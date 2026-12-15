# Walkthrough: Hard Stop, Challenge & State Cut in Action

This annotated transcript shows how `/grill-loop` differs from linear planning on a realistic engineering task.

**Initial user prompt:**
> `/grill-loop` We want to migrate our Node API from Express to Fastify to cut p95 latency from ~420 ms down to <80 ms.
> Rough stages: (1) benchmark current endpoints, (2) rewrite core routes in Fastify, (3) shadow-test and roll out.

---

### Turn 1 — Observe Silently → Entry Frame Audit

*(Agent reads `src/server.ts`, `src/middleware/auth.ts`, and `package.json` without asking unnecessary questions.)*

**Agent:**
> Before we touch Stage 1, here is the most fragile assumption in your frame:
>
> You are treating **framework overhead (Express → Fastify)** as the primary cause of the 420 ms p95 latency. Looking at `src/middleware/auth.ts`, every authenticated request runs an uncached SQL join across `sessions` and `org_memberships` before hitting any route handler. Express routing overhead at your scale is typically 1–5 ms, not 300+ ms.
>
> **Question (1 of 1 for Stage 1):** Should Stage 1 break down latency by layer (Express routing vs. auth middleware vs. DB query vs. serialization) on the top 5 endpoints, rather than benchmarking Express vs. Fastify head-to-head?
> - **(Recommended)** Layer breakdown on existing Express endpoints first
> - Benchmark Express vs. Fastify directly on a cloned route

**User:**
> Go with the layer breakdown.

---

### Turn 2 — Gate 1: Pre-Act Scope Lock

**Agent:**
> **Gate 1 — Scope Lock (Stage 1 only):**
> - **In scope**: Add temporary timing instrumentation (or run a read-only profiling script) against the top 5 endpoints on local/staging data and report p50/p95 split across routing, auth middleware, DB, and serialization.
> - **Explicitly excluded**: No Fastify dependency installation, no route rewrites, no schema migrations, no Stage 2–3 planning yet.
>
> Confirm to run Stage 1?

**User:**
> Confirmed.

---

### Turn 3 — Stage-Only Act → Gate 2: Hard Stop + Stage-Boundary Frame Audit

*(Agent executes ONLY Stage 1, collects the numbers, and stops immediately.)*

**Agent:**
> **Stage 1 Output (Top 5 endpoints, 500 reqs @ 20 concurrency):**
> - Overall p95: **418 ms**
> - Express routing + JSON serialization: **1.8 ms** (0.4%)
> - `authMiddleware` DB query (`sessions JOIN org_memberships`): **381 ms** (91.1%) — sequential scan on `org_memberships(user_id)`
> - Downstream handler + business query: **35.2 ms** (8.4%)
>
> **Gate 2 — Hard Stop & Frame Audit:**
> **Challenge**: Migrating from Express to Fastify can recover at most ~1 ms out of 418 ms. Rewriting routes (Stages 2–3) will miss the `<80 ms` goal completely.
>
> **Proposed Pivot:** Drop the Fastify migration entirely. Reframe the goal to **cut p95 below 80 ms by fixing the auth query bottleneck**, starting with a minimal new Stage 1: add a composite index on `org_memberships(user_id, org_id)` and re-run the same benchmark harness.
>
> Do you accept this Pivot?
> - **(Recommended)** Accept Pivot and drop Fastify migration
> - Keep Fastify migration for other reasons (e.g., schema validation / TypeScript DX) and run index fix first

**User:**
> Accept Pivot. Drop Fastify—we only cared about latency.

---

### Turn 4 — State Cut → New Stage 1

**Agent:**
> **State Cut**
> - **Invalidated**: Express routing overhead as the latency bottleneck; Stages 2–3 (Fastify rewrite & rollout).
> - **New Goal & Stages**: Cut API p95 latency from ~418 ms to `<80 ms`. Stage 1: add composite index on `org_memberships(user_id, org_id)` and re-verify p95 under the same benchmark.
> - **Kept**: Stage 1 profiling harness and 418 ms baseline.
>
> *(Proceeds to Grill & Gate 1 Lock for the new Stage 1: migration safety, zero-downtime `CREATE INDEX CONCURRENTLY`, and rollback plan.)*

---

### Final Turn — Exit Lock

*(After the new Stage 1 executes and drops p95 from 418 ms to 41 ms, the user confirms stop.)*

**Agent:**
> **Locked Spec / Summary**
> - **Final Goal**: Reduce API p95 latency below 80 ms (achieved: **41 ms**, down from 418 ms).
> - **Key Pivots**: Dropped Express → Fastify migration after Stage 1 profiling proved 91% of latency came from an unindexed auth join.
> - **Completed Stages**: Layer latency profiling; `CONCURRENTLY` composite index migration + post-fix load verification.
> - **Dropped Paths**: Fastify route rewrite, dual-stack shadow testing.
> - **Next Step**: Monitor production p95 for 24 h; only revisit handler-level caching if p95 drifts above 60 ms.
