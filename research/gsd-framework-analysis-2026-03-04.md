# GSD (Get Shit Done) Framework — Analysis
**Date:** 2026-03-04
**Analyst:** Jared (COO)
**Source:** Chase AI YouTube Short → identified as HWW upgrade candidate
**Links:** <https://github.com/gsd-build/get-shit-done> | `npx get-shit-done-cc@latest`

---

## Quick Take

GSD is a meta-prompting and spec-driven development framework for Claude Code. Solves **context rot** — quality degradation as Claude fills its context window. Key innovation: each task runs in a fresh subagent with a clean 200k context window. Task 50 has the same quality as Task 1.

We extracted 4 patterns → HWW-1.6 draft.

---

## The Context Rot Problem

| Context % | Quality |
|---|---|
| 0-30% | Peak — thorough, comprehensive |
| 50%+ | Rushing, cutting corners |
| 70%+ | Hallucinations, forgotten requirements, architectural drift |

Our agents currently run in single long sessions. Late-session code is measurably worse. GSD fixes this.

---

## The 4 Commands

1. **`/gsd:new-project`** — Interviews user → spawns parallel research agents → creates phased roadmap. Files: `PROJECT.md`, `REQUIREMENTS.md`, `ROADMAP.md`, `STATE.md`

2. **`/gsd:discuss-phase N`** — Identifies gray areas before building, collects human decisions upfront. Files: `{N}-CONTEXT.md`

3. **`/gsd:plan-phase N`** — Creates 2-3 atomic task plans per wave. Each plan fits in ~50% of fresh context. Plans ARE the executable instructions. Files: `{N}-RESEARCH.md`, `{N}-{X}-PLAN.md`

4. **`/gsd:execute-phase N`** — Runs plans in waves. Independent tasks parallel. Each task = fresh 200k context + atomic git commit. Files: `{N}-{X}-SUMMARY.md`, `{N}-VERIFICATION.md`

---

## What We Extracted → HWW-1.6

### §5 Context Management
- Fresh subagents per task (each gets clean 200k window)
- Orchestrator stays at 30-40% utilization
- Aggressive atomicity: max 2-3 acceptance criteria per task, ~30 min agent work
- Atomic git commit per task (bisectable history)

### §6 Discuss Phase
- Pre-sprint human input collection on gray areas
- Captures decisions in CONTEXT.md before planning begins
- Prevents mid-sprint blocking

### §7 Goal-Backward Verification
- "What must be TRUE?" not "Did we complete tasks?"
- Test observable behaviors, not task completion
- `verification` field added to FEATURES.yaml schema

### §8 State Persistence
- STATE.md tracks current phase, wave, completed/in-progress tasks
- Agents resume after session restart without repeated work

---

## Why We Didn't Install GSD Directly

GSD is designed for solo devs using Claude Code directly. Conflicts with our multi-agent orchestrator patterns. Better to extract patterns into HWW-1.6 than adopt the tool wholesale.
