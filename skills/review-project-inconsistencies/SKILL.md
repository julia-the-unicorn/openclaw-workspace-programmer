---
name: review-project-inconsistencies
description: "Review a project for inconsistencies across four layers: implementation, tests, documentation, and specification (if given). Expects a path to a project directory. Cross-check the layers against each other, record concrete mismatches, and append results to <project>/INCONSISTENCIES.md (created if missing; prior content preserved, findings appended in a new section). Use when asked to audit a project for contradictions between code, tests, docs, or a spec, to find drift, or to validate that documented behaviour matches what is implemented and tested."
---

# Review a Project for Inconsistencies

Audit one project (a directory path the user provides) and append cross-layer inconsistency findings to the project's `INCONSISTENCIES.md`. Work from the concrete files on disk, not assumptions. This is a review-and-report skill: it never edits source, tests, or docs to fix findings by default — it only writes the consistency report.

## Inputs

- `PROJECT`: a path to the project directory (relative or absolute). Required. Resolve it first and confirm it exists and is a directory.
- Layers to compare, in priority order (a layer that exists on disk is compared; a missing layer is reported as absent, not compared):
  1. `implementation` — the actual source code that ships behaviour (e.g. `src/`, `*.java`, `*.py`, `*.ts`).
  2. `tests` — executable tests asserting behaviour (e.g. `src/test`, `test/`, `tests/`, `*Test.*`).
  3. `documentation` — human-facing docs describing the project (e.g. `README.md`, `docs/`, `AGENTS.md`, CLI help text).
  4. `specification` — only if given; an authoritative spec the project claims to satisfy (e.g. `spec`, `SPEC`, `spec.md`, or an explicitly named spec path). Treat prose that merely claims spec (e.g. an ISSUES list) as documentation unless the user calls it a spec.
- Output: findings appended to `PROJECT/INCONSISTENCIES.md`. This is the only file this skill writes.

## Procedure

1. **Locate and map the layers.** Resolve `PROJECT` to an absolute path. List its top level and record what exists for each layer: source roots, test roots, docs files, and any spec file.
   - *Done when:* each layer is marked present or absent with the concrete paths found.

2. **Establish each layer's own ground truth.**
   - Implementation: extract the observable contract — public symbols, class/method/field names, CLI flags, config keys, filenames, formats, defaults.
   - Tests: extract what each test asserts — names, arguments, expected outcomes it pins.
   - Docs: extract every concrete claim — command syntax, option names, default values, feature lists, example outputs, diagrams.
   - Spec (if given): extract the normative requirements (numbered clauses, behaviour rules, required names/fields).
   - *Done when:* each present layer has a concrete inventory of its claims/contract.

3. **Cross-check the layers pairwise.** Compare inventories and record only concrete mismatches (exact-name or exact-value disagreements — not style opinions). Check at minimum:
   - Implementation ↔ docs: a documented option/symbol/flag/format the code lacks, or implemented behaviour docs describe differently (wrong default, wrong name, wrong signature).
   - Implementation ↔ tests: a test referencing a symbol/behaviour the implementation lacks, or implemented behaviour no test exercises.
   - Tests ↔ docs: tests assert one behaviour while docs describe another (e.g. a CLI default, naming rule, output format).
   - Spec ↔ any layer (if a spec is given): the spec says X but implementation/docs/tests do Y; or a layer claims conformance but contradicts a concrete clause.
   - Record each mismatch with: the two layers, the concrete disagreement (exact values), and the file(s)/line/identifier where each side lives. If exactness cannot be verified from a file, record it as an UNVERIFIED lead, not a confirmed finding.
   - *Done when:* each layer pair has been checked and each finding states the exact conflicting values and where each lives.

4. **Write the report — append, never overwrite.**
   - If `PROJECT/INCONSISTENCIES.md` does not exist, create it. If it exists, read it and keep all prior content.
   - Append a new section headed with an ISO date stamp `## YYYY-MM-DD — Consistency review` plus a one-line scope note. Under it, group findings by layer pair. Each finding is a bullet: `[LayerA ↔ LayerB] <what disagrees, with the two exact values> — <file> (implementation) vs <file> (test/docs/spec)`. Mark each `CONFIRMED` (both sides verified) or `UNVERIFIED`. End with a short summary of counts per pair.
   - Append semantics: read the existing file, append the new section, then write the whole file back. Preserve everything already there.
   - *Done when:* the existing file is unchanged except for the newly appended section.

5. **Verify.** Re-read `PROJECT/INCONSISTENCIES.md`. Confirm: (a) prior sections intact, (b) new section appended, (c) every finding has both layers, exact values, and file pointers, (d) no source/test/doc/spec file was modified. Report the number of findings per layer pair and the report path; do not claim a clean review unless both-sides verification produced zero findings.
   - *Done when:* verification passes and you can name the report file and the finding count.

## Rules

- Only ever write `PROJECT/INCONSISTENCIES.md`. Never edit implementation, tests, docs, or spec.
- Findings must be concrete (exact names/values/files). No style opinions, no generic "could be improved".
- A missing layer is reported as absent and skipped for comparison; do not invent a spec where none exists.
- Preserve existing report content on every append.
- If the project path is invalid or a required layer cannot be read, state the blocker and do not fabricate findings.