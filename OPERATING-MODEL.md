**LogBrio**

**Developer Operating Model**

*How we build. How we work. How we ship.*

Version 1.0  •  May 2026  •  Internal Document

Prepared by: Sujit

# 1. Purpose & Scope
This document defines how development work is conducted on the LogBrio platform. It covers the daily developer workflow, session discipline, tool setup, branching strategy, testing protocol, and troubleshooting process. It is the companion to the LogBrio PRD, which defines what to build. This document defines how to build it.

***This document is the source of truth for development process. Every developer—including Claude Code—follows these rules. When in doubt, consult this document before acting.***

## 1.1 Repositories in Scope
| **Repository** | **URL** | **Primary Purpose** |
|---|---|---|
| logbrio-app | github.com/logbrio/logbrio-app | Main application: React Native + Next.js. All specs, CLAUDE.md, and OPERATING-MODEL.md live here |
| logbrio-website | github.com/logbrio/logbrio-website | Marketing site (logbrio.com). Landing page, blog, pricing pages |
| logbrio-infra | github.com/logbrio/logbrio-infra | Terraform IaC, Supabase CLI config, DR runbooks, environment scripts |
| logbrio-ai-agents | github.com/techsilon-apps/logbrio-ai-agents | All Mastra AI agents. Deployed independently to Vercel. Called via API by logbrio-app |

# 2. Prerequisites – One-Time Setup
Complete these steps once before starting any development work. They do not repeat per session.

## 2.1 Accounts & Access
- GitHub account with access to github.com/logbrio org and github.com/techsilon-apps
- Vercel account connected to both GitHub orgs
- Supabase Pro account with DEV and PROD projects created
- Langfuse account (free Hobby tier) at cloud.langfuse.com
- Sentry account with logbrio-app and logbrio-ai-agents projects created
- Stripe account (test mode for development, live for production)
- Claude Code Max or Pro subscription active

## 2.2 Local Environment
- Node.js 20+ installed
- Git configured with SSH key added to GitHub
- VS Code or Cursor installed as primary IDE
- Claude Code installed: npm install -g @anthropic-ai/claude-code
- Expo CLI installed: npm install -g expo-cli (for React Native work)
- Mastra CLI installed: npm install -g @mastra/cli (for agent repo work)
- Terraform CLI installed (for infra repo work)
- Supabase CLI installed: npm install -g supabase

## 2.3 MCP Server Configuration
MCP servers extend Claude Code’s capabilities, allowing it to read GitHub issues, query Supabase, update Notion, and trace Langfuse data directly from the terminal session. Configure these once in your Claude Code MCP settings.

| **MCP Server** | **Purpose** | **When Used** |
|---|---|---|
| GitHub MCP | Read/write GitHub Issues, PRs, and repo content. Claude Code can read specs and update issues without leaving the terminal | Every session in any repo |
| Supabase MCP | Query database schema, run migrations, inspect RLS policies directly from Claude Code | App and infra repo sessions |
| Notion MCP | Read PRD and product docs. Claude Code can reference product decisions without leaving the terminal | When needing product context |
| Langfuse MCP | Query AI traces and token usage data. Debug agent behavior from Claude Code session | Agent repo sessions and debugging |
| Mastra MCP | Expose local Mastra agent documentation to Claude Code for accurate agent development | Agent repo sessions |

***MCP servers must be configured before your first Claude Code session. Without them, Claude Code cannot access GitHub Issues, Supabase schema, or Langfuse traces. Setup instructions are in /docs/setup/mcp-setup.md in logbrio-app.***

## 2.4 Environment Variables
Each repo has a .env.local file (never committed to git) and a .env.example file (committed, shows required keys without values). Required variables per repo:

### logbrio-app
`NEXT_PUBLIC_SUPABASE_URL=`

`NEXT_PUBLIC_SUPABASE_ANON_KEY=`

`SUPABASE_SERVICE_ROLE_KEY=`

`LANGFUSE_SECRET_KEY=`

