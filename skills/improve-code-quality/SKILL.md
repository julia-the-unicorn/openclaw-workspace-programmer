---
name: "improve-code-quality"
description: "Master orchestrator over the code-quality skill family. Routes and chains the sub-skills (identify-spec-deviation, identify-code-smell, identify-missing-best-practices, review-extra-dimensions, refactor-code, update-documentation) to improve a project's code quality WITHOUT increasing complexity, improving searchability and documentation. Splits work into a FAST review (run often, after each change: safe, behaviour-preserving, no breaking changes) and a DEEP review (run rarely: structural, may propose breaking changes — asks the user first, finds and fixes the smallest detail). Expects a path to a project directory and a review tier. Use when asked to improve a project's code quality, run a code-quality/fast/deep review, or clean up a Java project."
---

# Improve Code Quality (master orchestrator; fast + deep tiers)

This is a management/front-door skill: it reads the user's intent and the chosen review
tier, picks the correct sub-skill(s) from the code-quality family, and sequences them.
It does **not** re-implement any sub-skill — it routes to them and chains them. It
enforces the family's two invariants: **improve quality without increasing net
complexity**, and **behaviour-preserving unless the user consents to a breaking
change (deep review only)**.

## Sub-skills it manages (the family)

| Sub-skill | Where | What it does | Invoke when |
|---|---|---|---|
| `identify-spec-deviation` | `<workspace>/skills/` | spec ↔ code deviation report → `DEVIATIONS.md` | "does code match the spec?" |
| `identify-code-smell` | `<workspace>/skills/` | code-smell report → `SMELLS.md` | "find smells / long methods / god classes" |
| `identify-missing-best-practices` | `<workspace>/skills/` | best-practice gap report → `BEST_PRACTICES.md` | "what good-Java practice is missing?" |
| `review-extra-dimensions` | `<workspace>/skills/` | own additions: test gaps, naming consistency, coupling, dead code → `EXTRA_REVIEW.md` | "broader quality / untested paths / naming drift" |
| `refactor-code` | `<workspace>/skills/` | fixes findings (smells, gaps, deviations) behaviour-preserving → archive | "fix the smells / resolve findings" |
| `update-documentation` | `<workspace>/skills/` | syncs docs to live code, one canonical name per concept | "update docs / fix doc drift / naming" |

Related siblings it should not duplicate: `review-project-inconsistencies` /
`resolve-project-inconsistencies` (the documentation/audit family — use them for pure
doc-vs-code-vs-test drift; this family is code-quality focused). If a request is
documentation-drift-only, route there instead.

## The fast vs deep split (the core decision)

- **FAST review** — run *often* (after each change / commit). Cheap, surface-level,
  **zero behaviour change, no breaking changes**, safe to run unattended.
  - Applies on a small scope: the recent diff / changed files, plus light
    whole-project hygiene that is risk-free to flag (dead code, naming, magic values,
    formatting, doc/standard naming drift).
  - Runs: `identify-code-smell` (C/M scoped to the change), `identify-spec-deviation`
    (the changed behaviour vs spec), `update-documentation` (the changed feature),
    `identify-missing-best-practices` (light), `review-extra-dimensions` (light:
    naming/dead-code only).
  - Fixes: safe renames, extract constants, dead-code removal, doc sync — all
    behaviour-preserving, via `refactor-code` *fast-only* rules. Any risky/breaking item
    is *promoted to a deep-review ticket*, never attempted now.
  - **Never asks the user** — fast review must complete unattended. If a finding
    can't be fixed safely, record it for deep review.
- **DEEP review** — run *rarely*. Whole-project structure, root causes, the smallest
  detail/error. **May propose breaking changes** (public API, behaviour, architecture)
  — **must ask the user before implementing any of them**.
  - Runs the full set over the whole project: all identify/review skills at full depth,
    then `refactor-code` (all findings) and `update-documentation`.
  - The deep review *proposes* structural fixes (split a god class, change a module
    boundary, fix a spec deviation that needs behaviour change) and asks the user which
    to proceed with, then implements each in behaviour-preserving steps once consented.
  - It also hunts for and fixes the smallest detail/error in the project.

