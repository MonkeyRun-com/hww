# HWW-1.5 — How We Work
# Monkey Run Multi-Agent Development Standard
# Version: 1.5
# Created: 2026-02-13
# Status: Active

## Overview

HWW-1.5 defines how Monkey Run projects are structured, how agents coordinate, and how quality is enforced. It's the playbook for spinning up new projects and retrofitting existing ones.

This supersedes the informal patterns from HWW-1.0 (ad hoc CLAUDE.md + FEATURES.yaml era).

---

## 1. Repository Structure

Every Monkey Run project follows this layout:

```
project-root/
├── .agents/                     # Prompt-as-code (versioned agent configs)
│   ├── <agent-name>/
│   │   ├── system-prompt.md     # Versioned system prompt (semver)
│   │   └── config.yaml          # Model, temperature, inputs/outputs, gates
│   └── ...
├── specs/                       # Canonical specifications (source of truth)
│   ├── api/                     # OpenAPI specs
│   ├── data-models/             # JSON schemas
│   ├── components/              # UI component hierarchy
│   ├── user-flows/              # User journey definitions
│   └── tracking/                # Analytics event taxonomy
├── reports/                     # Agent output reports
│   ├── security/                # Security audit reports
│   └── qa/                      # Test execution reports
├── src/                         # Application source code
├── content/                     # MDX/markdown content (if applicable)
├── marketing/                   # Brand assets, copy, outreach
├── docs/                        # Internal documentation
├── public/                      # Static assets
├── .github/workflows/           # CI/CD pipelines
├── CLAUDE.md                    # Project-level agent directives (points to .agents/)
├── FEATURES.yaml                # Feature contract — what exists, what's planned
├── README.md                    # Project overview
└── orchestrator-state.json      # Task queue, status, dependencies
```

### Required Files (Every Project)
- `CLAUDE.md` — Project-level agent directives
- `FEATURES.yaml` — Feature contract
- `README.md` — Project overview with stack, agents, and links
- `.gitignore` — Framework-appropriate ignores

### Required Directories (Every Project)
- `.agents/` — At least one agent (the founder/cofounder)
- `docs/` — Internal documentation
- `src/` — Application code

### Optional Directories (Add As Needed)
- `specs/` — When project has API contracts or formal specs
- `reports/` — When running security/QA agents
- `content/` — When project has MDX/blog content
- `marketing/` — When project needs brand/copy assets
- `orchestrator-state.json` — When running multi-agent coordination

---

## 2. Agent Architecture

### 2.1 Prompt-as-Code

Every agent is defined in `.agents/<name>/` with two files:

**`system-prompt.md`** — The agent's full system prompt. Versioned with semver:
- **Major:** Breaking change (output format change, role change)
- **Minor:** Behavioral change (new checklist item, new rule)
- **Patch:** Typo fixes, clarifications

**`config.yaml`** — Agent configuration:
```yaml
agent:
  name: agent-name
  role: description
  version: 1.0.0
  model:
    primary: claude-opus-4-6       # Complex work
    fallback: claude-sonnet-4-5    # Routine tasks
  temperature: 0.1
  max_tokens: 16000
  prompt_file: system-prompt.md
  inputs:                          # What this agent reads
    - specs/**
    - FEATURES.yaml
  outputs:                         # What this agent writes
    - src/**
    - tests/**
  gates_required:                  # Must PASS before merge
    - security-agent
```

### 2.2 Agent Naming Convention

- **Founder/Cofounder agents:** `cf<Name>` (e.g., cfDonna, cfHopper)
- **Specialist agents:** `<role>-agent` (e.g., security-agent, qa-agent)
- **In conversation:** `<Name> (<PROJECT-DEPT>)` (e.g., Donna (HVCR-FOUNDER))

### 2.3 Standard Agent Roles

Scale up as needed. Not every project needs every agent.

