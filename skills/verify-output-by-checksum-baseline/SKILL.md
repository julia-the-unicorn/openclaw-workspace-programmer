---
name: "verify-output-by-checksum-baseline"
description: Verify a code or refactor change when the rendered output cannot be visually inspected or semantically grepped (opaque SVG glyph <path>s, no rasterizer, view_image fails). Establish a pre-change byte-checksum baseline, require refactor-invisible changes to be byte-identical, and diff regenerated artifacts to see exactly what changed.
---

# Verify Output by Byte-Checksum Baseline

Verify a change when the produced artifact can't be looked at. This generalises the
SVG-glyph lesson: a rendered diagram's text is embedded as opaque `<path>` data (no
`<text>` layer), there is often **no rasterizer** on the host, and `view_image` may
fail to determine dimensions — so you cannot grep, read, or view the output to confirm
it. When that happens, verify by **bytes and by diff**, not by eyeballing.

## When to use

- The deliverable is a rendered/compiled artifact (SVG, PDF, generated source, model
  output) whose *content* you cannot visually or textually inspect.
- You refactored the generator (e.g. rewrote a serialization transport) and must prove
  the output is unchanged.
- You changed an input/model/flag and must prove exactly what changed in the output.

## Procedure

### 1. Verify the inspection constraint first
- Confirm the artifact is genuinely unreadable: `view_image` returns something like
  "Unable to determine image dimensions", and there is no `<text>` layer to grep
  (SVGs ship glyphs as `<path d="...">`). If a readable text/PNG rendition exists, use
  reading/grep instead and skip the byte-baseline work.
- Check for a rasterizer once (`ls`/`read` the tool dir); on many hosts there is none
  (`rsvg-convert`/`inkscape`/`convert`/`cairosvg`/PIL). Do not chase installing one.

### 2. Establish a pre-change baseline checksum
- Before changing the generator/input, produce the current output and hash it:
  `sha256sum <output>` (capture the value). Keep the "before" artifact and its hash
  (uncommitted anchor file is fine).
- If a reference build already produced a known-good hash (e.g. a committed baseline or
  a prior verified render), reuse that exact value so results are comparable.

### 3. Apply the change, then re-render and re-hash
- Re-run the generator/compiler (see `build-under-restricted-exec` for the invocation
  shape under a restrictive exec gate).
- Hash the new output. Classify the result:
  - **Byte-identical** to baseline → a refactor that should be invisible-to-output is
    **proven safe** (default for refactors). `sha256sum -c` over a checksum file.
  - **Changed** → the change is **observable**. Diff it to enumerate *what* changed.

### 4. Diff regenerated artifacts to see exactly what changed
- For generated text (model.yaml, generated sources) use a normal `diff`/`read` of the
  two versions and confirm the delta matches **only** the intended change (e.g. two
  identifiers gained `[public, abstract]` + inherited-origin tags, nothing else).
- For opaque outputs, the byte difference *is* the evidence: if the delta is limited to
  the expected region, the change is confirmed; if it's `sha256sum -c` FAILED on an
  unrelated file, you have a regression to chase.

### 5. Keep a compile/test gate in parallel
- Always also run the green gate (`./gradlew build` / `test`) so byte-identity is
  corroborated by tests, not trusted alone.

## Principles

- **Refactor-invisible-to-output must be byte-identical.** If a transport/format
  change alters a single output byte, the refactor is not actually transparent.
- **Byte difference is evidence.** For opaque output you can't read, a changed hash is
  a first-class signal of effect; a matching hash is proof of no effect.
- **Anchor vs baseline:** a *stale* baseline is a trap. Verify the baseline hash you
  compare against is the correct current state (a committed-but-old hash may describe
  pre-change art; regenerate the anchor when uncertain).

## Pitfalls

- Don't `gitignore`/delete the baseline anchor before the verification is recorded.
- Don't claim "verified" from a changed byte-count alone; pair with the diff and the
  test gate.
- Don't view/read opaque SVGs expecting text — they have none; and don't `grep` the
  `<path>` data for semantic content.
