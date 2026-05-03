# ADR-007: Multi-repo strategy — logbrio org for app/website/infra, techsilon-apps for AI agents

## Status: Accepted

## Date: May 2026

## Context

LogBrio's surface area splits naturally into four concerns with different cadences, audiences, and operational profiles:

- **The product app** (mobile + web) — daily development, tightly coupled, single shared package.
- **The marketing site** — copy and design changes, no auth or data, deployed independently.
- **Infrastructure** — Terraform, Supabase config, DR runbooks. Changes infrequently. Different review profile (every change needs a `terraform plan` in the PR).
- **AI agents** — distinct framework (Mastra), distinct debugging tool (Studio), distinct deploy target, distinct authoring discipline. Reusable across more than just LogBrio (other Techsilon products will consume the same agent service).

We must choose between a monorepo and multiple repos, and where each repo lives.

## Decision

**Four repos across two GitHub organizations:**

| Repo | Org | Purpose |
|---|---|---|
| `logbrio-app` | `github.com/logbrio` | Mobile + web product. Source of truth for `CLAUDE.md`, `OPERATING-MODEL.md`, all specs, and ADRs. |
| `logbrio-website` | `github.com/logbrio` | Marketing site at logbrio.com. |
| `logbrio-infra` | `github.com/logbrio` | Terraform IaC, Supabase CLI config, DR runbooks. |
| `logbrio-ai-agents` | `github.com/techsilon-apps` | Mastra AI agents. Deployed independently to Vercel; called over an authenticated API by `logbrio-app`. |

The boundary between `logbrio-app` and `logbrio-ai-agents` is an HTTP API contract documented in `logbrio-app/docs/specs/architecture/agent-api-contract.md`. Both sides are deployed independently and must keep the contract in sync.

## Alternatives Considered

- **Single monorepo (Turborepo or Nx) for everything.** Strongest code-sharing story and atomic cross-cutting changes. Rejected because the agent layer is meant to serve multiple Techsilon products, not just LogBrio — putting it inside the LogBrio repo would make that reuse awkward and would force every agent-only deploy to walk through a much larger CI pipeline.
- **Single monorepo for `logbrio-app` + `logbrio-website` + `logbrio-infra`, agents separate.** Reasonable. Rejected because the marketing site has zero overlap with the app (no shared components, no shared types, separate deploy target) and the infra repo has a fundamentally different review and approval discipline. Splitting them keeps each repo small and each PR scope clear.
- **All four repos under `logbrio` org.** Simpler ownership story, but loses the explicit signal that the agent service is a Techsilon-level asset. Putting it under `techsilon-apps` makes its multi-product nature visible by location.
- **Agents under `logbrio` with a shared NPM package for other Techsilon apps.** Possible, but inverts the natural ownership — the agents service becomes a LogBrio asset that other products consume. We want it the other way: a Techsilon platform that LogBrio consumes.

## Consequences

**Benefits**
- Each repo has one job and a small, focused review surface.
- Independent deploy cadences. A copy change on the marketing site does not touch the app's CI. A Terraform change does not touch agent deploys.
- The agent service is reusable by other Techsilon products without untangling it from a LogBrio monorepo.
- Per-repo `CLAUDE.md` files give each Claude Code session a focused context window — the app session does not need to know about Terraform, the infra session does not need to know about React Native.
- Permissions and access can be scoped per repo (e.g. infra restricted to a smaller set of approvers).

**Tradeoffs**
- Cross-cutting changes (e.g. an agent API change that requires both an agent-side update and an app-side client update) are now two PRs across two repos and must stay in sync. Mitigated by:
  - The API contract spec in `logbrio-app/docs/specs/architecture/agent-api-contract.md` being the source of truth.
  - The operating model's explicit call-out: "If you change an agent endpoint URL or response schema, update the API contract spec and notify logbrio-app."
- No atomic "this commit changes both sides at once" — versioning and backwards-compatibility on the agent API matter from day one.
- Four sets of CI configs, four `.env.example` files, four sets of dependencies to keep current. Real cost; we accept it.
- A new contributor must understand which repo holds what. Mitigated by the repository map in `CLAUDE.md` and `OPERATING-MODEL.md`.

**Revisit when:** the agent API contract becomes a friction point that costs more than monorepo refactors would, or when the second Techsilon product consuming the agent service forces stronger versioning discipline.
