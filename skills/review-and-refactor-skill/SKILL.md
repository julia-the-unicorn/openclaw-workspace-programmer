---
name: "review-and-refactor-skill"
description: Review a skill's runtime results against its own description, identify problems, inconsistencies, loops, and misunderstandings in the skill's process, then refactor the skill and present every change to the user for review. If the skill becomes quite long, split it into several sub-skills (thin top-level manager + focused leaves). Use when a skill produced wrong/surprising output, when a skill description diverges from what it actually does, when a skill keeps looping or misunderstanding its goal, or when asked to "review/improve/refactor a skill" or "split a long skill".
---

# Review and Refactor a Skill

A meta-refinement loop: it audits a **skill** the way `review-project-inconsistencies`
audits a **code project**, but the "layers" are the skill's *description* (its SKILL.md)
and its *runtime results* (what actually happened when the skill ran). It finds process
defects, proposes a refactor (or a split into sub-skills), and hands **every** change to
the user for review before anything is applied. It never silently overwrites a skill.

This complements — but does not duplicate — `skill-creator` (validates SKILL.md
*structure*), `review-project-inconsistencies` (audits a *code project*), and the
skill-workshop reactive "that learned skill was wrong → patch it" fix.

## When to use

- A skill's output was wrong, surprising, or inconsistent.
- The skill description claims behavior the skill does not actually perform (or
  vice-versa).
- A skill keeps looping / re-entering a step / never terminates, or repeatedly
  misunderstands its goal.
- Asked to review, improve, refactor, or split a skill.

## Inputs

- `TARGET`: the skill name (or path to its SKILL.md / directory). Resolve it first and
  confirm it exists and is readable.
- Evidence of runtime results: recent executions of the skill — the artifacts it
  produced, the session history around it, or a fresh dry run of its key step. If no
  recorded results exist, say so and base the review on the description + a live trace.

## Procedure

### Phase 1 — Load the description and map it
1. **Read the full SKILL.md** of `TARGET` (frontmatter + body). Note the `name`,
   `description`, how it expects to be invoked, its input contract, its steps, and its
   stated verification / "Done when".
2. **Inventory its claims as a contract**: every step, every file/command/tool/path it
   references, every trigger it advertises in `description`, every outcome it promises.
3. *Done when:* you can state, for each step: what it does, what it needs, what it
   produces, and how the description advertises it.

### Phase 2 — Gather and verify runtime results
4. **Collect actual results.** Use recorded evidence (artifacts, prior session log) or
   run a minimal live trace of the skill's core step. Compare what the skill *actually
   does/produces* against the description's claims.
5. **Verify every referenced file/command/tool/path exists and is used as described**
   (the `author-docs-or-fixes-from-live-code` discipline, applied to the skill itself:
   the running behavior is ground truth, the description is the doc). If a step points
   at a missing/renamed asset or a tool that doesn't exist, that is a defect.
6. *Done when:* every ambiguity is resolved to "description-matches-runtime" or a
   concrete divergence, and you can cite where each side lives (file/step/line).

### Phase 3 — Classify defects
Find and, for each, record *where it lives* (which step/line) + *evidence*:
- **Problem** — a step that fails, is unreachable, has a wrong order, or produces wrong
  output under a described circumstance.
- **Inconsistency** — description ≠ body / description ≠ runtime (advertises behavior
  that differs from what the steps do or from real results), a step referencing a
  non-existent asset, duplicated or contradictory instructions.
- **Loop** — a step that re-enters an earlier step, a review/retry that can recurse
  without a terminating condition, self-referential routing, or a workflow that never
  reaches its "Done when".
- **Misunderstanding** — ambiguous or misleading phrasing in `description` or a step
  that made the skill (or a reader) act on the wrong interpretation (wrong input
  contract, wrong layer, wrong target).
7. Also record the **cohesion signal**: does the skill do more than one distinct job?
   Estimate the procedural body length. If the body is long **or** covers multiple
   unrelated jobs, flag "candidate for split".
8. *Done when:* a numbered findings list exists, each item tagged
   `[problem|inconsistency|loop|misunderstanding|split-candidate]` with evidence and a
   location.

### Phase 4 — Design the refactor
9. **Propose the smallest correct change for each finding.** Prefer fixing the
   description to match the real, intended behavior (docs-follow-code), unless the
   *process* itself is wrong and needs the steps changed. Merge findings touching the
   same passage into one edit.
10. **Decide split vs edit.** Split when the body is quite long (approx. >150–200 lines)
    **or** it performs more than one distinct job. When splitting:
    - Name a thin **top-level manager** (`manage-<family>` or `<topic>-<verb>`) that
      routes by intent to the leaves.
    - Name each **leaf sub-skill** and state exactly which steps/inputs each holds and
      how the manager dispatches to it (see the `manage-project-docs` /
      `render-and-verify` / `manage-skills` pattern in `<workspace>/skills/`).
    - Keep the routing conditions in each leaf's `description` so discovery still works.
11. *Done when:* a concrete refactor plan exists — either an edited single skill or a
    manager + leaf set — with each sub-skill's job and boundary stated.

### Phase 5 — Present changes for review (never auto-apply)
12. **Produce a review package** the user can approve before anything is written:
    - A summary of each finding and its resolved direction.
    - The proposed new/edited text (or the manager + leaves' texts for a split) as a
      diff or full proposed content.
    - Explicitly: **do not modify the target skill** until the user approves. For
      workspace skills (ordinary files the user owns) this means writing the proposal
      as a proposal, not in place; for learned skills use the skill-workshop pending /
      versioned flow.
13. **State the split decision** if a split-candidate was found: which sub-skills, what
    each holds, and why (length/count-of-jobs). Ask the user to confirm the split
    boundaries too, since splitting changes how the skill is discovered.
14. *Done when:* the review package is delivered and the user has either approved
    (then apply and report) or requested changes. If approved and applied, re-validate
    the result (frontmatter parses, steps are concrete, `name`/`description` present,
    pointers resolve) before reporting done.

## Principles

- **The skill's runtime behavior is ground truth; its description is the doc.** When
  they disagree, default to changing the description to match intended real behavior —
  but if the *process* is wrong, fix the steps and say so.
- **Never silently overwrite a skill.** Every change goes to the user for review first.
- **Splitting is for length or job-count, not for cleanliness alone.** Split when the
  body is quite long (>~150–200 lines) or does several distinct jobs; keep thin managers
  that only route, so you don't create a new meta-layer just to reorganize.
- **Findings must be concrete** — step/line + either the two diverging values or the
  reproducible failure — never "could be better".

## Pitfalls

- Don't conflate this with `skill-creator` (structure validation) or
  `review-project-inconsistencies` (code-project audit); this targets a skill's
  description-vs-results and its process.
- Don't apply edits during review; produce the review package and wait for approval.
- Don't split a short single-job skill just to look tidy; keep it one file.
- When splitting, don't duplicate steps across leaves or leave the manager without a
  concrete routing table.
- If the target skill's results are unrecorded, say so and use a live trace rather than
  inventing evidence.
