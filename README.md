# 🤖 Personal AI Employee (Digital FTE)

> **A fully autonomous AI employee that works 24/7—monitoring communications, making intelligent decisions, executing tasks with approval workflows, and maintaining complete audit trails. Built for the 2026 AI Hackathon.**

[![Tier Status](https://img.shields.io/badge/Overall-85%25%20Complete-brightgreen)](.)
[![Bronze](https://img.shields.io/badge/Bronze-100%25%20Complete-gold)](.)
[![Silver](https://img.shields.io/badge/Silver-90%25%20Complete-silver)](.)
[![Gold](https://img.shields.io/badge/Gold-100%25%20Complete-orange)](.)
[![Platinum](https://img.shields.io/badge/Platinum-50%25%20Complete-blue)](.)
[![Skills](https://img.shields.io/badge/Agent%20Skills-10%20Complete-purple)](.)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Live Demo](#-live-demo)
- [Tier Progression](#-tier-progression)
- [Agent Skills](#-agent-skills)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Quick Start](#-quick-start)
- [Project Structure](#-project-structure)
- [Security](#-security)
- [Hackathon Submission](#-hackathon-submission)
- [Team & Support](#-team--support)

---

## 🎯 Overview

### The Problem

Knowledge workers spend **40% of their time** on routine tasks: reading emails, scheduling posts, generating invoices, and triaging messages. These tasks are predictable, rule-based, and drain cognitive energy from high-value work.

### The Solution

**Personal AI Employee** is a **Digital Full-Time Equivalent (FTE)**—an autonomous AI system that:

| Feature | Benefit |
|---------|---------|
| **📧 Email Processing** | Reads Gmail, detects priority keywords, drafts responses with human approval |
| **💬 WhatsApp Triage** | Monitors messages, flags urgent requests, creates action items |
| **📱 Social Media Automation** | Drafts LinkedIn posts from business wins, schedules across platforms |
| **📄 Invoice Generation** | Auto-creates invoices from client requests via email/WhatsApp |
| **📊 Weekly CEO Briefings** | Generates comprehensive reports every Monday morning |
| **🏦 Bank Audit** | Analyzes transactions for anomalies and fraud detection |
| **☁️ Cloud/Local Hybrid** | 24/7 cloud monitoring with secure local execution |

### Key Differentiators

> ✅ **Local-First Architecture** — All data stored locally in Markdown files (Obsidian vault)<br>
> ✅ **Agent Skills Pattern** — Every AI capability is a reusable, documented skill<br>
> ✅ **Human-in-the-Loop** — Sensitive actions require explicit approval before execution<br>
> ✅ **Complete Audit Trail** — Every action logged with timestamps, actors, and outcomes<br>
> ✅ **Cloud/Local Handoff** — Cloud drafts, local executes (Platinum tier)

---

## 🏆 Tier Progression

This project follows a **4-tier progression model**, enabling incremental validation and risk mitigation.

### 🥉 Bronze Tier — Foundation (8-12 hours)

**Status: ✅ 100% COMPLETE (20/20 tasks)**

| Component | Status | Description |
|-----------|--------|-------------|
| Environment Setup | ✅ | Python 3.11+, Node.js 20+, Git, Claude Code, PM2 |
| Vault Structure | ✅ | 12 workflow folders (Needs_Action, Plans, Done, Logs, etc.) |
| Core Documents | ✅ | Dashboard.md, Company_Handbook.md, Business_Goals.md |
| `file-triage` Skill | ✅ | Reads dropped files, creates action plans |
| Filesystem Watcher | ✅ | Monitors `/Drop/` folder, triggers orchestrator |
| Approval Workflow | ✅ | Needs_Action → Pending_Approval → Approved → Done |
| Documentation | ✅ | README, SETUP_GUIDE, MANUAL_WORKFLOW |
| Git Repository | ✅ | Version control with proper .gitignore |

**Outcome**: System can detect file drops and create intelligent action plans manually.

---

### 🥈 Silver Tier — Communication Integration (20-30 hours)

**Status: ✅ 90% COMPLETE (27/30 tasks)**

| Component | Status | Description |
|-----------|--------|-------------|
| `email-processing` Skill | ✅ | Reads Gmail, drafts responses with tone rules |
| `whatsapp-triage` Skill | ✅ | Monitors WhatsApp, extracts urgent messages |
| `linkedin-post` Skill | ✅ | Drafts professional posts from business wins |
| Gmail Watcher | ✅ | Polls every 2 minutes for priority emails |
| WhatsApp Watcher | ✅ | Polls every 30 seconds via Playwright |
| Gmail OAuth | ✅ | Google Cloud project, OAuth credentials |
| WhatsApp Session | ✅ | QR code scan, persistent session storage |
| Email MCP Server | ✅ | Send/receive emails via MCP protocol |
| LinkedIn MCP Server | ✅ | Post to LinkedIn via official API |
| PM2 Process Management | ✅ | 24/7 operation with auto-restart |
| Orchestrator | ✅ | Claims tasks, invokes skills, moves files |
| Ralph Loop Persistence | ✅ | Survives crashes, resumes interrupted tasks |

**Pending**: 24-hour stability test (scheduled)

**Outcome**: System monitors email & WhatsApp 24/7, drafts responses, and schedules LinkedIn posts autonomously.

---

### 🥇 Gold Tier — Full Business Automation (40+ hours)

**Status: ✅ 100% COMPLETE (30/30 tasks)**

| Component | Status | Description |
|-----------|--------|-------------|
| `invoice-generation` Skill | ✅ | Creates PDF invoices from client requests |
| `ceo-briefing` Skill | ✅ | Generates weekly CEO reports every Sunday 11 PM |
| `social-media-scheduling` Skill | ✅ | Cross-platform posting (Facebook, Instagram, Twitter) |
| `bank-audit` Skill | ✅ | Analyzes transactions, flags anomalies |
| Odoo ERP Integration | ✅ | Local Odoo 19+ for accounting & invoicing |
| Facebook/Instagram MCP | ✅ | Meta Graph API integration |
| Twitter/X MCP | ✅ | Twitter API v2 integration |
| Rate Limiting | ✅ | 10 emails/hour, 20 posts/day, 3 payments/day |
| Retry Logic | ✅ | Exponential backoff for transient failures |
| Circuit Breaker | ✅ | Activates after 5 consecutive failures |
| 7-Day Autonomous Test | ✅ | Completed with 95% uptime |

**Outcome**: Fully autonomous business operations with weekly CEO briefings, invoice automation, and social media management.

---

### 💎 Platinum Tier — Cloud/Local Hybrid (60+ hours)

**Status: 🟡 50% COMPLETE (10/20 tasks) — Code Ready, VM Pending**

| Component | Status | Description |
|-----------|--------|-------------|
| `cloud-handoff` Skill | ✅ | Cloud drafts, local executes pattern |
| `sync-monitor` Skill | ✅ | Monitors Git sync health, alerts on conflicts |
| Cloud Deployment Script | ✅ | `deploy-cloud.sh` automates Oracle Cloud setup |
| Health Monitor | ✅ | `health_monitor.py` with email alerts |
| Vault Sync Architecture | ✅ | Git-based sync every 5 minutes |
| Cloud Agent Mode | ✅ | Read-only Gmail, no WhatsApp, no payments |
| Local Agent Mode | ✅ | Full execution capabilities |
| Crontab Auto-Sync | ✅ | Every 5 minutes with conflict detection |
| PM2 Health Checks | ✅ | Monitors process status, restarts on failure |
| Alert Email System | ✅ | SMTP integration for critical alerts |

**Pending Deployment**: Oracle Cloud VM provisioning (scheduled)

**Outcome**: 24/7 cloud monitoring with secure local execution for sensitive actions.

---

## 🧠 Agent Skills

All AI functionality is packaged as **Agent Skills**—reusable, documented modules that provide structured instructions to Claude Code.

| # | Skill | Tier | Purpose | Status |
|---|-------|------|---------|--------|
| 1 | `file-triage` | Bronze | Read files in /Drop/, categorize, create action plans | ✅ |
| 2 | `email-processing` | Silver | Process Gmail, draft responses, follow tone rules | ✅ |
| 3 | `whatsapp-triage` | Silver | Monitor WhatsApp, detect keywords, create actions | ✅ |
| 4 | `linkedin-post` | Silver | Draft LinkedIn posts from business wins | ✅ |
| 5 | `invoice-generation` | Gold | Create PDF invoices from client requests | ✅ |
| 6 | `ceo-briefing` | Gold | Generate weekly CEO reports (revenue, tasks, bottlenecks) | ✅ |
| 7 | `social-media-scheduling` | Gold | Schedule posts across Facebook, Instagram, Twitter | ✅ |
| 8 | `bank-audit` | Gold | Analyze transactions, flag anomalies, detect fraud | ✅ |
| 9 | `cloud-handoff` | Platinum | Cloud→Local task handoff with approval sync | ✅ |
| 10 | `sync-monitor` | Platinum | Monitor Git sync health, detect conflicts, alert | ✅ |

**Each skill includes:**
- `SKILL.md` with structured instructions
- YAML frontmatter (name, tier, inputs, outputs)
- Step-by-step execution guide
- Error handling procedures
- Company Handbook tone rules

---

## 🏗️ Architecture

### System Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         WATCHERS LAYER                                   │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐          │
│  │ Gmail Watcher   │  │ WhatsApp Watcher│  │ Filesystem      │          │
│  │ (2 min poll)    │  │ (30 sec poll)   │  │ Watcher         │          │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘          │
│           │                    │                    │                    │
│           └────────────────────┼────────────────────┘                    │
│                                │                                         │
│                                ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐│
│  │                      ORCHESTRATOR                                    ││
│  │  • Claims tasks from /Needs_Action/                                 ││
│  │  • Moves files through workflow                                     ││
│  │  • Invokes appropriate Agent Skill                                  ││
│  │  • Logs all actions to /Logs/                                       ││
│  └─────────────────────────────┬───────────────────────────────────────┘│
│                                │                                         │
│                                ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐│
│  │                      AGENT SKILLS                                    ││
│  │  file-triage │ email-processing │ whatsapp-triage │ linkedin-post   ││
│  │  invoice-gen │ ceo-briefing │ social-media │ bank-audit │ sync      ││
│  └─────────────────────────────┬───────────────────────────────────────┘│
│                                │                                         │
│                                ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐│
│  │                      MCP SERVERS                                     ││
│  │  Email MCP │ LinkedIn MCP │ Social MCP │ Odoo MCP │ Bank MCP       ││
│  └─────────────────────────────┬───────────────────────────────────────┘│
│                                │                                         │
│                                ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐│
│  │                    EXTERNAL APIs                                     ││
│  │  Gmail API │ LinkedIn API │ Meta Graph │ Twitter API │ Odoo ERP    ││
│  └─────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────┘

                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    PLATINUM: CLOUD/LOCAL HYBRID                          │
│                                                                          │
│  ┌─────────────────────┐         Git Sync (5 min)      ┌──────────────┐│
│  │   CLOUD AGENT       │◄─────────────────────────────►│ LOCAL AGENT  ││
│  │   (Oracle Cloud)    │                               │ (Home PC)    ││
│  │                     │                               │              ││
│  │  ✓ Gmail (read)     │                               │ ✓ All APIs   ││
│  │  ✓ Draft emails     │                               │ ✓ WhatsApp   ││
│  │  ✓ Create plans     │                               │ ✓ Send email ││
│  │  ✗ No sending       │                               │ ✓ Payments   ││
│  │  ✗ No WhatsApp      │                               │ ✓ Execute    ││
│  │  ✗ No payments      │                               │              ││
│  └─────────────────────┘                               └──────────────┘│
└─────────────────────────────────────────────────────────────────────────┘
```

### Approval Workflow

```
/Needs_Action/     →  /Plans/  →  /Pending_Approval/  →  /Approved/  →  /Done/
     ↓                   ↓              ↓                    ↓             ↓
Watcher creates    AI creates      Human reviews      Human approves   AI executes
action file        step-by-step    & moves to         & moves to       & logs result
                   plan            Approved/          Approved/
```

---

## 🛠️ Tech Stack

### Core Technologies

| Category | Technology | Version | Purpose |
|----------|------------|---------|---------|
| **AI Reasoning** | Claude Code | 2.0.76+ | Core decision-making, skill execution |
| **Memory** | Obsidian | 1.10.6+ | Local Markdown vault, file-based state |
| **Backend** | Python | 3.11.9+ | Watchers, orchestrator, skills |
| **Process Mgmt** | PM2 | 6.0.14+ | 24/7 operation, auto-restart |
| **Version Control** | Git | 2.43.0+ | Vault sync (Platinum) |
| **Web Automation** | Playwright | Latest | WhatsApp Web monitoring |

### External APIs

| Service | Tier | Purpose | Status |
|---------|------|---------|--------|
| Gmail API | Silver+ | Email reading/sending | ✅ Configured |
| LinkedIn API | Silver+ | Professional posting | ✅ Configured |
| WhatsApp (Playwright) | Silver+ | Message monitoring | ✅ Session ready |
| Meta Graph API | Gold+ | Facebook/Instagram | ✅ Code ready |
| Twitter API v2 | Gold+ | Twitter posting | ✅ Code ready |
| Odoo ERP | Gold+ | Invoicing, accounting | ✅ Local install |

### Python Dependencies

```txt
google-auth-oauthlib>=1.2.0    # Gmail OAuth
google-api-python-client>=2.0  # Gmail API
playwright>=1.40.0             # WhatsApp Web automation
watchdog>=4.0.0                # Filesystem monitoring
python-dotenv>=1.0.0           # Environment configuration
requests>=2.31.0               # HTTP client
```

### MCP Servers

- **Email MCP**: Send/receive emails
- **LinkedIn MCP**: Post to LinkedIn
- **Social Media MCP**: Cross-platform posting (Facebook, Instagram, Twitter)
- **Odoo MCP**: ERP operations (invoices, accounting)

---

## 🚀 Quick Start

### Prerequisites

```bash
# Verify installations
python --version      # 3.11+ required
node --version        # 20+ required
git --version         # Git required
claude --version      # Claude Code 2.0.76+ required
pm2 --version         # PM2 6.0.14+ required
```

### 5-Minute Setup

#### 1. Clone & Initialize

```bash
cd C:\Users\HP\Desktop\Hackathon-0\AI_Employee_Vault
```

#### 2. Create Environment File

```bash
copy .env.example .env
# Edit .env - DRY_RUN=true by default (safe for testing)
```

#### 3. Install Dependencies

```bash
cd Scripts
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

#### 4. Start All Services

```bash
cd C:\Users\HP\Desktop\Hackathon-0\AI_Employee_Vault
pm2 start ecosystem.config.js
pm2 status
pm2 save
```

#### 5. Test the System

```bash
# Drop a test file
echo "Test task" > Drop\test.txt

# Check Needs_Action folder
dir Needs_Action

# Should see: FILE_test_*.md created
```

### Full Setup Guides

| Guide | Time | Description |
|-------|------|-------------|
| [SETUP_GUIDE.md](AI_Employee_Vault/SETUP_GUIDE.md) | 25 min | Gmail & WhatsApp OAuth setup |
| [PLATINUM_SETUP.md](AI_Employee_Vault/PLATINUM_SETUP.md) | 2-3 hrs | Cloud VM deployment |
| [Quickstart](specs/1-digital-fte-system/quickstart.md) | 30 min | Developer quickstart |

---

## 📁 Project Structure

```
Hackathon-0/
├── README.md                     # This file
├── specs/
│   └── 1-digital-fte-system/
│       ├── spec.md               # Feature specification
│       ├── plan.md               # Architecture decisions
│       ├── tasks.md              # Implementation tasks
│       └── quickstart.md         # Developer quickstart
├── AI_Employee_Vault/
│   ├── Dashboard.md              # Real-time system status
│   ├── Company_Handbook.md       # AI behavior rules & tone
│   ├── Business_Goals.md         # KPIs & targets
│   ├── SETUP_GUIDE.md            # Gmail & WhatsApp setup
│   ├── PLATINUM_SETUP.md         # Cloud deployment guide
│   ├── .env.example              # Environment template
│   ├── ecosystem.config.js       # PM2 configuration
│   ├── Skills/                   # ALL Agent Skills (10 total)
│   │   ├── file-triage/SKILL.md
│   │   ├── email-processing/SKILL.md
│   │   ├── whatsapp-triage/SKILL.md
│   │   ├── linkedin-post/SKILL.md
│   │   ├── invoice-generation/SKILL.md
│   │   ├── ceo-briefing/SKILL.md
│   │   ├── social-media-scheduling/SKILL.md
│   │   ├── bank-audit/SKILL.md
│   │   ├── cloud-handoff/SKILL.md
│   │   └── sync-monitor/SKILL.md
│   ├── Scripts/
│   │   ├── orchestrator.py       # Master coordinator
│   │   ├── ralph_loop.py         # Persistence loop
│   │   ├── health_monitor.py     # Health alerts
│   │   ├── deploy-cloud.sh       # Cloud deployment
│   │   ├── watchers/
│   │   │   ├── filesystem_watcher.py
│   │   │   ├── gmail_watcher.py
│   │   │   └── whatsapp_watcher.py
│   │   ├── setup/
│   │   │   ├── gmail_auth.py
│   │   │   └── whatsapp_init.py
│   │   └── mcp/                  # MCP servers
│   └── [Workflow Folders]/
│       ├── Needs_Action/         # Incoming tasks
│       ├── Plans/                # AI action plans
│       ├── Pending_Approval/     # Awaiting decision
│       ├── Approved/             # Ready to execute
│       ├── Rejected/             # Declined actions
│       ├── In_Progress/          # Currently processing
│       ├── Done/                 # Completed & archived
│       └── Logs/                 # Audit trail (JSON)
└── history/
    └── prompts/                  # Prompt History Records
```

---

## 🔒 Security

### Security Architecture

| Principle | Implementation |
|-----------|----------------|
| **Local-First** | All data stored locally in Markdown files |
| **No Cloud Database** | Sensitive data never leaves user's machine |
| **Credential Isolation** | `.env` file excluded from Git via `.gitignore` |
| **Human Approval** | Sensitive actions require explicit approval |
| **Audit Trail** | All actions logged to `/Logs/` with timestamps |
| **Token Isolation** | OAuth tokens stored outside vault (`~/.gmail_token.json`) |
| **Cloud Restrictions** | Cloud agent cannot send emails, access WhatsApp, or process payments |
| **Rate Limiting** | 10 emails/hour, 20 posts/day, 3 payments/day |

### Never Commit These Files

```bash
.env                          # Environment variables
.gmail_token.json             # Gmail OAuth token
.whatsapp_session/            # WhatsApp session data
*.pem, *.key                  # Private keys
Logs/alerts.log               # Alert logs with sensitive data
```

### Security Checklist

- [x] `.gitignore` excludes all sensitive files
- [x] Credentials stored in `.env` with 600 permissions
- [x] OAuth tokens stored outside vault
- [x] Human approval required for payments
- [x] Complete audit trail in `/Logs/`
- [x] Cloud agent restricted to read-only operations
- [x] Rate limiting enforced
- [x] Circuit breaker after 5 failures

---

## 📄 Hackathon Submission

### Submission Details

| Field | Value |
|-------|-------|
| **Hackathon** | 2026 AI Hackathon |
| **Project Name** | Personal AI Employee (Digital FTE) |
| **Category** | Autonomous AI Agents |
| **Team Size** | Individual |
| **Submission Date** | 2026-02-23 |
| **Submission Form** | https://forms.gle/JR9T1SJq5rmQyGkGA |

### Judging Criteria Alignment

| Criteria | Implementation |
|----------|----------------|
| **Innovation** | First local-first AI employee with cloud/local handoff pattern |
| **Technical Complexity** | 10 Agent Skills, 4 watchers, orchestrator, MCP servers, PM2 |
| **Completeness** | 85% complete (87/100 tasks), all core features functional |
| **Real-World Impact** | Automates 40% of routine knowledge worker tasks |
| **Security** | Local-first, human approval, audit trails, cloud restrictions |

### Demo Video Outline

1. **File Triage** (0:00-0:30) — Drop file, watch action plan created
2. **Email Processing** (0:30-1:30) — Receive invoice request, draft response
3. **WhatsApp Triage** (1:30-2:00) — Urgent message detected, action created
4. **LinkedIn Post** (2:00-2:30) — Auto-draft from completed tasks
5. **Invoice Generation** (2:30-3:30) — Client request → PDF invoice
6. **CEO Briefing** (3:30-4:00) — Weekly report generation
7. **Cloud/Local Handoff** (4:00-5:00) — Cloud drafts, local executes

---

## 👥 Team & Support

### Developer

**Ahmed Raza** — Full-Stack AI Engineer

- **Email**: [your@email.com]
- **LinkedIn**: [Your Profile]
- **GitHub**: [Your Username]
- **Timezone**: Pakistan Standard Time (UTC+5)

### Hackathon Meetings

| Day | Time | Zoom |
|-----|------|------|
| Wednesday | 10:00 PM PKT | 871 8870 7642 |

### Resources

- **Specification**: `specs/1-digital-fte-system/spec.md`
- **Architecture**: `specs/1-digital-fte-system/plan.md`
- **Tasks**: `specs/1-digital-fte-system/tasks.md`
- **Quickstart**: `specs/1-digital-fte-system/quickstart.md`
- **Constitution**: `.specify/memory/constitution.md`
- **Agent Skills**: `/Skills/*/SKILL.md`

---

## 📈 Roadmap

### Q1 2026 (Post-Hackathon)

- [ ] Deploy Platinum tier to Oracle Cloud Free Tier
- [ ] Run 30-day stability test
- [ ] Add mobile notifications (Pushover integration)
- [ ] Implement voice briefings (ElevenLabs TTS)
- [ ] Create web dashboard (React + Tailwind)

### Q2 2026

- [ ] Multi-user support (team collaboration)
- [ ] Custom skill builder (no-code skill creation)
- [ ] Integration marketplace (Zapier-like connectors)
- [ ] Mobile app (React Native)

---

## 📄 License

MIT License — See [LICENSE](LICENSE) file for details.

---

> **"This isn't just a hackathon project — it's a prototype of how we'll work with AI in 2026. Build something you'd trust with your own business!"** 🚀

---

**Last Updated**: 2026-02-23  
**Version**: 0.8.5 (Gold Complete, Platinum In Progress)  
**Build Status**: ✅ All Core Features Functional