`LANGFUSE_PUBLIC_KEY=`

`LANGFUSE_BASEURL=https://cloud.langfuse.com`

`STRIPE_SECRET_KEY=`

`NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=`

`SENTRY_DSN=`

`LOGBRIO_AGENTS_API_URL=          # URL of deployed Mastra agent service`

`LOGBRIO_AGENTS_API_KEY=          # Auth key for agent service`

### logbrio-ai-agents
`OPENROUTER_API_KEY=              # For free-tier LLM routing`

`ANTHROPIC_API_KEY=               # For Standard/Premium Claude models`

`OPENAI_API_KEY=                  # For GPT-4o models`

`LANGFUSE_SECRET_KEY=`

`LANGFUSE_PUBLIC_KEY=`

`LANGFUSE_BASEURL=https://cloud.langfuse.com`

`SENTRY_DSN=`

`MASTRA_API_KEY=                  # Inbound auth key for agent API`

# 3. CLAUDE.md – The Session Contract
CLAUDE.md is the most important file in each repository. It is the meta-specification that every Claude Code session reads before doing any work. Think of it as a briefing document for a new team member who arrives fresh every session with no memory of the last one.

***Every Claude Code session starts with: read CLAUDE.md. This is non-negotiable. If CLAUDE.md is out of date, the session will drift.***

## 3.1 Required Sections in CLAUDE.md
| **Section** | **Contents** | **Update Frequency** |
|---|---|---|
| Project Overview | One paragraph: what LogBrio is, who it’s for, what problem it solves | Rarely (only if vision changes) |
| Architecture Summary | Tech stack, repo structure, how services connect, which MCP servers are active | When architecture decisions change |
| Current Phase | Which roadmap phase is active, what the phase goal is | Each phase transition |
| Active Feature | Which feature is currently being built. Link to spec file in /docs/specs/features/ | Every feature start |
| In Progress | What was started but not finished in the last session. Specific file names and line numbers if relevant | End of every session |
| Conventions | Branch naming, commit format, file naming, code style, import order | Rarely |
| Non-Negotiables | Things Claude Code must never do: skip tests, commit secrets, merge without PR, bypass RLS | Rarely |
| Context Handoff | Last session summary: what was done, what was left, what the next action is. Timestamp included | End of every session |

## 3.2 Context Handoff Template
At the end of every session, update the Context Handoff section in CLAUDE.md with the following structure:

`## Context Handoff`

`Last updated: [DATE TIME]`

`### What was completed this session`

`- [specific thing done, with file paths]`

`- [specific thing done]`

`### What is in progress (not committed)`

`- [file: what state it is in]`

`### Next action to take`

`- [exact first thing to do in the next session]`

`### Blockers or decisions needed`

`- [anything that needs a human decision before proceeding]`

# 4. Session Lifecycle
Every development session follows the same open and close discipline. This is the primary mechanism that prevents context loss and process drift.

## 4.1 Session Start Checklist
***Pull latest from main: git pull origin main***

***Check current branch: git branch — are you where you expect to be?***

***Check GitHub Issues board for any new comments or blockers on your active issue***

***Open Claude Code in the terminal: claude***

***First prompt to Claude Code: “Read CLAUDE.md and tell me what we’re working on today”***

***Confirm Claude Code has read the active spec file before writing any code***

***If starting a new feature: create the feature branch first (see Section 5)***

***Never start writing code before Claude Code has confirmed it has read CLAUDE.md and the active spec. A session started without this context will produce inconsistent work.***

## 4.2 During the Session
- Work in one feature at a time. Do not context-switch between features mid-session
- Commit frequently: every logical unit of work gets its own commit (not just end-of-day)
- Run tests before each commit: npm run test (Vitest) and npx playwright test for any UI changes
- If you discover an edge case not covered in the spec—stop. Update the spec first, then continue
- If Claude Code suggests something that contradicts the spec or CLAUDE.md—stop and resolve the conflict before proceeding
- Use Mastra Studio (mastra dev) in the agents repo when debugging agent behavior—never debug agents by reading raw logs alone

