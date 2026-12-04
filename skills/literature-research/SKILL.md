---
name: "literature-research"
description: Top-level front-door over the literature-research skill family: search-paper (find papers on a topic by query variation + user interaction), identify-core-concepts (core vs side concepts), structure-papers-by-topic (summarize papers by topic), research-side-concepts (recurse side concepts into new research), bigger-picture (wider context), structure-paper-development (historical development/breakthroughs), create-concept-index (concept->papers index), collect-open-research-questions, create-bib-file (with core concepts as keywords and complete default metadata), validate-citations (verify .bib citations and default-field completeness against source), create-summary (SUMMARY_<TOPIC>.md with quotations), validate-quotations (verify quotes against papers). Every identified/candidate paper is stored as an original PDF. Use when asked to do a literature search / research survey / related-work review / paper summary / build a bibliography for a topic.
---

# Literature Research (top-level orchestrator)

Front-door for turning a research topic into a validated, citable literature
overview. It reads the user's intent, routes to the correct sub-skill in the
family, and chains the multi-step pipeline into a coherent end-to-end run. It
does **not** re-implement any sub-skill; it selects, sequences, and verifies.

The whole family lives under `<workspace>/skills/literature-research/`; each
sub-skill is its own `SKILL.md` and each is also valid standalone.

## The family

| Sub-skill | File | What it does | Invoke when |
| --- | --- | --- | --- |
| `search-paper` | `search-paper/SKILL.md` | gather topic info with the user; vary queries (synonyms, combinations, multiple indices); **store the original PDF of every identified/candidate paper**; handle paywalls by asking the user for the paper | "find papers on X", "search the literature for X" |
| `identify-core-concepts` | `identify-core-concepts/SKILL.md` | extract research questions/goals/motivations; structure into **core** vs **side** concepts | "what are the core concepts here?", after search |
| `structure-papers-by-topic` | `structure-papers-by-topic/SKILL.md` | group + summarize papers by topic, tagging core & side concepts per paper | "summarize these papers", "organize by topic" |
| `research-side-concepts` | `research-side-concepts/SKILL.md` | treat side concepts as new core concepts and re-run search+structuring N times (user sets N); record the recursion depth | when searching should dig deeper into side branches |
| `bigger-picture` | `bigger-picture/SKILL.md` | situate the topic in its wider research field / neighbouring fields | "where does this topic live?", context phase |
| `structure-paper-development` | `structure-paper-development/SKILL.md` | historical timeline: idea origins, turning points, focus shifts, breakthroughs, leading ideas | "how did this field develop?", history phase |
| `create-concept-index` | `create-concept-index/SKILL.md` | build a concept -> papers index, split into core and side concepts | "index the concepts", deliverable phase |
| `collect-open-research-questions` | `collect-open-research-questions/SKILL.md` | gather explicit and implied open questions + next steps from the papers | "what's still open?", deliverable phase |
| `create-bib-file` | `create-bib-file/SKILL.md` | write a `.bib` bibliography with the **complete default metadata set** (author/title/year/venue/journal/booktitle/publisher/pages/doi/url/eprint), core concepts as keywords, with a citation key scheme | "make a .bib / bibliography for these papers" |
| `validate-citations` | `validate-citations/SKILL.md` | check every `.bib` entry against the real paper (authors, year, title, venue, pages, DOI) **and verify every default field is present/complete** | "check the .bib is correct", verification phase |
| `create-summary` | `create-summary/SKILL.md` | write `SUMMARY_<TOPIC>.md` with quotations: core concepts/questions/solutions, background/wider context, latest developments/breakthroughs, where to go next | "write a research summary" |
| `validate-quotations` | `validate-quotations/SKILL.md` | verify every quotation: the paper exists and the quoted/referenced part is really in it | "verify the quotes", final verification phase |

## When to use

- "Do a literature search / research survey for <topic>".
- "Survey related work", "review the state of the art on <topic>".
- "Build a bibliography / research summary for <topic>".
- "Find and summarize papers about X, then tell me the open questions."

## Decision & routing procedure