| Role | When to Add | Model |
|------|-------------|-------|
| Founder (cf*) | Always — day one | Opus |
| Security Agent | When handling payments, PII, or auth | Opus |
| QA Agent | When project has formal specs to test against | Sonnet |
| UX Agent | When project has significant UI surface | Opus |
| Marketing Agent | When separate marketing site exists | Sonnet |
| Orchestrator | When 3+ agents need coordination | Opus |

**Pre-seed projects:** Founder + Security (if applicable). That's it.
**Seed projects:** Add QA, maybe UX.
**Growth projects:** Full roster as needed.

### 2.4 Context Density > Delegation

The founder agent is a **builder-who-triages**, not a dispatcher. Product code (`src/`, `prisma/`, root configs) should stay with the founder agent who holds full codebase context. Delegating product code to background agents forces context rediscovery that costs more than the parallelism saves.

**Delegate only when ALL are true:**
1. Work is on an independent surface (marketing, security audit, product spec, research)
2. Agent has a well-scoped prompt in `.agents/` or `.cursor/rules/`
3. Work doesn't need architectural context
4. Task is describable in 3-5 sentences without explaining the codebase

**Lifecycle is a judgment call, not a pipeline.** The founder agent decides what each task needs: typo → commit, bug → fix+verify, large feature → plan+spec+TDD+build+test+security.

*Source: Halo (Atlas + Jared synthesis). Codified in `halo/.cursor/rules/atlas-orchestrator.mdc`.*

---

## 3. Coordination Protocol

### 3.1 Filesystem Is the Message Bus

Agents communicate through files, not conversation:
- `specs/` — Canonical contracts (spec agent writes, everyone reads)
- `reports/` — Review outputs (security/QA write, orchestrator reads)
- `orchestrator-state.json` — Task queue and dependencies
- `FEATURES.yaml` — Feature status (everyone reads)

### 3.2 Quality Gates

Code cannot merge without required gate approvals:
- **Security:** Mandatory for any code handling payments, PII, auth, or user data
- **QA:** Mandatory when integration/e2e tests exist
- **UX:** Advisory unless severity-1 issues found

### 3.3 Task States

```
PENDING → ASSIGNED → IN_PROGRESS → REVIEW → COMPLETE | BLOCKED
```

---

## 4. Development Standards

### 4.1 Prompting Standards (Opus 4.6)

All agent prompts should follow the principles in `docs/opus-prompting-guide.md`. Key rules for agent directive authors:

- **Explain WHY behind every rule** — Opus generalizes from motivations, not just rules
- **Use normal language** — avoid ALL CAPS, `CRITICAL`, `MUST`, or exclamation-heavy phrasing. Opus 4.6 overtriggers on aggressive emphasis.
- **Tell agents what TO DO, not what NOT to do** — "Build product code yourself because you hold full codebase context" > "Do NOT delegate product code"
- **Trust the model** — remove legacy "just in case" prompting. If a tool should trigger on obvious inputs, don't add "ALWAYS use this tool when..."
- **Provide context for constraints** — "Ask before destructive actions because recovery from deleted files costs more time than a 10-second confirmation" > "Ask before destructive actions."

### 4.2 Applied to All Agents (via CLAUDE.md)

```markdown
### Context Window Management
Continue working through your task list even as the context window fills. Save progress to files before context refreshes so the next session can pick up cleanly.

### Scope Discipline
Make changes that are directly requested or clearly necessary. Expanding scope without asking wastes the CEO's review time and risks introducing bugs in unrelated areas.

### Reversibility & Safety
Take local actions freely. Ask before destructive or irreversible actions, because recovery from mistakes costs more time than a quick confirmation.

### Temp File Cleanup
Clean up temporary files at end of task to keep the workspace navigable for other agents.
```

### 4.3 TDD Protocol (Dev Agents)

```
1. RED: Write a failing test. Confirm it fails.
2. GREEN: Write minimum code to pass. Confirm all tests pass.
3. REFACTOR: Clean up. Confirm all tests still pass.
```

