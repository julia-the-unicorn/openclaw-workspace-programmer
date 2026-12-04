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

### 5. Store every identified paper as an original PDF (mandatory)

The user must be able to inspect the **original paper** for every identified
paper, including possible/candidate papers — not a rendered summary. So for
**each** paper that makes it into the relevant set or the extended paper
collection, **download and save the original paper itself as a PDF**:

- Save to a dedicated papers directory, e.g. `papers/<slug>.pdf`, under the
  survey output location (e.g. `work/<topic>/papers/`). Use a stable filename
  (short slug or arXiv id).
- **Fetch the original document** from its authoritative source:
  - arXiv preprint → `https://arxiv.org/pdf/<id>` (reliable, no bot challenge).
  - OpenAccess DOI → download the publisher/author PDF when reachable.
  - If a channel is bot-blocked (e.g. ACM returns 403 to scripts, Springer
    serves a JS challenge) and no browser is available, record that honestly
    and try the arXiv mirror / open-access copy; otherwise list it under
    blocked-with-reason (below).
- **Verify the download** is a real PDF (e.g. starts with `%PDF`), not an HTML
  error/challenge page; a non-PDF download is **not** a stored paper.
- Record the storage status per paper in `PAPERS_<TOPIC>.md` (and the extended
  index): `stored-pdf` / `blocked` (with the exact reason) / `pending-user`.
- Keep a `PAPERS_MANIFEST` or `STORAGE_<TOPIC>.md` noting, for every paper in
  the corpus, whether the original PDF was stored or why it could not be
  fetched (ACM-403, Spring-js-challenge, no-OA/paywalled, SSRN/account-gated,
  no-fetchable-identifier for serial-only records). Be honest: never claim a
  paper is stored when only an HTML/challenge page or a summary was obtained.

### 5b. Record each paper's evidence type(s) (mandatory)

When a paper joins the relevant set or extended collection, record what kind of
**evidence** it provides, based on what you actually read in it
(abstract/intro/conclusion — never inferred from title alone). One paper may
carry **several** evidence types; record all that apply:

| Evidence type | Meaning |
| --- | --- |
| `formal-proof` | the paper proves a theorem / soundness / correctness result |
| `case-study` | results shown on a specific example / small set of examples |
| `empirical-evaluation` | a measured evaluation on a benchmark/data/corpus |
| `survey` | a survey / review / position overview of a field |
| `position/tool-proposal` | proposes an idea / tool / approach without (full) proof or evaluation |
| `benchmark` | introduces or uses a concrete benchmark / dataset / test suite |

Record the evidence type(s) per paper in `PAPERS_<TOPIC>.md` and the extended
index (e.g. a `evidence:` field per entry) **with the source part you read**
(abstract / §section / conclusion). This single field is what later skills use
so a survey never confuses "claimed" with "proven" or a case study with a
general theorem.

### 6. Handle paywalls and gaps

- If a relevant paper is behind a **paywall**, do not guess or fabricate its
  content. Ask the user to provide it (upload / a copy / a legal open version)
  and record it as `pending-user-provided` / `[pending-user-provided]`.
- The PDF-preferences above still apply: a paywalled paper is still recorded
  (with its DOI/arXiv id) but marked `blocked` and handed to the user; the
  user is asked to supply the original PDF.
- Note the same for any key paper you cannot retrieve at all.

### 7. Persist the search output

Write two artifacts (topic normalized to a short slug, e.g. `attention`):

- `PAPERS_<TOPIC>.md` — the **relevant set** (the working corpus) with
title/authors/year/venue/DOI/URL, a "retrieval status" (available / paywalled /
not-found), the per-entry **evidence type(s)** with the source part read, and
the inclusion reason. Keep the query family and per-index sources here so the
search is reproducible (also see `QUERIES_<TOPIC>.*` in step 7b).
- `EXTENDED_PAPERS_INDEX_<TOPIC>.md` — the **index of the extended paper
collection** (created in step 4b), only when candidates exceeded the shortlist
size. If the candidate set fit in the shortlist, there is no extended index;
note that explicitly rather than writing an empty one.

Both files cross-reference each other (each extended entry notes the related
relevant papers, and `PAPERS_<TOPIC>.md` links to the extended index).

