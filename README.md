# grill-loop

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

A stage-gated OODA loop skill for AI coding and reasoning agents. Built for **nonlinear, multi-stage tasks** where the output of Stage 1 can invalidate your original goal or make Stage 2–3 obsolete.

Most planning workflows assume your goal is fixed upfront:
- **`/grill-me`** grills you once up front, then hands off a frozen plan.
- **Plan Mode** locks all stages at once and marches straight through them.
- **`/grill-loop`** locks **one stage at a time**, executes only that stage, hits a **hard stop**, and uses the fresh output to **challenge your original goal and remaining stages** before moving on.

---

## Quick Install

### Option 1: Universal CLI (Recommended)

Works with Claude Code, Codex, Cursor, Gemini CLI, Antigravity, OpenCode, Cline, Roo Code, and other Agent Skills clients:

```bash
npx skills add big-stone-head/grill-loop
```

### Option 2: Claude Code Plugin Marketplace

Run inside Claude Code:

```text
/plugin marketplace add big-stone-head/grill-loop
/plugin install grill-loop@big-stone-head
```

### Option 3: Gemini CLI Extension (includes `/grill-loop` command)

```bash
gemini extensions install https://github.com/big-stone-head/grill-loop
```

### Option 4: Manual / Web Chat (Zero Install)

Copy [skills/grill-loop/SKILL.md](skills/grill-loop/SKILL.md) into your agent's `skills/grill-loop/` folder, or paste its body directly into Claude Projects, Custom GPTs, or the first turn of any chat.

---

## How It Works

```text
  [1. Observe Silently]  Read code, files, search, MCP before asking
            │
            ▼
  [2. Entry Frame Audit] Surface the most fragile assumption in your goal
            │
            ▼
  [3. Grill Current Stage] Resolve decisions one question at a time
            │
            ▼
  [4. Gate 1: Scope Lock] Confirm exact Stage N deliverable (exclude N+1)
            │
            ▼
  [5. Stage-Only Act] Execute ONLY the locked stage
            │
            ▼
  [6. Gate 2: Hard Stop + Frame Audit]
      Stop immediately → challenge the Goal & downstream stages with new evidence
            │
            ├── Premise invalidated? ──▶ [Pivot + State Cut] ──▶ Back to Step 1
            ├── More stages left?    ──▶ Next Stage (Step 1)
            └── Final stage done?    ──▶ [7. Exit Lock: Locked Spec / Summary]
```

### Why the Two Gates Matter

1. **Gate 1 (Pre-Act Scope Lock)** prevents the agent from quietly bundling downstream work into the current turn.
2. **Gate 2 (Post-Act Hard Stop)** forces the agent to stop the moment a stage deliverable lands—and forbids generic "still want to continue?" sign-offs. The agent must propose at least one **concrete, falsifiable challenge** grounded in the new output.
3. **State Cut on Pivot** emits a 3–5 line cut (`Invalidated` / `New Goal & Stages` / `Kept`) whenever a premise breaks, purging stale assumptions from the conversation instead of letting them silently leak forward.

---

## When to Use It (and When Not To)

| Situation | Use `/grill-loop`? | Better Alternative |
| :--- | :--- | :--- |
| Architecture selection, spike-then-build, or unfamiliar legacy refactoring where discovery changes the plan | **Yes** | — |
| Strategy, product specs, or research where Stage 1 data may overturn the hypothesis | **Yes** | — |
| Clear requirements that only need one upfront alignment pass | No | `/grill-me` or Plan Mode |
| Mechanical, single-step edits (bug fix with known root cause, rename, CRUD endpoint) | No | Ask the agent directly |

---

## Quick Start

Invoke with `/grill-loop` (Claude Code, Gemini CLI, Antigravity) or `$grill-loop` (Codex). Copy any starter prompt below:

```text
/grill-loop We want to migrate our REST API from Express to Fastify for lower latency. Let's start by verifying whether Express is actually the bottleneck before touching any routes.
```

```text
/grill-loop I'm planning a pricing page redesign to improve self-serve conversion. Audit our current funnel assumptions first, then decide what we should actually build.
```

```text
$grill-loop We need to split this monolith into three microservices: auth, billing, and notifications. Challenge the boundary assumptions before we design the first extraction.
```

### What to Expect on Your First Run

- **It reads before asking**: The agent inspects your repo or accessible sources first instead of bombarding you with questions it could answer itself.
- **It pushes back immediately**: Its first turn usually targets the weakest assumption in your initial goal—not a polite summary of what you just said.
- **It stops after Stage 1 on purpose**: When the agent delivers Stage 1 and halts with a challenge instead of marching into Stage 2, that is Gate 2 working as designed.

---

## Real-World Example (Excerpt)

Suppose you ask: *"Migrate our Node API from Express to Fastify (Stage 1: benchmark → Stage 2: rewrite core routes → Stage 3: deploy)."*

1. **Stage 1 locked & executed**: Agent benchmarks the top 5 endpoints and stops hard.
2. **Gate 2 Challenge**: Express routing accounts for **1.8 ms** out of **420 ms** p95; an unindexed `JOIN` in the auth middleware accounts for **380 ms**. Rewriting to Fastify will not move p95.
3. **Pivot + State Cut**:
   - **Invalidated**: Framework overhead is the bottleneck; Stages 2–3 (Fastify rewrite).
   - **New Goal & Stages**: Cut p95 latency below 80 ms → Stage 1: fix auth query index & verify under load.
   - **Kept**: Baseline benchmark harness from Stage 1.

Read the complete multi-turn transcript in [examples/walkthrough.md](examples/walkthrough.md).

---

## Repository Layout

```text
grill-loop/
├── skills/grill-loop/SKILL.md      # Core Agent Skill (standard spec, zero dependencies)
├── .claude-plugin/
│   ├── plugin.json                 # Claude Code plugin manifest
│   └── marketplace.json            # Claude Code marketplace catalog
├── gemini-extension.json           # Gemini CLI extension manifest
├── commands/grill-loop.toml        # Gemini CLI /grill-loop slash command
└── examples/walkthrough.md         # Full walkthrough with Hard Stop & State Cut
```

## License

[MIT](LICENSE)