### 4.4 Independent Verification

QA agent writes tests from **specs only**, never from implementation. This catches assumption errors where the dev agent misunderstood the spec.

---

## 5. Phase Workflow

### Phase 0: KICKOFF (Interactive)
Founder agent runs the kickoff protocol with the CEO: validate mission, review team, confirm priorities, verify stack, agree on gates, write it all down. See `docs/KICKOFF-PROTOCOL.md` for the full protocol. Triggered by first session, "plan mode", or empty orchestrator state.

### Phase 1: SPECIFY (Sequential)
Spec agent (or founder) produces architecture artifacts. No code starts until specs are approved.

### Phase 2: BUILD (Parallel)
Dev, marketing, QA agents work simultaneously. Maximum parallelism.

### Phase 3: VERIFY (Sequential Gates)
Security, QA, UX agents review. All required gates must PASS.

### Phase 4: ITERATE (Targeted)
Fix failures, re-verify with relevant gate agents only.

**For pre-seed projects:** Phases 1 & 2 are often combined (founder specs and builds). Phase 3 is security-only. Phase 4 as needed.

---

## 6. FEATURES.yaml Contract

Every project has a `FEATURES.yaml` that serves as the product contract:

```yaml
project:
  name: Project Name
  tagline: "One-liner"
  stage: idea | pre-seed | seed | growth
  audience:
    primary: who
    secondary: who

sections:
  - id: feature-id
    title: "Feature Name"
    description: "What it does"
    status: planned | in-progress | complete | blocked
    priority: P0 | P1 | P2 | P3

changelog:
  - date: "2026-02-13"
    version: "v0.1.0"
    title: "What changed"
    impact: minor | major | critical
    items:
      - type: new | fix | change | remove
        text: "Description"
```

---

## 7. Retrofitting Existing Projects

To bring an existing Monkey Run project up to HWW-1.5:

### Checklist
- [ ] Create `.agents/` directory with at least the founder agent
- [ ] Migrate system prompt from `CLAUDE.md` body → `.agents/<name>/system-prompt.md`
- [ ] Update `CLAUDE.md` to reference `.agents/` structure
- [ ] Add `config.yaml` for each agent
- [ ] Ensure `FEATURES.yaml` exists and is current
- [ ] Create `specs/` directory (if project has API contracts)
- [ ] Create `reports/` directory (if running review agents)
- [ ] Create `orchestrator-state.json` (if multi-agent)
- [ ] Verify `README.md` lists agents and their roles
- [ ] Commit with message: `chore: adopt HWW-1.5 multi-agent architecture`

### Migration Order (Recommended)
1. **HVCR.org** ✅ (done 2026-02-13)
2. **Halo** (has 4 agents, most complex)
3. **Commish Command** (3 agents)
4. **Backstage** (simple, 1 agent)

---

## 8. New Project Quickstart

```bash
# 1. Create project
mkdir -p ~/projects/MonkeyRun/<project-name>
cd ~/projects/MonkeyRun/<project-name>

# 2. Initialize
git init
# Copy structure from this playbook

# 3. Required files
# - CLAUDE.md (reference .agents/)
# - FEATURES.yaml (feature contract)
# - README.md (project overview)
# - .gitignore
# - .agents/<founder>/system-prompt.md + config.yaml

# 4. GitHub
gh repo create MonkeyRun-com/<project-name> --private --source=. --push

# 5. Verify
# Open in Cursor, confirm agent picks up .agents/ config
```

---

## Changelog

| Version | Date | Change |
|---------|------|--------|
| 1.0 | 2026-02-08 | Informal patterns (CLAUDE.md + FEATURES.yaml) |
| 1.5 | 2026-02-13 | Formalized .agents/ structure, prompt-as-code, quality gates, phase workflow |

---

*This document lives in `backstage/docs/HWW-1.5.md` and is the canonical reference for how Monkey Run projects are structured.*
