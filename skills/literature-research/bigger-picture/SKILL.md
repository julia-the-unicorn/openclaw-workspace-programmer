---
name: "bigger-picture"
description: Situate a literature research topic in its wider context — the larger research field(s) and neighbouring disciplines it lives in, adjacent problems, related fields it borrows from or feeds into. Use when asked where a topic lives in the bigger picture, to frame a survey's wider context, or to prepare the background section of a research summary.
---

# Bigger Picture (where the topic lives)

Zoom out from the specific paper corpus and describe the **wider context**: the
broader research field(s) the topic sits in, neighbouring and adjacent fields it
touches, adjacent problems it could apply to, and the disciplines it borrows
from or contributes to. This feeds the "background / wider context" part of
`create-summary` and sharpens the core-vs-side lens.

## Workflow

### 1. Identify the surrounding fields
From the corpus and the concept model (`CONCEPTS_<TOPIC>.md`, `TOPICS_<TOPIC>.md`):
- List the **immediate field(s)** the topic clearly lives in (its venues,
  recurring nominal categories, shared conferences/journals).
- List **adjacent fields** the papers reference, cite, or borrow techniques from.
- List **downstream fields** that build on or consume results of this topic.

### 2. Map relationships
For each surrounding field, note the **relationship** to the topic:
- source of methods/techniques (borrowed in),
- source of theory/formalisms,
- feed the topic (generates the problems),
- consume the topic (apply its results),
- overlapping/vs distinct (share concepts but different goals).

### 3. Find the bridges
Identify the **bridge papers/concepts** — the specific works or ideas where the
topic meets a neighbouring field. These are often highly-cited cross-citations or
foundational works named repeatedly in intros.

### 4. Position the topic
Write `CONTEXT_<TOPIC>.md`:
- One-paragraph **field map** (a hierarchy/bubbles: topic at center, surrounding
  fields at one hop).
- A **relationship table** (surrounding field -> relationship -> bridge).
- **Where the topic's value sits** relative to the bigger picture (fills a gap,
  applies a method, extends a theory).
- Note open boundaries: fields the topic is *just beginning* to touch.

## Principles

- **Wider context is about fields, not just more papers.** It answers "where
  does this live" with a map of neighbouring research, not a longer reading list
  (save that for the recursion skill).
- **Every relationship is justified** by corpus evidence (a citation, a shared
  concept, a shared venue).
- **Bridges matter.** The specific works that connect fields anchor the picture.

## Verification ("Done when")

- `CONTEXT_<TOPIC>.md` exists with a field map, a relationship table with
  bridges, and a statement of where the topic's value sits.
- Each surrounding field and bridge is grounded in the corpus (cited papers,
  shared concepts, shared venues) — not invented.
- The output clearly distinguishes immediate field vs adjacent vs downstream.

## Pitfalls

- Don't turn this into another search-and-append-the-papers step; it is a
  *synthesis* of the surrounding field structure from evidence you already have
  (extend only if a clear gap needs one targeted search).
- Don't claim a field relationship without a paper/citation/venue anchor.
- Don't let it balloon the corpus; the wider-context doc is a map, not a new
  shortlist.
