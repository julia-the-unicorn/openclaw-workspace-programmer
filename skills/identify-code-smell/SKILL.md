---
name: "identify-code-smell"
description: "Identify code smells in a project. Expects a path to a project directory. Scans implementation (mainly Java: src/**, *.java) for concrete code smells — naming, structure, object-orientation, data/state, and coupling — anchors each to a file:line, assigns a severity (C/M/L), and appends CONFIRMED findings to <project>/SMELLS.md (append-only, dated). Use when asked to find code smells, review code quality, or list what needs refactoring. This skill only identifies/reports; it does not fix."
---

# Identify Code Smells

Find concrete code smells in a project and record them in a dated, append-only report.
A smell is a surface symptom of a deeper structural problem — not necessarily a bug.
Work from the concrete files on disk, never assumptions. This is an audit-and-report
skill: it never edits implementation — it only appends findings to a smells report.

## Inputs

- `PROJECT`: a path to the project directory. Required. Resolve it and confirm it is a
  directory.
- Optional `SCOPE`: a sub-path or a comma list of files to limit the scan (default:
  the whole implementation). Useful for fast reviews of a recent diff.

## Smell catalog (grouped; scan for each)

- **Naming:** magic numbers/strings (bare literals with no named constant), vague or
  misleading names (`data`, `temp`, `list`, `thing`), name/behaviour divergence,
  abbreviations/encodings.
- **Structure:** long method (many decision points / deep nesting / many
  responsibilities), god object (class with many unrelated responsibilities), feature
  envy, data clumps (same fields always used together — should be a value object /
  `record`), long parameter list (> ~4), middle man, inappropriate intimacy, arrow /
  deeply nested code, dead code (unused fields/methods/params/imports/commented-out
  blocks), duplicate code (DRY), shotgun surgery.
- **Object-orientation:** primitive obsession (using primitives where an enum/value
  object fits), refused bequest (subclass not using inherited members), speculative
  generality (unused abstraction, single-implementer interface), lazy class,
  temporary field.
- **Data & state:** mutable shared/public fields, side effects in "pure-looking"
  methods, setters everywhere, null abuse (nulls passed/returned as normal values,
  pervasive null checks).
- **Dependency & coupling:** high coupling / low cohesion, tramp data, hidden
  dependencies, god package (package with many unrelated classes).

## Severity tiers

Tag every finding so reviews can be prioritised and re-run cheaply:
- **C (critical):** will cause a real defect or blocks maintenance (e.g. duplicate
  logic with drift risk, god class that can't change, deep arrow code with a bug).
- **M (moderate):** should fix — hurts readability/searchability but not immediately
  broken (e.g. magic number, vague name, long parameter list).
- **L (low):** polish — cosmetic, low payoff (e.g. minor dead import, naming nit).

## Procedure

1. **Map the implementation.** Resolve `PROJECT` to an absolute path. List the source
   roots (`src/**`, `*.java`, `src/main`, `src/test`). Apply `SCOPE` if given. Record
   what exists.
   - *Done when:* you know which files are in scope.

2. **Read each in-scope file** and check its members against the smell catalog above.
   For each smell found, record: the smell type, the exact offending construct (a
   quoted method/field/line), the file:line, and a severity C/M/L. Prefer the specific
   cause over the symptom (e.g. "duplicate discount logic in A and B" over "long
   method").
   - Only **concrete** smells: something you can point at with a name and a line. No
     vague "could be better".
   - Mark each the smell **CONFIRMED** only if you verified it directly in the file;
     if you suspect but cannot pin it down, record as **UNVERIFIED**.
   - *Done when:* every in-scope file has been checked and each smell has a type,
     anchor, and severity.

3. **Prioritise.** Order findings by severity, then by how more than one smell shares a
   root cause (cluster related smells — they likely share one refactor). Note clusters
   so `refactor-code` can fix the cause once.
   - *Done when:* findings are ordered and clusters are identified.

4. **Write the report — append, never overwrite.**
   - If `PROJECT/SMELLS.md` does not exist, create it; if it exists, read it and keep
     all prior content.
   - Append a new section headed `## YYYY-MM-DD — Code smells` plus a one-line scope
     note. Under it, group by severity (C/M/L). Each finding is a bullet:
     `[C/M/L] <smell type> — <file:line> (<exact construct>)`. End with counts per
     severity.
   - Append semantics: read the existing file, append the new section, write back.
     Preserve everything already there.
   - *Done when:* the existing file is unchanged except for the appended section.

5. **Verify.** Re-read `PROJECT/SMELLS.md`. Confirm: (a) prior sections intact,
   (b) new section appended, (c) every finding has a type, anchor, and severity,
   (d) no implementation file was modified. Report counts per severity and the report
   path.
   - *Done when:* verification passes and you can name the report and the counts.

## Rules

- Only ever write `PROJECT/SMELLS.md`. Never edit implementation.
- Findings must be concrete (exact construct + file:line). No style opinions.
- A missing/invalid `PROJECT` or an unreadable file is a blocker — state it, do not
  fabricate findings.
- This skill identifies smells only. Fixing is the job of `refactor-code`, which will
  apply the same CONFIRMED/C-M-L records with behaviour preserved.
