---
name: "manage-skills"
description: Top-level front-door over the skill-systems family: find, author, validate, install, curate, and route skills. Manages skills_search / skills_read (discover + load), skill-creator (author/repair/validate SKILL.md), clawhub (find/install skills/templates on ClawHub), skill-workshop (edit learned skills), the personal skill_library (personal-library skills), and the standing 'skills live in <workspace>/skills' directive. Use when asked to search for skills, create a skill, find the right skill, install one, review/validate skills, or organize skills into top-level managers over sub-skills.
---

# Manage Skills (top-level orchestrator)

Front-door for anything about skills themselves: discovering, authoring, validating,
installing, curating, and organizing them — including building top-level manager skills
that route to sub-skills. It selects the right mechanism for the task rather than
re-implementing any of them.

## The skill-systems it manages

| Mechanism | Kind | What it does | Use when |
|---|---|---|---|
| `skills_search` / `skills_read` | tool | discover eligible skills by task / load a full SKILL.md | "find a skill for X", load exact instructions before acting |
| `skill-creator` | app skill | author/repair/validate/restructure SKILL.md + bundled resources | creating or fixing a SKILL.md |
| `clawhub` | app skill | search/install/verify/publish skills, plugins, templates | getting an existing skill/plugin rather than writing one |
| `skill-workshop` | tool | edit this agent's *learned* skills (versioned, auto-load) | patching a learned skill after it proved wrong/incomplete |
| `skill_library` (personal) | tool | author skills in the requesting person's personal library | personal-library skills (async/versioned) |
| workspace `skills/` dir | files | the canonical home for this agent's reusable skills | per the standing directive, below |

## Standing directive (enforced)

**Skills live in `<workspace>/skills` (i.e. `~/.openclaw/workspace-programmer/skills/`),
never elsewhere.** When authoring a new reusable skill, store it at
`<workspace>/skills/<name>/SKILL.md`. Personal-library / workshop-skills entries are the
exception for learned or non-workspace skills; port a personal-library skill into
`<workspace>/skills` when it becomes a durable, project-independent procedure.

## Decision & routing procedure

1. **Classify the request:**
   - *Find the right skill* → `skills_search` (task/phrase query), then `skills_read`
     the best match fully before acting. Don't guess by name.
   - *Author a new skill* → `skill-creator` for structure/validation; write it into
     `<workspace>/skills/<name>/SKILL.md` (match the established format: YAML
     `name`+`description` frontmatter, `#` title, numbered/steps workflow, principles,
     verification / Done when, pitfalls).
   - *Create a top-level manager over sub-skills* → author a `manage-<family>` skill in
     `<workspace>/skills/` that (a) lists the sub-skills with their triggers, (b) routes
     by classifying intent, (c) chains multi-step workflows, (d) names each sub-skill's
     resolve step. See `manage-project-docs` / `render-and-verify` for the pattern.
   - *Get an existing skill/plugin* → `clawhub` (search, install, verify) before writing
     a custom one (Existing Solutions Preflight).
   - *Fix a learned skill that misled you* → `skill-workshop` (patch the named skill).
   - *Work in the personal library* → `skill_library` (list → read `skill_id` → update
     only on request; never publish unsolicited improvements).
2. **Before authoring any skill, verify what already covers it.** Use `skills_search`
   against the intended task and check the personal library `list` + workspace `skills/`
   listing; do not duplicate an existing skill (just extend/port it). Confirm a named
   skill is actually invocable for this agent (a personal-library skill may expose a
   hashed deployable name like `s_render_sv_...`) rather than assuming a readable name.
3. **Author or route**, applying the established in-workspace SKILL.md format and
   keeping each skill project-independent (no hard-coded project paths unless they are
   host toolchain anchors).
4. **Validate + verify.** For a new/edited skill: `skill-creator` validate (or an
   equivalent structural check) — frontmatter parses, `name`/`description` present,
   steps are concrete, and the claim of "Done when" is honestly testable. Confirm the
   file exists at `<workspace>/skills/<name>/SKILL.md`.
5. **Provide for review.** New skills are handed to the user for review (this is an
   explicit standing ask): summarize what each does, which sub-skills it manages, and
   any overlap you reconciled.

## Pitfalls / routing rules

- Deferred skill tools (`skills_search`, `skills_read`, `skill-workshop`) are called via
  `dispatch_action(id=..., args={...})` with non-empty args — not directly.
- Don't create a skill that already exists under another name; search first.
- Don't publish/alter a personal-library skill unless the user requested the change;
  describe unsolicited improvements, don't ship them.
- Keep manager skills thin: route and sequence, don't duplicate the sub-skill's body.
- Enforce the workspace-skills directive on every new reusable skill.
