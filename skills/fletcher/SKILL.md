---
name: "fletcher"
description: fletcher is a Typst package for drawing **diagrams with arrows**, built on top of CeTZ.
---

# fletcher — Commutative diagrams, flowcharts & arrow figures for Typst

fletcher is a Typst package for drawing **diagrams with arrows**, built on top of CeTZ.
Use it for commutative diagrams (algebra/category theory), state machines, flowcharts,
Feynman diagrams, and any figure of labeled boxes connected by arrows. Requires the
`typst` skill for document basics; it internally uses CeTZ.

Reference sources: the manual PDF in `<workspace>/literature/fletcher-manual.pdf`
(**0.5.8**) and the current online version (**0.6.0**) at <https://fletcher-package.github.io>.
The public API (`diagram`, `node`, `edge`, shapes, marks) is consistent across both.

## Import

```typ
#import "@preview/fletcher:0.6.0" as fletcher: diagram, node, edge
```

- Bare-import the three main functions as above, or keep the namespace:
  `#import "@preview/fletcher:0.6.0"` and call `#fletcher.diagram(...)`.
- Access node shapes: `#import "@preview/fletcher:0.6.0": fletcher` then
  `fletcher.shapes.parallelogram`, or `#import fletcher.shapes: diamond, brace`.
- Draw raw in a CeTZ canvas: `#import fletcher: cetz`, then
  `#cetz.canvas({ import fletcher.cetz.draw: *; edge(..) })` — `flexigrid()` provides
  the elastic coordinate system used by `diagram()`.

## Minimal diagram

```typ
#diagram(
  node((0,0), [A]),
  edge("->", [f]),
  node((1,0), [B]),
)
```

Nodes can be placed by *elastic coordinates* (row/column indices like a table) or by
*absolute* coordinates (`(1cm, 2cm)`). With elastic coords, layout grows to fit content.
An edge between consecutive `node()`/`edge()` calls uses the previously drawn point
(`edge("->")` auto-connects the last two nodes). Label text goes in `[...]` content —
**string labels are disallowed** as positional args (use `label: "x"`).

## `node()` options

```typ
node((0,0), [Label],            // pos + content
  name: <A>,                    // label to reference (<A>)
  shape: "ellipse",             // see shapes below
  fill: blue.lighten(90%),
  stroke: .5pt + black,
  inset: 0.2em, outset: 0.1em,  // padding / anchor outset
  extrude: (-2pt, 2pt),         // multi-stroke offset(s)
  width: 1cm, height: 1cm, radius: 0.5cm,
  enclose: (<A>, <B>),          // expand this node to group others
  colspan: 2, rowspan: 2,       // span elastic cells
  align: center + horizon,      // align content in cell
)
```

- `name: <A>` lets later nodes/edges reference `<A>`; edges can target `<A.east>` etc.
- `enclose` builds a larger node around existing ones (groups / containers).
- Node shapes (via `shape:` string or `fletcher.shapes.*`): `rect`, `circle`,
  `ellipse`, `pill`, `parallelogram`, `keystone`, `diamond`, `triangle`, `house`,
  `chevron`, `hexagon`, `octagon`, `cylinder`, plus `brace`, `bracket`, `paren`,
  `stretched-glyph` (0.5.8 manual also listed `trapezium`, but **0.6.0 renamed it
  to `keystone`** — verified by compiling). Other shapes may appear as custom
  functions. Many accept `dir`, `angle`, `fit`, `aspect`, `tilt`, `rings`.

## `edge()` options

```typ
edge(<A>, <B>, "->", [label],   // from, to, marks, label
  bend: 20deg,                  // arc curvature (+, clockwise)
  corner: right,                // right-angle corner(s)
  vertices: ((0,0),(1,0),(1,1)),// explicit polyline path
  label-pos: 0.5, label-side: left,
  label-sep: 0.1em, label-angle: 0deg,
  decorations: "wave",          // wave | zigzag | coil (or function)
  dash: "dashed",               // stroke dash style
  kind: "arc",                  // line | arc | poly
  shift: 2pt,                   // offset edge perpendicular to direction
  stroke: 1pt + red,
  snap-to: (none, auto),        // edge-to-node snapping control
  layer: 0, floating: false,
)
```

- **Vertices**: between `edge()` calls an omitted coordinate means "previous point";
  `edge("d")` means down one cell → `edge((0,1))`. Multi-segment via comma-separated
  shorthands: `edge("r,u,ll")` and `vertices:` / `corner-radius:` for rounded turns.
