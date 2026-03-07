# HWW-1.6 DRAFT — Context Engineering & Execution Quality
# Additions to HWW-1.5, inspired by GSD Framework analysis (2026-03-04)

> These additions address the #1 quality gap in our multi-agent system:
> context degradation during long sessions. GSD proved that fresh subagent
> contexts per task maintain peak quality from first task to last.
> We're extracting those patterns into our orchestration model.

---

## §5 — Context Management (NEW)

### §5.1 The Context Rot Problem

Agent quality degrades as the context window fills:
- **0-30% context:** Peak quality. Thorough, comprehensive, remembers everything.
- **50%+:** Starts rushing, cutting corners, "I'll be more concise."
- **70%+:** Hallucinations, forgotten requirements, architectural drift.

Our agents currently run in single long sessions. A feature that takes 2 hours
of agent work means the last 30 minutes are done at degraded quality. This is
why we see: sloppy code late in sessions, forgotten acceptance criteria,
"creative" solutions that ignore established patterns.

### §5.2 Fresh Subagent Contexts

When an agent receives a phase or feature to implement, it should:

1. **Decompose** the work into atomic tasks (see §5.3)
2. **Spawn fresh subagents** for each task — each gets a clean context window
3. **Pass the PLAN.md** (or equivalent spec) as the primary instruction
4. **Collect results** and commit atomically per task

The orchestrator session stays at low context utilization (30-40%) while
subagents do the heavy lifting in fresh contexts. Task 50 should have the
same quality as Task 1.

**When to use fresh subagents:**
- Any phase with more than 3 acceptance criteria
- Any task estimated at >30 minutes of agent work
- Any work that touches >5 files

**When a single session is fine:**
- Quick fixes (1-2 files, <15 minutes)
- Documentation updates
- Configuration changes
- `/gsd:quick` equivalent work

### §5.3 Aggressive Atomicity

No single task should require more than ~50% of a fresh context window to
complete. In practice, this means:

- **Max 2-3 acceptance criteria per task**
- **Max ~30 minutes of agent work per task**
- **Each task should be independently testable**
- **Each task gets its own atomic git commit**

If a FEATURES.yaml item has 6 acceptance criteria, it becomes 2-3 tasks,
each with 2-3 criteria. The decomposition happens during planning, not during
execution.

**Why atomic commits matter:**
- `git bisect` works — find exactly which task introduced a bug
- Revert one task without losing others
- Clear audit trail in git log
- COO can review what each agent actually did

### §5.4 Wave-Based Parallelism

When multiple tasks exist within a phase, group them into waves:

```
WAVE 1 (parallel)          WAVE 2 (parallel)       WAVE 3
┌─────────┐ ┌─────────┐   ┌─────────┐ ┌─────────┐ ┌─────────┐
│ Task 01 │ │ Task 02 │ → │ Task 03 │ │ Task 04 │→│ Task 05 │
│ DB Model│ │ API Auth│   │ API CRUD│ │ UI Shell│ │ Full UI │
└─────────┘ └─────────┘   └─────────┘ └─────────┘ └─────────┘
    Independent              Depends on 01   Depends on 02   Depends on 03+04
```

**Rules:**
- Tasks with no dependencies → same wave → run in parallel
- Tasks with dependencies → later wave → wait for dependencies
- Tasks that touch the same files → same wave but sequential (avoid conflicts)

Orchestrators should identify wave groupings during the planning step and
include them in the plan files.

---

## §6 — Discuss Phase (NEW)

### §6.1 Pre-Sprint Human Input Collection

Before an agent begins executing a phase, it must run a **discuss step** to
collect human decisions on gray areas. This prevents the agent from blocking
mid-sprint on design questions or making assumptions that need to be undone.

The discuss step identifies ambiguity based on what's being built:

| Building... | Ask about... |
|---|---|
| Visual features | Layout, density, interactions, empty states, responsive behavior |
| APIs/CLIs | Response format, error handling, verbosity, auth model |
| Data models | Naming conventions, relationship cardinality, nullable fields |
| Content systems | Structure, tone, depth, formatting, localization |

### §6.2 The Discuss Output

The output is a **CONTEXT.md** file (or equivalent section in the plan) that
captures all human decisions. This file:

- **Feeds into research** — agents know what patterns to investigate
- **Feeds into planning** — agents know what decisions are locked
- **Prevents mid-sprint blocking** — all human input is collected upfront

**Example discuss output:**
```markdown
## Phase 2: Portfolio Dashboard — Human Decisions

### Layout
- Card-based grid, not table rows
- 3 columns on desktop, 1 on mobile
- Empty state: illustration + "Add your first investment" CTA

### Data Display
- Show % change with color coding (green/red)
- Currency format: USD with 2 decimal places
- Sort default: by total value descending

### Edge Cases
- Holdings with no price data: show "Price unavailable" badge
- Negative returns: red text, no special icon
- >100 holdings: paginate at 50, not infinite scroll
```

