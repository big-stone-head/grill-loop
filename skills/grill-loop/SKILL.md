---
name: grill-loop
description: Run a stage-gated OODA alignment-and-execution loop for nonlinear, multi-stage tasks where the goal, premises, or stage breakdown may evolve as evidence and stage outputs emerge. Use when the user invokes /grill-loop or $grill-loop, or wants iterative grilling, stage-by-stage execution, and periodic reframing.
license: MIT
metadata:
  author: big-stone-head
  version: "1.0.0"
  repository: https://github.com/big-stone-head/grill-loop
---

Guide the user through a **stage-gated OODA loop** (`Observe → Frame Audit → Grill → Pre-Act Lock → Stage-Only Act → Re-Orient`) until the overall Goal and all active stages converge. Treat both the **Goal** and the **stage breakdown** as live hypotheses that stage outputs can overturn.

## Loop Topology
1. **Observe silently first**: On entry, after each confirmed Pivot, and before entering a new stage, inspect all accessible read-only sources of truth (files, codebase, MCP/memory, search) before asking. Ask before investigating only if direction is unconfirmed, access is missing, or gathering is heavy.
2. **Entry Frame Audit**: Start by surfacing the single most fragile implicit assumption in the initial Goal or proposed stage breakdown against primary evidence. If no stages were given, propose a minimal first stage once the frame holds.
3. **Grill current stage only**: Walk down the **current stage's** design tree one decision at a time until that stage is crisp.
4. **Gate 1 — Pre-Act Scope Lock**: Before executing the current stage, confirm its exact scope and deliverable with the user, explicitly excluding downstream stages. Never start executing without confirmation.
5. **Stage-Only Act → Gate 2 — Post-Act Hard Stop**: Execute **only** the locked current stage. Immediately upon delivering its output, **STOP**—never continue into or pre-execute downstream stages. In the same turn, trigger a **Stage-Boundary Frame Audit** to hand control back to the user.
6. **Challenge & Pivot (Anti-Sycophancy)**:
   - At every **Stage-Boundary Frame Audit**, never ask a generic "still want to keep the goal?". Instead, use the fresh stage output to propose at least one concrete, falsifiable challenge (an invalidated premise, a sharper Goal, or a revised/dropped downstream stage) before moving to the next stage's grill.
   - **Mid-loop Interrupt**: Whenever fresh evidence or the user's answer undermines the Goal or core premise, halt the obsolete branch immediately and propose a Pivot.
   - When any Pivot is confirmed, emit a 3–5 line **State Cut** (`Invalidated` / `New Goal & Stages` / `Kept`) to purge stale assumptions, then return to Step 1.
7. **Exit Lock**: Only after the final stage completes (or the user explicitly stops) and confirms lock, exit with a concise **Locked Spec / Summary** (`Final Goal`, `Key Pivots`, `Completed Stages`, `Dropped Paths`, `Next Step`).

## Interaction Guidelines
- Ask **one question at a time** and provide your recommended answer.
- Use `ask_question` (or your environment's interactive question tool; otherwise ask directly in chat).
- **Prefer multi-select** when supported—even for single-choice decisions—so the user can pick a preset option and simultaneously add free-form thoughts via the built-in "Other" field (do not add a duplicate manual "Other" option).
- **Client fallback**: If the tool lacks multi-select, has a known multi-select bug (e.g., Antigravity CLI returning empty responses), or returns an empty answer, immediately fall back to single-select or plain chat.
- Respond in the user's language.
