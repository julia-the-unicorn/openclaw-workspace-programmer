---
name: "create-project-architecture-docs"
description: Create navigation-oriented architecture documentation for an arbitrary code project: module/dependency analysis, an index of where features originate, a terminology file, and per-module detail files under /doc. Use when asked to document a project's architecture, build a project map/index, write terminology/core-concept docs, or make a project navigable without reading it in full.
---

# Create Project Architecture Documentation

Produce a **navigation-oriented** documentation set that lets a reader find where
to work in a project **without reading the whole codebase**. This generalises the
process used for `contract-chameleon` (see `work/contract-chameleon/doc/` as a
reference example).

## When to use

- "Document the architecture of <project>".
- "Create an index / map of how to navigate <project>".
- "Write terminology/overview docs for <project>".
- "Help a newcomer find what part is responsible for what feature."

## Output layout (targets `/doc` under the project root)

```
<project>/doc/
├── README.md            <- INDEX + navigation + "feature → file" table (entry point)
├── architecture.md      <- General architecture: module interactions & dependency graph
├── terminology.md       <- Core concepts & how they work
├── modules/
│   ├── <module-1>.md    <- Per-module detail: how it works, feature origins
│   └── <module-2>.md
└── process-reevaluation.md  <- how the docs were made + process problems (optional, recommended)
```

Keep **`README.md` (index) and `architecture.md`** broad (the "broad picture");
push all detail into **one file per module/class-group** under `modules/`. This is
the rule "broad overview + details in additional files".

## Workflow

### 1. Inventory the module/package structure
- Identify the build system and its module list first. For Gradle: read
  `settings.gradle` (includes) and each module's `build.gradle`
  (`implementation project(...)` lines). For Maven: `pom.xml` modules + deps.
  For others: package/manifest files.
- **The `build.gradle`/`pom` dependency declarations are the single most reliable
  source of module interactions** — prefer them over guessing from imports.
- Capture: module name, its project deps, its notable external deps.

### 2. Survey each module's source tree
- List `.java`/source files per module: `find <module> -name '*.java'` (single
  allowed read-only listing) or the `ls` tool. Try to use `ls`/`read` tools when
  `exec` approval is restrictive.
- Identify **entry points / key classes** per module (e.g. `main`, base classes,
  registries, translators, printers).
- Read only what is ambiguous; skim class names + package layout for the rest.

### 3. Reuse prior analysis
- If `doc/findings.md`, `INCONSISTENCIES.md`, or a prior review exists, **cite and
  reuse** its facts (limitations, dead code, task-name mismatches) instead of
  re-deriving or duplicating them. Cross-link, don't copy.

### 4. Write top-down (index → general → concepts → detail)
1. `README.md` first: how-to-use note, doc map, project one-paragraph, a
   **"I want to change/do <X> → start here" table**, the dependency diagram
   "at a glance", and provenance/consistency notes. Explain how the doc set is
   structured and how to use it (put this near the top).
2. `architecture.md`: the broad picture (purpose, layers, data-flow through the
   layers, what each layer never does), the authoritative dependency table, and
   "how to change the architecture".
3. `terminology.md`: one entry per core concept — *what*, *why*, *where it lives*
   (with links), plus a quick term→location lookup table.
4. `modules/*.md`: one per module — Responsibility, package layout & key classes,
   "How it works (feature → origin)", watch-outs (dead code, limitations, gotchas),
   and Links (terminology + architecture + consumers/dependencies).

### 5. Cross-link everything
- `README.md` ↔ `architecture.md` ↔ `terminology.md` ↔ each `modules/*.md` ↔
  `findings.md`/`INCONSISTENCIES.md`. Use relative links (`../terminology.md`, etc.)
  so the set is portable.
- Point each "feature" to a module/class so a reader knows **where to look**.

### 6. Record process lessons
- Append a short `process-reevaluation.md`: steps taken, problems found
  (tooling restrictions, risk of duplicate diagrams, small modules, experimental
  trees), what worked, what to change. This feeds future runs.

## Principles (the "why" that generalises)

- **Navigation first:** every doc answers "where do I go for feature X?" before
  deep-diving into implementation.
- **Ignore the irrelevant:** don't exhaustively describe trivial modules; state
  they're thin and move on.
- **Broad-vs-detail split:** index/general docs stay overview-level; every detail
  goes to a dedicated per-module file. Never dump long derivations into the index.
- **Link to design decisions:** mention the motivating comment/code/finding where
  a decision was made so background is one link away.
- **Flag experimental/dead code:** if a tree is not in the active build (e.g.
  alternate AST under `exp/`) verify against the build config and label it clearly.
- **Add a staleness marker:** note "last verified against <commit/date>" per module
  so future updaters can detect drift (see the update skill).

## Verification
- Confirm every link target exists (walk the tree once).
- Ensure the index's "feature → file" table covers the modules a user is most
  likely to change.
- Keep the index landing on the map, don't bury it below long preamble.

## Pitfalls
- Don't duplicate a fact in two authoritative places without saying which is
  authoritative.
- Don't describe `exp/`/alternate files as active without build-config evidence.
- Don't skip the "what each layer never does" boundary notes — they prevent the
  most common integration mistakes.
