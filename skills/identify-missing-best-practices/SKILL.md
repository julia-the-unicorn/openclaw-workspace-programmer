---
name: "identify-missing-best-practices"
description: "Identify missing best coding practices in a project. Expects a path to a project directory. Checks the implementation against a best-practice checklist (Java-focused: validation, error handling, resource management, immutability, enums/records, null policy, testing, style consistency, hygiene), records each gap with a file:line anchor and a severity (C/M/L), and appends CONFIRMED findings to <project>/BEST_PRACTICES.md (append-only, dated). Use when asked to find missing best practices, check code against good-Java conventions, or list quality-gate gaps. This skill only identifies/reports; it does not fix."
---

# Identify Missing Best Practices

Find where a project lacks practices that a careful Java codebase should have. A
*gap* = a place where an established good practice is absent and that absence creates
a defect class or a maintenance/searchability cost. Work from the concrete files on
disk, never assumptions. This is an audit-and-report skill: it never edits code — it
only appends findings to a best-practices report.

## Inputs

- `PROJECT`: a path to the project directory. Required. Resolve it and confirm it is a
  directory.
- Optional `SCOPE`: a sub-path or a comma list of package/file roots to limit the scan
  (default: the whole implementation, excluding test dirs unless indicated).

## Best-practice checklist (Java focus; scan for each)

**Correctness & robustness**
- Input validation at public boundaries (null, range, invariants); fail fast.
- Deliberate error handling — typed exceptions or explicit result types (`Optional`,
  sealed results), not silent swallows or bare `catch (Exception)`.
- No empty catch blocks / swallowed exceptions.
- `equals`/`hashCode`/`toString` consistent (or use `record`).
- Resources closed via try-with-resources (not manual `close()` that leaks on error).
- Thread-safety for shared state (immutability, sync, thread-safe collections) — or at
  least *documented* intent.
- Explicit null policy (`Optional` / `Objects.requireNonNull` / `@Nullable`+`@NonNull`
  declared), not silent null tolerance.

**API & type design**
- Enums / small value objects / `record`s used instead of magic values.
- Constructors fully initialise; getters don't mutate.
- `final` classes where inheritance isn't intended.
- No exposed mutable collections (return unmodifiable views / copies).

**Testing & quality gates**
- Tests assert behaviour, not implementation (no tests pinning private names/lines).
- Meaningful coverage of interesting paths (edges, errors, boundaries), not just happy
  path.
- Fast, deterministic tests (no sleeps/network in unit tests).
- A passing build/CI entry point (`./gradlew test`).
- Tests that can actually fail (an always-green test is worse than none).

**Style & consistency**
- Consistent formatting/naming across files (spot-check: do similar files differ?).
- No dead imports/fields; no commented-out blocks.
- Useful logging (consistent levels, no log-spam, no wrong-level swallow).

**Hygiene (only where it matters, not cargo-cult)**
- No obvious needless object churn in hot loops.
- Lazy init only with evidence.

## Severity tiers

- **C (critical):** absence will cause a real defect (e.g. no input validation on a
  public boundary, swallowed exceptions, resource leak on error).
- **M (moderate):** should fix — maintenance/searchability cost (e.g. magic values,
  inconsistent null policy, no test on a critical path).
- **L (low):** polish (e.g. minor style inconsistency, a nit).

## Procedure

1. **Map the implementation.** Resolve `PROJECT`. List source roots and (for the
   testing checklist) whether a test tree exists. Apply `SCOPE`. Record what exists.
   - *Done when:* you know which files are in scope and whether a test suite exists.

2. **Check each in-scope file against the checklist.** For each checklist item,
   determine if the practice is present, absent, or not-applicable (apply judgment —
   not everything applies to every project; don't cargo-cult). For each gap record: the
   checklist item, the exact place it should exist (file:line), and severity C/M/L.
   - Only **concrete** gaps you can point at. "Could have more tests" needs a specific
     critical path with no test.
   - Mark each gap **CONFIRMED** only if verified in the file; otherwise **UNVERIFIED**.
   - *Done when:* every applicable checklist item has been assessed and each gap has
     an anchor and severity.

3. **Write the report — append, never overwrite.**
   - If `PROJECT/BEST_PRACTICES.md` does not exist, create it; if it exists, read it
     and keep all prior content.
   - Append a new section headed `## YYYY-MM-DD — Missing best practices` plus a
     one-line scope note. Under it, group by severity (C/M/L). Each finding is a
     bullet: `[C/M/L] <practice missing> — <file:line>`. End with counts per severity.
   - Append semantics: read the existing file, append the new section, write back.
     Preserve everything already there.
   - *Done when:* the existing file is unchanged except for the appended section.

4. **Verify.** Re-read `PROJECT/BEST_PRACTICES.md`. Confirm: (a) prior sections
   intact, (b) new section appended, (c) every gap has a checklist item, anchor, and
   severity, (d) no code file was modified. Report counts per severity and the report
   path.
   - *Done when:* verification passes and you can name the report and the counts.

## Rules

- Only ever write `PROJECT/BEST_PRACTICES.md`. Never edit implementation.
- Findings must be concrete (exact place + file:line). No generic "could be improved".
- A missing/invalid `PROJECT` or an unreadable file is a blocker — state it, do not
  fabricate findings.
- Judge applicability; don't flag a best-practice gap where the practice genuinely
  doesn't apply.
- This skill identifies gaps only. Fixing is the job of `refactor-code`, applying the
  same CONFIRMED/C-M-L records with behaviour preserved.
