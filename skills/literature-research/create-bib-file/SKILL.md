---
name: "create-bib-file"
description: Create a BibTeX (.bib) bibliography of the papers in a literature survey, putting the core concepts as keywords and using a consistent citation key scheme. Use when asked to produce a .bib / bibliography / BibTeX file for a set of papers, or as a deliverable of a literature-research run.
---

# Create a .bib File (with core concepts as keywords)

Produce a valid BibTeX (`.bib`) file covering the papers in the survey, where
each entry's **keywords** carry the paper's **core concepts** (from the concept
model) and each citation key follows a single, predictable scheme. The `.bib` is
then handed to `validate-citations` before being trusted.

## Workflow

### 1. Decide the entry types and scope
- Cover every paper in the corpus (shortlist + recursion additions) that you
  actually have metadata for; mark paywalled/undelivered papers only if the user
  wants placeholders (and flag them, do not fill in guessed fields).
- Map each paper to a BibTeX `@type` from its real publication form: `article`
  (journal), `inproceedings` (conference paper), `book`, `incollection`,
  `@techreport`, `@misc`/`@online` (preprint/arXiv/website), etc. Prefer the
  peer-reviewed venue when both exist.

### 2. Choose a citation-key scheme (pick one, apply it everywhere)
Preferred, human/sortable:
`<FirstAuthorSurname><Year><FirstTitleWordLowercase>` e.g. `smith2024attention`.
Fallbacks when collisions occur: append a letter (`smith2024attentionb`) or use
venues. State the scheme in the `.bib` header comment so it is reproducible.

### 3. Write accurate fields
For each entry fill (from the real paper/citation metadata):
- `author` (full list or `et al` per style), `title`, `year`, `venue`/`journal`
  /`booktitle`, `volume`/`number`/`pages`, `publisher`, `doi`, `url`, `eprint`
  (arXiv id). Do **not** invent values you don't have — leave a field empty or
  mark it `TODO` rather than guess.
- **`keywords`**: insert the paper's **core concepts** (and, separated, its side
  concepts if useful) as comma-separated terms taken from `CONCEPTS_<TOPIC>.md` /
  `INDEX_<TOPIC>.md`. Use the normalized concept names; note in a comment which
  are core vs side if that distinction matters to the consumer (e.g.
  `keywords = {core: attention; side: transformers}`).

### 4. Apply a consistent structure and header
- Add a header `% ` comment block: the topic, the citation-key scheme, the
  concept-keyword convention, and the date/round the file was built.
- Keep alphabetical or grouped-by-venue ordering consistent (alphabetical by
  citation key is simplest).
- Validate it parses (e.g. with a BibTeX linter if available) before saving.

### 5. Persist
Write the file as `<TOPIC>.bib` in the survey output location (e.g. the project
`work/<topic>/` dir). Then run `validate-citations` on it (never ship an
unvalidated `.bib`).

## Principles

- **Accurate over complete.** Better a `TODO` than a fabricated DOI/pages/venue.
- **Keywords encode the concept model.** Core concepts are keywords — this is what
  makes the `.bib` queryable by the survey's own concepts.
- **One scheme, applied everywhere.** Predictable citation keys are part of the
  deliverable's quality.

## Verification ("Done when")

- `<TOPIC>.bib` exists, parses as valid BibTeX, with every corpus paper present.
- Each entry's citation key follows the declared scheme; `keywords` carry the
  paper's core concepts (side concepts separated/tagged).
- No invented fields; missing metadata is empty or `TODO`.
- `validate-citations` has been run (or a blocker to running it is recorded).

## Pitfalls

- Don't guess `doi`/`pages`/`year`; missing -> verify via `validate-citations`.
- Don't put a single generic keyword list on all entries; keywords should reflect
  each paper's own concept tags.
- Don't mix citation-key styles; inconsistencies break automated citation.
- Don't conflate the paper's *topic* with its *core concepts*; keywords come from
  the concept model, not the shortlist label.
