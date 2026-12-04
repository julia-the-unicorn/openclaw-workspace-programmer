---
name: "use-project-architecture-docs"
description: Use the navigation-oriented architecture documentation (doc/ index, architecture.md, terminology.md, modules/*.md) to develop a new feature or redesign part of a program — find the right place to change, trace impact, and implement with minimal reading. Use when asked to add a feature, extend, or refactor and the project has a /doc set created by create-project-architecture-docs.
---

# Use Project Architecture Documentation to Develop / Redesign

Drives feature development and redesign work **from the documentation set** so you
change the right place without reading every file. Works with any project that has
the `doc/` layout from `create-project-architecture-docs`. If the layout is
absent, read that skill first (or fall back to a quick module survey).

## When to use

- "Add <feature> to the project".
- "Extend support for <tool/language>".
- "Refactor / redesign <subsystem>".
- Before touching code, to scope where the change must happen and what it affects.

## Core mindset

The docs are a **map, not the territory**: they tell you *where* to work and *who
is affected*, but you must read the actual code at the identified site before
editing. Treat `doc/*` as the fast path; always verify against live code.

## Workflow

### 1. Locate the change site (start at the index)
- Open `doc/README.md`; use its **"I want to change / add a feature → start here"**
  table to find the module(s) that own the feature.
- If the concept is unfamiliar, read `doc/terminology.md` (and look up the
  relevant term's "where it lives") to ground yourself.
- Read the matched `doc/modules/<module>.md` to learn that module's
  **Responsibility**, key classes, and **feature → origin** mapping.

### 2. Understand the surrounding flow
- Read `doc/architecture.md` for the **data flow** through the layers and what each
  layer must/must-not depend on (boundaries). This tells you *where the new code
  belongs* (adapter vs language module vs core vs CLI).
- Follow the module doc's **Links** to consumers/dependencies to know the impact
  surface before you change anything.

### 3. Read the actual code at the identified site
- Open the specific class named in the module doc. Skim its structure, then focus
  on the method/registry named as the "feature origin".
- Trace the pattern the module doc describes (e.g. a translation registry, a
  printer, a subcommand) so your new code matches existing conventions.

### 4. Implement following the documented pattern
- For a **new feature**:
  - If it's a new tool/extension: replicate an existing module the doc calls the
    "reference template" (e.g. an existing adapter), reusing its ServiceLoader
    registration and CLI wiring.
  - If it's within an existing module: edit the class the doc points to and add a
    **new feature entry** to that module's "feature → origin" section.
- For a **redesign / refactor**:
  - Use the module's "watch-outs" and `architecture.md` boundaries to know what you
    may and may not change (e.g. which layers may depend on which).
  - The "How it works" section names the seams (registries, printers, contexts)
    where a redesign can land with least blast radius.

### 5. Trace and verify impact
- From the module doc's **Links** (consumers/dependencies), enumerate everything
  that could be affected (adapters consuming an AST, CLI context providers, tests).
- Update affected code; re-run the relevant module's and integration tests.
- If behavior expectations changed, check `doc/findings.md` / `INCONSISTENCIES.md`
  for subtleties the code documents (single-abstraction limits, dead code to avoid,
  CI gaps). Do not reinvent behavior the docs already warn about.

### 6. Update the docs (close the loop)
- Run the `update-project-architecture-docs` skill so the map reflects your change:
  update the feature→file table, the module "feature → origin" entry, and the
  staleness marker. **Docs that drift are a bug**, same as code.

## Redesign checklist

When redesigning a subsystem, answer from the docs before coding:

1. **Which layer owns it?** (adapter / language / core / CLI) — from `architecture.md` layers.
2. **What must it not depend on?** — from the boundary section.
3. **What seams exist?** — from the module's "How it works" (registries, printers, contexts).
4. **Who consumes it?** — from the module doc's Links.
5. **What limitations/tests constrain it?** — from watch-outs + `findings.md`.
6. **Where does behavior get verified?** — from `tests-integration.md` / test module.

## Principles

- **Index first, then drill.** Never start by opening every source file.
- **Broad picture guides placement; module doc guides implementation; live code
  confirms.**
- **Respect layering** — a change that violates a documented boundary will ripple
  across the whole set.
- **Close the documentation loop** — a feature is not "done" until the map points
  to it.

## Verification
- The feature's code lives in the module the docs predicted (or docs were updated
  as part of the change).
- No documented boundary was violated (check `architecture.md` boundaries).
- Docs' "feature → file" table and the module's "feature → origin" both mention the
  new feature after the change.
