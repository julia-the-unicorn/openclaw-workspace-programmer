---
name: "collect-open-research-questions"
description: Collect the open research questions and further possible steps from a literature corpus — explicit open problems, limitations that point forward, and implied next steps. Use when asked what is still open in a field, to build the "where to go next" of a survey, or to identify research opportunities from the papers.
---

# Collect Open Research Questions & Next Steps

Extract, from the papers themselves, the **open problems** and **further
possible steps** in the surveyed area. This is the "what's still unsolved and
what could be done next" view — grounded in what the authors said, not in your
own speculation presented as theirs.

## Workflow

### 1. Mine the corpus for forward pointers
For each paper, look for statements that point to future work. Typical sources:
- An explicit **"future work"** / **"open problems"** / **"limitations"**
  section or sentence.
- Framings like "remains an open question", "has not been addressed", "we leave
  X for future work".
- **Limitations** the authors state (scaling, generality, evaluation gaps) —
  these imply next steps even when not framed as future work.
- **Contrasts with prior work** that logically point to a gap.

For each finding, record: the paper, the verbatim or closely paraphrased claim,
and whether it is an *explicit* open question, a *limitation*, or an *implied*
gap.

### 2. Normalise into open questions
- Merge findings that express the same open problem into one **open research
  question** (ORQ).
- State each ORQ as a question ("How can X be extended to Y?" / "What is the
  theoretical bound on Z?").
- Tag each ORQ with its **evidence** (the papers/lines that raise it) and its
  type (explicit / limitation / implied).

### 3. Derive further possible steps
For each ORQ, and separately, list **further possible steps**:
- concrete experiments, extensions, or methods the papers themselves suggest;
- the natural next paper a researcher could write (combining the open questions
  with the state of the art from `DEVELOPMENT_<TOPIC>.md` / `bigger-picture`).

### 4. Rank by feasibility/impact (optional but useful)
Optionally order ORQs by how central they are to the core concepts and how
tractable the next step looks (clearly label this as your judgment, not the
papers').

### 5. Persist
Write `OPEN_QUESTIONS_<TOPIC>.md`:
- A numbered list of **open research questions**, each with type + evidence.
- A list of **further possible steps**, each tied to the ORQ or gap it addresses.
- A short "most promising next directions" note (clearly the survey author's
  synthesis).

## Principles

- **Attribution is everything.** An open question is only valid as far as the
  paper evidence behind it; separate the papers' claims from your synthesis.
- **Explicit > inferred.** Label each ORQ by type so the reader knows whether
  authors said it or you inferred it from limitations/gaps.
- **Questions then steps.** Open questions feed "where to go next"; further steps
  make them actionable.

## Verification ("Done when")

- `OPEN_QUESTIONS_<TOPIC>.md` exists with numbered ORQs (each with type and
  paper evidence) and further possible steps.
- Every ORQ traces to a paper/line in the corpus (no invented open problem).
- Explicit author "future work" statements were not collapsed/lost as implied.

## Pitfalls

- Don't present your own speculation as an author-claimed open question; use the
  type labels to keep this honest.
- Don't skip limitation-derived gaps — they are often the most concrete next
  steps.
- Don't dump every sentence from a "future work" section verbatim; normalise into
  a clean, deduplicated ORQ list.