### 7b. Commit the runnable search for reproducibility (mandatory)
Literature research must be **reproducible**: someone (or a later run) should be
able to re-run the discovery and get the same or a comparable corpus. So persist
— in the survey output location, e.g. `work/<topic>/` — the **actual machine-usable
search**, not just a prose description:

- **`QUERIES_<TOPIC>.<ext>`** — the runnable query family: the exact queries run
  per index (JSON or CSV), each with the index, the query string, and (if
  machine-executable) the endpoint used. Keep the `term -> variants` map from
  step 2 as part of it so the families can be reconstructed.
- A **`REPRO_<TOPIC>.md`** note (or a section at the top of `QUERIES_<TOPIC>.*`)
  recording: the date/round, the indices used and any that were down or skipped
  and why, the shortlist-size / scope constraints, and any de-duplication rule.
  State explicitly whether re-running is expected to reproduce the exact
  corpus (deterministic end-to-end) or only a comparable one (live indexes
  drift).
- Cross-reference `QUERIES_<TOPIC>.*` from `PAPERS_<TOPIC>.md` so the
  discovery is linked to the corpus it produced.

If an index has no machine-runnable query (e.g. a manual web UI), record that
and keep the exact human-entered query string so it can be re-entered.
Never claim the search is reproducible if the query family is only described
in prose and not captured as runnable data.

## Principles

- **Search is interactive, not one shot.** The topic, field, and research
  questions come from the user; queries vary across synonyms and indices.
- **Reproducible provenance.** Every candidate carries *where* it was found and
  *which query* found it; the quer family itself is committed as runnable data
  (`QUERIES_<TOPIC>.*`) so discovery can be re-run.
- **Evidence is labeled at intake.** Every paper records its evidence type(s)
  (formal proof / case study / empirical evaluation / survey /
  position-tool-proposal / benchmark) with the source part read — so a
  "claimed" result is never later reported as a "proven" one.
- **Never fabricate.** A paywalled/undeliverable paper is recorded and handed to
  the user, not invented.

## Verification ("Done when")

- You gathered the field + research questions + point of interest from the user
  (or explicit defaults were accepted).
- You generated and ran a query family across at least 5 indices (or recorded
  why fewer were used).
- `PAPERS_<TOPIC>.md` exists with title/authors/year/venue/DOI/URL/status,
  per-entry retrieval status, **and per-entry evidence type(s) with the source
  part read**, covering the **relevant set**.
- If candidates exceeded the shortlist size: `EXTENDED_PAPERS_INDEX_<TOPIC>.md`
  exists, indexing every non-relevant paper that was retained, with the reason
  it was set aside and how to promote it back.
- **The original PDF of every relevant and candidate paper is stored in
  `papers/` (verified `%PDF`), or its non-storage is recorded with an exact
  reason** (blocked / pending-user). None is silently missing.
- **The runnable query family (`QUERIES_<TOPIC>.*`) and a `REPRO_<TOPIC>.md`
  note are committed**, recording the indices used, any that were down/skipped,
  and whether the corpus is expected to be exactly or comparably reproducible.
- Paywalled papers are marked and the user asked to provide them.

## Pitfalls

- Don't run one single query and call it a search; variation is the point.
- Don't treat a paper's evidence type as a single fixed label; a paper may be
  several things at once (e.g. a benchmark **and** a case study). Record all
  that apply.
- Don't infer an evidence type from the title alone — read the abstract/
  intro/conclusion and record which part you used.
- Don't leave the search as prose only; commit `QUERIES_<TOPIC>.*` so the
  discovery is actually re-runnable.
- Don't drop over-capacity papers — park them in the extended paper collection
  with its index instead of discarding them.
- Don't confuse the extended index with the concept index (`create-concept-index`
  indexes the working corpus; the extended index covers the retained overflow).
- Don't treat a paywall as the end — convert it into an explicit user ask.
- Don't include a paper you never actually retrieved (viewed), especially later
  when quoting or citing it.
- Don't store a non-PDF (HTML error/challenge page) as if it were the paper;
  verify `%PDF` and reject/delete bogus files.
- Don't ship a corpus where only summaries exist — store the originals, and
  where that is impossible, record the exact reason in the manifest.
- Prefer `web_search` / `web_fetch` / `skills_search`-style tools over guessing
  URLs; if no search tool is configured, report the blocker and ask the user.
