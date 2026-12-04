---
name: document-project-findings
description: Document a code project into ./doc/findings.md, basing structure on a sibling project's findings doc, from code/tests/comments/inputs.
---

# Document a Code Project's Findings

Produce `doc/findings.md` for a target project when asked to document it, basing the structure on a sibling/reference project's existing findings doc. Derive everything from the code, tests, comments, and checked-in inputs - no external assumptions.

## Steps

1. Confirm the working branch (`git branch --show-current`) and note HEAD (commit + merge title) for the doc header.
2. Read the reference project's `doc/findings.md` in full to mirror its section structure (e.g. "What the code is", "Architecture", test findings, comment highlights, observations).
3. Inspect test cases: enumerate unit tests under `src/test`, and the integration-test harness in `build.gradle` / sub-`build.gradle` files. Distinguish what is actually wired up from what is commented out - commented-out `runIntegrationTest` / pipeline blocks mean those tests do NOT run; record that as a finding.
4. Read the test input files the harness consumes (`.clib` / `.toml` / `.key` / Java sources) and any checked-in generated output or artifacts the tests reference.
5. Mine source comments across the main modules: provenance notes (class-level "experimental / single-abstraction" style quotes), `TODO:` gaps, and known limitations. Quote distinctive comments verbatim.
6. List every module from `settings.gradle`, the build/toolchain stack, submodules (`.gitmodules`), and result-file extensions.
7. Base all claims on the inspected code/inputs; put each concrete fact in the section it evidences. In "Observations / risks", include only direct consequences of inspected code/tests (unwired tests, unimplemented term ops, case mismatches between a build file and checked-in filenames), not speculation.
8. Write to `./doc/findings.md` on the current branch (do not switch branches). End with a `*Generated from the repository on branch <name> (HEAD <hash>).*` line.
9. Leave the file uncommitted unless the user asks to commit; report the path and note the branch.

Run read-only survey commands as single pipelines (`find ... | grep`), not `cd ... && ...` chains or `for ... do` loops: multi-command chains and cwd-changing forms are denied by the shell policy, while a single-pipeline `find`/`grep` is typically allowed once. When a survey command is denied, fall back to the `ls` and `read` tools to enumerate and inspect files instead of retrying the denied command.
