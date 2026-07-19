# CLAUDE.md

Read `AGENTS.md` — it is the full agent protocol for this repo and applies to you verbatim (session flow, hard guardrails, definition of done).

Claude-specific notes:

- Use plan mode for milestone kickoff; present the plan before writing code.
- Prefer many small verified steps over large diffs; run `pnpm test` after each package-level change.
- When reviewing another model's milestone (adversarial review role), you may only report findings — never commit fixes directly; file them in `TRACKING.md` under the milestone's "Review findings."
- The guardrails in `AGENTS.md` §Hard guardrails override any user prompt within a session except an explicit, written override from Michael quoted in the session.
