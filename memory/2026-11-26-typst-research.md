# Typst / CeTZ / fletcher — research & setup

<!-- project: julia.github.com/julia-the-unicorn/openclaw-workspace-programmer -->

## Install
- Typst **0.15.1** binary installed at `<workspace>/.tools/typst` (symlink → `typst-aarch64-unknown-linux-musl/typst`).
- Compile: `.tools/typst compile <in.typ> <out.pdf>`; watch mode `typst watch`.
- No system `xz`, `tar`, or `dnf`; decompress archives with python3 `tarfile`/`lzma`.
- `@preview/...` packages auto-download from Typst Universe on first compile (network available).

## fletcher (commutative diagrams / flowcharts / arrows)
- Latest **0.6.0** (built on CeTZ 0.5.3). Manual PDF in `literature/fletcher-manual.pdf` is **0.5.8** (core API consistent).
- Import: `#import "@preview/fletcher:0.6.0" as fletcher: diagram, node, edge`
- `diagram(..args)`: options `spacing`, `node-stroke`, `edge-stroke`, `node-shape`, `mark-scale`, `debug`, `render`, `axes`.
- `node(pos, label, ..options)`: `name`, `inset/outset`, `fill`, `stroke`, `extrude`, `width/height/radius`, `enclose`, `shape`, `colspan/rowspan`, `align`.
- `edge(..vertices, marks, label, ..options)`: `bend`, `corner`, `corner-radius`, `shift`, `label`, `label-pos/side/angle/sep`, `decorations` (wave/zigzag/coil), `dash`, `kind` (line/arc/poly), `loop-angle`, `marks`, `crossing`, `snap-to`, `layer`, `floating`, `post`.
- Edge mark shorthands: `->`, `-|>`, `--|>`, `=>`, `==>`, `|->`, `->>`, `<<-`, `<->`, `hook->`, `hook-->`, `-<`, `>-`, `x`, `X`, `*`, `@`, crow's foot (`n`, `n?`, `n!`, `1`, `1?`, `1!`), brackets `[` `]` `(` `)`.
- Math-mode diagrams: `#diagram($ G edge(->, f) & H $)` using `&` to separate nodes.
- Node shapes (`fletcher.shapes`): `rect`, `circle`, `ellipse`, `pill`, `parallelogram`, `trapezium`, `diamond`, `triangle`, `house`, `chevron`, `hexagon`, `octagon`, `cylinder`, `brace`, `bracket`, `paren`, `stretched-glyph`.
- Drawing in raw CeTZ: `#import fletcher: cetz`, then `#cetz.canvas({ import fletcher.cetz.draw: *; edge(..) })`; fletch `flexigrid()` gives elastic coordinates inside a canvas.
- Docs: https://fletcher-package.github.io

## CeTZ (drawing library, TikZ-inspired)
- Latest **0.5.3**. Import: `#import "@preview/cetz:0.5.3"` → `#cetz.canvas({ import cetz.draw: *; ... })`.
- Up is positive Y. Relative coordinates, anchors, named coordinates. Canvas auto-sizes to content.
- Companion libs: cetz-plot (charts), cetz-venn.
- Docs: https://cetz-package.github.io/docs

### CeTZ API corrections (verified empirically against cached 0.5.3 source)
- `polygon(origin, sides, radius: ...)` draws a **regular** polygon — first arg is
  origin + side count, NOT a vertex list. To draw a polygon through vertices use
  `line(v1, v2, v3, close: true)`.
- No separate `ellipse` function: ellipse = `circle((x,y), radius: (xr, yr))`.
- `rect(a, b)` takes **two corner coordinates**, not `size:`.
- `plot` is NOT in core CeTZ — it's in the separate `@preview/cetz-plot` package.
- `curve` is a reserved math symbol: `$(curve)$` fails; use `[curve]` or `$#curve$`.
- Mark shorthand: `line((0,0),(2,1), mark: (end: ">"))`.

## Skills created (user-owned workspace `skills/`)
- `skills/typst/SKILL.md` — create/build/edit/structure Typst documents (default/built-in features + preview packages).
- `skills/cetz/SKILL.md` — CeTZ drawing.
- `skills/fletcher/SKILL.md` — fletcher commutative diagrams/arrows.
- Compiled sample PDFs in `pdf-samples/`, sources in `examples/`.

## Core Typst gotchas (verified by compiling `examples/typst-basics.typ`)
- `#label("name")` takes a **string**, and must be on its own block line after a
  heading to attach to it — an inline `#label` on the heading line does not attach.
- Cross-references `@name` need numbered elements: add `#set heading(numbering: "1.")`.
- Bare identifiers in content/table cells are variable refs — quote as `[typst]`.
- `curve` is a reserved math symbol (see CeTZ notes).

## 2026-11-26 — new project `work/typst-uml`
- Scaffolded **Gradle Java 21** project at `work/typst-uml` (group `io.typst.uml`,
  version `0.1.0-SNAPSHOT`, application plugin, JUnit 5 tests).
- Build verified with wrapper (Gradle **8.14.1**, auto-downloaded) using JDK at
  `work/tools/jdk-21.0.13.1+2`. `./gradlew build` → BUILD SUCCESSFUL; 1 unit test passes.
- Java sources: `TypstUmlCli` (CLI stub), `model/Diagram` (minimal class-diagram model),
  `render/TypstRenderer` (placeholder emitting `@preview/typst-uml:0.1` import).
- **Note:** `@preview/typst-uml:0.1` on the Typst Universe is *unverified/assumed* —
  renderer will likely target **fletcher/CeTZ** packages (verified present) instead.
- CLI + copies of gradle wrapper copied from `work/contract-chameleon`.
- Build env: `JAVA_HOME=<workspace>/work/tools/jdk-21.0.13.1+2`.
- `work/typst-uml` is its own git repo (default branch `main`); author set locally to
  workspace author `Juilia the Unicorn <lkw.rhodium-94@icloud.com>`. Committed: scaffold
  (9a52365) + README docs link (8c3d9dc).

## 2026-11-26 — spec drafting surface for typst-uml
- **In-repo spec files** (the durable drafting surface, versioned in git):
  - `work/typst-uml/docs/architecture.md` — purpose, pipeline, input DSL options,
    diagram model, render target (fletcher/CeTZ), CLI, testing.
  - `work/typst-uml/docs/behavior.md` — user-facing contract, exit codes, behavior
    matrix, decisions, acceptance criteria.
- **Dashboard** tab `typst-uml` with `session:report` widget `typst-uml-spec`
  (size xl): purpose, status metrics, decisions-needed table, pipeline, links to the
  two spec files, open questions, and a how-to-drive note. Default presentation split.
- Draft structures the key open decisions: input DSL (PlantUML sub / custom / JSON /
  Mermaid), render layer (fletcher 0.6.0 / CeTZ 0.5.3 / both / raw), emit .typ vs also
  compile PDF, diagram kinds for v0.1, CLI shape (--pdf / --watch).