## 4.3 Session Close Checklist
***All work in progress is committed to the feature branch (even if incomplete)***

***Push the feature branch to origin: git push origin feature/your-branch-name***

***Update the Context Handoff section in CLAUDE.md (see Section 3.2 template)***

***Commit the CLAUDE.md update: git commit -m 'docs: update context handoff [date]'***

***Push the CLAUDE.md update to the same branch***

***If the feature is complete: open a PR (see Section 5.3)***

***Update the GitHub Issue with a comment summarizing what was done this session***

***If ending work for the day: check Sentry for any new errors in DEV environment***

***If agents were deployed: check Langfuse for any unexpected trace patterns***

# 5. Branch Strategy & PR Rules
## 5.1 Branch Naming
| **Type** | **Pattern** | **Example** |
|---|---|---|
| Feature | feature/[issue-number]-short-description | feature/42-vitals-log-entry |
| Bug fix | fix/[issue-number]-short-description | fix/67-dashboard-crash-ios |
| Spec / docs | spec/[issue-number]-feature-name | spec/38-condition-layer-schema |
| Infrastructure | infra/short-description | infra/supabase-rls-policies |
| Agent feature | agent/short-description | agent/research-agent-v1 |
| Hotfix (prod) | hotfix/short-description | hotfix/login-redirect-loop |

## 5.2 Conventional Commits
All commits must follow the Conventional Commits format. This enables automated changelogs and keeps history readable.

`feat:     New feature or capability`

`fix:      Bug fix`

`docs:     Documentation or spec change only`

`spec:     New or updated feature spec (no code change)`

`refactor: Code restructure with no behavior change`

`test:     Adding or updating tests`

`chore:    Dependency updates, config changes, tooling`

`infra:    Terraform or infrastructure changes`

`agent:    Mastra agent changes (use in logbrio-ai-agents repo)`

Examples:

`feat(vitals): add pre/post dialysis weight fields to vitals log`

`fix(dashboard): resolve null pointer on empty vitals array`

`spec(condition-layer): add cancer oncology schema definition`

`docs: update context handoff 2026-05-15`

## 5.3 Pull Request Rules
Every change to main goes through a PR. No direct commits to main. Ever.

- PR title must follow conventional commit format
- PR description must reference the GitHub Issue number: Closes #42
- PR description must link to the spec file if it implements a feature: Spec: docs/specs/features/vitals-log.md
- PR checklist (add to PR template in .github/pull_request_template.md):
  - Spec file created or updated in /docs/specs/features/?
  - CLAUDE.md context handoff updated?
  - Vitest unit tests pass: npm run test?
  - Playwright E2E tests pass for affected flows?
  - No secrets or API keys in code?
  - Supabase RLS policies verified for any new tables?
- PR must be reviewed before merging (even if solo—use it as a self-review checkpoint)
- Vercel preview deploy must be healthy before merging

# 6. Spec-First Feature Workflow
Every feature follows this exact sequence. No shortcuts.

## 6.1 The Complete Feature Flow
- Create a GitHub Issue describing the feature. Link to the relevant PRD section.
- Create a feature branch: spec/[issue-number]-feature-name
- Write the spec file in /docs/specs/features/[feature-name].md using the spec template
- Open a spec-only PR. No code. Title: spec(feature-name): add feature specification
- Review the spec: are acceptance criteria testable? Is the data model complete? Are edge cases covered?
- Merge the spec PR. The spec is now the source of truth.
- Create the implementation branch: feature/[issue-number]-feature-name
- Start Claude Code. Point it to the spec: “Read the spec at docs/specs/features/[feature-name].md and implement it”
- Build, test against acceptance criteria, commit frequently
- Update the spec if edge cases were discovered during implementation
- Open implementation PR referencing the spec and the GitHub Issue
- Verify Vercel preview deploy. Run full Playwright suite.
- Merge to main. Feature ships on next production deploy.

