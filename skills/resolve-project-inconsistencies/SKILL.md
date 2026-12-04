---
name: resolve-project-inconsistencies
description: "Resolve cross-layer inconsistencies that a prior review recorded in <project>/INCONSISTENCIES.md. For each confirmed finding, verify the ground truth against the live code/tests/examples, decide which side is stale (default: documentation follows the running code), fix the stale side, then move the resolved finding plus how it was resolved to <project>/Old-Inconsistencies.md and clear it from INCONSISTENCIES.md. Use when asked to fix the drift, resolve mismatches, or reconcile docs with a reviewed project."
---

# Resolve a Project's Inconsistencies

Consume the findings recorded in a project's `INCONSISTENCIES.md` (produced by the
`review-project-inconsistencies` skill) and resolve them one by one. Work from the
concrete files on disk, never assumptions. This skill *fixes* the mismatches; it is
the review skill's counterpart.

## Inputs

- `PROJECT`: a path to the project directory. Required. Resolve it first and confirm
  it exists and is a directory.
- Source of findings: `PROJECT/INCONSISTENCIES.md`. If it is missing or empty, state
  that there is nothing to resolve and stop.
- Archive target: `PROJECT/Old-Inconsistencies.md`. If it does not exist, create it;
  it follows the report's archive pattern (prior content preserved, new dated section
  appended).

## Orientation

For each finding, identify the two (or more) involved layers and open the cited files:
implementation (`src/**`), tests (`src/test/**`, `*Test.*`), examples (shipped
`example/**` output such as `model.yaml`), and documentation (`README.md`, `docs/**`).
Read the actual artifacts — a finding may be stale or may point at the wrong line, so
verify each one before acting.

## Procedure

1. **Read the findings.** Read `PROJECT/INCONSISTENCIES.md` and `PROJECT/Old-Inconsistencies.md`
   (if present). Record the current findings and the established archive pattern
   (typically: verbatim findings kept, then a dated `## Resolution status (YYYY-MM-DD)`
   section mapping each finding to how it was resolved).

2. **Establish ground truth for each finding.**
   - Determine what the implementation *actually* does (public symbols, defaults, CLI
     flags, signatures, formats, emitted shapes) by reading the code.
   - Check whether tests and shipped examples agree with the code.
   - Check what the documentation claims.
   - *Done when:* for each finding you can name the two conflicting values and the
     files/lines where each lives, and which side the code-plus-tests-plus-examples
     support.

3. **Decide the resolution direction.**
   - If code, tests, and examples agree but the docs disagree: the docs are stale —
     the fix is to update the documentation to match the running code.
   - If behavior genuinely conflicts across code/tests/examples (two live artifacts
     disagree), determine the intended contract from tests+examples (or ask the user).
   - If the intended solution is **not clear** — which side should win is genuinely
     ambiguous and you cannot infer it from the files — ask the user. Do not guess.
   - *Done when:* each finding has a decided direction: which artifact is stale and
     what the corrected text should be.

4. **Fix the stale side only.** By default, edit only documentation
   (`README.md`, `docs/**`, `typst/README.md`). Do **not** edit implementation,
   tests, or example files unless the user explicitly directs otherwise (e.g. "the
   examples are correct — update the docs" implies the examples are authoritative and
   must be left alone). Write the smallest correct change for each finding. If several
   findings touch the same passage, merge them into one consistent edit.

5. **Move resolved findings to the archive.** Append a new dated section to
   `PROJECT/Old-Inconsistencies.md` containing the resolved findings plus a
   `Resolution status` block that records, per finding, what was changed and in which
   file(s). Preserve all prior archive content.

6. **Clear the resolved findings from `INCONSISTENCIES.md`.** Replace the resolved
   finding bodies with a short outcome note (or state there are no open findings),
   pointing at the archive. Keep the report header/scope so the file stays useful as
   the working report.

7. **Verify.** Re-read the edited files. Confirm: no implementation/test/example file
   changed (unless directed), every finding is either fixed in docs or its blocker
   recorded, the archive section lists each resolved finding with how it was resolved,
   and `INCONSISTENCIES.md` no longer lists open resolved findings. Report the per-finding
   resolution and the archive path.

## Rules

- Verify each finding against the code before fixing it; a finding may be stale.
- Default resolution is **docs follow the running code**; treat tests and shipped
  examples as authoritative references along with the code.
- **Never edit implementation, tests, or examples unless the user says otherwise.**
- If the intended solution is unclear, ask the user rather than guess.
- Preserve prior content of `INCONSISTENCIES.md` and `Old-Inconsistencies.md`; append,
  never overwrite.
- Report a concrete blocker if the project path is invalid, a cited file cannot be
  read, or a finding cannot be safely resolved.