1. **Classify the request** against the sub-skills' triggers:
   - *Search/discovery only* -> `search-paper`.
   - *Concept extraction* -> `identify-core-concepts`.
   - *Summarize / group by topic* -> `structure-papers-by-topic`.
   - *Deeper search (side branches)* -> `research-side-concepts`.
   - *Wider context / where the topic lives* -> `bigger-picture`.
   - *Historical development* -> `structure-paper-development`.
   - *Any index/deliverable* -> `create-concept-index`, `create-bib-file`,
     `create-summary` (pick the named deliverable).
   - *Open questions* -> `collect-open-research-questions`.
   - *Verify a deliverable* -> `validate-citations` and/or `validate-quotations`.
   - *Ambiguous / whole-pipeline* -> run the full chain below.
2. **Chain the full pipeline** when the user wants an end-to-end survey
   (this is the default for "literature research on <topic>"):
   `search-paper` -> `identify-core-concepts` -> `structure-papers-by-topic`
   -> (optionally `research-side-concepts` ×N) -> `bigger-picture` ->
   `structure-paper-development` -> `create-concept-index` ->
   `collect-open-research-questions` -> `create-bib-file` ->
   `validate-citations` -> `create-summary` -> `validate-quotations`.
   Stop at the point the user asked for; never silently skip the verification
   steps that apply to a delivered artifact.
3. **Resolve each sub-skill's identity** with `skills_read` before acting so you
   use its exact inputs, outputs, and "Done when" checks (deferred tools go
   through `dispatch_action(id=..., args={...})`).
4. **Iterate with the user** where the workflow requires input: the topic /
   research questions in `search-paper`, the recursion count N in
   `research-side-concepts`, and paywall papers (ask the user to provide them).
5. **Verify the deliverables.** Never ship a `.bib` or a summary with
   unverified citations/quotations. Run `validate-citations` on the `.bib` and
   `validate-quotations` on the summary before calling the survey complete.

## Principles (the "why")

- **Everything about a survey must be traceable.** Every claim, quotation,
  and citation ties back to a real paper you actually saw.
- **The originals are stored.** Every identified paper — and every possible /
  candidate paper — is stored as an **original PDF** so the user can inspect
  the real paper, not a rendered summary. A paper with only a summary or a
  non-PDF download is not a stored paper; blocked/paywalled retrievals are
  recorded honestly and handed to the user.
- **The bibliography carries the full default metadata.** The `.bib` for every
  paper includes the complete default set — title, authors, source, venue /
  journal, publish year, and publisher/pages/doi/url/eprint as applicable.
- **Complete, then validate.** The default fields are filled completely (missing
  values only ever as marked `TODO`), then `validate-citations` verifies that
  every default field is present and matches an authoritative source.
- **Interactive by design.** Literature research is a dialogue with the user
  (the field, the research questions, the point of interest) — never a single
  blind query.
- **Verify before delivering.** The family ends in two independent validation
  steps because unverified citations and fabricated quotations are the classic
  failure of automated literature surveys.
- **Core vs side is a lens, not a fixed label.** A "side" concept becomes a new
  core concept when it earns its own research pass (`research-side-concepts`).

## Pitfalls / routing rules

- Don't re-derive a sub-skill's procedure here; this skill only selects and
  sequences.
- Don't skip validation on a deliverable you produced. If a paper is behind a
  paywall and unverifiable, say so and ask the user for it — do not guess.
- Don't skip storing the original PDFs; capture the real paper for every
  identified and candidate paper, and record any retrieval that was blocked.
- Keep each skill project-independent: no hard-coded project paths.
- If a sub-skill can't be invoked (no search tool configured), report the
  concrete blocker and offer the manual/paywall path; never fabricate results.

## Verification ("Done when")

- The produced artifacts exist at the agreed paths: `PAPERS_<TOPIC>.*`,
  `CONCEPTS_<TOPIC>.md`, `INDEX_<TOPIC>.md`, `<TOPIC>.bib`, and
  `SUMMARY_<TOPIC>.md` (see each sub-skill for the exact names).
- The original PDF of every identified/candidate paper is stored, or its
  retrieval is recorded as blocked/pending with the exact reason.
- `validate-citations` passed on the `.bib`, including verifying that every
  default field is present and matches the source; `validate-quotations` passed
  on the summary (or their failures are explicitly recorded as blockers, not
  hidden).
- Every concept in the index and every paper in the summary has a traceable
  source.
