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

## Client communication & shared Drive (`drive/`)
- **Author voice (Andrés → Azu):** All client-facing documents, forms, and Drive notes (`drive/`) must be written in singular first person (*yo / te / me*) as Andrés speaking directly to Azu—never plural ("nosotros", "envíenme", "cámbienla") and never third-person ("avísale a Andrés").
- **Plain, warm Spanish — zero jargon:** Use clear, everyday Spanish. Never include technical terminology (Git, Vite, Cloudflare, OAuth, APIs, routing, repos, scripts, or backend/frontend concepts) or confusing raw paths when a plain label or link works.
- **No internal workflow disclosure:** Never reveal internal tooling, AI/agent assistance, sync mechanics, or how notes were captured (e.g., voice-note transcripts, recordings, WhatsApp scrapes, `.internal/` intake). When referencing prior context, use neutral phrasing such as *"comunicación interna"* or *"nuestra conversación anterior"*.
- **Keep shared Drive clean:** Never drop working blueprints, intermediate drafts, or internal-only instructions into `drive/`. Stage drafts in chat or `.internal/` first; only clean, Azu-facing deliverables belong in the shared folder.
- **Explicit approval gate for Drive publishing:** Never run `./drive/sync-drive.sh`, `rclone`, or push/publish new or modified files to the shared Google Drive without Andrés reviewing the exact content and giving explicit approval first.