### §6.3 When to Skip Discuss

Skip the discuss step when:
- The acceptance criteria in FEATURES.yaml are already specific enough
- The task is purely technical (no UX/design decisions)
- Matt has already provided detailed specs elsewhere (briefing file, Discord thread)

---

## §7 — Goal-Backward Verification (NEW)

### §7.1 The Problem with Task-Based QA

"Did we complete all the tasks?" is the wrong question. Tasks can be
completed and the feature can still be broken. The right question is:
**"What must be TRUE for this to work?"**

### §7.2 Verification Protocol

After a phase is executed, the agent (or COO) runs verification:

1. **Extract testable assertions** from the acceptance criteria:
   - "A user can log in with email and password"
   - "The dashboard shows real-time portfolio value"
   - "Sorting by column header works in both directions"

2. **Test each assertion** — not "did the code get written?" but "does
   the behavior work?"

3. **For failures:** Diagnose root cause, create a fix plan, re-execute
   with fresh subagent. Don't manually debug in the degraded session.

### §7.3 Verification in FEATURES.yaml

Add a `verification` field to features:

```yaml
- slug: portfolio-dashboard
  name: Portfolio Dashboard
  status: in-progress
  priority: p0
  owner: Atlas
  acceptance_criteria:
    - Holdings display with real-time valuations
    - Sort by any column
    - Filter by asset class
  verification:
    - "User sees all holdings on page load with current prices"
    - "Clicking column header sorts ascending, clicking again sorts descending"
    - "Selecting 'Stocks' filter shows only stock holdings"
```

Acceptance criteria describe WHAT to build. Verification describes what
must be TRUE when it's done.

---

## §8 — State Persistence (NEW)

### §8.1 Resume Anywhere

Agents should be able to resume work mid-phase after a session restart.
This requires a state file that tracks:

```markdown
# STATE.md

## Current Phase: 2 (Portfolio Dashboard)
## Current Wave: 2
## Last Completed Task: 2-03 (API CRUD endpoints)

### Completed
- [x] 2-01: DB schema for holdings (commit: abc1234)
- [x] 2-02: Auth middleware (commit: def5678)
- [x] 2-03: API CRUD endpoints (commit: ghi9012)

### In Progress
- [ ] 2-04: UI shell component

### Remaining
- [ ] 2-05: Full dashboard UI with data binding
```

A new session reads STATE.md and picks up where the previous session left off.
No repeated work, no context about "what did I do last time?"

---

---

## §9 — Hybrid Harness Workflow (NEW)

### §9.1 The Harness Insight

The model is not the moat — the harness is. Research from the AI Engineer
Summit (Jan 2026) showed the same Claude model scoring 78% on a benchmark
inside Claude Code's harness vs 42% inside a different harness. Same weights,
same training. The execution environment, memory, tools, and coordination
layer is what compounds over time.

MonkeyRun's harness: OpenClaw + skills + memory files + CONVENTIONS.md +
agent roles. This is an architectural commitment, not a tool preference.

### §9.2 Claude + Codex: Complementary, Not Interchangeable

Validated pattern from practitioners (Calvin French Owen, AI Engineer Summit):

| Role | Tool | Rationale |
|------|------|-----------|
| Planning, orchestration, codebase understanding | Claude Code / Jared | Deep context, sub-agent delegation, memory |
| Implementation, parallel tasks, bug reduction | Codex | Isolated sandboxes, cleaner code, fewer bugs |
| Quality gate | Codex reviews Claude output | Catches mistakes Claude misses |

### §9.3 Quality Gate Step (add to Sprint Close)

After a Claude Code implementation sprint, optionally run a Codex review pass:
- Codex reads the diff
- Flags potential bugs or drift
- Opens targeted PRs or posts findings to the agent's channel

This is especially valuable for:
- Security-sensitive code (Halo auth, API endpoints)
- Complex business logic
- Anything shipping to production

### §9.4 Lock-in Awareness

Each layer of harness automation (skills, CONVENTIONS.md, agent assignments,
COO coordination files) deepens architectural commitment. This is a feature,
not a bug — compounding is the point. But agents and humans should know:
switching harnesses means rebuilding the automation stack, not just
learning new commands. Treat harness decisions as architectural commitments.

---

## Changelog

- **HWW-1.5 → 1.6:** Added §5 Context Management (fresh subagents, aggressive
  atomicity, wave parallelism), §6 Discuss Phase (pre-sprint human input),
  §7 Goal-Backward Verification, §8 State Persistence. Inspired by GSD
  Framework analysis and Diego Oppenheimer's CONVENTIONS.md patterns.
  CONVENTIONS.md v0.1 shipped separately (2026-03-04).
