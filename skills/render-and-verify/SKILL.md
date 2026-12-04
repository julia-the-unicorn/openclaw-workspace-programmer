---
name: "render-and-verify"
description: Top-level orchestrator over the typst/diagram/render family that routes and chains produce → render → verify under a restricted exec sandbox. Manages: typst (author Typst markup + stdlib), cetz (technical figures), fletcher (arrow diagrams on cetz), build-under-restricted-exec (run the render binary when the exec gate denies normal shell forms), and verify-output-by-checksum-baseline (confirm the rendered artifact when it can't be visually inspected or grepped). Use when asked to make a diagram/document/figure, render it, or prove the output is correct.
---

# Render & Verify (top-level orchestrator)

Front-door for anything that produces rendered output — Typst documents, CeTZ technical
figures, fletcher arrow diagrams — and for proving the output is right. It routes to the
correct authoring sub-skill, invokes the renderer under the host's exec constraints, and
applies the mandatory verification gate. It does **not** re-implement any sub-skill.

## Sub-skills it manages (the family)

| Sub-skill | Where | What it does | Invoke when |
|---|---|---|---|
| `typst` | `<workspace>/skills/` | author documents with Typst markup + stdlib | authoring any Typst doc |
| `cetz` | `<workspace>/skills/` | technical figures in Typst (TikZ-like) | a figure/diagram in Typst |
| `fletcher` | `<workspace>/skills/` | arrow-based diagrams on top of CeTZ | arrows/flows/flowcharts |
| `build-under-restricted-exec` | `<workspace>/skills/` | run the typst binary when exec denies `cd &&`, env-prefix, `which`, pipelines | invoking the renderer under this exec gate |
| `verify-output-by-checksum-baseline` | `<workspace>/skills/` | prove a render is unchanged/correct when output is unviewable/ungreppable | any render that can't be eyeballed |

## When to use

- "Make a diagram / figure / document", "render this", "show it changed nothing", or
  "is the output correct?" — this router decides the authoring tool, the invocation,
  and the verification.

## Decision & routing procedure

1. **Pick the authoring sub-skill** by content:
   - Plain document/markup → `typst`.
   - Technical figure (grids, axes, shapes) → `cetz`.
   - Arrows / flow / dependency diagram → `fletcher` (built on cetz; check both).
   - Load the chosen sub-skill's SKILL.md to author the source file correctly.

2. **Render with the restricted-exec shape.** Use `build-under-restricted-exec`:
   - Invoke the binary by **absolute path**
     (`.../work/tools/typst/typst-aarch64-unknown-linux-musl/typst compile <in> <out>`),
     with `workdir` set to the project/owning dir so in-file relative imports resolve.
   - Use `env` tool-params for any environment (e.g. `JAVA_HOME`) and `ask:"allow"`
     where the gate requires it — never shell env-prefix forms.
   - Multi-page diagrams: SVG export is **single-page only**; use a page-number
     template `{p}` / `{0p}` to emit per-page SVGs when you need more than page one.
   - Author source in a **versioned source file** (e.g. `*.typ`), never render from a
     throwaway; keep the source so regeneration + baseline works.

3. **Verify the output (mandatory), using `verify-output-by-checksum-baseline`.**
   - If the output can be read/grepped/opened (plain text, PNG), do that.
   - If it cannot (SVG embeds glyphs as opaque `<path>` data with **no** `<text>`
     layer; host has no rasterizer; `view_image` fails with "Unable to determine image
     dimensions"), verify by bytes:
     1. establish a pre-change `sha256sum` baseline of the output;
     2. require a refactor-invisible change to be **byte-identical** (`sha256sum -c`);
     3. if the hash changed, that byte difference is the evidence — report/diff exactly
        what changed.
   - Run a compile/test gate in parallel where the project has one, so byte-identity is
     corroborated and not trusted alone.

4. **Report.** Name the source file, the produced artifact(s), the hash/baseline result
   (identical vs changed), and the exact change if observable. Never claim "verified"
   from a changed byte count alone without the diff + gate.

## Pitfalls / routing rules

- Don't try to `grep` SVG `<path>` data for text — there is none readable; use the
  checksum-baseline path.
- Don't render to PNG when the host lacks a rasterizer and `view_image` can't read it —
  SVG + checksum is the reliable route here.
- Don't retry a denied exec form; switch to the absolute-path + `workdir`/`env` shape.
- Keep the source and baseline so "nothing changed" can be proven later; a stale
  baseline is a trap — regenerate the anchor when unsure of the current state.
