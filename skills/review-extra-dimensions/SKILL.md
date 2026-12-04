---
name: "review-extra-dimensions"
description: "Extra code-quality review dimensions beyond the core audit skills — the author's own additions. Expects a path to a project directory. Checks test-coverage gaps on critical paths, naming/terminology consistency (one concept, one name), cohesion & coupling hotspots, and dead-code sweep, tagging each CONFIRMED finding with a severity (C/M/L) and appending to <project>/EXTRA_REVIEW.md (append-only, dated). Use when asked for a broader code-quality review, to find untested critical paths, naming drift, coupling hotspots, or dead code. Only identifies/reports; it does not fix."
---

# Review Extra Dimensions (the author's own additions)

Complementary review passes that materially improve quality, searchability, and
re-runnability beyond spec-deviation, code-smell, and best-practice gaps. Work from
the concrete files on disk, never assumptions. Audit-and-report only: appends findings
to a dated report, never edits code.

## Inputs

- `PROJECT`: a path to the project directory. Required. Resolve it and confirm it is a
  directory.
- Optional `SCOPE`: a sub-path or file list to limit the scan (default: whole
  implementation + test tree).

## The four extra dimensions (scan for each)

1. **Test-coverage gaps on critical paths.**
   - Find the behaviour most likely to break or most expensive to fix (public
     boundaries, error/edge cases, core business logic) and check whether a
     *meaningful* test covers it.
   - Flag: a critical path with no test; a test that asserts nothing meaningful (e.g.
     `assertTrue(true)`, no assertions); a test pinned to implementation (asserts
     private method names / line-dependent behaviour) so it breaks on harmless
     refactors.
   - Severity C covers a critical path with no safety net; M a real edge case with no
     test; L a weak-but-present test.

2. **Naming / terminology consistency.**
   - Pick each distinct concept the project deals with and check whether it has one
     canonical name used consistently across code, docs, and (via alias) spec.
   - Flag: two code names for the same concept (`Order` vs `Purchase`), a doc/spec name
     that differs from the code name for the same thing, synonyms scattered so `grep`
     can't find all uses.
   - This is the searchability dimension: a concept with several names is unfindable.

3. **Cohesion & coupling hotspots.**
   - For each class/package, estimate cohesion (does its members serve one purpose?)
     and coupling (how many other classes/packages it references).
   - Flag: god classes / god packages, high-coupling low-cohesion modules, a class
     referencing far too many others, feature envy, tramp data. Note *where* the
     hard-to-change spots are so people know before editing.

4. **Dead-code sweep.**
   - Find unused fields, methods, parameters, imports, local variables, unreachable
     branches, and commented-out blocks.
   - Flag each with file:line. Prefer the specific instance over a blanket "there is
     dead code". (A "possibly unused" public method that might be API is UNVERIFIED,
     not CONFIRMED.)

## Severity tiers

- **C (critical):** causes a real defect class or blocks maintenance (e.g. critical
  path with no test, concept with 3 names, god class that can't change).
- **M (moderate):** should fix — readability/searchability/maintainability cost.
- **L (low):** polish (e.g. a dead import, a nit).

## Procedure

1. **Map the project.** Resolve `PROJECT`. List implementation and test roots. Apply
   `SCOPE`. Record what exists.
   - *Done when:* you know the in-scope files and whether a test tree exists.

2. **Run each dimension.** For each of the four dimensions above, scan the in-scope
   files and capture concrete findings: the dimension, the exact construct / place,
   file:line, and severity. Mark each **CONFIRMED** only if verified in the file;
   otherwise **UNVERIFIED** (e.g. a possibly-unused public method).
   - *Done when:* all four dimensions have been scanned and each finding has an anchor
     and severity.

3. **Write the report — append, never overwrite.**
   - If `PROJECT/EXTRA_REVIEW.md` does not exist, create it; if it exists, read it and
     keep all prior content.
   - Append a new section headed `## YYYY-MM-DD — Extra-dimension review` plus a
     one-line scope note. Under it, group by dimension. Each finding is a bullet:
     `[C/M/L] <dimension> — <file:line> (<exact construct>)`. Mark CONFIRMED/UNVERIFIED.
     End with counts per dimension.
   - Append semantics: read the existing file, append the new section, write back.
     Preserve everything already there.
   - *Done when:* the existing file is unchanged except for the appended section.

4. **Verify.** Re-read `PROJECT/EXTRA_REVIEW.md`. Confirm: (a) prior sections intact,
   (b) new section appended, (c) every finding has a dimension, anchor, and severity,
   (d) no code file was modified. Report counts per dimension and the report path.
   - *Done when:* verification passes and you can name the report and the counts.

## Rules

- Only ever write `PROJECT/EXTRA_REVIEW.md`. Never edit implementation or tests.
- Findings must be concrete (exact construct + file:line). No generic "could be
  better".
- A missing/invalid `PROJECT` or an unreadable file is a blocker — state it, do not
  fabricate findings.
- The two "searchability" dimensions (naming consistency, dead code) are the ones that
  most directly serve the family's searchability goal; do not skip them.
- Identifies only. Fixes are the job of `refactor-code`, applying the same
  CONFIRMED/C-M-L records with behaviour preserved.
