---
name: "structure-papers-by-topic"
description: Structure a paper corpus by topic — group papers into themes and write a per-topic summary, tagging each paper's core and side concepts. Use after identifying core concepts, or when asked to "summarize these papers", "organize the papers by topic", or build the grouped overview of a literature survey.
---

# Structure Papers by Topic (summarize + tag concepts)

Organize the retrieved papers into topical groups and produce one summary per
group, tagging every paper with its **core** and **side** concepts (using the
model from `identify-core-concepts`). This is the layer between raw paper
shortlists and the refined concept index / summary.

## Workflow

### 1. Build a topic grouping
From the paper list and the concept model (`CONCEPTS_<TOPIC>.md`), propose a set
of **topics**. Each topic:
- is a coherent research theme (a cluster of papers that share a core concern),
- is stable at the level of the field (don't split on paper-by-paper nuance), and
- has a short name and a one-line definition.

Cluster each paper into exactly one topic; if a paper genuinely spans two, keep
it in its primary topic and cross-reference the second.

### 2. Summarize each paper within its topic
For each paper write a concise summary (a short paragraph, or a few bullets):
- What it does (approach/contribution).
- Its answer to the relevant research question, if it has one.
- Its **core** and **side** concepts (referencing the concept model).
- Its **evidence type(s)** (from `PAPERS_<TOPIC>.md`: formal proof / case study /
  empirical evaluation / survey / position-tool-proposal / benchmark) — a paper
  may carry several; record all that apply. This tags the paper so the `.bib`
  and summary never over-state what the paper actually proved vs demonstrated.
Keep it faithful to the actual content you read (abstract/intro/conclusion), and
record which part you read as the source.

### 2b. Build the coverage map (mandatory)
Turning the corpus into a survey requires knowing **how much is covered where**.
Add an explicit **coverage map** to `TOPICS_<TOPIC>.md` (top of the file, after
or beside the flat `paper -> topic` table) that records:

- **Branch/field/topic counts** — how many distinct branches, fields, or topic
  groups the survey actually covers (each group, its one-line definition, and
  its paper count).
- **Depth rating per topic** — rate each topic `thin` / `medium` / `deep` based
  on how many papers and how much *independent evidence* it has:
  - `thin` — 0–2 papers, or several papers but all position/tool-proposals with
    no proof or evaluation;
  - `medium` — a handful of papers, mixed evidence;
  - `deep` — multiple papers with independent, substantive evidence (proofs,
    evaluations, case studies).
- **Coverage gaps** — explicitly list any branch / field the survey is *not*
  covering or only thinly covering (e.g. "C++ tooling: thin — 1 position paper,
  no formal proof"). A thin area must be named as a **gap**, never silently
  dropped. State whether closing it would need a targeted search
  (`research-side-concepts`) or new primary literature.

The coverage map is how the survey's *breadth* claim is checked: it turns
"we cover cross-language verification" into "we cover these 10 branches, of
which N are deep, M medium, and K thin (gaps)."

### 3. Summarize each topic
For each topic write a **topic summary**:
- The shared research question/goal of the group.
- How the papers relate (build on each other, compete, fill gaps).
- The consensus vs open disagreements within the topic.

### 4. Persist
Write `TOPICS_<TOPIC>.md` containing, per topic: the topic summary, the grouped
paper summaries with per-paper core/side concept tags **and evidence type(s)**,
and the topic-to-concept links. Keep a flat "paper -> topic" lookup table at the
top **plus the coverage map** (see step 2b: branch counts, depth ratings,
coverage gaps).

## Principles

- **Papers serve topics, concepts serve papers.** Group by shared concern, then
  describe each member faithfully.
- **Tagged, not buried.** Every paper records its core/side concepts **and its
  evidence type(s)** so the concept index, `.bib` keywords, and summary can be
  built without reinterpretation — and so no paper's proof/case-study/position
  nature is lost.
- **Coverage is measured.** The survey records how many branches/fields it
  covers and rates each topic thin/medium/deep; thin areas are flagged as gaps,
  not dropped.
- **Faithful summaries.** Summarize what the paper actually says; never invent a
  contribution or result you did not read in the paper.

## Verification ("Done when")

- Every candidate paper in the corpus is assigned to a topic (or the omission is
  recorded, e.g. paywalled/undelivered).
- `TOPICS_<TOPIC>.md` exists with per-topic summaries and per-paper summaries,
  each paper tagged with its core and side concepts **and its evidence type(s)**
  (with the source part read).
- A **coverage map** is present: branch/field/topic counts, a `thin` / `medium` /
  `deep` rating per topic, and an explicit list of coverage gaps.
- Each summary cites the paper and the source part (abstract/intro/etc.).

## Pitfalls

- Don't invent a paper's content to fill a topic; mark it unavailable instead.
- Don't fill a topic with papers whose evidence type is unknown; go back and
  record it (abstract/intro/conclusion) rather than guessing.
- Don't claim a topic is well-covered when it is `thin`; the coverage map must
  name thin areas as gaps.
- Don't split topics so finely that each paper is its own group — a topic is a
  theme, not a title.
- Don't let the concept model drift from what the papers actually say; update
  `CONCEPTS_<TOPIC>.md` if the reading reveals a mismatch.
