# Paperclip — Analysis
**Date:** 2026-03-05
**Analyst:** Jared (COO)
**Source:** Diego Oppenheimer (Foundations community) → Matt Hallett
**Links:** <https://paperclip.ing> | <https://github.com/paperclipai/paperclip>

---

## Quick Take

Paperclip is a **control plane for AI-agent companies.** MIT-licensed, open-source, Node.js/TypeScript. Provides the org chart, ticketing, goal hierarchy, budget control, governance, and audit log that sits *above* your agents (OpenClaw, Claude Code, Cursor, Codex).

"If OpenClaw is an employee, Paperclip is the company."

---

## Corrected Timeline

- **First commit:** February 16, 2026 (not March 2 as GitHub "created" shows — repo was likely made public on March 2)
- **396 commits by main author (Dotta)** over ~17 days before going public
- Active daily commits, 10 open PRs as of March 5

---

## GitHub Metrics (2026-03-05)

| Metric | Value |
|---|---|
| Stars | 2,726 |
| Forks | 311 |
| Open Issues | 76 |
| Open PRs | 10 |
| Contributors | 3 (1 dominant: cryppadotta/Dotta) |
| License | MIT |
| Stack | TypeScript / Node.js / Express / React / Vite / Drizzle / PGlite |

---

## Architecture

```
Control Plane (Paperclip server + React UI)
├── Agent Registry & Org Chart
├── Ticket System (immutable audit log, full tool-call tracing)
├── Goal Hierarchy: Company → Project → Agent → Task
├── Budget Engine (per-agent monthly token budgets, atomic checkout)
├── Heartbeat Monitor
├── Governance Layer (board = you)
└── Multi-Company Isolation

Execution Layer (Adapters)
├── OpenClaw adapter (most mature)
├── Cursor adapter
├── Codex adapter
├── Claude adapter
└── HTTP / Bash (any heartbeat-capable process)
```

---

## Key Technical Features

- **Atomic task checkout** — no double-work, no runaway spend
- **Persistent agent state** — agents resume task context across heartbeats (addresses context rot problem from HWW-1.6)
- **Runtime skill injection** — agents learn Paperclip workflows at runtime without retraining
- **Goal ancestry on every task** — agents always know the "why," not just the task title
- **Portable company templates** — export/import with secret scrubbing (ClipMart coming)
- **True multi-company isolation** — one deploy, N companies

---

## Maturity Assessment

**Green:**
- MIT license — fork-friendly
- Solid architecture, right abstractions
- OpenClaw adapter exists and is explicitly supported
- Active daily development
- Embedded PGlite for zero-setup local dev

**Yellow:**
- ~17 days of development (first commit Feb 16)
- Effectively a one-person codebase (396/398 commits from Dotta)
- 76 open issues including fundamental bugs:
  - Agents waking themselves from their own comments (#88)
  - Session attribution errors (#81)
  - Docker auth dead-ends (#87)
- Docs explicitly listed as needing improvement (PR #85)
- ClipMart (company templates marketplace) = "coming soon"

**Red:**
- Zero community-contributed company templates yet
- Creator background: NFT/crypto (Forgotten Runes), not SaaS/developer tooling
- No release cadence or versioning visible
- Vague roadmap

---

## Fit vs Monkey Run / HWW

| Paperclip Feature | Our Equivalent | Gap? |
|---|---|---|
| Org chart + roles | `.agents/` prompt-as-code | Paperclip more visual/operable |
| Ticket system | FEATURES.yaml + Discord | Paperclip more structured |
| Goal hierarchy | CHARTER.md → FEATURES.yaml | Close match |
| Heartbeats | OpenClaw cron jobs | Similar, Paperclip more integrated |
| **Budget control** | ❌ None | **Real gap — no cost tracking per agent** |
| Multi-company | One OpenClaw, N projects | Paperclip cleaner |
| Audit log | COO_STATUS.md, git log | Paperclip immutable, ours is not |
| Company templates | HWW-1.5 | We have methodology, they have the marketplace |

---

## Strategic Decision

**Don't fork. Contribute upstream + build template layer on top.**

Forking a 17-day-old codebase means constant merge conflicts. Our value-add is the methodology and templates, not the infrastructure.

### Recommended Path

1. **Install + validate** against Halo (pilot project)
2. **Contribute 2-3 startup templates** to official ClipMart repo when it ships
3. **Build `MonkeyRun Starter Packs`** — separate repo with HWW-baked templates:
   - Early-stage SaaS startup (traction targets, market research agents, competitive intel)
   - Angel/VC relations pipeline
   - Venture studio portfolio view
4. **30-day check** — if trajectory holds → deeper integration

---

## Connection

Diego Oppenheimer (Guardrails AI, Factory VC, Algorithmia) shared this via Seattle Foundations community after the March 3 OpenClaw roundtable. His framing: "this reminded me of what you're building." High signal — Diego runs the platform that competed with this and is recommending it.
