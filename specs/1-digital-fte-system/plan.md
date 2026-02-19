# Implementation Plan: Digital FTE - Autonomous Personal AI Employee

**Branch**: `1-digital-fte-system` | **Date**: 2026-02-20 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `specs/1-digital-fte-system/spec.md`

---

## Summary

Build a local-first autonomous AI system that operates as a Digital Full-Time Equivalent (FTE), proactively managing personal and business operations 24/7. The system uses Claude Code for reasoning, Obsidian for memory/state management via markdown files, Python watchers for perception, Agent Skills for all AI functionality, and MCP servers for external actions.

**Technical Approach**: File-based state management with folder transitions (`/Needs_Action/` → `/Plans/` → `/Pending_Approval/` → `/Approved/` → `/Done/`) enables complete human visibility and control without databases. Every AI capability is packaged as a named Agent Skill (SKILL.md files) for consistency and reusability.

**Tier Progression**: Bronze (8-12h) → Silver (20-30h) → Gold (40+h) → Platinum (60+h)

---

## Technical Context

**Language/Version**: Python 3.13+, Node.js 24+
**Primary Dependencies**: google-auth-oauthlib, google-api-python-client, playwright, watchdog, python-dotenv, requests (Python); @modelcontextprotocol/sdk (Node.js)
**Storage**: Local markdown files in Obsidian vault (no database)
**Testing**: Manual testing in DRY_RUN mode, PM2 process monitoring
**Target Platform**: Local machine (Windows/macOS/Linux), Cloud VM (Ubuntu 22.04+ for Platinum)
**Project Type**: Single project with modular structure (watchers, orchestrator, MCP servers, Agent Skills)
**Performance Goals**: Email detection <2 min, WhatsApp detection <30 sec, orchestrator cycle <5 min
**Constraints**: DRY_RUN=true by default, rate limits (10 emails/hr, 20 social posts/day), no credentials in Git
**Scale/Scope**: Single-user system, 60-80 hours total development, 8-week timeline

---

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Compliance | Evidence |
|-----------|------------|----------|
| **I. Local-First Architecture** | ✅ Pass | All data in local Obsidian vault; API calls only for reading/sending; cloud (Platinum) only drafts |
| **II. Human-in-the-Loop Safety** | ✅ Pass | Approval file pattern mandatory; sensitive actions require move to /Approved/ |
| **III. Proactive, Not Reactive** | ✅ Pass | Watchers continuously monitor; orchestrator runs 5-min cycles; CEO briefing auto-generated |
| **IV. All AI Functionality = Agent Skills** | ✅ Pass | All AI capabilities documented as SKILL.md files in /Skills/ |
| **V. Fail-Safe by Design** | ✅ Pass | DRY_RUN default; exponential backoff; circuit breaker; watchdog monitoring |

**GATE STATUS**: ✅ PASSED — All constitution principles satisfied

---

## Project Structure

### Documentation (this feature)

```text
specs/1-digital-fte-system/
├── plan.md              # This file
├── research.md          # Phase 0 output (technical decisions)
├── data-model.md        # Phase 1 output (entities, schemas)
├── quickstart.md        # Phase 1 output (setup guide)
├── contracts/           # Phase 1 output (API contracts)
│   └── api-contracts.md
└── tasks.md             # Phase 2 output (NOT created by /sp.plan)
```

### Source Code (repository root / AI_Employee_Vault)

