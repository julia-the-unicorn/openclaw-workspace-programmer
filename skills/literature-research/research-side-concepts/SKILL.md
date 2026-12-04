---
name: "research-side-concepts"
description: Research side concepts as new core concepts — pick one or more side concepts from the concept model, re-run search + concept identification + topic structuring on each as its own mini-survey, for a number of recursion rounds N requested by the user. Use when a literature survey should dig deeper into side branches, or when asked to research a side concept further / repeat the search-identify-structure loop N times.
---

# Research Side Concepts (recursive deepening)

A literature survey often needs side concepts understood at the same depth as
the core ones. This skill **promotes** a side concept to a pseudonymous core
concept and runs the `search-paper` -> `identify-core-concepts` ->
`structure-papers-by-topic` loop on it, for **N** rounds the user requests.
It is the recursive engine of the family.

## Workflow

### 1. Decide what to recurse into
- Read `CONCEPTS_<TOPIC>.md` and offer the user the current **side concepts**.
- Ask the user which side concept(s) to research as new core concept(s), and
  **how many rounds N** to run (request the number explicitly — it drives scope).
- If they defer, choose the side concept(s) most upstream of the core questions
  (the ones the core concept model depends on) and a modest N (e.g. 1), and say
  what you chose.

### 2. Promote the side concept (round starts)
For each chosen side concept `S`:
- Create a working context: `S` is now the "topic" of a mini-survey.
- Record the parent relationship: `S` was a side concept of parent topic `T`
  (this parentage is part of the output provenance).

### 3. Run the search-identify-structure loop on `S`
- **Search** (`search-paper` discipline): gather the narrower research question
  for `S` (from the user if needed), build a query family, search multiple
  indices, handle paywalls by asking the user.
- **Identify core concepts** (`identify-core-concepts` discipline): find `S`'s
  own research questions/goals/motivations and its new core vs side concepts.
- **Structure papers by topic** (`structure-papers-by-topic` discipline):
  group the `S` papers and summarize them, tagging concepts.
This is **round 1** of `S`. Nested sub-surveys are annotated with their depth.

### 4. Handle round depth N
- Each round consumes one step of the budget `N`.
- If N > 1 for a promoted concept, its own **side concepts** become the next
  round's targets (same procedure, depth+1).
- Stop when rounds exceed N **or** a promoted concept has no meaningful side
  concepts to recurse into (record why you stopped early).

### 5. Merge results back
- Fold each promoted concept and its sub-survey back into the parent model:
  - the promoted concept is **annotated** in `CONCEPTS_<TOPIC>.md` as
    "researched as core" with a link to its sub-survey.
  - the sub-survey's papers and concepts are merged into the corpus documents
    (`PAPERS_<TOPIC>.md`, `TOPICS_<TOPIC>.md`), clearly marked with their source
    sub-survey and depth.
- Preserve provenance: every sub-survey keeps a pointer to its parent concept.

### 6. Persist recursion state
Update a `RESEARCH_LOG_<TOPIC>.md` (or a section in the corpus doc) recording:
the recursion tree (parent -> promoted side concept -> depth), `N` and how many
rounds actually ran, and any early stop with its reason.

## Principles

- **Recursion is explicit and bounded.** The user sets N; you record depth and
  the stop condition. No unbounded deepening.
- **Side concepts become core by promotion.** A promoted side concept is treated
  as a core concept of its sub-survey, then folded back annotated.
- **Provenance is preserved.** Every nested paper keeps a parentage pointer.

## Verification ("Done when")

- The user has been asked which side concept(s) to promote and for N (a count).
- Each promoted side concept has a completed search->identify->structure loop
  recorded at its depth.
- Results are folded back into the parent model **with provenance links** and a
  recursion log exists; N and the actual round count are visible.

## Pitfalls

- Don't recurse without asking for, or setting, an explicit N — that's how a
  survey explodes in scope.
- Don't drop the parent->child provenance when merging; the recursion tree must
  remain traceable.
- Don't relabel every side concept as core unconditionally; promotion is the
  *decision to research it*, not an automatic reclassification.
