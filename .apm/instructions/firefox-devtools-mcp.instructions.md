---
description: firefox-devtools-mcp project conventions
applyTo: "**"
---
# firefox-devtools-mcp Tribal Knowledge

## Hierarchy (Rule 0)
- This file overrides global mandates for this project.

## Build & Test
- Build: `npm run build` (if defined)
- Test: `npm test` (if defined)
- Container: `docker-compose up`

## Self-Healing
- Record local conventions here.
- ### Candidates for Global
  - (Empty)

## Core Workflow
- **ExecPlan:** Research -> Strategy -> Execution using `PLANS.md`.
- **Context Hygiene:** Read local `AGENTS.md` first.
- **Validation:** Empirical reproduction tests required for all fixes.
- **Maintenance:** Update `PLANS.md` and `CONTEXT.md` at end-of-session.
- **Patch-Based Updates:** Patch large files rather than rewriting entirely.

## Git Workflow
- **Safety:** Never commit `.gemini/` or `.agents/`. Confirm before committing to `main`.
- **Standard:** Signed commits (`-S`), Semantic messages (`feat:`, `fix:`).

## Node.js MCP Server Conventions
- **Build:** `npm run build` (if defined) — check `scripts/` for build tooling
- **Test:** `npm test` (if defined)
- **Lint:** `npx eslint .` (if configured)
- **Docker:** `docker-compose up` for local development
- **Isolation:** `npm install --cache "$srcdir/npm-cache"` for reproducible builds
- **Privileged Access:** This MCP server may require browser access — gate privileged features with explicit opt-in and document security implications.