## 6.2 Feature Spec Template
Save this template as /docs/specs/features/[feature-name].md for every new feature:

`# [Feature Name]`

`## Overview`

`[One paragraph: what this feature does and why it exists]`

`## User Story`

`As a [patient / caregiver / general user],`

`I want to [action],`

`So that [outcome].`

`## Acceptance Criteria`

`1. [Testable condition – the feature is done when all pass]`

`2. [Testable condition]`

`3. [Testable condition]`

`## Data Model`

`[Tables, fields, types, relationships affected]`

`## API Contract`

`[Endpoints, request/response shapes, auth requirements]`

`## UI Behavior`

`[Screen states, interactions, validation, error states, loading states]`

`## Condition Layer`

`[How this feature behaves differently per health condition, if applicable]`

`## Edge Cases`

`[Known boundary conditions and how they are handled]`

`## Out of Scope`

`[Explicitly what this spec does NOT cover]`

`## Test Scenarios (Playwright)`

`[Key E2E scenarios derived from acceptance criteria]`

`## Status`

`[ ] Spec drafted  [ ] Spec reviewed  [ ] Implementation started  [ ] Implementation complete  [ ] Shipped`

# 7. Repo-Specific Workflow Rules
## 7.1 logbrio-app (Main Application)
This is the primary development repo. Most day-to-day work happens here.

- All specs, ADRs, CLAUDE.md, and OPERATING-MODEL.md live in this repo
- Supabase migrations are managed here via the Supabase CLI: supabase db diff and supabase db push
- Never run supabase db push to PROD directly—migrations go through CI/CD pipeline only
- RLS policies must be created for every new Supabase table before any data can be written
- Environment: use npm run dev for Next.js web, npx expo start for React Native mobile
- Shared business logic lives in /packages/core—never duplicate logic between web and mobile

## 7.2 logbrio-ai-agents (Mastra Agents)
This repo has a distinct workflow because agents are developed and debugged differently from application code.

- Always run Mastra Studio during agent development: mastra dev
- Studio opens at localhost:4111—use it to replay agent runs, inspect tool calls, and debug prompts
- Never debug agents by reading raw console logs—Studio gives you the full execution graph
- Agent API endpoints are authenticated with MASTRA_API_KEY—never expose this to the frontend
- Every agent change must be tested with at least 3 representative inputs before deployment
- Check Langfuse after every agent deployment to confirm traces look clean
- Agents are versioned independently—a breaking change to an agent API requires updating logbrio-app’s API client too
- The API contract between logbrio-app and logbrio-ai-agents is defined in /docs/specs/architecture/agent-api-contract.md in logbrio-app

***If you change an agent endpoint URL or response schema, update the API contract spec and notify logbrio-app. These are separate repos with separate deployments—they must stay in sync.***

## 7.3 logbrio-website (Marketing Site)
- Lighter workflow—no Supabase, no agents, no complex state
- Content changes (copy, pricing, blog) do not require a spec—just a PR
- Design changes that affect brand consistency must be reviewed against the Figma design system
- Deploy previews are automatic via Vercel—always check the preview before merging

## 7.4 logbrio-infra (Infrastructure)
- All Terraform changes require a terraform plan output in the PR description
- Never run terraform apply directly against PROD—use the CI/CD pipeline
- Supabase CLI config changes are co-located here with Terraform
- DR runbooks are maintained in /runbooks/—update them when infrastructure changes

# 8. Mastra Studio Workflow
Mastra Studio is the local developer playground for building and debugging AI agents. It is not a production tool—it runs locally in the logbrio-ai-agents repo during development.

## 8.1 Starting Studio
`cd logbrio-ai-agents`

`mastra dev`

`# Studio opens at http://localhost:4111`

## 8.2 What Studio Shows You
- All registered agents and their configurations
- Full execution graph for every agent run: each step, tool call, LLM call, and output
- Token usage and cost per run
- Ability to replay any previous run with modified inputs
- Prompt inspection: see exactly what was sent to the LLM and what came back
- Memory inspection: what the agent remembers across sessions

