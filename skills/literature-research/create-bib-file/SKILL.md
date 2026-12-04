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

### 3. Write complete, accurate default fields (mandatory)

Every entry **must carry the full default information set** so the bibliography
is self-contained and citable. For each entry fill **all** of these default
fields from the real paper / authoritative citation metadata:

| Default field | Notes |
| --- | --- |
| `author` | full author list (or `et al` per style) |
| `title` | exact paper title |
| `year` | publication / publication year |
| venue / journal / `booktitle` | where it was published (journal, conference proceedings, or arXiv/preprint marker) |
| publisher (when known) | venue publisher (ACM/Springer/IEEE/...) |
| `volume`/`number`/`pages` | when the published version provides them |
| `doi` | DOI when the paper has one |
| `url` | stable / DOI or open-access URL |
| `eprint` (arXiv id) | for preprints |

Rules:
- **Completeness:** every default field must be present and filled. Do not emit
  an entry missing a default field *silently* — anything missing is a marked
  `TODO`, never a silent omission.
- **Accuracy over guessing:** if a value cannot be established from an
  authoritative source, fill it with `TODO` and a comment naming what is
  missing, so `validate-citations` can close it — never invent a value (no
  made-up DOI/pages/year/venue).
- Source the fields from the paper metadata itself (the stored original PDF,
  the publisher page, Crossref, arXiv, DBLP), not from memory.
- **`keywords`**: insert the paper's **core concepts** (and, separated, its side
  concepts if useful) as comma-separated terms taken from `CONCEPTS_<TOPIC>.md` /
  `INDEX_<TOPIC>.md`. Use the normalized concept names; note in a comment which
  are core vs side if that distinction matters to the consumer (e.g.
  `keywords = {core: attention; side: transformers}`).
- **evidence (in a `note` field)**: record the paper's **evidence type(s)** here
  so the machine-readable bibliography preserves the proof/case-study/position
  nature of each paper. Use the value set from `search-paper` (formal-proof,
  case-study, empirical-evaluation, survey, position/tool-proposal, benchmark);
  a paper may carry several (e.g. `note = {evidence: case-study, benchmark;
  abstract}`). Keep the source part you read (abstract/section/conclusion) so
  the tag is verifiable.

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
- **Complete defaults come first.** The full default set (author, title, year,
  venue/journal, publisher, pages, doi, url, eprint) is mandatory for every
  entry so the `.bib` is self-contained and citable; `TODO` marks block
  completion, they do not replace it.
- **Keywords encode the concept model.** Core concepts are keywords — this is what
  makes the `.bib` queryable by the survey's own concepts.
- **Evidence is preserved in the bibliography.** Each entry's `note` records the
  paper's evidence type(s) so the machine-readable corpus keeps the
  proof/case-study/position distinction.
- **One scheme, applied everywhere.** Predictable citation keys are part of the
  deliverable's quality.

## Verification ("Done when")

- `<TOPIC>.bib` exists, parses as valid BibTeX, with every corpus paper present.
- **Every entry has all default fields filled** (author, title, year, venue /
  journal / booktitle, publisher when known, volume/number/pages, doi, url,
  eprint) — missing default metadata is only ever a marked `TODO`, never a
  silent omission.
- Each entry's citation key follows the declared scheme; `keywords` carry the
  paper's core concepts (side concepts separated/tagged); a `note` records the
  paper's **evidence type(s)** with the source part read.
- No invented fields; missing metadata is empty or `TODO`.
- `validate-citations` has been run (or a blocker to running it is recorded)
  and every default field was verified complete against an authoritative source.

## Pitfalls

- Don't guess `doi`/`pages`/`year`; missing -> verify via `validate-citations`.
- **Don't ship a `.bib` whose entries are missing default fields (author, title,
  year, venue/journal, publisher, pages, doi, url, eprint). Complete the default
  set for every entry and then validate it — an incomplete `.bib` is not done.**
- Don't put a single generic keyword list on all entries; keywords should reflect
  each paper's own concept tags.
- Don't mix citation-key styles; inconsistencies break automated citation.
- Don't conflate the paper's *topic* with its *core concepts*; keywords come from
  the concept model, not the shortlist label.
