---
name: "validate-citations"
description: Validate the correctness of citations in a .bib bibliography file — check every entry (authors, title, year, venue, pages, DOI) against the real paper via authoritative metadata (Crossref, publisher page, arXiv, Semantic Scholar). Use after creating a .bib, or when asked to check / verify that a bibliography is correct.
---

# Validate Citations in a .bib File

Verify every entry in a BibTeX (`.bib`) file against the **real, published
metadata** of the paper, and fix or flag anything wrong. This is the
anti-fabrication gate for the bibliography: an unvalidated `.bib` must not be
treated as trustworthy.

## Workflow

### 1. Inventory the entries
Parse `<TOPIC>.bib` and list every citation key with its claimed fields
(authors, year, title, venue, volume/issue/pages, DOI, URL/arXiv id).

### 2. Resolve each paper to its authoritative metadata
For each entry, fetch the paper's true metadata from an authoritative source:
- **DOI → Crossref** (preferred; a DOI is the strongest single anchor) or the
  publisher's page.
- **arXiv id** for preprints (check the current title/authors/year and whether a
  published version now exists).
- **Title/authors → Semantic Scholar / DBLP / publisher search** when no DOI/arXiv
  id is known.

Record, per entry, the **source used** and the **resolved true values**.

### 3. Compare and classify
For each field, compare `.bib` value to the resolved truth and label the entry:
- **OK** — all fields match.
- **Fixable error** — wrong year/venue/authors/typo/DOI: correct it directly and
  note the change.
- **Missing** — a field was empty/`TODO` and is now known: fill it.
- **Discrepancy to confirm** — .bib and source disagree and you cannot tell which
  is right from metadata alone (e.g. an `et al` list): flag for a human.
- **Not found / inaccessible** — no authoritative record reachable: mark the
  entry as `UNVERIFIED` and state why (the paper was paywalled, DOI dead, etc.).

### 4. Apply corrections
- Edit `<TOPIC>.bib` in place with the corrections.
- Add/keep a `note` field or a separate `CITATION_VALIDATION_<TOPIC>.md` recording
  the per-entry verdict (OK / fixed / missing / confirmed / UNVERIFIED), the
  source used, and the date.

## Principles

- **Every citation is checked; nothing is assumed.** Author order, title
  casing, years, pages, and DOIs all get verified against an authoritative
  source.
- **Fix, don't just flag** errors you can resolve with confidence from metadata.
  Only genuinely ambiguous or unreachable cases become human-flagged.
- **The verdict is recorded**, so the survey's deliverables show exactly what was
  verified and what remains open.

## Verification ("Done when")

- Every entry in `<TOPIC>.bib` has a recorded verdict (OK / fixed / missing /
  confirmed / UNVERIFIED) in `CITATION_VALIDATION_<TOPIC>.md` (or entry notes).
- All `Fixable error` and `Missing` cases were corrected in the `.bib`.
- Any `UNVERIFIED` entry is explicitly listed with its reason; no unverifiable
  entry is silently presented as validated.

## Pitfalls

- Don't trust a DOI/URL string in the `.bib` without resolving it — the string
  itself may be wrong.
- Don't mark an entry validated without naming the authoritative source used.
- Don't guess corrections; if metadata conflicts and you cannot resolve it, use
  the `Discrepancy to confirm` verdict rather than inventing a value.
- Don't skip validation on a freshly created `.bib` (see `create-bib-file`).
