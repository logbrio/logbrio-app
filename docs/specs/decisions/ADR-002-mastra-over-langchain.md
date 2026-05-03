# ADR-002: Mastra over LangChain as the AI agent framework

## Status: Accepted

## Date: May 2026

## Context

LogBrio is AI-first. Multiple agents will run across the product surface — research, summarization, vitals trend analysis, condition-specific guidance, caregiver briefings — and each one needs:

- Tool calling (Supabase queries, external APIs, document retrieval).
- Structured outputs that the app can render reliably.
- Memory across multi-turn interactions.
- A way to swap LLMs (Claude, GPT-4o, OpenRouter free models) by tier without rewriting the agent.
- A debugging story that does not depend on grepping JSON logs.

The team is small. The agent layer must be inspectable end-to-end by one person at 11pm.

## Decision

Use **Mastra** as the AI agent framework. All agents live in the separate `logbrio-ai-agents` repo (see ADR-007), authored in TypeScript, and developed locally against **Mastra Studio** (`mastra dev` → `localhost:4111`).

Studio is the primary debugging tool — execution graphs, prompt inspection, tool-call replay, and per-run cost are visible without writing extra logging.

## Alternatives Considered

- **LangChain (TS).** The most mature ecosystem, but the abstraction surface is large and shifts often. Maintaining production code through LangChain's API churn has been a recurring complaint across the industry, and the framework's "everything is a chain" model is heavier than what we need. Tooling (LangSmith, LangGraph) is excellent but pulls us deeper into one vendor's stack.
- **LlamaIndex.** Strong on retrieval and indexing, weaker on multi-agent orchestration and tool calling. Our problem is more "agents that take actions" than "agents that read documents."
- **Bare SDKs (Anthropic / OpenAI directly).** Maximum control, no framework tax, but we would re-implement memory, tool routing, eval harness, and tracing ourselves. Acceptable for one agent; unmanageable across the half-dozen we expect by Phase 3.
- **Vercel AI SDK alone.** Great primitives for streaming and tool use in the app layer, but not a framework for authoring and operating standalone agents. We will still use it on the *client* side; Mastra owns the *agent* side.

## Consequences

**Benefits**
- TypeScript-native end to end — same language as `logbrio-app`. No Python service to operate.
- Studio gives a real debugging loop. Per the operating model: "Never debug agents by reading raw console logs — Studio gives you the full execution graph."
- Smaller, more opinionated surface than LangChain. Less to learn, less to break on upgrade.
- Plays cleanly with Langfuse for production observability (see ADR-004).

**Tradeoffs**
- Mastra is younger than LangChain. Smaller community, fewer Stack Overflow answers, fewer pre-built integrations. We accept this for the velocity and clarity it gives us today.
- We are betting on Mastra's roadmap. If the project stalls, we have a migration cost — though because agents are isolated to one repo behind an API contract, the blast radius is contained.
- Studio is a local dev tool, not a production console. Production observability is Langfuse's job (ADR-004); the two must be configured together.

**Revisit when:** Mastra fails to keep pace with model capabilities (e.g. new tool-calling formats, structured output APIs), or when we need agent capabilities that require dropping into a more flexible framework.