- **Relative/absolute/expression coordinates** (CeTZ-style): `rel: (theta, d)`,
  `interpolating(<P>, 80%, <Q>)`, polar `(45deg, 1cm)`, named-coordinate refs.
- **Label positioning**: `label-pos` accepts a unit interval or `(segment, pos)`;
  `label-side: left|right|center`, `label-anchor`, `label-sep`, `label-angle`.
- **Loop/self edges**: `edge(<A>, <A>, "->", loop: top)` or `loop-angle: 30deg`;
  `bow` for a bow-shaped self-edge.

## Edge mark shorthands (arrowheads)

Passed positionally (marks) or as the string part: `"->"`, `"<->"`, `"|->"`,
`"->>"`, `"==>"`, `"-->"`, `"-|>"`, `"<|-"`, `"--|>"`, `"<--"`, `"<<"`,
`"hook->"`, `"hook-->"`, `"x"`, `"X"`, `"*"` (dot), `"@"` (circle),
`">="`/`"=>"` variations, plus crow's-foot notation for entity-relationship:
`"n"` (many), `"n?"` (zero+), `"n!"` (one+), `"1"` (one), `"1?"` (zero/one),
`"1!"` (exactly one). Brackets/parens: `"["`, `"]"`, `"("`, `")"`.
Middle marks allowed: `"|->-|"`, `"hook-/->>"`. Custom marks via `edge(marks: (...))`.

Examples of common arrows:

```typ
node((0,0),[A]) edge("->")  node((1,0),[B])      // A -> B
edge("=>")                    // A => B  (implication)
edge("|->")                   // element maps-to
edge("->>")                   // surjection/epi
edge("hook->")                // inclusion/mono
edge("<->")                   // bijection
```

## Math-mode diagrams (very concise)

Use `&` in a math block to separate nodes; this is the terse style in the manual:

```typ
#diagram($
  G edge(->, f) & im(f) \
  G slash ker(f) edge("ur", tilde(f), "hook-->") & 0
$)
```

- Each `&` delineates a column, `\` a new row — nodes are placed on the grid by position.
- Edges/labels are written with `edge(...)` inline; `in-math: true` must be set on the
  edge for math-mode use: `#let e = edge.with(in-math: true)`.
- String shorthands target compass directions (`"ur"`, `"d"`, `"l"`, ...) within the grid.

## Advanced

- **Groups**: a `node(..., enclose: (<A>, <Z>))` wraps several nodes; edges then connect
  to the group outline.
- **Hide for slides**: `fletcher.hide()` removes an element (optionally leaving layout).
- **`render:` / `post:`** escape hatches intercept the diagram data and let you draw with
  CeTZ directly for full control.
- **Debug**: `diagram(debug: 1)` shows the coordinate grid, `debug: 2` bounding boxes;
  node/edge `debug: true` shows their own frames.
- Global defaults on `diagram(...)`: `spacing`, `node-stroke`, `edge-stroke`,
  `node-shape`, `mark-scale`, `axes`, `render`.

## Worked compile examples

See `<workspace>/examples/` for runnable sources: `fletcher-*.typ`. Compile with
`.tools/typst compile examples/<f>.typ pdf-samples/<f>.pdf`. Ships a state machine,
a commutative square, a flow chart, and a Feynman diagram.

## Pitfalls

- **String edge labels are rejected** (0.5+): use content `edge(.., [text])` or
  `label: "text"`.
- **0.5.8 → 0.6.0** changed little in the Public API, but 0.6.0 rewrote internals and
  requires `in-math: true` for math-mode edges — if a math diagram fails, check that.
- Elastic vs absolute coordinates: mixing `(0,0)` grid cells with `(1cm, 2cm)` is fine,
  but grid cells are not physical sizes — don't assume `spacing` maps 1:1 to lengths.
- Edges auto-snap to node outlines; if an edge endpoint is off, use `snap-to: (none, ..)`
  or place explicit vertices.
- Requires CeTZ (auto-fetched). Import both at top with version pins.

## References

- Manual (this workspace): `literature/fletcher-manual.pdf`
- Docs: <https://fletcher-package.github.io>
- Universe: <https://typst.app/universe/package/fletcher/> (current 0.6.0)
- CeTZ base (sibling skill): `skills/cetz/SKILL.md`
