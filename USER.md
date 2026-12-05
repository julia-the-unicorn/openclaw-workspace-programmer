# USER.md - User Model

Store stable user preferences and profile facts as directives that can guide future sessions.

Use one directive per entry:

```md
<!-- observed: YYYY-MM-DD | status: active -->

- Prefer concise progress updates during implementation work.
```

- Begin each directive with an imperative such as `Always`, `Never`, or `Prefer`.
- Record the observation date and either `active` or `superseded` on the metadata line.
- When a preference changes, mark the old entry `superseded` and rewrite the active directive in place. Never append a contradictory active directive.
- Keep stable communication style, relationships, and active-project context here. Put durable non-profile facts and decisions in `MEMORY.md`.
- Save this file at the workspace root as `USER.md`. It loads every session with a separate 4,000-character budget.

## Directives

<!-- observed: 2026-12-01 | status: active -->

- Always create skills in `<workspace>/skills` (i.e. `~/.openclaw/workspace-programmer/skills`), never elsewhere.

<!-- observed: 2026-12-01 | status: active -->

- Prefer navigation-oriented architecture documentation: an index (`doc/README.md`) with a feature-to-file map, a general `architecture.md`, a `terminology.md`, and per-module detail files under `doc/modules/`.

<!-- observed: 2026-12-01 | status: active -->

- For recurring project documentation work, use the dedicated skills `create-project-architecture-docs`, `update-project-architecture-docs`, and `use-project-architecture-docs`.

<!-- observed: 2026-12-04 | status: active -->

- Never try to inspect PNG images for rendering/verification; use SVG output instead (the host has no rasterizer and PNGs cannot be visually confirmed, while SVGs can be verified by checksum/diff).

## Related

- [Agent workspace](/concepts/agent-workspace)