## 8.3 Agent Development Loop
- Write or modify the agent in /agents/[agent-name]/index.ts
- Start Studio: mastra dev
- Test the agent with a real input in the Studio playground
- Inspect the execution graph—did the agent take the right path? Did it use the right tools?
- If a tool call is wrong: fix the tool definition, not just the prompt
- If the LLM response is wrong: refine the prompt in Studio, then copy the improved prompt back to code
- Run 3+ representative test inputs before committing
- Check Langfuse after deployment to confirm production traces match Studio behavior

## 8.4 Langfuse in Production
Langfuse runs passively in production and staging. You check it, you don’t configure it per session. Here’s when to check it:

- After every agent deployment: confirm traces are appearing and execution paths look correct
- When a user reports “the AI gave a weird response”: find the trace in Langfuse, inspect the exact LLM input/output
- Weekly: check the token usage dashboard to confirm costs are within expected range per tier
- When optimizing prompts: compare before/after traces to confirm improvement

# 9. Testing Protocol
***Tests are not optional. A PR without passing tests does not merge. No exceptions.***

## 9.1 Test Types and When to Run
| **Test Type** | **Tool** | **When to Run** | **What It Covers** |
|---|---|---|---|
| Unit tests | Vitest | Before every commit | Pure functions, business logic, data transformations, utility functions |
| Component tests | Vitest + Testing Library | Before every commit | React component rendering and interaction in isolation |
| E2E tests | Playwright | Before opening a PR | Full user flows against Vercel preview deploy |
| Agent tests | Mastra evals + Vitest | Before every agent PR | Agent tool calling, response quality, safety guardrails |
| CI pipeline | GitHub Actions | Automatic on every PR | Runs all of the above; PR cannot merge if CI fails |

## 9.2 Generating Test Scenarios
Test scenarios for Playwright E2E tests are derived directly from the spec acceptance criteria. For every acceptance criterion in a spec file, there must be a corresponding Playwright test. Claude Code can generate the initial Playwright tests from the spec—use this prompt:

`"Read the spec at docs/specs/features/[feature-name].md and generate`

` Playwright test scenarios for each acceptance criterion. Place them`

` in /e2e/[feature-name].spec.ts"`

Review the generated tests before committing—AI-generated tests need human verification that they test the right thing.

## 9.3 Running Tests
`# Unit and component tests`

`npm run test`

`# E2E tests against preview deploy`

`PLAYWRIGHT_BASE_URL=[vercel-preview-url] npx playwright test`

`# E2E tests against local dev server`

`npx playwright test --base-url=http://localhost:3000`

`# Agent evals (in logbrio-ai-agents repo)`

`npm run eval`

# 10. Troubleshooting Protocol
When something breaks in DEV or PROD, follow this protocol in order. Do not skip steps.

## 10.1 Application Errors (Frontend / API)
- Go to Sentry. Find the error event by time or by what the user described.
- Copy the Sentry Event ID. Add it to the GitHub Issue you create for this bug.
- Read the full stack trace in Sentry—it will include the exact file, line, and context.
- Check the Vercel deployment logs for the same timeframe: Vercel dashboard → Deployments → Functions.
- Create a GitHub Issue with: Sentry Event ID, reproduction steps, expected vs actual behavior.
- Create a fix/ branch and fix against the spec. If no spec exists for this behavior, write one first.
- Write a Playwright test that would have caught this bug. Add it to the test suite.
- PR the fix. Reference the GitHub Issue. CI must pass before merging.

## 10.2 Agent / AI Errors
- Ask the user for the approximate time of the bad AI response.
- Go to Langfuse. Filter traces by time window. Find the relevant trace.
- Open the trace and inspect: what was the exact prompt sent? What did the LLM return? Which tools were called?
- Identify whether the problem is: a bad prompt, a tool calling error, a wrong LLM response, or a safety guardrail issue.
- Reproduce the issue in Mastra Studio using the same input.
- Fix the prompt or tool in Studio first, then copy the fix to code.
- Run agent evals to confirm the fix doesn’t break other scenarios.
- Deploy and check Langfuse to confirm the fix works in production.

