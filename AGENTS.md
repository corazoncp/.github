# AGENTS.md: corazoncp hub

Organization hub (`corazoncp/.github`, pull-mirrored to self-hosted Gitea `corazoncp/.profile`) and container workspace for **El Corazón como Portal**.

```yaml
# Planning Contract (owned by projects)
project_number: 1
```

## Rules for working in this workspace
- **Multi-repo boundary:** Root tracks organization-wide strategy, discovery (`docs/`), and [`ROADMAP.md`](./ROADMAP.md). Deliverables like `corazoncp-landing/` (and future `corazoncp-api/`) are independent nested Git repositories ignored by root—always verify `git rev-parse --show-toplevel` so code, `docs/specs/`, branches, and commits land in the target repo.
- **Source of truth:** Read [`ROADMAP.md`](./ROADMAP.md), GitHub milestones/issues, root `docs/`, and the target repo's `docs/specs/` before changing code. Never invent offerings, pricing, schedules, therapeutic claims, or contact details.
- **Evidence-gated vertical slices:** Build strictly what the active slice requires. Do not introduce backend services (`corazoncp-api`), databases, auth, booking calendars, or payment gateways ahead of an active milestone.
- **Same-slice doc sync:** Update affected specs, docs, and Mermaid diagrams in the same slice whenever behavior, scope, or invariants change.
- **Interaction language:** Always interact, reason, document, commit, and communicate in English by default, while preserving sovereign Spanish for client-facing copy, public branding, and verbatim quotes.
- **Organization-level project planning:** Root acts as the organization hub for shared documentation and roadmap, while execution spans multiple nested repositories (`corazoncp-landing`, future `corazoncp-api`, etc.). Kanban project boards coordinating issues and pull requests across these deliverables are rooted at the organization level via GitHub Projects v2 (`project_number: 1`, `https://github.com/orgs/corazoncp/projects/1`), never isolated within child repositories.
- **Public hosting & client privacy:** All `corazoncp` repositories are hosted publicly on GitHub (with pull mirrors on self-hosted Gitea). Never commit `.internal/` intake files, client PII, questionnaire submissions, or unapproved photos/copy; only Azu-approved public assets and contact channels may enter tracked files.
