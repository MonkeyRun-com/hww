# Setup Guide — Early-Stage SaaS Template

## Step 1: Create Your Company in Paperclip

1. Open Paperclip (`npx paperclipai onboard --yes` if first time)
2. Click **+ Add company** or use the `+` button in the bottom-left sidebar
3. **Company name:** Your project name (e.g. "HAL")
4. **Goal:** "Build [product]. Reach [traction milestone]."
   - Example: "Build the #1 portfolio tracking tool for solo angels. Reach 50 beta users."

---

## Step 2: Copy Agent Files to Your Project

Copy the `agents/` directory from this template into your project root:
```bash
cp -r path/to/template/agents /your/project/agents
```

Then customize each `HEARTBEAT.md` for your project:
- Replace `[PROJECT]` with your project name
- Replace `[WORKING_DIR]` with your project root path
- Update file paths in the Situational Awareness table
- Update agent names (CoFounder → "Atlas", PM → "Mona", etc.) if desired

---

## Step 3: Configure Each Agent in Paperclip

For each agent, click **AGENTS → + (hover)** in the left sidebar.

### CoFounder Engineer

| Field | Value |
|-------|-------|
| Agent name | [Name] (CoFounder) |
| Title | Lead Engineer / CoFounder |
| Adapter | Claude (local) |
| Working directory | /absolute/path/to/your/project |
| Prompt Template | `You are [Name] (CoFounder) on [PROJECT]. Read your HEARTBEAT.md and follow the protocol exactly. Working directory: [path]` |
| Agent instructions file | /absolute/path/to/your/project/agents/cofounder/HEARTBEAT.md |
| Model | Claude Opus 4.6 |
| Skip permissions | ✅ On |
| Max turns per run | 80 |
| Heartbeat on interval | ✅ On |
| Run heartbeat every | 14400 sec (4h) |
| Can create new agents | ✅ Enabled |

### Product Manager

| Field | Value |
|-------|-------|
| Agent name | [Name] (PM) |
| Title | Product Manager |
| Adapter | Claude (local) |
| Working directory | /absolute/path/to/your/project |
| Prompt Template | `You are [Name] (PM) on [PROJECT]. Read your HEARTBEAT.md and follow the protocol exactly.` |
| Agent instructions file | /absolute/path/to/your/project/agents/pm/HEARTBEAT.md |
| Model | Claude Sonnet |
| Skip permissions | ✅ On |
| Max turns per run | 40 |
| Heartbeat on interval | ❌ Off |
| Can create new agents | ❌ Disabled |

### Security Engineer

| Field | Value |
|-------|-------|
| Agent name | [Name] (Security) |
| Title | Security Engineer |
| Adapter | Claude (local) |
| Working directory | /absolute/path/to/your/project |
| Prompt Template | `You are [Name] (Security) on [PROJECT]. Read your HEARTBEAT.md and follow the protocol exactly.` |
| Agent instructions file | /absolute/path/to/your/project/agents/security/HEARTBEAT.md |
| Model | Claude Sonnet |
| Skip permissions | ✅ On |
| Max turns per run | 40 |
| Heartbeat on interval | ❌ Off |
| Can create new agents | ❌ Disabled |

### Marketing

| Field | Value |
|-------|-------|
| Agent name | [Name] (Marketing) |
| Title | Marketing |
| Adapter | Claude (local) |
| Working directory | /absolute/path/to/your/project |
| Prompt Template | `You are [Name] (Marketing) on [PROJECT]. Read your HEARTBEAT.md and follow the protocol exactly.` |
| Agent instructions file | /absolute/path/to/your/project/agents/marketing/HEARTBEAT.md |
| Model | Claude Sonnet |
| Skip permissions | ✅ On |
| Max turns per run | 40 |
| Heartbeat on interval | ✅ On |
| Run heartbeat every | 86400 sec (24h) |
| Can create new agents | ❌ Disabled |

### Research Analyst

| Field | Value |
|-------|-------|
| Agent name | [Name] (Research) |
| Title | Research Analyst |
| Adapter | Claude (local) |
| Working directory | /absolute/path/to/your/project |
| Prompt Template | `You are [Name] (Research) on [PROJECT]. Read your HEARTBEAT.md and follow the protocol exactly.` |
| Agent instructions file | /absolute/path/to/your/project/agents/research/HEARTBEAT.md |
| Model | Claude Sonnet |
| Skip permissions | ✅ On |
| Max turns per run | 30 |
| Heartbeat on interval | ❌ Off |
| Can create new agents | ❌ Disabled |

---

## Step 4: Create Bootstrap Files in Your Project

Run this from your project root to create the expected HWW file structure:

```bash
mkdir -p docs/operations docs/product

# WIP.md
cat > docs/operations/WIP.md << 'EOF'
# [PROJECT] — Work In Progress

**Protocol:** Every agent checks in at session start and checks out at session end.

## Active Sessions

| Agent | Task | Files | ETA |
|-------|------|-------|-----|
| *(none)* | | | |

## Session Log

| Date | Agent | Task | Output |
|------|-------|------|--------|

## Conflict Protocol

1. Check WIP.md first. If another agent lists a file you need, read their entry.
2. Non-overlapping sections? Proceed but note it.
3. Same section? Wait or flag to CEO for sequencing.
EOF

# COO_STATUS.md
cat > docs/operations/COO_STATUS.md << 'EOF'
# [PROJECT] — COO Status Hub

**Last Updated:** [DATE]
**Stage:** [Pre-seed / Seed / etc.]
**Health:** 🟡 IN PROGRESS

## Open Items

- [ ] Initial setup complete
- [ ] First feature shipped
- [ ] First external user

## Agent Coordination

- **CoFounder:** [status]
- **PM:** Waiting for first backlog
- **Security:** Waiting for first code review
EOF

# PATTERNS.md
cat > docs/operations/PATTERNS.md << 'EOF'
# Patterns — [PROJECT]

Reusable patterns discovered during development. Harvested for cross-project propagation.

## Imported Patterns (from HWW-1.5)

See: https://github.com/MonkeyRun-com/hww
EOF

# FEATURES.yaml
cat > FEATURES.yaml << 'EOF'
product_info:
  name: "[PROJECT]"
  description: "[description]"
  current_version: "0.1.0"
  stage: "pre-launch"

features: {}
EOF
```

---

## Step 5: First Ticket

Create your first Paperclip issue and assign to CoFounder:

**Title:** Bootstrap project structure  
**Description:** Read your HEARTBEAT.md. Create `docs/operations/WIP.md`, `docs/operations/COO_STATUS.md`, `docs/operations/PATTERNS.md`, and `FEATURES.yaml` if they don't exist. Run `git log --oneline -10` and review current codebase state. Update COO_STATUS.md with an accurate project snapshot. Commit and push.

---

## Heartbeat Cost Guide

| Interval | Cost/day (Opus, idle) | Recommended For |
|----------|----------------------|-----------------|
| 1h | ~$30 | ❌ Too expensive for monitoring |
| 4h | ~$7 | ✅ Active development phase |
| 8h | ~$3.50 | ✅ Maintenance phase |
| 24h | ~$1 | ✅ Marketing/low-frequency agents |
| Off | $0 | ✅ On-demand only (security, research) |

**Rule of thumb:** Use `wake_on_demand` (ticket assignment) as the primary trigger. Reserve heartbeat intervals for agents that need to self-direct without a ticket (CoFounder in active dev, Marketing for content cadence).
