---
name: "manage-project-docs"
description: Top-level front-door that routes project-documentation and drift work to the right sub-skill and chains them: create-project-architecture-docs (new index/architecture), update-project-architecture-docs (sync after a feature), use-project-architecture-docs (navigate before editing), document-project-findings (doc/findings.md), author-docs-or-fixes-from-live-code (verify claims), review-project-inconsistencies (audit 4 layers), resolve-project-inconsistencies (fix findings). Use when asked to document a project, update docs, audit for drift, fix findings, or resolve mismatches — you should not have to guess which of several overlapping doc skills applies.
---

# Manage Project Documentation & Drift (top-level orchestrator)

This is a management/front-door skill: it reads the user's intent, picks the correct
sub-skill from the documentation family, and chains the multi-step workflows. It does
**not** re-implement any sub-skill; it routes to them and sequences them.

## Sub-skills it manages (the family)

| Sub-skill | Where | What it does | Invoke when |
|---|---|---|---|
| `create-project-architecture-docs` | `<workspace>/skills/` | navigation-oriented index (`doc/README.md`), architecture.md, terminology.md, per-module files | "document this project's architecture", "build a project map", first-time docs |
| `document-project-findings` | workshop-skills | `doc/findings.md` from code/tests/comments | "write a findings doc" mirroring a sibling's structure |
| `update-project-architecture-docs` | `<workspace>/skills/` | sync docs after a feature/refactor | "update the docs" on a project that has the doc set |
| `use-project-architecture-docs` | `<workspace>/skills/` | navigate via /doc before adding a feature | "add a feature / refactor", find where to change |
| `author-docs-or-fixes-from-live-code` | `<workspace>/skills/` | verify every claim against live code; docs follow code | writing any doc/fix/claim, resolving a doc-vs-code disagreement |
| `review-project-inconsistencies` | workshop-skills | append findings to `INCONSISTENCIES.md` across 4 layers | "audit for drifts/contradictions", validate docs vs code vs tests |
| `resolve-project-inconsistencies` | workshop-skills | verify + fix stale side, archive to `Old-Inconsistencies.md` | "fix the drift / resolve the inconsistencies" |

## When to use

- The request is documentation-, audit-, or drift-flavored but doesn't name a specific
  skill. This router decides which one applies.

## Decision & routing procedure

1. **Classify the request** against the sub-skills' triggers:
   - *New docs / first-time map* → `create-project-architecture-docs`.
   - *Update existing docs after changes* → `update-project-architecture-docs`.
   - *Add a feature / find where to change* → `use-project-architecture-docs` first.
   - *Write a findings doc* → `document-project-findings`.
   - *Audit for contradictions / validate* → `review-project-inconsistencies`.
   - *Fix drift already recorded* → `resolve-project-inconsistencies`.
   - *Write/fix any single doc claim* → `author-docs-or-fixes-from-live-code` discipline.
   - Ambiguous/mixed → pick the dominant intent; if the user said "document and audit",
     do the create/update docs step **then** the review step (see chaining below).

2. **Resolve each sub-skill's command identity** before invoking. Workspace skills use
   their directory names (`<workspace>/skills/<name>`). Workshop-skills may expose a
   hashed deployable name (e.g. `s_review_pr_...`) — look these up via `skills_read` /
   the personal library `list` rather than assuming, and load the sub-skill's SKILL.md
   to read its full inputs (`PROJECT` path, output files) before acting.

3. **Apply `author-docs-or-fixes-from-live-code` as a running discipline** on *every*
   route: treat running code/tests as ground truth, never trust a prior README/memory
   for a mutable fact, cite `file:line`, and prefer the code side when docs diverge
   (unless a recorded ADR/user decision says otherwise).

4. **Chain review → resolve when both were requested (or drift was found).**
   `review-project-inconsistencies` only *writes the report*; it never fixes. If the
   user wants findings fixed, follow it with `resolve-project-inconsistencies` so the
   stale side actually gets corrected and archived. Do not skip the fix step and call
   it "done".

5. **Verify the deliverable.** For docs: the index/architecture/terminology/module
   files exist and each concrete claim has a live-code anchor. For a review: the report
   path and finding count. For a resolution: findings are fixed or their blocker
   recorded, and archived.

## Lifecycle of a docs task (typical full chain)

1. `create-project-architecture-docs` → `doc/` index + architecture + terminology + modules.
2. `update-project-architecture-docs` (again) after each feature/refactor that changes a module or breaks a link.
3. Periodically `review-project-inconsistencies` → `INCONSISTENCIES.md`.
4. `resolve-project-inconsistencies` → fix + archive.

## Pitfalls / routing rules

- Don't re-derive a sub-skill's procedure here; this skill only selects and sequences.
- Don't run `resolve` without a preceding `review` (or an existing populated
  `INCONSISTENCIES.md`); `resolve` needs findings input.
- Don't skip live-code verification (`author-docs-or-fixes-from-live-code`) on any
  claim — it is the anti-drift guarantee that keeps this family honest.
- If the project has no `doc/` set, `update`/`use-project-architecture-docs` may not
  apply; fall back to create first and say so.
- Prefer `ls`/`read` over chained-shell `exec` for survey/inspection (see
  `build-under-restricted-exec` for the exec constraints on this host).