```text
~/AI_Employee_Vault/
├── Dashboard.md                  # Real-time status
├── Company_Handbook.md           # AI behavior rules
├── Business_Goals.md             # KPIs & targets
├── .env                          # Secrets (NEVER commit)
├── .env.example                  # Template (commit this)
├── .gitignore                    # Git exclusions
├── /Needs_Action/                # Incoming tasks
├── /Plans/                       # AI action plans
├── /Pending_Approval/            # Human decisions needed
├── /Approved/                    # Ready to execute
├── /Rejected/                    # Declined actions
├── /In_Progress/                 # Currently executing
│   ├── /Cloud/                   # Claimed by cloud agent (Platinum)
│   └── /Local/                   # Claimed by local agent
├── /Done/                        # Completed & archived
├── /Logs/                        # Audit trail (JSON)
├── /Briefings/                   # Weekly CEO reports
├── /Accounting/                  # Financial data
├── /Templates/                   # Document templates
├── /Contacts/                    # Client information
├── /Skills/                      # ALL Agent Skills
│   ├── file-triage/
│   │   └── SKILL.md
│   ├── email-processing/
│   │   └── SKILL.md
│   ├── whatsapp-triage/
│   │   └── SKILL.md
│   ├── linkedin-post/
│   │   └── SKILL.md
│   ├── invoice-generation/
│   │   └── SKILL.md
│   ├── ceo-briefing/
│   │   └── SKILL.md
│   ├── social-media-scheduling/
│   │   └── SKILL.md
│   └── bank-audit/
│       └── SKILL.md
└── /Scripts/
    ├── watchers/
    │   ├── filesystem_watcher.py
    │   ├── gmail_watcher.py
    │   └── whatsapp_watcher.py
    ├── setup/
    │   ├── gmail_auth.py
    │   └── whatsapp_init.py
    ├── orchestrator.py
    ├── watchdog.py
    ├── ralph_loop.py
    ├── health_monitor.py
    └── mcp/
        ├── email-mcp/
        │   └── index.js
        ├── browser-mcp/
        │   └── index.js
        ├── odoo-mcp/
        │   └── index.js
        └── social-mcp/
            └── index.js
```

**Structure Decision**: Single vault structure at repository root (~/AI_Employee_Vault/) with clear folder separation by state. All automation code in /Scripts/, all AI logic in /Skills/ as Agent Skills.

---

## Complexity Tracking

> **No constitution violations — all principles satisfied**

---

## Phase 0: Research Summary

All technical unknowns resolved in `research.md`. Key decisions:

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Python Version | 3.13+ | Latest stable, best type hints, all libraries support it |
| Node.js Version | 24+ | Latest LTS, native fetch, best MCP SDK compatibility |
| Gmail Auth | OAuth 2.0 + token refresh | Secure, revocable, industry standard |
| WhatsApp Integration | Playwright (hackathon) / Business API (production) | Quick setup vs ToS compliance tradeoff |
| LinkedIn API | Marketing Developer Platform | Official, ToS-compliant |
| Odoo Integration | JSON-RPC | Faster, preferred in Odoo 19+ |
| Process Management | PM2 | Industry standard, auto-restart, log aggregation |
| State Management | Folder transitions | Simple, auditable, Git-compatible |
| Error Handling | Exponential backoff + circuit breaker | Prevents cascading failures |

**Constitution Check (Post-Research)**: ✅ PASSED

---

## Phase 1: Design Summary

### Data Model

File-based state management with 6 core entities:
1. **Action File**: Task/event with YAML frontmatter (type, created, status, priority)
2. **Plan File**: Step-by-step action plan in /Plans/
3. **Approval File**: Human-readable approval request in /Pending_Approval/
4. **Audit Log Entry**: Immutable JSON record in /Logs/YYYY-MM-DD.json
5. **Dashboard State**: Real-time status in Dashboard.md
6. **Agent Skill Definition**: SKILL.md files in /Skills/

State transitions: `/Needs_Action/` → `/Plans/` → `/Pending_Approval/` → `/Approved/` → `/Done/`

### API Contracts

Documented in `contracts/api-contracts.md`:
- **External**: Gmail API, LinkedIn API, Meta Graph API, Twitter API v2, Odoo JSON-RPC
- **Internal MCP**: Email MCP, Browser MCP, Odoo MCP, Social MCP
- **Error Handling**: Standard error response format, error code taxonomy
- **Rate Limiting**: Per-service limits enforced in code

### Quickstart Guide

`quickstart.md` provides:
- 5-minute Bronze setup
- Full Silver tier setup (60 minutes)
- Common issues & solutions
- Development workflow

---

## Next Steps

**Phase 2**: Run `/sp.tasks` to generate implementation task list with:
- Phase 1: Setup tasks (vault structure, dependencies)
- Phase 2: Foundational tasks (watchers, orchestrator)
- Phase 3+: User story tasks (organized by priority P1→P2→P3)

**Quality Gates**:
- Bronze → Silver: Manual workflow 3x, file-triage skill working
- Silver → Gold: 24h uptime, 3 real workflows, PM2 stable
- Gold → Platinum: 7-day autonomous, CEO briefing accurate
- Platinum → Submit: 30-day uptime, 0 security breaches

---

**Plan Status**: ✅ COMPLETE  
**Ready for Tasks**: Yes  
**Artifacts Generated**: research.md, data-model.md, quickstart.md, contracts/api-contracts.md
