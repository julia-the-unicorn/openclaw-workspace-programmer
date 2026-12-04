---
name: "create-summary"
description: Create a SUMMARY_<TOPIC>.md research summary from a literature survey — with quotations — covering core concepts/questions/solutions, background/wider context, latest developments/breakthroughs/leading ideas, and where to go next. Use as the final deliverable of a literature-research run, or when asked to write a research summary for a topic.
---

# Create a Research Summary (SUMMARY_<TOPIC>.md)

Produce the final, readable **`SUMMARY_<TOPIC>.md`** of the survey — a
self-contained research overview that includes **quotations** from the papers and
is structured around four mandated parts:

1. **Core Concepts / Questions / Solutions**
2. **Background / Wider Context**
3. **Latest Development / Breakthroughs / Leading Ideas**
4. **Where to Go Next**

Every factual claim and quotation traces to a paper in the corpus.

## Workflow

### 1. Assemble the inputs
Gather the outputs of the earlier stages: `CONCEPTS_<TOPIC>.md` (core/side
concepts), `TOPICS_<TOPIC>.md` (topic structure), `CONTEXT_<TOPIC>.md` (wider
context), `DEVELOPMENT_<TOPIC>.md` (history + state of the art),
`INDEX_<TOPIC>.md`, `OPEN_QUESTIONS_<TOPIC>.md`, and the corpus documents.
The summary is a *synthesis of these*, not a new independent analysis.

### 2. Write the four mandated parts

**Core Concepts / Questions / Solutions**
- The core concepts (as defined in the model) and the central research questions
  they answer.
- The solutions/approaches the field has produced for those questions, with the
  papers that are the evidence.

**Background / Wider Context**
- Distilled from `CONTEXT_<TOPIC>.md`: the immediate field, adjacent fields,
  and where the topic sits (keep it summary-length, not a repeat of the full
  context doc).

**Latest Development / Breakthroughs / Leading Ideas**
- From `DEVELOPMENT_<TOPIC>.md`: the state of the art, the recent
  breakthroughs/turning points, and the leading ideas that now dominate.

**Where to Go Next**
- From `OPEN_QUESTIONS_<TOPIC>.md`: the open research questions and the further
  possible steps, plus a short "most promising next directions" synthesis
  (clearly labeled as the survey author's view).

### 3. Add quotations (with discipline)
Where a claim benefits from the authors' own words, add a **quotation**:
- Quote verbatim from text you actually read in the paper.
- Cite the paper (citation key from `<TOPIC>.bib` / `INDEX`) AND where in the
  paper the quote came from (e.g. "Abstract", "§3.2", "p.5") so it can be
  verified.
- Use quotation marks around verbatim text; distinguish your paraphrase from the
  authors' exact words.
- Do **not** quote a paper you never actually retrieved.

### 3b. Statement-level traceability (mandatory ledger)
The summary is a synthesis; to keep it honest, **every factual claim** (not just
the quotations) must be traceable to a paper:
- Tag each factual claim / solution / reported result with a **citation key**
  `[PAPER_KEY]` (from `<TOPIC>.bib` / `INDEX_<TOPIC>.md`) **plus the paper's
  evidence type(s)** (formal proof / case study / empirical evaluation / survey /
  position-tool-proposal / benchmark) so the reader sees not only *who said it*
  but *how convincingly it is backed*.
- A claim that is the **survey author's own synthesis** must be labeled as such
  ("In our assessment…") — it may carry a key of the paper(s) it synthesizes,
  but it must never be written as if the paper(s) said it.
- **Fail on orphan claims**: before the summary ships, every substantive
  statement either (a) has a `[PAPER_KEY]`, or (b) is explicitly labeled as the
  author's synthesis. A summary with an untagged factual claim is not done — tag
  it or remove it (see `validate-quotations`, which audits this ledger).
This is the step that makes the summary's *correctness* independently checkable:
no claim floats without a source.

### 4. Link and annotate
- Note every paper cited by its stable citation key so it maps back to the
  `INDEX_<TOPIC>.md` and `<TOPIC>.bib`.
- Add a short footer listing the source documents this summary was synthesized
  from.
- Include a **promised-vs-achieved closure summary**: a short section that
  distills `DEVELOPMENT_<TOPIC>.md`'s closure table into the survey's own
  assessment — which ideas in the field are *demonstrated*, which are *claimed
  but only shown on narrow cases / proposed*, and where the open gaps are
  (clearly labeled as the survey author's differentiated analysis).

### 5. Persist + verify
Write the file as `SUMMARY_<TOPIC>.md`. Before calling it complete, run
`validate-quotations` on it (verify every quotation is real and in the paper).
Never ship an unverified summary.

## Principles

- **Synthesis, not dumping.** Reuse the upstream docs; compress them into a
  cohesive narrative rather than concatenating.
- **Every part is grounded** in the corpus; a claim in the summary traces to a
  paper/doc. **Every factual claim carries a `[PAPER_KEY]` + evidence type**
  (statement-level ledger); nothing floats without a source.
- **Quotations are exact and traceable** — verbatim text, with paper + location,
  so they can be independently checked.
- **The structure is fixed** to the four mandated parts, regardless of the topic.

## Verification ("Done when")

- `SUMMARY_<TOPIC>.md` exists and contains all **four** mandated parts in order.
- Core concepts, background, latest development, and where-to-go-next each draw
  on their upstream doc (linked/cited).
- Quotations are verbatim, cited (paper + location), and came from papers you
  actually read.
- **Statement-level traceability passed**: every factual claim carries a
  `[PAPER_KEY]` (+ evidence type) or is explicitly labeled as the author's
  synthesis — no orphan claims.
- The **promised-vs-achieved closure** section distills the development diff
  (demonstrated vs claimed-only vs proposed, and the gaps).
- `validate-quotations` has been run (or a blocker recorded).

## Pitfalls

- Don't write conclusions the corpus doesn't support; stay within what the papers
  say.
- Don't fabricate quotations or quote papers you never saw.
- Don't drop one of the four mandated parts to make the summary shorter.
- Don't mix your paraphrase with the authors' words without marking it.
- Don't leave any factual claim without a `[PAPER_KEY]` or a "our synthesis"
  label — an orphan claim is a traceability failure, not a stylistic choice.
- Don't report a case-study or position-paper result as if it were a proven
  general result; match each claim's wording to the paper's evidence type.
