---
name: "CeTZ"
description: CeTZ ("CeTZ, ein Typst Zeichenpaket") is a library for drawing technical figures in Typst, with an API inspired by TikZ and Processing.
---

# CeTZ — Drawing package for Typst (TikZ-inspired)

CeTZ ("CeTZ, ein Typst Zeichenpaket") is a library for drawing technical figures in
Typst, with an API inspired by TikZ and Processing. It is the base that `fletcher`
builds on. Use this skill for arbitrary technical drawing: geometry, graphs, diagrams,
plots of shapes, coordinate-based figures. For commutative diagrams / arrow diagrams,
prefer the sibling `fletcher` skill. Requires the `typst` skill for document basics.

## Import & basic canvas

```typ
#import "@preview/cetz:0.5.3"

#cetz.canvas({
  import cetz.draw: *
  // drawing calls here
})
```

- `cetz.canvas({ ... })` draws one figure. The braces run in a context where drawing
  functions are available after `import cetz.draw: *`.
- **Up is positive** (+y is up, like math, opposite of screen coordinates).
- The canvas auto-sizes to the drawn content; you do not manage a bounding box manually.
- Uses relative coordinates and anchors, so small local changes don't shift everything.
- For local package installs it can be imported as `@local/cetz:0.5.3`.

## Coordinates

All coordinates default to canvas units; `pt`/`cm`/`mm` give absolute physical lengths.

```typ
cetz.canvas({
  import cetz.draw: *
  line((0,0), (2,1))          // absolute pair
  line((0,0), (1cm, 1cm))     // physical length(s)
  line((0,0), (30deg, 2))     // polar: (angle, radius)  -> up is 0deg
  let a = (1,1)
  line((0,0), rel(a))         // relative to the last coordinate
  line((0,0), a + (1,0))      // offset addition
  line((0,0), (a, a))         // interpolate between two points
})
```

Key helpers/math on coordinates:

- `rel((dx,dy))` — relative to "current" / previous position.
- `(a, b)` two-point form interpolates a point *between* two coordinates.
- Anchors: a named coordinate like `<origin>` and `(name)` references it; anchors on
  the last-known label: `.east`, `.north`, `.west`, `.south`, `.north-east`, etc.

## Drawing primitives

```typ
cetz.canvas({
  import cetz.draw: *
  line((0,0), (2,1))                       // straight segment; stroke: 1.2pt + red
  bezier((0,0), (1,2), (2,-1), (3,0))      // cubic Bezier (control1, control2, end)
  cetz.draw.arc((0,0), start: 0deg, stop: 90deg, radius: 1)   // arc
  circle((0,0), radius: 1)                 // circle, stroke:/fill:
  circle((0,0), radius: (2,1))             // ELLIPSE = circle with tuple (x-, y-) radius
  rect((0,0), (2,1))                       // rectangle: rect(a, b) TWO corner coordinates
  polygon((0,0), 5, radius: 0.5)            // REGULAR polygon: polygon(origin, sides, radius)
  line((0,0), (1,1), (2,0), close: true)    // closed polygon through vertices (line + close)
})
// NOTE: `plot` is NOT core CeTZ — it lives in the separate @preview/cetz-plot package.
```

Every primitive takes `stroke:`, `fill:`, `name:` (for anchors/labels), and many take
`line-width`, `arrow`, etc. `stroke: none` disables the outline; `fill: none` no fill.

## Lines with arrows & markers

```typ
line((0,0), (2,1), mark: (end: ">"))       // arrowhead shorthand ">"
line((0,0), (2,1), mark: (end: "stealth"))
line((0,0), (2,1), mark: (start: ">", end: "stealth"))
line((0,0), (2,1), mark: (end: ">"), dash: "dashed")
```

Mark names include `">"`, `"stealth"`, `"circle"`, `"bar"`, `"x"`, plus fletcher's
richer arrowheads when fletcher is loaded (see `fletcher` skill).

## Labels, text & named anchors

```typ
cetz.canvas({
  import cetz.draw: *
  content((1,1), box(fill: white)[$A$])    // place text/content at a point
  // Anchors let later calls reference earlier ones:
  line((0,0), (2,1), name: "base")
  // (with fletcher, use node/edge for labeled boxes; see fletcher skill)
})
```

For labeled nodes/boxes and arrows between them, prefer **fletcher** (see sibling skill),
which is built on CeTZ and adds `diagram()`, `node()`, `edge()`.

## Transformation & styling

```typ
#cetz.canvas({
  import cetz.draw: *
  group(translate: (1,0), scale: 2, rotate: 30deg, {
  rect((0,0), (2,1), fill: yellow)         // rect uses TWO corners, not size:
  })
})
```

- `group(..)` wraps several draws with `translate`, `scale`, `rotate`, `flip`.
- Global styling: `#cetz.canvas({ set-style(fill: ..., stroke: ...) ... })`.

## Layers & debug

- `cetz.canvas(debug: true, { ... })` draws the coordinate grid (x right, y up, axis tics).
- Layers controlled with `layer:` options / `set-style(layer: ...)` to order objects.

## Companion libraries

- `cetz-plot` — plotting/charts (functions, axes, data); provides the `plot`
  function (NOT in core CeTZ): `#import "@preview/cetz-plot:0.1.1"`.
- `cetz-venn` — 2- and 3-set Venn diagrams.
- Many others listed in the CeTZ docs ("Projects using CeTZ").

## Workflow (compile)

1. Source the figure inside a `#cetz.canvas({ import cetz.draw: * ... })` block, either
   inline or wrapped in a `#figure(...)` with a caption.
2. Compile: `.tools/typst compile examples/<name>.typ pdf-samples/<name>.pdf`
3. Use `typst watch` while iterating; errors give file:line:col.
4. Inspect with the `pdf` tool; send via `MEDIA:` when asked.

## References

- Online manual: <https://cetz-package.github.io/docs>
- Universe page: <https://typst.app/universe/package/cetz> (current 0.5.3)
- fletcher (arrow diagrams on CeTZ): sibling skill + <https://fletcher-package.github.io>

## Pitfalls

- +y is up (math convention), not down — a common first source of confusion.
- Coordinate arithmetic needs the two-point `(a, b)` interpolation form or `+` offsets;
  don't assume `(x+1, y)` works (write `rel((1,0))` or use a named coordinate).
- `curve` is a reserved math symbol — don't write `$(curve)$` as a label;
  use plain text `[curve]` or `$#curve$`/`std.curve`.
- `circle((0,0), radius: (xr, yr))` draws an ellipse; there is no separate
  `ellipse` function.
- `rect(a, b)` takes two corner coordinates — not `size:`.
- `polygon(origin, sides, radius: ...)` draws a **regular** polygon; to draw a polygon
  through given vertices use `line(v1, v2, v3, close: true)` (verified against source).
- Canvas auto-resizes: don't add manual padding unless you want a fixed figure size —
  wrap canvas in a `#box`/`#block` of fixed `width`/`height` if you need one.
