---
name: "identify-spec-deviation"
description: "Identify places where a project's implementation deviates from its specification. Expects a path to a project directory and (optionally) a path to its spec. Cross-checks the spec's concrete claims against the running code's observable contract, records each deviation with the two exact values and file:line anchors, and appends CONFIDENT findings to <project>/DEVIATIONS.md (append-only, dated). Use when asked to check that code matches its spec, find spec drift, or verify a feature is implemented as specified. This skill only identifies/reports; it does not fix."
---

# Identify Specification Deviation from Code

Find where the implementation does not match what the specification says. Work from
the concrete files on disk, never assumptions. This is an audit-and-report skill: it
never edits implementation or spec — it only appends findings to a deviations report.

## Inputs

- `PROJECT`: a path to the project directory. Required. Resolve it and confirm it is
  a directory.
- `SPEC`: optional path to the specification file. If omitted, look for a likely spec
  in the project (e.g. `SPEC`, `spec`, `SPEC.md`, `docs/spec.md`, or a file the user
  names). If only prose that *claims* spec-ness but is really documentation, treat it
  as documentation, not a spec, and say so. If no spec exists, report that and stop —
  there is nothing to check deviation against.

## Ground truth

- **Spec** = authoritative for *what was requested* (normative claims: behaviour,
  option/field names, defaults, formats, return values, error cases, ordering).
- **Implementation (code + passing tests)** = authoritative for *what the system
  actually does* (public symbols, signatures, defaults, CLI flags, config keys, output
  formats, exceptions, handled cases).
- A claim must be **concrete** (exact name/value/format/behaviour) to be checkable.
  Vague prose is a goal, not a checkable clause — list it as such, do not mark it
  CONFIRMED.

## Procedure

1. **Locate the spec and read it.** Resolve `SPEC` (or find it in `PROJECT`). Extract
   every normative claim into a checklist: {behaviour, field/option name, default,
   format, return value, error case, ordering guarantee} with the file:line where each
   lives. If two spec lines conflict, note both.
   - *Done when:* you have a concrete, line-anchored spec-claim inventory, or you have
     stated clearly there is no spec to check against (and stopped).

2. **Extract the code's observable contract.** From `src/**`, `*.java`, settings/config
   files, and CLI entry points, extract what the code exposes: public symbols, method
   names/signatures, parameter defaults, CLI flags, config keys, output formats,
   defaults, and handled vs unhandled cases. Anchor each to a file:line.
   - *Done when:* you can name what the code actually does, independent of what the
     spec claims.

3. **Cross-check spec claims against the code.** For each spec claim, ask: does code
   behaviour match? Specifically look for:
   - **Spec says X, code does Y** — canonical deviation (record both exact values).
   - **Spec names a feature/option/field/case the code lacks** (missing behaviour).
   - **Default mismatch** — same option, different default in spec vs code.
   - **Naming mismatch** — the same concept has different names in spec vs code
     (separate from behaviour; a searchability hazard, still record it).
   - Only record **extra** code behaviour the spec omits when it could *conflict*
     with spec intent; otherwise it's an implementation detail (skip).
   - Mark each deviation **CONFIRMED** only when both the spec side and the code side
     are verified from concrete files. If either side cannot be verified yet, mark
     **UNVERIFIED** and say why.
   - *Done when:* every concrete spec claim has been checked and each deviation
     records the two exact values and where each lives.

4. **Write the report — append, never overwrite.**
   - If `PROJECT/DEVIATIONS.md` does not exist, create it; if it exists, read it and
     keep all prior content.
   - Append a new section headed `## YYYY-MM-DD — Specification deviations` plus a
     one-line scope note (SPEC used). Under it, group findings by spec area. Each
     finding is a bullet: `[spec ↔ code] <what disagrees, with the two exact values> —
     <spec file:line> vs <code file:line>` marked `CONFIRMED` or `UNVERIFIED`. End with
     a short summary of counts.
   - Append semantics: read the existing file, append the new section, write back.
     Preserve everything already there.
   - *Done when:* the existing file is unchanged except for the appended section.

5. **Verify.** Re-read `PROJECT/DEVIATIONS.md`. Confirm: (a) prior sections intact,
   (b) new section appended, (c) every finding has both sides, exact values, and
   file:line anchors, (d) no implementation or spec file was modified. Report the
   number of deviations and the report path. Do not claim a clean check unless
   both-sides verification produced zero findings.
   - *Done when:* verification passes and you can name the report and the count.

## Rules

- Only ever write `PROJECT/DEVIATIONS.md`. Never edit implementation or spec.
- Findings must be concrete (exact names/values/files). No style opinions.
- Mark CONFIRMED only on verified both sides; otherwise UNVERIFIED.
- If no spec exists, or `PROJECT` is invalid, or a required file can't be read, state
  the blocker and do not fabricate findings.
- This skill identifies deviation only. Fixing is the job of `refactor-code` (ask the
  user which side wins when the deviation's right answer is ambiguous).
