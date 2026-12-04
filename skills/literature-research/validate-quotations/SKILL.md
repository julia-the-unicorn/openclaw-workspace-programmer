---
name: "validate-quotations"
description: Validate every quotation in a research summary — check that the cited paper exists and that the quoted/referenced part actually occurs in that paper. Use after creating a research summary, or when asked to verify quotes in a document are real and correctly attributed.
---

# Validate Quotations in a Summary

Verify the integrity of **every quotation** (and exact-reference) in a research
summary — the two classic failure modes are (a) the cited paper does not exist /
was never read, and (b) the quote is fabricated or shifted from what the paper
actually says. This is the final anti-fabrication gate on a research summary;
it must pass (or its failures be explicitly recorded) before the survey is
delivered.

## Workflow

### 1. Inventory the quotations
Scan `SUMMARY_<TOPIC>.md` and extract every quotation and exact reference:

- **Verbatim quote** — text in quotation marks, plus its citation (paper + part,
  e.g. abstract / §section / page).
- **Close reference** — any claim that points to a specific paper/section/page
  ("as X shows in §2", "see Y, p.3").

For each, record: the quoted/claimed text, the cited paper (citation key/title),
and the cited location.

### 1b. Audit the statement-level traceability ledger (mandatory)
Beyond the quotations, audit the **whole summary's factual-claim ledger** (from
`create-summary` step 3b):

- Walk every substantive factual claim in `SUMMARY_<TOPIC>.md` (solutions,
  reported results, "X demonstrates Y" statements).
- Check that each has a `[PAPER_KEY]` citation **or** is explicitly labeled as
  the author's synthesis (e.g. "In our assessment…").
- **Flag every orphan claim** — a factual statement with no key and no
  synthesis label. An orphan claim is a traceability failure: tag it or remove
  it. Record each as `ORPHAN` (and whether you tagged it or removed it).
- Also check that each keyed claim's **wording matches the paper's evidence
  type**: a claim must not overstate (e.g. report a case-study demonstration as
  a proven general theorem). Mismatches are flagged `OVERSTATED` and corrected
  to match the evidence.
- Report the ledger verdict: how many claims were traceable vs orphaned,
  and that no substantive statement is left untagged.

### 2. Confirm the paper exists (and was read)
For each citation, confirm the paper is a **real, existing** paper and that you
actually retrieved/read it (it must be in the corpus / you must have its text).
Flag anything that:
- does not exist (fabricated title/authors),
- was never retrieved (e.g. only known from a secondary source, or paywalled —
  this makes any quote from it unverifiable), or
- the citation key does not resolve in `<TOPIC>.bib` / `INDEX_<TOPIC>.md`.

### 3. Confirm the quoted part is really in the paper
For each verbatim quote, **locate the exact text** in the paper you actually
have:
- Search the paper's text (or the section/page cited) for the quoted words.
- **Exact match** — quote matches the paper's text verbatim (allowing only
  trivial case/punctuation noise): mark `OK`.
- **Paraphrase/drift** — the paper says something close but not identical: mark
  `INEXACT` — either correct the quote to be verbatim, or downgrade it to a
  clearly-marked paraphrase with a correct page/section.
- **Not found** — the quoted text does not appear in the paper: mark
  `FABRICATED/SHIFTED` — remove or replace it; never leave a false quote.
- **Cannot confirm** — you do not have the paper's full text (paywalled only
  abstract): mark `UNVERIFIED` and state why.

### 4. Confirm location accuracy
Even a real quote must be attributed to the right part (abstract vs §3 vs p.5).
If the quoted text appears but in a different section/page than cited, fix the
location reference.

### 5. Fix + record
- Correct `SUMMARY_<TOPIC>.md` in place for every `INEXACT`, wrong-location, and
  removed `FABRICATED/SHIFTED` quote.
- Append a `QUOTATION_VALIDATION_<TOPIC>.md` (or a summary footer) recording each
  quote's verdict (`OK` / `INEXACT` / `NOT FOUND` / `UNVERIFIED`), the corrected
  text/location, and the date.
- Leave no unhandled `FABRICATED` quote in the summary.

## Principles

- **Verbatim means verbatim.** Only text that matches the paper counts as a
  quotation; anything else is a paraphrase and must be labeled as such.
- **Verify existence first, content second.** Confirm the paper is real and that
  you have it before checking the quote inside it.
- **Every claim is traceable, not just quotes.** The ledger audit fails on any
  orphan factual claim (no paper key, no synthesis label), so the summary's
  correctness is fully checkable.
- **Claim strength matches evidence.** A claim's wording must not exceed the
  paper's evidence type (proof vs case study vs position).
- **Fix in place and record.** The summary is corrected and the per-item verdict
  is preserved as an audit trail.

## Verification ("Done when")

- Every quote/reference in `SUMMARY_<TOPIC>.md` has a verdict
  (`OK` / `INEXACT` / `NOT FOUND` / `UNVERIFIED`) recorded in
  `QUOTATION_VALIDATION_<TOPIC>.md`.
- All `INEXACT` quotes are corrected to verbatim or downgraded to labeled
  paraphrase; all false (`NOT FOUND`) quotes are removed.
- No quote is attributed to a paper you never actually retrieved, and location
  references (page/section) are accurate.
- **The traceability ledger passed**: no orphan factual claim remains (every
  claim has a `[PAPER_KEY]` or a synthesis label), and no claim overstates its
  paper's evidence type; `ORPHAN`/`OVERSTATED` cases were flagged and resolved.

## Pitfalls

- Don't verify a quote against a secondary source's summary and call it verified;
  you must match it to the paper's own text.
- Don't pass a near-match as verbatim; distinguish `INEXACT`.
- Don't skip the existence check — a plausible-sounding quote from a non-existent
  paper is the most dangerous fabrication.
- Don't leave `UNVERIFIED` quotes unmarked; make the limitation explicit.
- Don't overlook orphan claims just because they have no quotation marks — the
  ledger audit covers every factual statement, so a tagged-but-keyless claim is
  still a traceability failure.
