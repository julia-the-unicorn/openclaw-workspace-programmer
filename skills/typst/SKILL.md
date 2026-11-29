---
name: "Typst"
description: Author documents with the Typst markup language and standard library.
---

# Typst Core — Create, Build, Edit & Structure Documents

Author documents with the Typst markup language and standard library. This skill covers
the built-in/default features for creating, compiling, editing and structuring `.typ`
documents, plus how to use `@preview` packages. It is the base skill; see the sibling
skills `cetz` (drawing) and `fletcher` (commutative diagrams/arrows) for diagrams.

## Toolchain (this workspace)

- Binary: `<workspace>/.tools/typst` (Typst 0.15.1, aarch64). Use the full path.
- Compile one file: `.tools/typst compile in.typ out.pdf`
- Watch mode (recompile on save): `.tools/typst watch in.typ`
- Compile current dir: `.tools/typst compile main.typ` (defaults to `main.pdf`).
- Font/package cache lives under the user data dir; `@preview/...` packages auto-download
  from the Typst Universe on first compile (no manual install needed when online).
- On this host there is **no** system `xz`/`tar`/`dnf`. Decompress archives with
  `python3 -c "import tarfile; tarfile.open('f.tar.xz','r:xz').extractall()"`.

## Document skeleton

```typ
#import "@preview/cetz:0.5.3"
#import "@preview/fletcher:0.6.0" as fletcher: diagram, node, edge

#set document(title: "My Doc", author: "You", date: "2026")
#set page(paper: "a4", margin: 2cm, numbering: "1")
#set text(font: "New Computer Modern", size: 11pt, lang: "en")
#set par(justify: true)

= Top-level heading      // "=" level-1, "==" level-2, ... "======" level-6
== Section
=== Subsection

Hello, *bold*, _italic_, `mono`, #link("https://typst.app")[link].

Math: $x^2 + y^2 = z^2$, inline $a/b$, display block:
$ integral_0^1 x dif x = 1/2 $
```

## Structuring: headings, outline, references, labels

```typ
= Introduction <sec:intro>     // label via <id>
See @sec:intro for details.    // cross-reference
#outline()                      // table of contents

#figure(
  rect(width: 3cm, height: 2cm)[A figure box],
  caption: [A sample figure],
) <fig:box>
See @fig:box.

#bibliography("refs.bib")       // BibLaTeX/BibTeX files supported natively (.bib)
#cite(<doe2023>)
```

- `#outline()` lists headings automatically; `#outline(target: figure)` for figures.
- Labels (`<name>`) on any element enable `@name` references and `#ref(<name>)`.
- Reference numbering: `#set ref(style: "apa")`, `#set heading(numbering: "1.1")`.

## Content containers & layout

```typ
#block(width: 60%, fill: luma(95%))[boxed block]
#grid(columns: 2, [left], [right])
#columns(2)[ multi-column text ]
#place(top + right, rect(fill: red))[corner badge]   // absolute placement
```

- `#v(2em)` vertical space, `#h(1em)` horizontal space; `#pagebreak()`.
- Block elements: `block`, `box` (inline), `rect` (bordered box), `circle`.
- Images: `#image("pic.png", width: 50%)` (SVG/PNG/JPEG/GIF).

## Tables

```typ
#table(
  columns: 3,
  align: center,
  [Name], [Qty], [Price],
  [Widget], [2], [$14.99$],
  [Gadget], [1], [$29.99$],
)
```

`#table(columns: (1fr, 2fr), ...)`, `#table.cell(colspan: 2)[...]`,
`#table.header[...]`, `#table.footer[...]`, `stroke`, `fill` styling.

## Math

- Delimiters: inline `$...$`, display `$ ... $` on its own block or `$ x $`.
- `^` superscript, `_` subscript, `sum`, `int`, `prod`, Greek letters via names (`alpha`).
- Parentheses auto-size with `( group )`; `dif` for d, `sqrt`, `frac(a,b)`/`a/b`.
- `#set math.equation(numbering: "(1)")` + `#math.equation[...] <eq:x>` cross-refs.

## Scripting (loops, conditionals, functions, styling)

```typ
#for i in range(3) [
  Step #(i + 1): done \
]

#let emphasize(body) = box(stroke: (bottom: 2pt + red))[#body]
#emphasize[Important text]

#show heading.where(level: 1): set text(red)   // restyle all level-1 headings
#show "TODO": emph          // highlight occurrences of a string
```

- `#let name = ...` definitions; `#if/else`, `#for`, functions with `#let f(x) = ...`.
- `#set rule` / `#show rule` for global styling; `context` + `locate` for layout-aware logic.

## Using `@preview` packages (default-package workflow)

Third-party libraries and templates live on the Typst Universe under the `@preview`
namespace. They auto-download at compile time.

```typ
#import "@preview/example:0.1.0"        // whole package
#import "@preview/example:0.1.0": thing  // bare import of one name
#import "@preview/example:0.1.0" as e    // namespaced
#import "@preview/tidy:0.4.0"            // example: automatic formatting/derive helpers
```

Common well-known packages you'll encounter: `cetz` (drawing), `fletcher` (arrows),
`tidy`, `codelst` (source listings), `polylux` (slides), `mantys` (academic template),
`drafting`, `minimal`/`modern` templates. Always pin an exact version (`:0.6.0`).

## Compile & iterate workflow (for "create/build" tasks)

1. Scaffold: `examples/<name>.typ` for source, compile to `pdf-samples/<name>.pdf`.
2. Compile once: `.tools/typst compile examples/<name>.typ pdf-samples/<name>.pdf`.
3. Iterate: use `typst watch` for live recompile while editing.
4. Check errors: typst reports file:line:col errors on stdout/stderr — fix and recompile.
5. Build all: loop over `.typ` files (a `for f in examples/*.typ` shell loop compiling each).
6. Inspect PDFs with the `pdf` tool or send via `MEDIA:`.

## Editing conventions

- Markup is whitespace/concisely structured; one element per line for readability.
- Comments with `//` (line) and `/* */` (block).
- Keep `@preview` imports at the top, version-pinned.
- Prefer `#set` for global defaults; use `#show` rules for targeted restyling.
- When a value repeats, hoist it to a `#let`/function rather than inlining.

## Pitfalls

- `#set` must come before the elements it styles (use a `#show` rule to restyle earlier content).
- Bare string edge labels on `fletcher` `edge()` are disallowed (0.5+); pass content `[...]`
  or a named `label:` argument.
- `@preview` requires network on first compile; if offline, pre-place packages in
  `$XDG_DATA_HOME/typst/packages/preview/<name>/<version>/`.
- Absolute paths in `#image`/`#include` are relative to the compiling document.
- A leading `#` is required on function calls in markup, but not inside a code block or
  when the call begins a line that Typst auto-interprets (rule: use `#` in markup, omit
  inside code/`#let` bodies when passing as an argument).
- Bare identifiers in markup/table cells are variable refs — quote as content `[word]`.
- `#label("name")` takes a **string**; to attach it to a heading put it on its own line
  right after the heading. (Simpler: use the `= Heading <name>` label syntax.)
- `@name` cross-references need the element numbered — add `#set heading(numbering: "1.")`
  or reference a figure/equation that has numbering.
