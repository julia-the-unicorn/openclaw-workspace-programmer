---
name: "refactor-code"
description: "Refactor code to fix problems identified by the sibling audit skills (identify-spec-deviation, identify-code-smell, identify-missing-best-practices) — or manually supplied findings. Expects a path to a project directory. For each CONFIRMED finding, verify ground truth against the live code/tests, apply the smallest behaviour-preserving refactor (renames, extract constants/methods, value objects, dead-code removal, doc sync), keep tests green, and record each fix in the project's findings archive. Asks the user before any breaking/structural change or anything that raises net complexity. Use when asked to refactor a project, fix smells, or resolve review findings."
---

# Refactor Code (fix smells, best practices, and spec deviations)

Consume findings from the family's audit skills (`SMELLS.md`, `BEST_PRACTICES.md`,
`DEVIATIONS.md`, and/or `INCONSISTENCIES.md`) and fix them one by one with
behaviour-preserving changes. Work from the concrete files on disk, never assumptions.
This skill *fixes*; it is the counterpart to the identify/review skills.

## Inputs

- `PROJECT`: a path to the project directory. Required. Resolve it and confirm it is a
  directory.
- Sources of findings (read any/all that exist):
  - `PROJECT/SMELLS.md` (from `identify-code-smell`)
  - `PROJECT/BEST_PRACTICES.md` (from `identify-missing-best-practices`)
  - `PROJECT/DEVIATIONS.md` (from `identify-spec-deviation`)
  - `PROJECT/INCONSISTENCIES.md` (from `review-project-inconsistencies`)
- Archive target: `PROJECT/Old-Refactorings.md` (created if missing; prior content
  preserved, new dated section appended).
- Test entry point (optional, auto-detected): `./gradlew test`, `mvn test`, etc.

## Master refactoring rules (applies to every fix)

1. **Improve, don't expand.** Same behaviour, better structure. No new features during
   a refactor.
2. **Smallest correct change.** One smell/issue at a time; each change reviewable.
3. **Complexity guard.** If a fix adds net complexity (indirection, extra layers) with
   no measurable gain, don't do it — prefer the simpler alternative. Simple beats
   clever.
4. **Tests green before and after.** A refactor that breaks the build/tests is not
   done. If there's no test safety net and the change is non-trivial, add a test first
   or pause and ask.
5. **Refactor toward the spec.** If the change would *introduce* a spec deviation,
   stop and reconsider.

## Procedure

1. **Read the findings.** Read the relevant findings file(s). For each finding record:
   the issue type (smell / best-practice gap / spec deviation / doc inconsistency), the
   exact construct + file:line, severity, and the CONFIRMED/UNVERIFIED status. Prefer
   CONFIRMED items; treat UNVERIFIED as leads to verify, not fix.
   - *Done when:* you have a concrete, ordered list of issues to address.

2. **Verify ground truth for each finding before acting.** Open the cited file(s), read
   the actual code/tests, and confirm the finding is still true (a finding may be stale
   or point at the wrong line). For spec deviations, re-read the spec clause and the
   code; decide against the ground-truth rule from `identify-spec-deviation` (code +
   passing tests = what it does; spec = what was requested).
   - *Done when:* for each issue you can name the two values at stake and which files
     they live in.

3. **Decide the fix for each issue.**
   - **Code smells:** apply a behaviour-preserving recipe: long method/arrow code →
     extract method + early returns/guard clauses; duplicate code → extract; long
     parameter list / data clumps → value object (`record`); primitive obsession →
     enum/value object; magic values → named constants/enums; dead code → delete
     (recoverable via VCS); vague names → rename to reveal intent (all uses);
     god class → split by responsibility; god switch → polymorphism *only* when types
     are stable and it genuinely lowers complexity (else document the switch).
   - **Best-practice gaps:** add the missing practice at the concrete site (e.g.
     validate a boundary, use try-with-resources, replace a swallowed catch with a
     typed error, make a collection unmodifiable, add a meaningful test for an
     untested critical path). Keep it minimal.
   - **Spec deviations:** fix the *stale side*. Default: docs follow the running code;
     if code + tests agree on behaviour and only the spec is stale, do **not** change
     code — flag the need to update the spec and ask the user (a spec is usually an
     external contract; changing it unilaterally may be wrong). If the code really
     deviates from an authoritative spec, that is a **behaviour change — ask the user
     first** before implementing.
   - **Doc inconsistency:** update the documentation to match the running code (see
     `update-documentation`).
   - *Ask the user before:* any breaking/public-API change, any behavioural change,
     any deep/structural change (module boundaries, inheritance, dependency
     direction), or any fix whose correct direction is ambiguous. Do not guess.
   - *Done when:* every issue has a decided fix that preserves behaviour (or an
     explicit ask-the-user blocker recorded).

4. **Apply the fixes.** Edit only the files each fix requires. Apply the smallest
   correct change per issue. Where several findings share a root cause, fix the cause
   once. Do **not** touch the spec, tests' behavioural expectations, or unrelated code
   unless a given fix requires it (e.g. adding a missing validation test).
   - *Done when:* each fix is applied and is behaviour-preserving.

5. **Verify.** Run the test entry point (e.g. `./gradlew test`) and confirm it stays
   green (or that any change is exactly the intended fix). Re-read the changed files:
   no unrelated edits, no net complexity increase, names still consistent, no new
   spec deviation. If the build can't run on this host, say so and verify by
   re-reading the changed code carefully.
   - *Done when:* tests green (or blocker stated) and each changed file reads
     correctly.

6. **Record the fixes in the archive.** Append a new dated section to
   `PROJECT/Old-Refactorings.md` listing, per finding: the issue, what changed, and in
   which file(s). Then update the source findings file(s): for each fixed finding,
   replace the body with a short "fixed — see Old-Refactorings.md YYYY-MM-DD" note.
   Preserve the report headers and any *unfixed* findings.
   - *Done when:* archive lists every resolved finding with how it was resolved, and
     the findings file(s) no longer list open resolved items.

## Rules

- Verify each finding against live code before fixing it; a finding may be stale.
- **Never increase net complexity.** Prefer the simpler refactor. If the only fix adds
  complexity, pause and ask.
- **Ask the user before** breaking changes, behavioural changes, deep/structural
  changes, and when the correct direction is ambiguous.
- Fix one issue at a time in smallest correct increments; keep tests green.
- Preserve prior content of the findings file(s) and the archive; append, never
  overwrite.
- A refactor that introduces a spec deviation or changes public behaviour without
  consent is a failure, not a fix.
- Report a concrete blocker if `PROJECT` is invalid, a cited file cannot be read, the
  build cannot run, or a fix's direction is genuinely ambiguous and needs the user.