## 10.3 Infrastructure / Database Errors
- Check Vercel deployment status first—is the app even deployed correctly?
- Check Supabase dashboard for database health, connection pool usage, and slow queries.
- Check Supabase logs for RLS policy violations—these surface as 403 errors with no clear frontend message.
- If a migration is causing issues: never roll back manually. Create a forward-fix migration instead.
- For data integrity issues: use Supabase point-in-time recovery. Follow the DR runbook in logbrio-infra/runbooks/.

# 11. Deployment Model
All deployments are automated. No manual deploys ever. If you find yourself thinking “I’ll just push this directly—it’s a small change”—stop. Use the PR process.

## 11.1 Deployment Flow
| **Trigger** | **Target** | **What Happens** |
|---|---|---|
| Push to feature/* branch | Vercel Preview | Automatic preview deploy. URL posted as PR comment. Use for testing and review. |
| Merge PR to main | Vercel Production | Automatic production deploy. GitHub Actions runs tests first. Deploy only if all pass. |
| Push to agent feature branch | Vercel Preview (agents) | Automatic preview deploy of agent service. Test agent API against preview URL. |
| Merge agent PR to main | Vercel Production (agents) | Automatic production deploy of agent service. Update logbrio-app LOGBRIO_AGENTS_API_URL if URL changes. |
| Supabase migration push | Supabase DEV or PROD | Via CI/CD only. Never run supabase db push to PROD manually. |

## 11.2 Environment Promotion
- DEV environment: Supabase DEV project + Vercel preview deploys
- PROD environment: Supabase PROD project + Vercel production deploy (main branch)
- No staging environment in Phase 0-2. Preview deploys serve this purpose.
- Add a dedicated staging environment in Phase 3 when the AI layer goes live

# 12. Quick Reference
## 12.1 Daily Commands
| **Action** | **Command** |
|---|---|
| Start Claude Code | claude |
| Start Next.js dev server | npm run dev |
| Start Expo (React Native) | npx expo start |
| Start Mastra Studio | mastra dev |
| Run unit tests | npm run test |
| Run E2E tests | npx playwright test |
| Create Supabase migration | supabase db diff -f migration_name |
| Push migration to DEV | supabase db push --db-url [DEV_URL] |
| Check Langfuse traces | cloud.langfuse.com (browser) |
| Check Sentry errors | sentry.io (browser) |
| Check Vercel deployments | vercel.com/logbrio (browser) |

## 12.2 Key File Locations
| **File / Folder** | **Repo** | **Purpose** |
|---|---|---|
| CLAUDE.md | logbrio-app | Session contract. Read at start of every Claude Code session. |
| OPERATING-MODEL.md | logbrio-app | This document. The development process rules. |
| /docs/specs/features/ | logbrio-app | One .md spec file per feature. Source of truth for what to build. |
| /docs/specs/decisions/ | logbrio-app | Architecture Decision Records (ADRs). Why decisions were made. |
| /docs/specs/architecture/ | logbrio-app | System overview, data models, API contracts. |
| .github/pull_request_template.md | all repos | PR checklist. Enforces spec, test, and review requirements. |
| /e2e/ | logbrio-app | Playwright E2E test files. One file per feature. |
| /runbooks/ | logbrio-infra | Disaster recovery and operational runbooks. |

# 13. Document Control
| **Version** | **Date** | **Author** | **Changes** |
|---|---|---|---|
| 1.0 | May 2026 | Sujit | Initial Developer Operating Model for LogBrio |

***This document is version-controlled in logbrio-app/OPERATING-MODEL.md. All changes go through a PR. The PR description must explain why the process is changing, not just what changed.***

*LogBrio • Developer Operating Model • Internal • May 2026*

***“Con Brio – With Energy and Spirit”***
