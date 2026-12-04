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

### 3b. Promised vs achieved — differential analysis (mandatory)
For **each paper** in the corpus, compare what it **promised** (its stated goals,
research questions, claims — from abstract/intro) against what it **achieved**
(what it actually demonstrated/evidenced — using the paper's evidence type(s)
from `PAPERS_<TOPIC>.md`). Record:

- **Promise**: the paper's stated goals / claimed contributions (quoted or
  closely paraphrased with source: abstract / intro / §contributions).
- **Achieved**: what it actually delivers, matched against its evidence type(s)
  (formal proof vs case study vs empirical evaluation vs position-proposal vs
  benchmark). E.g. a paper that *claims* a general soundness result but only
  *demonstrates* it on two small case studies is `promised: general proof` /
  `achieved: case-study demonstration`.
- **Differential verdict**: `met` / `partially met` / `not met / not reached`.
- **Blockers, when not reached**: for anything under-delivered, explain *why*
  — e.g. `complexity` of the general case unmatched by the tooling,
  `required-work` (the full construction was scoped out / left to future work),
  `scope` (only a subset formalized), `missing-evaluation` (no empirical
  backing), `unsound assumption` (the general case is open). This is a
  **differentiated** analysis: it surfaces *where* and *why* each paper stops
  short, not just an overall pass/fail.

The whole corpus's differential analysis is collected into a **closure table**
in `DEVELOPMENT_<TOPIC>.md` (see step 4): one row per paper — promise | achieved |
verdict | blockers. This directly answers the survey's "what was promised vs
achieved, and why not reached" question for every paper.

### 4. Persist
Write `DEVELOPMENT_<TOPIC>.md`:
- A **timeline** (date-ordered milestones: event/idea, year, key paper(s)).
- A short **narrative** "history of ideas" (a few paragraphs) describing the
  development in order.
- Per-core-concept **lifecycle** summaries (origin -> turning points -> leading
  form).
- A "state of the art now" paragraph listing the current leading ideas.
- The **promised-vs-achieved closure table** (from step 3b): per paper `promise`,
  `achieved`, `verdict` (met / partially met / not met), and `blockers`
  (complexity / required work / scope / missing evaluation / unsound
  assumption).
- A short **differential synthesis**: which claims in the field rest on solid
  evidence (proof / evaluation) vs which are only proposed or demonstrated on
  narrow cases — i.e. the survey's own "what is really settled vs what is
  promised" net assessment.

## Principles

- **Chronology is evidence.** Every milestone maps to dated paper(s); ordering
  and causality are grounded in dates and citations, not assertion.
- **Structural, not just chronological.** "First, then, now" is only meaningful
  when labeled with *what kind* of step each milestone was (turning point,
  breakthrough, shift, etc.).
- **Promised is compared to achieved.** Each paper's stated goals are set against
  its actually-delivered evidence; unreached goals get a **blocker analysis**, so
  the survey surfaces *where and why* claims stop short of their promise.
- **Differential, not pass/fail.** The field is assessed claim-by-claim — which
  results are proven, which are only demonstrated on narrow cases, which are
  merely proposed — rather than a blanket "this works / this doesn't".
- **The present is a leading idea, not a dead end.** The newest anchors define
  where the field is heading (feeds "where to go next").

## Verification ("Done when")

- `DEVELOPMENT_<TOPIC>.md` exists with a dated timeline, a written development
  narrative, and per-core-concept lifecycles.
- Every milestone (origin/turning point/shift/breakthrough/leading idea) is
  anchored to a specific dated paper or citation.
- The "state of the art now" names concrete papers.
- The **promised-vs-achieved closure table** is present with one row per paper
  (promise / achieved / verdict / blockers), and a differential synthesis
  distinguishes proven vs demonstrated-vs-claimed results.

## Pitfalls

- Don't write a generic history of the field you happen to know; only use what
  the corpus supports (extend with a targeted search only if a clear dating gap
  needs it).
- Don't present topic-summaries as a timeline; the timeline must be **ordered
  and labeled by development step**.
- Don't invent a "breakthrough" status; label it only with paper/citation
  evidence of its impact.
- Don't record an under-delivered paper as simply "failed"; give the **blocker**
  (complexity, required work, scope, missing evaluation), so the survey says
  *why* a promise was not reached.
- Don't read a case-study demonstration of a result as an achieved general
  proof; the differential analysis must match achievement to the paper's
  evidence type.
