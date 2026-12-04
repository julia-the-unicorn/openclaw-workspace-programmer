---
name: "create-concept-index"
description: Create an index from concepts to papers for a literature survey, split into core and side concepts — every concept lists the papers that instantiate it. Use when asked to index the concepts of a survey, to produce a concept->paper lookup, or as a deliverable before writing the .bib and summary.
---

# Create Concept Index (concept -> papers, core & side)

Produce the authoritative **concept -> papers** index of the survey, split into
**core** and **side** concept sections. This is the lookup deliverable that ties
the conceptual model (`CONCEPTS_<TOPIC>.md`) to the concrete paper list and feeds
the `.bib` keywords and the summary.

## Workflow

### 1. Reuse the concept model
Read `CONCEPTS_<TOPIC>.md` for the core/side classification and each concept's
paper anchors; read `TOPICS_<TOPIC>.md` / `PAPERS_<TOPIC>.md` for the full paper
list and any additions from recursion (`research-side-concepts`).

### 2. Build the mapping
For **every concept** (core first, then side), list every paper that
instantiates or materially uses it, using the anchor tags already recorded.
For each concept -> paper pair, add a short relation label (e.g. "defines",
"applies", "motivates", "surveys", "extends") so the index is more than a bare
lookup.

### 3. Split core and side
- **Core concepts** section: ordered by centrality to the research questions.
- **Side concepts** section: ordered by how strongly they support the core.

### 4. Cross-check
- Every paper in the corpus appears under at least one concept.
- Every concept in `CONCEPTS_<TOPIC>.md` appears in the index.
- Papers promoted via recursion are present with their provenance.

### 5. Persist
Write `INDEX_<TOPIC>.md`:

- **Core concepts** -> each concept name, definition (one line), and the
  `papers` list with relation labels.
- **Side concepts** -> same, plus a "supports" note naming the core concept(s).
- An **inverse lookup** at the bottom: paper -> list of concepts (so a reader can
  go either direction).

## Principles

- **Two-way navigable.** The reader can go concept -> papers and paper ->
  concepts.
- **Every edge labeled.** The index records *how* a paper relates to a concept,
  not just that it does.
- **Authoritative and complete** — the survey's single source of truth for the
  concept-paper map; the `.bib` keywords and summary draw from it.

## Verification ("Done when")

- `INDEX_<TOPIC>.md` exists with a core-concepts section and a side-concepts
  section, each concept listing its papers with relation labels.
- Every paper in the corpus appears under >= 1 concept; every concept in the
  model appears in the index (completeness check passed).
- The inverse (paper -> concepts) lookup is present.

## Pitfalls

- Don't omit the inverse lookup — "concept -> papers" alone is not an index a
  reader can navigate from a paper.
- Don't add relation labels that the source material doesn't support.
- Don't leave recursion-derived papers out; they are part of the corpus and must
  appear, with provenance.
