---
name: "structure-paper-development"
description: Structure the historical development of research ideas across a literature corpus — timeline of idea origins, turning points, shifts in focus, breakthroughs, and leading ideas. Use when asked how a field developed over time, to reconstruct the history of ideas, or to prepare the "latest development / breakthroughs" part of a research summary.
---

# Structure Paper Development (history of ideas)

Reconstruct the **evolution** of a research area from the corpus: where the ideas
came from, the turning points, focus shifts, breakthroughs, and the leading ideas
that now dominate. Produces a chronological narrative that is grounded in the
papers (and their published dates / citation relationships), not a generic story.

## Workflow

### 1. Assemble the chronological backbone
From the corpus (`PAPERS_<TOPIC>.md` + `TOPICS_<TOPIC>.md`):
- Order the papers by publication date.
- Identify the **foundational/early** works (the first statements of core ideas,
  usually the most-cited oldest papers in the shortlist).
- Note each paper's position relative to the others (builds on / diverges from /
  answers an earlier paper).

### 2. Identify the narrative structure
Look for the classic developmental elements and label papers accordingly:
- **Idea origins** — where a core idea first appears (often a foundational paper
  or a borrowing from another field).
- **Turning points** — a paper that decisively changes the direction or opens a
  new line.
- **Shifts in focus** — the emphasis changing over time (e.g. from theory to
  systems, from problem X to problem Y).
- **Breakthroughs** — results that unlock large chunks of subsequent work (new
  capability, record result, enabling method).
- **Leading ideas** — the concepts/methods the current state of the art centers
  on (often the most-cited *recent* anchors).

### 3. Draw the development path
For each core concept, trace its **lifecycle**: origin -> (turning points) ->
current leading form. Note where concepts split, merge, or are superseded.

### 4. Persist
Write `DEVELOPMENT_<TOPIC>.md`:
- A **timeline** (date-ordered milestones: event/idea, year, key paper(s)).
- A short **narrative** "history of ideas" (a few paragraphs) describing the
  development in order.
- Per-core-concept **lifecycle** summaries (origin -> turning points -> leading
  form).
- A "state of the art now" paragraph listing the current leading ideas.

## Principles

- **Chronology is evidence.** Every milestone maps to dated paper(s); ordering
  and causality are grounded in dates and citations, not assertion.
- **Structural, not just chronological.** "First, then, now" is only meaningful
  when labeled with *what kind* of step each milestone was (turning point,
  breakthrough, shift, etc.).
- **The present is a leading idea, not a dead end.** The newest anchors define
  where the field is heading (feeds "where to go next").

## Verification ("Done when")

- `DEVELOPMENT_<TOPIC>.md` exists with a dated timeline, a written development
  narrative, and per-core-concept lifecycles.
- Every milestone (origin/turning point/shift/breakthrough/leading idea) is
  anchored to a specific dated paper or citation.
- The "state of the art now" names concrete papers.

## Pitfalls

- Don't write a generic history of the field you happen to know; only use what
  the corpus supports (extend with a targeted search only if a clear dating gap
  needs it).
- Don't present topic-summaries as a timeline; the timeline must be **ordered
  and labeled by development step**.
- Don't invent a "breakthrough" status; label it only with paper/citation
  evidence of its impact.