## Invariants (enforced on every route)

1. **Do not increase net complexity.** Every fix must leave the code simpler to read
   than before, or be reverted. If a refactor adds indirection with no measurable gain,
   skip it (this is the anti-over-engineering guard).
2. **Behaviour-preserving unless consented.** Only a deep review, with the user's
   explicit go-ahead, may change behaviour/API/structure.
3. **Improve searchability and documentation.** Naming consistency (one concept, one
   name) and keeping docs in sync with code are first-class goals, not afterthoughts.
4. **Re-runnable and general.** Take a `PROJECT` path; never hard-code paths or file
   lists; re-derive the map each run; append dated reports so re-runs show progress.

## Decision & routing procedure

1. **Take `PROJECT` and the tier.** Resolve `PROJECT` to a directory. If no tier is
   named, ask one blocking question: "fast (frequent, safe) or deep (rare, structural,
   may need a breaking-change decision)?" Default to fast if the user is unsure and the
   recent change is small.
2. **FAST:**
   - Determine the scope: the recent diff (git diff of the last commit/uncommitted
     changes) or the changed files the user names. Apply that scope to all identify
     passes.
   - Run identify passes scoped to the change: `identify-code-smell`,
     `identify-spec-deviation`, `identify-missing-best-practices` (light),
     `review-extra-dimensions` (naming + dead-code only).
   - Apply safe `refactor-code` fixes (behaviour-preserving only). Promote risky items
     to a `DEEP-REVIEW-NOTES.md` ticket instead of fixing now.
   - Run `update-documentation` for the changed feature.
   - Verify tests still green; report changed files, fixes applied, and what was
     promoted to deep review.
3. **DEEP:**
   - Run the full identify set over the whole project: `identify-spec-deviation`,
     `identify-code-smell`, `identify-missing-best-practices`, `review-extra-dimensions`.
   - Prepare the structural proposal: read all findings, cluster root causes, and draft
     the refactor plan (which structural/spec/breaking fixes are candidates).
   - **Ask the user** which structural fixes to proceed with (breaking/behavioural or
     deep/architectural changes are never implemented without consent).
   - Implement consented fixes via `refactor-code` in behaviour-preserving steps, then
     `update-documentation`.
   - Verify tests green; report what was changed, what was asked, and what was deferred
     or declined.
4. **Verify the deliverable.** Confirm the findings report(s) exist with the appended
   dated sections, the fixes are applied and behaviour-preserving, docs match code, and
   net complexity did not rise. Report the concrete outcome and the report paths.

## Lifecycle (typical deep cycle)

1. `identify-spec-deviation` + `identify-code-smell` + `identify-missing-best-practices`
   + `review-extra-dimensions` → the audit reports.
2. Review + cluster findings → structural proposal.
3. Ask user for breaking/structural consent.
4. `refactor-code` fixes (behaviour-preserving, consented items).
5. `update-documentation`.
6. Re-run the fast path after each change to catch new smells immediately.

## Pitfalls / routing rules

- Don't re-derive a sub-skill's procedure here; this skill only selects and sequences.
- **Don't let a deep review do breaking changes without asking.** That is the tier's
  defining boundary.
- Don't let a fast review attempt a breaking/structural fix; promote it instead.
- Don't increase net complexity in pursuit of "clean code" — the family's stated goal
  is improvement *without* added complexity.
- If the request is pure documentation-drift audit/fix, route to
  `manage-project-docs` (its review/resolve skills) instead of this family.
- Prefer `ls`/`read` for inspection; use the project's build entry point (e.g.
  `./gradlew test`) to verify, per the exec constraints of this host.
