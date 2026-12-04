---
name: "update-documentation"
description: "Update a project's documentation to match its live code after a feature, refactor, or review finding resolved the drift (docs-follow-code). Expects a path to a project directory. Anchors every doc claim to a live code/test file:line, syncs README/docs (and, when present, the navigation-oriented doc/ index, architecture.md, terminology.md, modules/ built by create-project-architecture-docs) so feature names, options, defaults, and file maps match what is implemented, and improves searchability by keeping one canonical name per concept. Use when asked to update docs, fix doc-vs-code drift, or keep documentation current."
---

# Update Documentation to Match Live Code

Bring a project's documentation in line with what the code actually does. This is the
documentation half of the code-quality family: the *fix* for doc-side inconsistencies
and the *haven* for spec/code naming. Work from the concrete files on disk, never
assumptions — docs follow the running code, not the other way around.

## Inputs

- `PROJECT`: a path to the project directory. Required. Resolve it and confirm it is a
  directory.
- Optional `DOC_SCOPE`: specific doc file(s) to update. Default: all docs and (if
  present) the `doc/` set.
- Optional, auto-detected: whether the project uses the navigation-oriented doc set
  (`doc/README.md` index + feature→file map, `architecture.md`, `terminology.md`,
  `modules/*`).

## Ground truth

- The **running code + passing tests** are authoritative for what the project does.
- **Documentation must follow the code.** A doc claim that contradicts the code is
  stale documentation, not evidence the code is wrong (unless a recorded
  ADR/user decision says otherwise — then preserve it and note it).
- Every doc claim you write must anchor to a concrete code/test `file:line`.

## Procedure

1. **Map the code and the docs.** List the implementation (`src/**`), the test tree,
   and the docs (`README.md`, `docs/**`, and the `doc/` set if present). Record the
   concrete public contract the code exposes: entry points, feature names, CLI flags,
   config keys, defaults, output formats. Anchor each to file:line.
   - *Done when:* you know what the code actually exposes and which docs cover it.

2. **Extract every concrete doc claim.** From each doc file, list the concrete claims:
   command syntax, option/feature names, default values, example output, feature lists,
   file maps, terminology. Anchor each to its doc location.
   - *Done when:* you have a doc-claims inventory to check against the code.

3. **Sync each claim to the code.** For each doc claim, compare against the mapped
   contract. Fix mismatches: wrong feature/option name, wrong default, wrong example,
   wrong filename, a documented feature the code lacks (remove or mark), or a real
   feature the docs omit (add). When a concept's code name differs from its doc/spec
   name, make the **code name canonical** and record the alias in `terminology.md` (if
   present) so searchability is preserved.
   - Apply the `terminology` discipline: **one concept, one canonical name** across
     code, docs, and (via alias) spec — so `grep <name>` finds everything.
   - *Done when:* every concrete doc claim matches the code, and naming is consistent.

4. **Update the navigation-oriented doc set if present.** If the project has a `doc/`
   index built by `create-project-architecture-docs`: refresh the feature→file map,
   `architecture.md`, `terminology.md`, and any `modules/*` files whose module changed
   (this is the `update-project-architecture-docs` workflow). Fix any links that broke.
   - *Done when:* the doc set matches the current module structure and links resolve.

5. **Verify.** Re-read the changed docs and the code anchors. Confirm: every claim now
   matches the code with a file:line anchor, no code file was changed, naming is
   consistent (one canonical name per concept), and any doc that no longer applies was
   updated or removed — documentation does not contradict the running code.
   - *Done when:* verification passes and you can name the files updated and the
     claims corrected.

## Rules

- Only edit documentation (README, docs/**, doc/**, comments that are wrong). Never
  edit implementation or tests.
- Every claim anchors to a live code/test file:line; docs follow code.
- Keep one canonical name per concept for searchability; record aliases, don't scatter
  synonyms.
- Preserve prior content; make targeted edits, not rewrites.
- If a doc claim is so stale that you can't tell what the code does, read the code
  until you can — do not guess.
- This skill complements `refactor-code` (which may call it to fix doc-side findings)
  and the `author-docs-or-fixes-from-live-code` discipline shared by the doc family.
