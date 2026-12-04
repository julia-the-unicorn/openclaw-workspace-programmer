---
name: "identify-core-concepts"
description: Identify the core concepts of a literature set — research questions, goals, and motivations — and structure them into core vs side concepts. Use after searching papers, when asked "what are the core concepts / research questions / goals", or when building the concept view of a literature survey.
---

# Identify Core Concepts (research questions, goals, motivations)

Extract the conceptual skeleton of a body of literature: what the field is
trying to do (research questions, goals, motivations) and which concepts are
**core** to that effort vs **side** (supporting / adjacent / borrowed). Produces
the concept model the rest of the family reuses (topic structure, index, `.bib`
keywords, summary).

## Workflow

### 1. Read the corpus for intent
For each paper in the shortlist (`PAPERS_<TOPIC>.md` or an equivalent input),
extract:
- **Research question(s)** — the explicit or clearly implied question it answers.
- **Goal(s)** — what it sets out to achieve.
- **Motivation(s)** — why the problem matters (gap, pain, opportunity).

Source these from the abstract, intro/motivation, and contributions/conclusion —
not from title alone. Quote or paraphrase with a paper reference so the claim is
traceable.

### 2. Normalise concepts
- Merge near-identical phrasings across papers into one concept name (keep a
  variants list).
- Name each concept concisely (a noun phrase), with a one-line definition.
- Record which papers use it (forward references into the concept model).

### 3. Classify core vs side
- **Core concept**: central to the field's research questions/goals — the topic
  cannot be understood without it; papers largely revolve around it.
- **Side concept**: relevant but supporting, neighbouring, or borrowed from
  another field; understanding it helps but is not required to grasp the core.

Use the user's research questions as the primary lens: a concept is core if it
answers or is inseparable from *their* questions. Note borderline cases and the
reason for the call.

### 4. Structure the concepts
Write `CONCEPTS_<TOPIC>.md`:

- **Core concepts** — each with: definition, why it's core, the papers that
  anchor it, and its relationship to other core concepts.
- **Side concepts** — each with: definition, which core concept(s) it supports,
  and the papers that raise it.
- A short **concept graph** section: core concepts and the edges (A depends on
  B, A uses B's techniques, A motivates B).

## Principles

- **Traceable.** Every concept cites the paper(s) it was read from.
- **User-centered core/side split.** "Core" is judged against the research
  questions/goals, not against the origin field's own priorities alone.
- **A concept is an abstraction, not a paper.** Normalise picks the concept,
  then records which papers instantiate it.

## Verification ("Done when")

- Every paper in the corpus had its research question/goal/motivation extracted
  (or the omission recorded).
- `CONCEPTS_<TOPIC>.md` exists with a **core** section and a **side** section,
  each concept named, defined, and linked to its anchor papers.
- Core/side classifications are justified against the user's research questions.

## Pitfalls

- Don't list papers as concepts; isolate the *concept* first, then its papers.
- Don't skip side concepts — they fuel the recursion step
  (`research-side-concepts`) and the wider-context step (`bigger-picture`).
- Don't judge core-ness by citation count alone; relevance to the research
  questions wins.
