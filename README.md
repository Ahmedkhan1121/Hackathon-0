# Personal AI Employee (Digital FTE)

> **An autonomous AI assistant that works like a real employee—proactively managing your business 24/7, handling routine tasks autonomously, and only interrupting for genuinely critical decisions.**

[![Status](https://img.shields.io/badge/status-in%20development-yellow)](.)
[![Tier](https://img.shields.io/badge/tier-silver%20in%20progress-orange)](.)
[![Python](https://img.shields.io/badge/python-3.11+-blue)](.)
[![Node](https://img.shields.io/badge/node-20+-green)](.)
[![License](https://img.shields.io/badge/license-MIT-blue)](.)

---

## 📋 Table of Contents

- [What It Does](#-what-it-does)
- [Tier Progression](#-tier-progression)
- [Tech Stack](#-tech-stack)
- [How to Run](#-how-to-run)
- [Current Status](#-current-status)
- [Project Structure](#-project-structure)
- [Security](#-security)
- [Contributing](#-contributing)
- [Support](#-support)

---

## 🎯 What It Does

This system is a **Digital Full-Time Equivalent (FTE)**—an AI employee that:

| Capability | Description |
|------------|-------------|
| **📧 Email Processing** | Monitors Gmail, detects priority keywords (urgent, invoice, payment), drafts responses with human approval |
| **💬 WhatsApp Triage** | Watches for urgent messages, creates action items, triggers appropriate skills |
| **📱 Social Media** | Drafts and schedules LinkedIn posts based on business wins |
| **📊 Weekly Briefings** | Generates comprehensive CEO reports every Monday morning |
| **📄 Invoice Generation** | Automatically creates invoices from client requests |
| **🔍 File Triage** | Monitors local folders, categorizes dropped files, creates action plans |

### Key Value Proposition

> **Replace reactive chatbot interactions with proactive employee-like behavior**—working while you sleep, handling routine tasks autonomously, and only interrupting for genuinely critical decisions.

### How It Works

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Watchers      │────▶│  Orchestrator    │────▶│   Agent Skills  │
│ (Gmail, WhatsApp│     │ (Claims tasks,   │     │ (email-processing,│
│  Filesystem)    │     │  moves files)    │     │  invoice-generation)│
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                │                        │
                                ▼                        ▼
                        ┌──────────────────┐     ┌─────────────────┐
                        │  Approval Flow   │     │   MCP Servers   │
                        │ Needs_Action →   │     │ (Gmail, LinkedIn,│
                        │ Pending_Approval │     │  Email, Odoo)   │
                        │ → Approved → Done│     │                 │
                        └──────────────────┘     └─────────────────┘
```

---

## 🏆 Tier Progression

The project follows a 4-tier progression model, allowing incremental development and validation:

### Bronze Tier (8-12 hours) ✅ COMPLETE

**Foundation & File-Based Workflow**

- [x] Vault structure with all folders
- [x] Core documents (Dashboard, Handbook, Goals)
- [x] Filesystem watcher operational
- [x] `file-triage` Agent Skill
- [x] Manual Claude Code triggering
- [x] Basic approval workflow tested

**Outcome**: System can detect file drops and create action plans manually.

---

### Silver Tier (20-30 hours) 🟡 IN PROGRESS (9/15)

**Communication Channel Integration**

| Component | Status | Notes |
|-----------|--------|-------|
| `email-processing` Skill | ✅ Complete | Drafts responses |
| `whatsapp-triage` Skill | ✅ Complete | Message detection |
| `linkedin-post` Skill | ✅ Complete | Post drafting |
| Gmail Watcher | ✅ Complete | Needs OAuth setup |
| WhatsApp Watcher | ✅ Complete | Needs session init |
| PM2 Process Mgmt | ✅ Complete | Ready for 24/7 |
| Gmail OAuth Setup | ⏳ Pending | 15 min setup |
| WhatsApp Session | ⏳ Pending | 10 min setup |
| 24-Hour Stability Test | ⏳ Pending | Run after setup |

**Outcome**: System monitors email & WhatsApp, drafts responses, schedules LinkedIn posts.

---

### Gold Tier (40+ hours) 🔴 NOT STARTED

**Full Business Automation**

- [ ] Odoo ERP integration
- [ ] `invoice-generation` Skill
- [ ] `ceo-briefing` Skill (weekly reports)
- [ ] `social-media-scheduling` Skill
- [ ] `bank-audit` Skill (transaction analysis)
- [ ] Facebook/Instagram/Twitter APIs
- [ ] 7-day autonomous operation test

**Outcome**: Fully autonomous business operations with weekly CEO briefings.

---

### Platinum Tier (60+ hours) 🔴 NOT STARTED

**Cloud/Local Hybrid Deployment**

- [ ] Cloud VM deployment (Oracle Cloud Free Tier)
- [ ] Vault sync via Git (every 5 minutes)
- [ ] Cloud/Local handoff pattern
- [ ] Health monitoring & alerting
- [ ] 30-day production stability test

**Outcome**: 24/7 cloud monitoring with local execution for sensitive actions.

---

## 🛠️ Tech Stack

### Core Technologies

| Category | Technology | Purpose |
|----------|------------|---------|
| **AI Reasoning** | Claude Code | Core decision-making, skill execution |
| **Memory** | Obsidian (Markdown) | Local file-based state management |
| **Backend** | Python 3.11+ | Watchers, orchestrator, skills |
| **Process Mgmt** | PM2 | 24/7 process monitoring & restart |
| **Version Control** | Git | Vault sync (Platinum tier) |

### External APIs

| Service | Tier | Purpose |
|---------|------|---------|
| Gmail API | Silver+ | Email reading & sending |
| LinkedIn API | Silver+ | Professional posting |
| WhatsApp (Playwright/Business API) | Silver+ | Message monitoring |
| Facebook/Instagram Graph API | Gold+ | Social media posting |
| Twitter/X API | Gold+ | Twitter posting |
| Odoo ERP | Gold+ | Invoicing & accounting |

### Python Dependencies

```
google-auth-oauthlib    # Gmail OAuth
google-api-python-client # Gmail API
playwright              # WhatsApp Web automation
watchdog                # Filesystem monitoring
python-dotenv           # Environment configuration
requests                # HTTP client
```

### MCP Servers

- **Email MCP**: Send/receive emails
- **LinkedIn MCP**: Post to LinkedIn
- **Social Media MCP**: Cross-platform posting (Gold+)
- **Odoo MCP**: ERP operations (Gold+)

---

## 🚀 How to Run

### Prerequisites

```bash
# Verify installations
python --version      # 3.11+ required
node --version        # 20+ required
git --version         # Git required
claude --version      # Claude Code required
pm2 --version         # PM2 required (npm install -g pm2)
```

### Quick Start (15 minutes)

#### 1. Clone & Initialize

```bash
cd C:\Users\HP\Desktop\Hackathon-0\AI_Employee_Vault
```

#### 2. Create Environment File

```bash
copy .env.example .env
# Edit .env - set DRY_RUN=true (default, safe for testing)
```

#### 3. Install Python Dependencies

```bash
cd Scripts
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

#### 4. Test Filesystem Watcher

```bash
# Terminal 1 - Start watcher
python Scripts\watchers\filesystem_watcher.py

# Terminal 2 - Drop test file
echo Test > Drop\test.txt

# Check Needs_Action folder for created action file
```

#### 5. Start All Services (PM2)

```bash
cd C:\Users\HP\Desktop\Hackathon-0\AI_Employee_Vault
pm2 start ecosystem.config.js
pm2 status
pm2 save
```

### Full Setup Guides

| Guide | Time | Description |
|-------|------|-------------|
| [SETUP_GUIDE.md](AI_Employee_Vault/SETUP_GUIDE.md) | 25 min | Gmail & WhatsApp OAuth setup |
| [PLATINUM_SETUP.md](AI_Employee_Vault/PLATINUM_SETUP.md) | 2-3 hrs | Cloud VM deployment |
| [Quickstart](specs/1-digital-fte-system/quickstart.md) | 30 min | Developer quickstart |

---

## 📊 Current Status

### Overall Progress: 30% (29/97 tasks)

| Tier | Progress | Status |
|------|----------|--------|
| **Bronze** | 20/20 ✅ | COMPLETE |
| **Silver** | 9/15 🟡 | IN PROGRESS |
| **Gold** | 0/30 🔴 | NOT STARTED |
| **Platinum** | 0/20 🔴 | NOT STARTED |

### Completed Milestones

- [x] Environment setup (Python, Node, Git, Claude Code, PM2)
- [x] Vault structure with all workflow folders
- [x] Core documents (Dashboard, Handbook, Goals)
- [x] `file-triage` Agent Skill (Bronze)
- [x] `email-processing` Agent Skill (Silver)
- [x] `whatsapp-triage` Agent Skill (Silver)
- [x] `linkedin-post` Agent Skill (Silver)
- [x] Filesystem watcher
- [x] Gmail watcher (needs OAuth)
- [x] WhatsApp watcher (needs session)
- [x] Orchestrator with skill invocation
- [x] Ralph Wiggum persistence loop
- [x] PM2 configuration

### Pending Setup (Silver Tier)

- [ ] **Gmail OAuth**: Create Google Cloud project, run auth script (15 min)
- [ ] **WhatsApp Session**: Run init script, scan QR code (10 min)
- [ ] **24-Hour Stability Test**: Run autonomous test (wait 24 hours)

### Next Steps

1. Complete Gmail OAuth setup
2. Initialize WhatsApp session
3. Run 24-hour stability test
4. Begin Gold tier (Odoo integration)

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
│   ├── Skills/                   # ALL Agent Skills live here
│   │   ├── file-triage/SKILL.md
│   │   ├── email-processing/SKILL.md
│   │   ├── whatsapp-triage/SKILL.md
│   │   └── linkedin-post/SKILL.md
│   ├── Scripts/
│   │   ├── orchestrator.py       # Master coordinator
│   │   ├── ralph_loop.py         # Persistence loop
│   │   ├── watchers/
│   │   │   ├── filesystem_watcher.py
│   │   │   ├── gmail_watcher.py
│   │   │   └── whatsapp_watcher.py
│   │   └── setup/
│   │       ├── gmail_auth.py
│   │       └── whatsapp_init.py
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

### What's Safe

- ✅ All data stored locally in markdown files
- ✅ No cloud databases (until Platinum tier)
- ✅ Credentials in `.env` (never committed to Git)
- ✅ Human approval required for all sensitive actions
- ✅ Complete audit trail in `/Logs/`
- ✅ Token files stored outside vault

### Security Rules

| Rule | Enforcement |
|------|-------------|
| No credentials in code | `.gitignore` excludes `.env`, tokens, sessions |
| Human approval for payments | Orchestrator checks approval folder |
| Dry-run by default | `DRY_RUN=true` until 24+ hour test |
| Audit logging | All actions logged to `/Logs/` |

### Never Commit These Files

```bash
.env
.gmail_token.json
.whatsapp_session/
*.pem
*.key
```

---

## 🤝 Contributing

### Development Workflow

1. **Pick a task** from `specs/1-digital-fte-system/tasks.md`
2. **Create branch**: `git checkout -b feature/<task-name>`
3. **Implement & test** in `DRY_RUN=true` mode
4. **Commit**: `git commit -m "[TIER] Description"`
5. **Push & PR**

### Testing Requirements

- All skills must have `SKILL.md` documentation
- Test in dry-run mode before enabling actions
- Update `Dashboard.md` with status changes
- Log all actions to `/Logs/`

---

## 📞 Support

| Resource | Link/Contact |
|----------|--------------|
| **Hackathon Meetings** | Every Wednesday, 10:00 PM PKT |
| **Zoom ID** | 871 8870 7642 |
| **Documentation** | See `/Skills/*/SKILL.md` |
| **Hackathon Submission** | https://forms.gle/JR9T1SJq5rmQyGkGA |
| **Specs** | `specs/1-digital-fte-system/` |

---

## 📄 License

MIT License - See LICENSE file for details

---

> **Remember**: This isn't just a hackathon project — it's a prototype of how we'll work with AI in 2026. Build something you'd trust with your own business! 🚀

---

_Last updated: 2026-02-23_
