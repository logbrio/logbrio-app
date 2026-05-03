# ADR-004: Langfuse over LangSmith for AI observability

## Status: Accepted

## Date: May 2026

## Context

Once agents are in production, "did the AI behave correctly?" becomes a daily question. We need:

- A trace for every agent run: prompts sent, responses returned, tools called, tokens used, cost incurred.
- The ability to look up "what did the model say to user X at 3:14pm yesterday?" when a user reports a bad answer.
- Prompt-level analytics — which prompt versions perform best, which produce drift.
- Eval support, so we can compare prompt or model changes against a held-out set before deploying.
- A path that does not lock our observability data inside one framework's vendor stack.

We chose Mastra (ADR-002), not LangChain. The observability choice must work for a non-LangChain agent framework.

## Decision

Use **Langfuse** for AI observability across `logbrio-ai-agents`. Start on the free **Hobby tier** at `cloud.langfuse.com`. Instrument every agent run with Langfuse's SDK so every Mastra execution emits a trace.

Per the operating model: check Langfuse after every agent deployment, when investigating a user-reported "weird AI response," and weekly for token cost trends.

## Alternatives Considered

- **LangSmith.** The natural pairing for LangChain. We are not on LangChain (ADR-002), and adopting LangSmith would mean either constraining our agent framework choice or building an awkward bridge. LangSmith is also paid-from-day-one and proprietary — there is no self-host escape.
- **Helicone.** Strong on cost and proxy-based tracing, weaker on multi-step agent execution graphs and prompt management. A good fit for "instrument every LLM call" but less compelling for "debug a failing agent run end to end."
- **Arize Phoenix.** Open source and capable, but the operational model (run your own collector, manage storage) is more than we want to take on in Phase 0.
- **Sentry traces alone.** Sentry already covers application errors, but it is not designed for prompt/response inspection or LLM cost analysis. Wrong tool.
- **Roll our own (log to Postgres, build a viewer).** Tempting and would always be cheaper than a SaaS tier, until it isn't. Building an LLM observability tool is not the product.

## Consequences

**Benefits**
- Framework-agnostic: works with Mastra, raw SDK calls, or anything that calls an LLM.
- Free Hobby tier is sufficient for Phase 0–1 traffic. Self-hostable later if cost or data residency requires it — we are not locked into the SaaS.
- Built-in eval and prompt-management features cover use cases we would otherwise hand-roll.
- Pairs cleanly with Mastra Studio: Studio for local development, Langfuse for production.

**Tradeoffs**
- Hobby tier has retention and seat limits. We will outgrow it; budget should plan for the paid tier by Phase 2.
- One more SDK to instrument and one more dashboard to remember to check. The operating model bakes this into the agent-deployment checklist so it does not get skipped.
- An outbound dependency on `cloud.langfuse.com` from the agent service. If Langfuse is down, traces are dropped — agent execution must not block on observability.

**Revisit when:** Hobby-tier limits bite, Mastra ships native observability that supersedes Langfuse, or compliance requires self-hosting.
