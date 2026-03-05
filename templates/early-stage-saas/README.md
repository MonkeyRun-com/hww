# Early-Stage SaaS Startup — Paperclip Template

**HWW Methodology | Monkey Run**

A production-ready Paperclip company template for early-stage SaaS startups. Bakes in the HWW (How We Work) operating standard — the same playbook used across the Monkey Run portfolio.

---

## What's Included

**5 agents, pre-configured with HWW-compatible HEARTBEAT.md files:**

| Agent | Role | Model | Heartbeat |
|-------|------|-------|-----------|
| [CoFounder Engineer](agents/cofounder/HEARTBEAT.md) | Lead builder, architect, ship owner | Opus | 4-8h |
| [Product Manager](agents/pm/HEARTBEAT.md) | Backlog, specs, market signals | Sonnet | Off (wake on demand) |
| [Security Engineer](agents/security/HEARTBEAT.md) | Security audits, vulnerability reviews | Sonnet | Off (wake on demand) |
| [Marketing](agents/marketing/HEARTBEAT.md) | Content, landing page, SEO | Sonnet | 24h |
| [Research Analyst](agents/research/HEARTBEAT.md) | Competitive intel, market signals, pricing | Sonnet/Haiku | Off (wake on demand) |

---

## Setup

See [SETUP.md](SETUP.md) for step-by-step Paperclip configuration.

**Quick start:**
```bash
# Clone or download this template
# Follow SETUP.md to create your company in Paperclip
# Point each agent's "Agent instructions file" at agents/{role}/HEARTBEAT.md
# Set working directory to your project root
# Create HAL-1: assign CoFounder to bootstrap the codebase
```

---

## HWW Conventions Baked In

- **WIP.md** — Real-time visibility into concurrent agent sessions
- **COO_STATUS.md** — Single-file project state for COO monitoring
- **FEATURES.yaml** — Product-marketing sync contract
- **BACKLOG.md** — PM-owned priority stack
- **PATTERNS.md** — Cross-project pattern harvesting

**File structure expected in your project:**
```
docs/
  operations/
    WIP.md
    COO_STATUS.md
    PATTERNS.md
  product/
    BACKLOG.md
    CHARTER.md
    PRODUCT_BRIEF.md
agents/
  cofounder/
    HEARTBEAT.md     ← points to this template
  pm/
    HEARTBEAT.md
  security/
    HEARTBEAT.md
  marketing/
    HEARTBEAT.md
  research/
    HEARTBEAT.md
FEATURES.yaml
```

---

## Recommended Paperclip Settings

**Company goal format:**
> "Build [product description]. Reach [traction milestone]."

**Budget guidance (subscription auth):**
- CoFounder: unlimited (primary builder)
- PM: $20/month (backlog + specs)
- Security: $15/month (audits only)
- Marketing: $25/month (weekly content cadence)
- Research: $10/month (on-demand research runs)

**When to use each wake mode:**
- `wake_on_demand` → all agents (primary mode — create a ticket, agent wakes)
- `heartbeat_interval` → CoFounder (4-8h for self-directed work), Marketing (24h for content cadence)
- Never set hourly heartbeats — each idle read costs $1-2 at Opus pricing

---

## Origin

Battle-tested on the [Halo](https://github.com/MonkeyRun-com/halo) project (angel investor portfolio tracker). 
Methodology: [HWW-1.5](../../docs/HWW-1.5.md) | [Monkey Run](https://github.com/MonkeyRun-com)
