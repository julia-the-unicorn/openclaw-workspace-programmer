---
name: "search-paper"
description: Find papers on a given topic for a literature search. Interactively gathers the research field, research questions, wider topic, and point of interest from the user; varies the search query using synonyms, different combinations, and multiple indices (Google, Bing, arXiv, Semantic Scholar, Crossref, publisher sites...); asks the user to provide the paper when it is paywalled. Use at the start of any literature-research run, or when asked to "find papers on X".
---

# Search Papers (for a given topic)

Produce a grounded list of relevant papers for a research topic. This is the
discovery entry point of the `literature-research` family and is deliberately
**interactive**: you must understand the field and the user's research questions
before you search, and you must vary queries rather than fire one blind search.

## Workflow

### 1. Gather context interactively (do not skip)

Ask the user a small set of targeted questions (best asked together, not one at
a time) so the search is not wasted:

- **Research field** — which field/venue do they care about?
- **Research questions** — what are they actually trying to answer? (their goal,
  not just the topic string)
- **Wider topic / point of interest** — what specifically catches their interest,
  what angle, what do they want to *do* with the results?
- **Scope constraints** — time window (recent only?), language, venue type
  (workshops/journals/preprints), a minimum/maximum corpus size.

Supply sensible defaults if they defer, and record their answers — they anchor
the synonyms and relevance judgments below.

### 2. Build a query-family, not a single query

- Decompose the topic into its **key terms** and their **synonyms / related
  terms** (acronyms, alternate spellings, adjacent field terms).
- Generate several query **combinations**: term A AND B; A OR synonym(A);
  phrase-quotes; plus/minus operators; time filters.
- Record a small mapping `term -> variants` so later skills can reuse it.

### 3. Search multiple indices and vary

Run the query family across as many of these as are available/appropriate:

| Index | Typical use |
| --- | --- |
| General web (Google/Bing web search) | discovery, grey literature, blogs pointing to key papers |
| arXiv (cs/physics/etc.) | preprints, newest result |
| Semantic Scholar | literature graph, related/forward citations, abstracts |
| Crossref | citation metadata, venue + DOI ground truth |
| DBLP | CS/SE bibliography |
| Publisher sites (ACM/IEEE/Springer/Elsevier) | authoritative versions |
| Google Scholar (if accessible) | citation counts, highly-cited anchors |

For each index:

- Vary the query (different combinations from the family, not the same string).
- Collate results into a candidate list with the source index and query noted.
- De-duplicate by title/DOI/authors as you go.

### 4. Relevance-filter, rank, and split relevant vs extended

- Keep papers that plausibly answer the research questions or cover a key term.
- Prefer authoritative anchors (highly cited, canonical venue) plus **recent**
  work; keep preprints when they push the state of the art.
- **Split when the candidate set exceeds the shortlist size** (10–40 papers,
  or whatever the user set as the target corpus size):
  - **Relevant set** — the papers that best answer the research questions /
    cover the core key terms. This is the working shortlist (10–40 papers) and
    the corpus the later skills actually analyze.
  - **Extended paper collection** — everything else that is still on-topic but
    out of the working corpus (marginal relevance, tangential, near-duplicates,
    etc.). These are *retained*, not discarded.
- State each entry's **inclusion reason** and, for extended entries, why it was
  not kept in the relevant set.
- Both sets carry the same metadata: title, authors, year, venue/arXiv id,
  DOI/URL, and the reason it's included.

### 4b. Index the extended paper collection

Create an **index for the extended paper collection** so those papers stay
navigable even though they are not in the working corpus. For each extended
paper record at least: citation key / title, authors, year, venue/arXiv id,
DOI/URL, the (sub-)topic or key terms it touches, and why it was set aside
(so a reader can promote it back into the relevant set if needed). Group or
sort the index by (sub-)topic or year so it is navigable. Persist it as
`EXTENDED_PAPERS_INDEX_<TOPIC>.md`, and cross-reference it from
`PAPERS_<TOPIC>.md` (and later from the concept index / `.bib` if extended
papers are included there).

### 5. Handle paywalls and gaps

- If a relevant paper is behind a **paywall**, do not guess or fabricate its
  content. Ask the user to provide it (upload / a copy / a legal open version)
  and record it as `[pending-user-provided]`.
- Note the same for any key paper you cannot retrieve at all.

### 6. Persist the search output

Write two artifacts (topic normalized to a short slug, e.g. `attention`):

- `PAPERS_<TOPIC>.md` — the **relevant set** (the working corpus) with
title/authors/year/venue/DOI/URL, a "retrieval status" (available / paywalled /
not-found), and the inclusion reason. Keep the query family and per-index
sources here so the search is reproducible.
- `EXTENDED_PAPERS_INDEX_<TOPIC>.md` — the **index of the extended paper
collection** (created in step 4b), only when candidates exceeded the shortlist
size. If the candidate set fit in the shortlist, there is no extended index;
note that explicitly rather than writing an empty one.

Both files cross-reference each other (each extended entry notes the related
relevant papers, and `PAPERS_<TOPIC>.md` links to the extended index).

## Principles

- **Search is interactive, not one shot.** The topic, field, and research
  questions come from the user; queries vary across synonyms and indices.
- **Reproducible provenance.** Every candidate carries *where* it was found and
  *which query* found it.
- **Never fabricate.** A paywalled/undeliverable paper is recorded and handed to
  the user, not invented.

## Verification ("Done when")

- You gathered the field + research questions + point of interest from the user
  (or explicit defaults were accepted).
- You generated and ran a query family across at least 5 indices (or recorded
  why fewer were used).
- `PAPERS_<TOPIC>.md` exists with title/authors/year/venue/DOI/URL/status and
  per-entry retrieval status, covering the **relevant set**.
- If candidates exceeded the shortlist size: `EXTENDED_PAPERS_INDEX_<TOPIC>.md`
  exists, indexing every non-relevant paper that was retained, with the reason
  it was set aside and how to promote it back.
- Paywalled papers are marked and the user asked to provide them.

## Pitfalls

- Don't run one single query and call it a search; variation is the point.
- Don't drop over-capacity papers — park them in the extended paper collection
  with its index instead of discarding them.
- Don't confuse the extended index with the concept index (`create-concept-index`
  indexes the working corpus; the extended index covers the retained overflow).
- Don't treat a paywall as the end — convert it into an explicit user ask.
- Don't include a paper you never actually retrieved (viewed), especially later
  when quoting or citing it.
- Prefer `web_search` / `web_fetch` / `skills_search`-style tools over guessing
  URLs; if no search tool is configured, report the blocker and ask the user.
