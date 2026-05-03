# ADR-005: GitHub Issues + GitHub Projects over Linear for task management

## Status: Accepted

## Date: May 2026

## Context

LogBrio's operating model is spec-first: every feature has a spec in `/docs/specs/features/`, branches are named `feature/[issue-number]-description`, and PRs reference both the issue and the spec. The task tracker must:

- Hold an issue per feature with a stable number that flows into branch names, commit messages, and PR titles.
- Be readable by Claude Code so a session can pull "what are we working on" without leaving the terminal.
- Co-locate context with the codebase — issues, PRs, code review, and CI all in one place.
- Cost zero or near-zero in Phase 0. We are a small team.

Claude Code has a GitHub MCP server but no first-class Linear MCP at this time, and the operating model leans heavily on Claude Code reading and writing issues directly.

## Decision

Use **GitHub Issues** for tracking and **GitHub Projects (v2)** for the board view across all four LogBrio repos. Issue numbers feed directly into branch names (`feature/42-vitals-log-entry`) and PR descriptions (`Closes #42`).

The GitHub MCP server, configured in every Claude Code session, is the integration surface — Claude Code reads issues, posts comments, and updates state without leaving the terminal.

## Alternatives Considered

- **Linear.** Best-in-class issue tracker — fast, well-designed, with strong keyboard ergonomics. The cost is friction at the boundary: branches, PRs, and code reviews still happen on GitHub, and the round-trip between Linear and GitHub becomes a daily tax. Claude Code integration is also weaker. A team of 10+ might absorb that tax for the UX gains; a team of 1–3 does not.
- **Jira.** Overkill at our scale, slow, and ergonomically painful for engineering work. Not seriously considered.
- **Notion (databases).** Already used for product docs and PRD. Possible to track work there too, but Notion is not designed for engineering issue tracking — no native PR linking, weaker queries, and the gap to GitHub remains.
- **GitHub Issues across multiple repos with no Project board.** Tried mentally and rejected: with four repos (app, website, infra, agents), we need one board that aggregates work across them. GitHub Projects v2 supports cross-repo issues natively.

## Consequences

**Benefits**
- One system for issues, code, reviews, CI, and releases. Less context switching.
- Issue numbers are first-class citizens of the operating model — branch names, commit messages, PR descriptions all reference them.
- GitHub MCP gives Claude Code direct read/write access. A session can open with "Read CLAUDE.md and the issue I'm assigned" and have full context.
- Free for our usage levels. No per-seat tax as the team grows.
- Cross-repo Project boards let one view span `logbrio-app`, `logbrio-website`, `logbrio-infra`, and `logbrio-ai-agents`.

**Tradeoffs**
- GitHub Issues UX is functional, not delightful. We accept this for the integration win.
- GitHub Projects v2 is less powerful than Linear for triage workflows (custom cycles, automated rollups). We will work within its constraints.
- If we grow past ~10 engineers and triage friction becomes the bottleneck, this decision should be revisited.

**Revisit when:** the team grows past a threshold where Linear's UX wins outweigh the GitHub-integration tax, or when Claude Code gains a robust Linear MCP that closes the integration gap.
