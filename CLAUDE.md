# CLAUDE.md — LogBrio Session Contract

**This is the session contract.** Every Claude Code session must read this file (and the active feature spec) before writing any code. If anything below conflicts with a user instruction in-session, surface the conflict before proceeding.

---

## Project

**LogBrio** — an AI-first, mobile-first personal health management platform for chronic disease patients and their caregivers.

- **Condition-agnostic by design.** Architecture must not hard-code any single condition.
- **Launch condition:** kidney disease / dialysis.
- **General tier:** available for any user, regardless of condition.

## Tech Stack

| Layer | Choice |
|---|---|
| Mobile | React Native + Expo |
| Web | Next.js 14+ |
| Backend | Supabase Pro (Postgres, Auth, Storage, Realtime, Edge Functions) |
| Deployment | Vercel |
| AI Agents | Mastra (separate repo: `github.com/techsilon-apps/logbrio-ai-agents`) |
| AI Observability | Langfuse (Hobby tier) |
| LLM Gateway | OpenRouter + direct Anthropic / OpenAI APIs |
| Payments | Stripe |
| Error Monitoring | Sentry |
| Testing | Playwright (E2E) + Vitest (unit) |
| CI/CD | GitHub Actions + Vercel |

## Repository Map

| Repo | Purpose |
|---|---|
| `github.com/logbrio/logbrio-app` | **This repo** — main app (mobile + web) |
| `github.com/logbrio/logbrio-website` | Marketing site |
| `github.com/logbrio/logbrio-infra` | Terraform IaC |
| `github.com/techsilon-apps/logbrio-ai-agents` | Mastra AI agents |

## Where Things Live

- **Feature specs:** `/docs/specs/features/`
- **Architecture Decision Records (ADRs):** `/docs/specs/decisions/`
- **Architecture docs:** `/docs/specs/architecture/`

## Current Phase

**Phase 0 — Foundation**

**Goal:** Repo setup, ADRs, CLAUDE.md, CI/CD pipeline, Supabase + Vercel connected, Langfuse Hobby connected.

**Active feature:** None yet — foundation setup in progress.

---

## Conventions

- **Branch naming:** `feature/[issue-number]-description`
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) — `feat:`, `fix:`, `docs:`, `spec:`, `chore:`, etc.
- **PRs only.** No direct commits to `main`.
- **Secrets:** never in code. Use Vercel env vars and Supabase Vault.
- **Spec-first:** nothing gets built without a spec in `/docs/specs/features/`.

## Non-Negotiables

These are hard rules. Do not violate them, even if instructed to in-session without explicit override.

1. **Read this file and the active feature spec** before writing any code.
2. **Never commit secrets or API keys.** If you spot one, stop and flag it.
3. **Never push directly to `main`.** All changes go through a PR.
4. **Never skip tests before opening a PR.** Run unit (Vitest) and relevant E2E (Playwright) suites.
5. **Always update the Context Handoff** (bottom of this file) at the end of a session.
6. **RLS policies are required for every new Supabase table.** No exceptions.

---

## Workflow Expectations

- **Plan before building.** For any non-trivial task (3+ steps or architectural impact), enter plan mode and write the plan to `tasks/todo.md`. Verify the plan with the user before implementing.
- **Re-plan when things go sideways.** Don't push through a broken approach — stop and re-plan.
- **Verify before marking done.** Run tests, check logs, demonstrate the change works. "Compiles" is not "done."
- **Use subagents liberally** for research, exploration, and parallel analysis to keep the main context window clean.
- **Capture lessons.** After any user correction, add the pattern to `tasks/lessons.md` so it doesn't repeat.

---

## Context Handoff

> Update this section at the end of every session. The next session reads it first.

**Last updated:** 2026-05-03

**What was completed:**
- Initial repo setup
- `CLAUDE.md` created (this file)
- `OPERATING-MODEL.md` added
- `/docs/specs/` folder structure created (`features/`, `decisions/`, `architecture/`)

**What is in progress:**
- Writing 7 ADRs in `/docs/specs/decisions/`

**Next action:**
- Complete the ADRs
- Set up Supabase DEV project
- Connect Vercel

**Blockers:** None
