# ADR-001: Supabase over Neon as the database platform

## Status: Accepted

## Date: May 2026

## Context

LogBrio needs a Postgres-backed platform that covers more than just storage. The product surface includes:

- Authenticated patient and caregiver accounts (email, OAuth, magic link).
- Per-row authorization for sensitive health data — a patient must never see another patient's vitals.
- File storage for lab PDFs, photos, and exported reports.
- Realtime subscriptions so caregivers see vitals updates the moment a patient logs them.
- Server-side functions for AI orchestration callbacks, Stripe webhooks, and scheduled jobs.

We are a small team in Phase 0 with no SRE capacity. The platform we choose will host PHI-adjacent data and must support row-level security as a first-class feature. We need to ship a working app, not assemble five vendors.

## Decision

Use **Supabase Pro** as the backend platform. Postgres, Auth, Storage, Realtime, and Edge Functions all live behind a single dashboard, a single billing relationship, and a single client SDK.

Row-Level Security (RLS) policies are mandatory for every new table — this is captured as a non-negotiable in `CLAUDE.md` and the PR template.

## Alternatives Considered

- **Neon.** Excellent serverless Postgres with branching, but it is *only* Postgres. We would still need to bolt on Auth (Clerk, Supertokens, Auth.js), Storage (S3/R2), Realtime (Ably, Pusher, custom WebSockets), and a function runtime. Five integration points to maintain instead of one. Branching is appealing but does not justify the integration tax at our stage.
- **Firebase.** Mature auth and realtime, but Firestore is NoSQL. Healthcare data is highly relational (patients ↔ conditions ↔ vitals ↔ medications ↔ caregivers) and we want SQL, joins, and a real schema we can reason about.
- **AWS (RDS + Cognito + S3 + AppSync).** Most flexible, most powerful, most operational overhead. Wrong tradeoff for a Phase 0 team without dedicated ops.
- **PlanetScale.** MySQL-based and (at the time of this decision) without a free Postgres path. Our schema modeling assumes Postgres features (JSONB, RLS, partial indexes).

## Consequences

**Benefits**
- One vendor for DB, auth, storage, realtime, and functions — small team can move fast.
- RLS is the security boundary. Auth and authorization live next to the data, not in a separate service that can drift.
- Generous local dev story via Supabase CLI (`supabase db diff`, `supabase db push`).
- First-class TypeScript types generated from the schema.

**Tradeoffs**
- Vendor lock-in. Migrating off Supabase later means rewriting auth, storage, and realtime — not just moving the database. We accept this in exchange for Phase 0 velocity.
- RLS discipline is non-negotiable. A missing policy is a data-leak bug. Every PR touching schema must verify policies; this is enforced in the PR template.
- Edge Function cold starts and execution limits will eventually push some workloads (long-running AI agent calls) out to a separate service — which is exactly why agents live in `logbrio-ai-agents` (see ADR-007).
- Supabase Realtime is good but not infinite. If we hit subscription limits we will need to evaluate dedicated realtime infrastructure.

**Revisit when:** we exceed Supabase Pro's connection or storage limits, or when compliance (HIPAA BAA, regional data residency) requires a setup Supabase cannot provide.
