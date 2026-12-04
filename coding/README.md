# coding/ — Clean-Code & Best-Practices Research (Java focus)

Research collected for the *code-quality skill family* goal. These notes are the
evidence base the skills under `<workspace>/skills/` were built from. They are meant
to be reviewed, extended, and re-read as the project develops.

## Files

| File | Contents |
|---|---|
| `README.md` | This index. |
| `clean-code-and-design.md` | Core research: clean-code principles, SOLID, code smells catalog, best-practice gaps, spec-deviation detection, complexity, searchability, documentation, fast vs deep tiers. |

## How this feeds the skills

Each skill in the family encodes a slice of this research as a concrete, re-runnable
procedure. Mapping:

| Skill | Research basis |
|---|---|
| `identify-spec-deviation` | Spec ↔ code cross-check procedure (clean-code-and-design.md §"Spec deviation"). |
| `identify-code-smell` | Code-smells catalog (§"Code smells"). |
| `identify-missing-best-practices` | Best-practice checklist (§"Best-practice gaps"). |
| `refactor-code` | Refactoring rules (§"Refactoring") across spec/code-smell/best-practice. |
| `update-documentation` | Doc patterns + searchability (§"Documentation & searchability"). |
| `review-extra-dimensions` (own ideas) | Test-coverage gaps, naming consistency, coupling/cohesion, dead code (§"Own-idea additions"). |
| `improve-code-quality` (master) | Fast vs deep tiers (§"Fast vs deep review"). |

## Status

Research phase complete; used to author the skill family. Revisit if any skill needs
a deeper evidence base.

## Related

- `<workspace>/skills/manage-skills/` — the top-level manager over the skill systems.
- `<workspace>/skills/manage-project-docs/` — the sibling manager over the
  documentation/audit family (whose skills this family's `identify-spec-deviation`
  and `refactor-code` complement).
