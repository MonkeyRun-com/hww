# Paperclip Evaluation Plan — Halo Pilot
**Status:** Planning
**Pilot Project:** Halo (angel/VC investment dashboard, pre-seed)
**Evaluation Period:** March 2026

---

## Objective

Validate whether Paperclip improves on our current OpenClaw + cron + CONVENTIONS.md setup for a real project. Specifically test:

1. Does the org chart + ticket system reduce coordination friction vs FEATURES.yaml + Discord?
2. Does per-agent budget tracking surface real cost insights?
3. Does goal ancestry actually help agents produce better work?
4. Does Paperclip's heartbeat model integrate cleanly with OpenClaw?

---

## Setup Steps

- [ ] Install Paperclip locally: `npx paperclipai onboard --yes`
- [ ] Create "Halo" company in Paperclip
- [ ] Define company goal: "Build the #1 portfolio tracking tool for solo angels. Reach 50 beta users."
- [ ] Define projects: MVP Security Fixes, Beta Launch, Customer Discovery
- [ ] Hire agents:
  - Atlas (Founder/CEO) — Claude Code / Cursor
  - Nova (PM) — OpenClaw cron (existing)
  - Jared (COO) — OpenClaw main session
  - Alex (Security) — Claude Code
- [ ] Configure OpenClaw adapter (heartbeat integration)
- [ ] Migrate 2-3 FEATURES.yaml items into Paperclip tickets as a test

---

## Success Criteria

- [ ] Agent tickets created and visible in Paperclip UI
- [ ] Budget tracking shows real token spend per agent
- [ ] At least one task executed end-to-end through Paperclip (ticket → agent → done → audit log)
- [ ] No meaningful regression vs current setup

---

## Findings Log

*(To be populated during evaluation)*

---

## Decision Framework

| Outcome | Action |
|---|---|
| Paperclip adds clear value (budget tracking, audit log, coordination) | Migrate all Monkey Run projects, contribute templates |
| Paperclip is roughly equivalent | Wait 60 days for maturity, re-evaluate |
| Paperclip creates friction vs current setup | Document why, contribute issues upstream, revisit in 90 days |
