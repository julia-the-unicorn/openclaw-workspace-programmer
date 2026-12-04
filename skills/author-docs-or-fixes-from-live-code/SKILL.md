---
name: "author-docs-or-fixes-from-live-code"
description: Before writing a doc, findings entry, INCONSISTENCIES record, or code fix, verify every claim against the live code/tests rather than trusting a prior README, doc, or memory. Treat the running code as ground truth, write claims with exact file evidence, and prefer the code side when docs disagree.
---

# Author Docs or Fixes from Live Code (ground-truth discipline)

Write accurate documentation and make correct fixes by grounding every claim in the
**current code and tests**, not in a prior README, an old doc/decision, or memory.
Repeatedly, "the README says X but the code does Y" was the driver of wasted edits on
multiple projects; this skill prevents reintroducing those stale facts.

## When to use

- "Document this module", "write an architecture/findings doc", "fix the docs".
- Auditing a project for inconsistencies (before recording a finding).
- Editing a decision/ADR or help text that a doc implies.
- Making a code change where the surrounding docs describe a different behavior.

## Principles

- **The running code is ground truth.** When a doc/README/decision and the code
  disagree, default to *the code* unless there is a recorded, deliberate reason the doc
  is authoritative (an ADR explicitly superseding code, or a user decision). Then say
  which side is authoritative out loud.
- **Distinguish "advertised" from "implemented."** A README can advertise an adapter,
  flag, or command that no source class implements. Record the gap explicitly
  (advertised-but-absent), don't silently take either side.
- **Never trust a prior doc/memory for a mutable fact** (a flag's default, a path, an
  exit code, a field name). Re-verify from source each time; memory is a pointer, not a
  proof.

## Procedure

### 1. Open the authoritative source first
- For a class/flag/behavior: the actual source file, not its doc comment (Javadoc can
  be stale too — cross-check the code).
- For a build/dependency fact: the `build.gradle`/`pom.xml`/`settings.gradle`
  declarations, which are the most reliable source of module interactions.
- For a CLI fact: the argument/command code and the help output, not the README table.

### 2. Read the class at the cited seam before editing
- When a doc points at a class for a feature, open that class and confirm it really
  owns the behavior. If the behavior lives elsewhere (a shared base class, a registry,
  a translator), say so and point the doc at the real location.

### 3. Verify the specific values you will print
- Flag names/defaults, exit codes, file paths, field names, command names, module
  lists, dependency arrows — each one that appears in your output must be checked
  against source. Record the `file:line` (or a stable anchor) so the claim is
  retraceable and future drift is detectable.

### 4. When docs and code disagree, decide the stale side
- Check whether a prior review/INCONSISTENCIES/findings file already adjudicated the
  point; cite and reuse it instead of re-deriving.
- If there is a deliberate decision (an ADR, a recorded user choice) keep that side and
  note the code intentionally diverges.
- Otherwise, update the **doc** to follow the **code** (docs are the cheaper, safer
  thing to change; code follows running behavior by definition). Record the
  resolution.

### 5. Quote-only the typos / legacy you keep
- If you must preserve an old spelling (a historical log, a deliberately-documented
  "there is no alias" note), label it as intentionally kept so it is not "fixed" back.

## Verification / Done when
- Every literal fact you wrote (name, path, default, exit code, module, arrow) has a
  live-code anchor.
- You can name which side was stale in every doc-vs-code disagreement you touched.
- A `grep` over the output for stale tokens (old flag names, old module names,
  obsolete command names) returns only the intentionally-kept references.

## Pitfalls
- Don't "correct" code to match a doc on a whim; change docs to follow code unless a
  decision says otherwise.
- Don't copy a fact from one doc to another without re-verifying it against code (the
  copy inherits any original error).
- Don't trust a Javadoc/comment as proof by itself; it is documentation too, and can be
  stale — the body is the proof.
- When unsure a class exists, `ls`/`read` the package rather than assuming from a name.
