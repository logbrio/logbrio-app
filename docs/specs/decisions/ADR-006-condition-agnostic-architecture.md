# ADR-006: Condition-agnostic architecture with condition schema layer

## Status: Accepted

## Date: May 2026

## Context

LogBrio launches with kidney disease and dialysis as the first supported condition, but the long-term thesis is broader: chronic disease patients across many conditions (cardiac, oncology, autoimmune, metabolic, neurological) need the same fundamental capabilities — vitals tracking, medication management, caregiver visibility, AI-assisted education, appointment context.

There are also general-tier users who want LogBrio without any condition-specific framing.

If we hard-code kidney logic into the schema, screens, agents, and validation, then adding the second condition becomes a fork-and-modify exercise — and the third condition becomes a rewrite. We have seen this pattern fail in healthcare products before.

## Decision

Build a **condition-agnostic core** with a **condition schema layer** that plugs in per-condition behavior:

- The core schema models concepts that exist for *every* user: profile, vitals (generic), medications, appointments, caregivers, documents, notifications.
- Each condition contributes a **condition schema** that declares its specific extensions: which vitals fields are relevant (e.g. pre/post-dialysis weight for kidney), which guidance modules apply, which agent prompts and tool sets are activated, which validation rules and reference ranges apply.
- A user has zero or more active conditions. The general tier is the case of zero active conditions.
- Screens and agents read the condition layer at render/run time and adapt behavior — they do not branch on `if (condition === 'kidney')`.

Condition schema definitions live in `/docs/specs/architecture/condition-layer/` (one file per condition) and are referenced by feature specs in `/docs/specs/features/`.

## Alternatives Considered

- **Build kidney-only first, refactor later.** The "we'll generalize when we need to" path. In practice the refactor never happens cleanly — kidney assumptions leak into table names, column constraints, agent prompts, and UI copy. The cost of extracting them later is consistently higher than the cost of designing for them now.
- **One schema per condition (parallel forks).** Each new condition is a parallel deployment with its own tables, agents, and screens. Maximum isolation, maximum duplication. Caregivers managing patients with multiple conditions get a fragmented experience. Operationally untenable past two conditions.
- **Fully generic EAV (entity-attribute-value).** Model everything as flexible attributes on a generic entity. Maximum flexibility, terrible ergonomics — every query becomes a join soup, every type guarantee disappears, and Postgres' real strengths (typed columns, indexes, constraints) are abandoned. Wrong tradeoff.
- **Plugin architecture with runtime-loaded condition modules.** Cleanest in theory. Premature for our team size and unnecessary when conditions can be declarative schemas registered at build time.

## Consequences

**Benefits**
- Adding a new condition is a schema and prompt task, not a refactor. Time-to-second-condition is the metric this decision optimizes.
- One codebase, one mobile app, one web app — all conditions and the general tier.
- Caregivers managing patients with multiple conditions get a coherent experience by default.
- Forces clean separation between "platform behavior" and "condition behavior" — a healthy architectural boundary that pays dividends elsewhere (e.g. when an AI agent needs to know what condition context to apply).

**Tradeoffs**
- Higher upfront design cost. Phase 0 spends time on the condition layer that a kidney-only build would skip.
- Risk of the abstraction being wrong. We mitigate by launching with one condition and only generalizing once a second condition forces a real test of the boundaries — until then, treat the condition layer as provisional and refine it when adding condition #2.
- Some kidney-specific features (e.g. dialysis-session-specific UI flows) will need to live somewhere. The condition layer must support condition-specific screens and agents, not just data fields.
- Validation, reference ranges, and clinical thresholds become condition-layer responsibilities — a missing or wrong entry has clinical implications. Treat condition schemas as production code, not configuration.

**Revisit when:** adding the second condition forces real strain on the condition layer's boundaries. That is the moment to refactor the abstraction with two real data points instead of one.
