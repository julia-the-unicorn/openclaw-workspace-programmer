---
name: "update-project-architecture-docs"
description: Keep the navigation-oriented architecture documentation (doc/README.md, architecture.md, terminology.md, modules/*.md) in sync after a new feature is developed or the code changes. Use when a feature/refactor changed a module, when doc links break, or when asked to "update the docs" for a project that follows the create-project-architecture-docs layout.
---

# Update Project Architecture Documentation After Code Changes

Keeps the nav-oriented doc set (`<project>/doc/`) accurate when the **code, build,
or features change**. Works for any project with the layout produced by
`create-project-architecture-docs`. **First read that skill** if the layout is not
present yet.

## When to use

- After adding / removing / renaming a module, class, package, or CLI command.
- After changing a module's dependencies or adding an external dependency.
- After a new feature is implemented in an existing module.
- When the index ("feature → file" table) or terminology no longer matches the code.

## Core rule

**Docs are subordinate to the running code.** When code and docs disagree, verify
the ground truth from the **live code + `build.gradle` + tests**, then fix the
**stale side** — normally the docs (unless the code is the regression).

## Workflow

### 1. Detect what changed
- `git diff` / `git log -p` since the "last verified" marker each module doc
  carries.
- Re-read `settings.gradle` + each touched module's `build.gradle` (module list,
  `implementation project(...)`, external deps).
- Note new/renamed/removed classes, entry points, CLI subcommands, ServiceLoader
  registrations (`META-INF/services/...`), and new tests.

### 2. Update the index and general docs
- **`doc/README.md`**: refresh the doc map, the one-paragraph snapshot, and the
  **"feature → file" table** (add rows for new features, fix changed targets).
- **`doc/architecture.md`**: update the dependency diagram + the authoritative
  per-module dependency table; update the layers if a module layer changed and the
  "how to change the architecture" list if a build/CLI wiring changed.
- **`doc/terminology.md`**: add/rename concept entries; fix the term→location table.

### 3. Update the affected module files
- For each touched module (`doc/modules/*.md`):
  - **Package layout:** add/remove classes you changed.
  - **"How it works (feature → origin)":** describe the new feature and the class
    it originated in; put implementation detail *here*, not in the index.
  - **Dependencies:** mirror any `build.gradle` change.
  - **Watch-outs:** add new gotchas/limitations; remove resolved ones
    (and cross-link to `findings.md`/`INCONSISTENCIES.md` if the project tracks those).
- Add a **new module file** if a module was added (and add it to the README map).

### 4. Update dependent documentation
- If the IR/AST shape or the CLI args changed, all consumers of that module are
  affected — update each `modules/<consumer>.md` ("Consumers / consuming modules")
  and any "feature → file" rows that point there.
- If tests changed, update `tests-integration.md`/test notes (task names, CI).

### 5. Re-verify links & consistency
- Confirm every relative link in the updated docs still resolves.
- Re-run the cross-layer consistency mindset: docs ↔ `build.gradle` ↔ tests ↔ code.
- If you find code/docs drift you did NOT cause, record it in the project's
  `INCONSISTENCIES.md` (or bug) rather than silently papering over it.

### 6. Update the staleness marker
- Set each touched module file's "last verified against <commit/date>" to the new
  HEAD so the next updater knows the baseline.

## Scenarios & quick reference

| Change | Update |
|---|---|
| New module added | README map + architecture table + new `modules/<name>.md` + consumers' links |
| Module renamed | rename `modules/*.md`, fix README map + all links |
| New CLI command/adapter | `.cl` + the adapter's module file + README "feature→file" + terminology if a new concept |
| New feature in a module | that module's "feature → origin" section + README table row |
| Dependency added/removed | `architecture.md` table + module's Dependencies section |
| AST/IR shape change | `lang-contract_lib.md`/`lang-tools.md` + every adapter that consumes it + README rows |
| Bug/limitation fixed | module watch-outs + remove resolved note + update `findings.md`/`INCONSISTENCIES.md` links |

## Principles

- **Small, targeted edits** — don't rewrite the whole doc set when one module changed.
- **Index stays broad** — put feature detail in the module file, not the index.
- **One authoritative source per fact** (index says where; module says how).
- **Consistency over volume** — a one-line stale note is worse than a corrected
  module file.

## Verification
- `grep` the index for every "feature → file" row and confirm the file exists and
  mentions the feature.
- Breadcrumb check: from the README map, a reader should reach the changed module
  in ≤2 links.
