<!--
SYNC IMPACT REPORT
==================
Version change: 0.0.0 → 1.0.0 (Initial ratification)
Modified principles: None (initial creation)
Added sections:
  - Core Mission & Vision
  - System Architecture Overview
  - Legal & Ethical Guidelines
  - Technical Standards
  - Security & Privacy Guardrails
  - Quality Standards
  - Collaboration & Support
  - Success Metrics
  - Guiding Principles
Removed sections: None (initial creation)
Templates requiring updates:
  - .specify/templates/plan-template.md ✅ pending review
  - .specify/templates/spec-template.md ✅ pending review
  - .specify/templates/tasks-template.md ✅ pending review
Follow-up TODOs:
  - TODO(TEMPLATE_SYNC): Verify plan-template.md Constitution Check section aligns with new principles
  - TODO(TEMPLATE_SYNC): Update spec-template.md if new mandatory sections required
  - TODO(TEMPLATE_SYNC): Ensure tasks-template.md reflects Agent Skills requirement
-->

# Digital FTE Constitution

**Project Name:** Digital FTE - Autonomous Personal Assistant  
**Created:** February 2026  
**Hackathon Duration:** 6-8 Weeks (Phased Implementation)  
**Target Achievement:** Bronze → Silver → Gold → Platinum  
**Total Estimated Hours:** 60-80 hours

---

## PART I: FOUNDATIONAL PHILOSOPHY

---

## Core Principles

### I. Local-First Architecture

**Every data stored in local Obsidian vault (markdown files); No cloud databases or third-party storage; API calls only for reading (Gmail fetch) or controlled actions (send email); Encryption at rest for sensitive folders**

**Rationale:** Your bank statements, WhatsApp messages, and business data are private. They should never leave your machine unless absolutely necessary.

**Implementation:**
- All data stored in local Obsidian vault (markdown files)
- No cloud databases or third-party storage
- API calls only for reading (Gmail fetch) or controlled actions (send email)
- Encryption at rest for sensitive folders

---

### II. Human-in-the-Loop Safety

**AI can draft, but humans must decide on irreversible actions; The "Approval File" Pattern mandatory: AI creates file in /Pending_Approval/, Human reviews, Human approves (moves to /Approved/) OR rejects (moves to /Rejected/), Orchestrator executes approved actions only, Logs everything to /Logs/ for audit**

**Rationale:** AI can draft, but humans must decide on irreversible actions.

**The "Approval File" Pattern:**
1. AI detects need for sensitive action
2. Creates file in `/Pending_Approval/`
3. Human reviews (reads the file)
4. Human approves (moves to `/Approved/`) OR rejects (moves to `/Rejected/`)
5. Orchestrator executes approved actions only
6. Logs everything to `/Logs/` for audit

---

### III. Proactive, Not Reactive

**Traditional AI waits for prompts; This AI continuously monitors and acts autonomously; Example workflow: 8:00 AM auto-generates CEO briefing, Throughout day watches Gmail/WhatsApp for keywords, 6:00 PM drafts social media posts, 11:00 PM audits bank transactions, 24/7 ready to act on detected events**

**Traditional AI:** Waits for you to type prompts  
**This AI:** Continuously monitors and acts autonomously

**Example Workflow:**
- **8:00 AM:** Auto-generates CEO briefing (revenue, bottlenecks, suggestions)
- **Throughout day:** Watches Gmail, WhatsApp for keywords ("urgent", "invoice", "payment")
- **6:00 PM:** Drafts social media posts for approval
- **11:00 PM:** Audits bank transactions, flags unusual spending
- **24/7:** Ready to act on detected events

---

### IV. All AI Functionality = Agent Skills (NON-NEGOTIABLE)

**Every AI capability must be built as an Agent Skill; Reusable across workflows; Consistent behavior and outputs; Easy to update and maintain; Claude Code can invoke them efficiently; Makes the system auditable and predictable**

**Non-negotiable requirement:** Every AI capability must be built as an Agent Skill.

**Why Agent Skills?**
- Reusable across workflows
- Consistent behavior and outputs
- Easy to update and maintain
- Claude Code can invoke them efficiently
- Makes the system auditable and predictable

**Examples:**
- `email-processing` skill — reads and categorizes emails
- `invoice-generation` skill — creates invoice from client data
- `ceo-briefing` skill — generates weekly business report
- `social-media-scheduling` skill — drafts and schedules posts

---

### V. Fail-Safe by Design

**Default to dry-run mode (DRY_RUN=true); Retry logic for transient errors (network timeouts); Never auto-retry payment APIs; Watchdog process monitors and restarts crashed watchers; Graceful degradation (if Gmail API fails, queue emails locally)**

**Murphy's Law:** Anything that can go wrong, will go wrong.

**Implementation:**
- Default to dry-run mode (`DRY_RUN=true`)
- Retry logic for transient errors (network timeouts)
- Never auto-retry payment APIs
- Watchdog process monitors and restarts crashed watchers
- Graceful degradation (if Gmail API fails, queue emails locally)

---

## PART II: ARCHITECTURAL PRINCIPLES

---

## System Architecture Overview

### The Five-Layer Model

```
┌─────────────────────────────────────────────────────────────┐
│                    EXTERNAL WORLD                           │
│   Gmail  │  WhatsApp  │  Banks  │  Social Media  │  Files  │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│              PERCEPTION LAYER (The "Senses")                │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐        │
│  │ Gmail Watcher│ │WhatsApp Watch│ │Finance Watcher│        │
│  │  (Python)    │ │ (Playwright) │ │   (Python)   │        │
│  └──────┬───────┘ └──────┬───────┘ └──────┬───────┘        │
│         └────────────────┼────────────────┘                 │
│                          ▼                                  │
│              Creates .md files in /Needs_Action/            │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│           MEMORY LAYER (The "Brain Storage")                │
│                   OBSIDIAN VAULT (Local)                    │
│  /Needs_Action/ │ /Plans/ │ /Pending_Approval/              │
│  /Approved/ │ /Done/ │ /Logs/ │ Dashboard.md                │
│  Company_Handbook.md │ Business_Goals.md                    │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│         REASONING LAYER (The "Decision Maker")              │
│                     CLAUDE CODE                             │
│  Read vault → Analyze → Plan → Write approval               │
│  Invokes Agent Skills for all AI functionality              │
│  Output: Plan.md files, approval requests                   │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│      AGENT SKILLS LAYER (The "Specialized Workers")         │
│  email-processing │ invoice-generation │ ceo-briefing       │
│  social-media-scheduling │ file-triage │ payment-draft      │
│  All AI functionality lives here as reusable skills         │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│           ACTION LAYER (The "Hands")                        │
│                    MCP SERVERS                              │
│  Email MCP │ Browser MCP │ Calendar MCP │ Social MCP        │
│  Odoo MCP (Gold) │ Cloud Bridge (Platinum)                  │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow: From Event to Action

**Scenario:** Client sends WhatsApp message: "Can you send the invoice?"

1. **PERCEPTION** → WhatsApp Watcher detects keyword "invoice"
2. **MEMORY** → Creates `/Needs_Action/WHATSAPP_client_a_2026-02-10.md`
3. **REASONING** → Orchestrator triggers Claude Code
4. **AGENT SKILL** → `invoice-generation` skill builds the invoice
5. **APPROVAL** → Creates `/Pending_Approval/EMAIL_invoice_client_a.md`
6. **HUMAN** → Reviews and moves to `/Approved/`
7. **ACTION** → Email MCP sends invoice
8. **LOGGING** → Action logged to `/Logs/2026-02-10.json`

---

## PART III: LEGAL & ETHICAL GUIDELINES

---

## Legal Warnings

### WhatsApp Automation Disclaimer

> ⚠️ **CRITICAL WARNING:** Using Playwright to automate WhatsApp Web may violate WhatsApp's Terms of Service (Section 4a). WhatsApp can ban your account if automation is detected.
>
> **Safer Alternative:** Use the official **WhatsApp Business API** (cloud.whatsapp.com) instead of Playwright automation. The Business API is designed for programmatic access and is officially supported.
>
> **Using Playwright is at your own risk.** This project uses it only for educational/hackathon purposes. Always check the latest ToS before using in production.

### Social Media Rate Limits & ToS
- **Facebook/Instagram:** Meta Graph API has rate limits (200 calls/hour per user). Respect them.
- **Twitter/X:** API v2 has tiered access. Free tier has limited posts per month.
- **LinkedIn:** Official API required for automated posting. Playwright automation violates LinkedIn ToS.

### Banking Automation
> ⚠️ Never automate actual payment execution without multiple layers of human approval. Bank APIs vary by provider. Always use official APIs (not browser automation) for financial actions.

---

## Ethical Guidelines

### Responsible Automation
- ✅ Disclose AI involvement in emails (add "AI-assisted" note to signature)
- ✅ Respect "opt-out" requests from contacts
- ✅ Never use AI for deceptive purposes
- ✅ Review AI decisions weekly to catch drift
- ❌ Don't automate emotional/sensitive communications
- ❌ Don't use AI for legal/medical decisions

### When Should AI NOT Act Autonomously?
- Emotional contexts: Condolence messages, conflict resolution
- Legal matters: Contract signing, legal advice
- Medical decisions: Health-related actions
- Financial edge cases: Unusual transactions, new recipients, large amounts
- Irreversible actions: Anything that cannot be easily undone

### Data Minimization
- Only collect data necessary for tasks
- Delete chat logs older than 90 days
- Never share user data with third parties
- Encrypt vault if containing financial data

---

## PART IV: DEVELOPMENT STANDARDS

---

## Technical Standards

### Vault Folder Structure

```
~/AI_Employee_Vault/
├── Dashboard.md                  # Real-time status
├── Company_Handbook.md           # AI behavior rules
├── Business_Goals.md             # KPIs & targets
├── README.md                     # Setup instructions
├── MANUAL_WORKFLOW.md            # Bronze workflow guide
├── .env                          # Secrets (NEVER commit)
├── .env.example                  # Template (commit this)
├── .gitignore                    # Git exclusions
├── /Needs_Action/                # Incoming tasks
├── /Plans/                       # AI action plans
├── /Pending_Approval/            # Human decisions needed
├── /Approved/                    # Ready to execute
├── /Rejected/                    # Declined actions
├── /In_Progress/                 # Currently executing
│   ├── /Cloud/                   # Claimed by cloud agent
│   └── /Local/                   # Claimed by local agent
├── /Done/                        # Completed & archived
├── /Logs/                        # Audit trail (JSON)
├── /Briefings/                   # Weekly CEO reports
├── /Accounting/                  # Financial data
├── /Templates/                   # Document templates
├── /Contacts/                    # Client information
├── /Skills/                      # Agent Skills (ALL AI functionality)
│   ├── email-processing/
│   ├── invoice-generation/
│   ├── ceo-briefing/
│   ├── social-media-scheduling/
│   ├── file-triage/
│   └── payment-draft/
├── /Drop/                        # Files to be processed
└── /Scripts/                     # Automation code
    ├── watchers/                 # Gmail, WhatsApp, Filesystem
    ├── orchestrator.py           # Master coordinator
    ├── watchdog.py               # Process health monitor
    ├── setup/                    # One-time setup scripts
    └── mcp/                      # MCP servers
```

### File Naming Convention
- **Timestamps:** ISO 8601 format (`2026-01-07T10:30:00Z`)
- **Action files:** `ACTION_TYPE_description_timestamp.md`
- **Example:** `EMAIL_invoice_client_a_2026-01-07.md`

### YAML Frontmatter Schema

**All task files must include:**
```yaml
---
type: email | whatsapp_message | payment | social_post | file_drop
created: 2026-02-10T14:30:00Z
status: pending | in_progress | approved | completed
priority: low | normal | high | urgent
---
```

### Coding Standards

**Python Code:**
- Follow PEP 8 style guide
- Type hints mandatory for all functions
- Docstrings required for all classes/functions
- Use `logging` module (no `print()` statements in production)
- All secrets in `.env` files (never hardcoded)

**Agent Skills:**
- Always reference `Company_Handbook.md` for behavior rules
- Use structured output formats (YAML frontmatter in markdown)
- Include completion signals (`<promise>TASK_COMPLETE</promise>`)
- Request human approval via file creation, not console prompts
- Each skill must have a `SKILL.md` describing its purpose and usage

---

## Security & Privacy Guardrails

### Credential Management
```bash
# .env file structure (NEVER commit to Git)
VAULT_PATH=~/AI_Employee_Vault
DRY_RUN=true  # Set to false ONLY after thorough testing

# Gmail API
GMAIL_CLIENT_ID=your_client_id
GMAIL_CLIENT_SECRET=your_client_secret
GMAIL_TOKEN_PATH=~/.gmail_token.json

# WhatsApp (if using - see legal warning above)
WHATSAPP_SESSION_PATH=/secure/local/path/.whatsapp_session

# Banking (if applicable)
BANK_API_TOKEN=your_token

# Social Media
FACEBOOK_ACCESS_TOKEN=your_token
TWITTER_API_KEY=your_key
TWITTER_API_SECRET=your_secret
ODOO_URL=http://localhost:8069
ODOO_DB=your_db
ODOO_USERNAME=admin
ODOO_PASSWORD=your_password
```

### Action Authorization Matrix

| Action | Auto-Execute | Requires Approval |
|--------|--------------|-------------------|
| Read emails | ✅ Yes | ❌ No |
| Draft replies | ✅ Yes (known contacts) | ❌ No |
| Send emails | ❌ No | ✅ Always |
| Read WhatsApp | ✅ Yes | ❌ No |
| Draft WhatsApp reply | ✅ Yes | ❌ No |
| Send WhatsApp message | ❌ No | ✅ Always |
| Create invoice (draft) | ✅ Yes | ❌ No |
| Send invoice | ❌ No | ✅ Always |
| Post to social media | ❌ No | ✅ Always |
| Schedule social post | ✅ Yes (draft) | ❌ No |
| Log transactions | ✅ Yes | ❌ No |
| Make payments | ❌ NEVER AUTO | ✅ + 2FA always |
| Delete files | ❌ No | ✅ Always |

### Audit Requirements
Every action must log to `/Logs/YYYY-MM-DD.json`:
```json
{
  "timestamp": "2026-01-07T10:30:00Z",
  "action_type": "email_send",
  "actor": "claude_code",
  "skill_used": "email-processing",
  "target": "client@example.com",
  "parameters": {"subject": "Invoice #123"},
  "approval_status": "approved",
  "approved_by": "human",
  "result": "success"
}
```

### Rate Limiting
- Emails: Max 10/hour
- Payments: Max 3/day, always require fresh approval
- Social posts: Max 20/day
- API calls: Respect per-service limits

### Secrets Never Leave Local Machine
For Platinum tier (Cloud/Local hybrid):
- ❌ Banking credentials NEVER on cloud
- ❌ WhatsApp session NEVER on cloud
- ❌ Payment tokens NEVER on cloud
- ✅ Cloud can only draft, not execute sensitive actions

---

## Quality Standards

### Definition of Done (DoD)
A feature is "done" when:
- [ ] Code passes dry-run testing without errors
- [ ] HITL approval workflow tested manually
- [ ] Error handling implemented (try/except blocks)
- [ ] Audit logging added (includes `skill_used` field)
- [ ] AI functionality built as named Agent Skill
- [ ] Documented in README.md
- [ ] Committed to Git with descriptive message

### Code Review Checklist
- [ ] No hardcoded credentials (check for API keys, passwords)
- [ ] All external calls have retry logic
- [ ] Logging statements added for debugging
- [ ] File paths use `Path()` from `pathlib` (not string concatenation)
- [ ] Type hints present on function signatures
- [ ] Docstrings explain what/why, not just how
- [ ] DRY_RUN mode supported

---

## Collaboration & Support

### Weekly Research Meetings
- **When:** Every Wednesday, 10:00 PM (Pakistan Standard Time)
- **Where:** Zoom (Meeting ID: 871 8870 7642)
- **Agenda:**
  - Share progress updates (what worked, what didn't)
  - Demo one working feature
  - Discuss blockers and solutions
  - Learn from peers' approaches

### Help & Support
- **Technical Issues:** Post in hackathon Discord/Slack
- **Claude Code Questions:** https://agentfactory.panaversity.org
- **Architecture Decisions:** Ask during Wednesday meetings
- **Security Concerns:** Email faculty immediately
- **Hackathon Submission Form:** https://forms.gle/JR9T1SJq5rmQyGkGA

---

## Success Metrics (Self-Assessment)

At project end, evaluate:

| Metric | Target | Actual |
|--------|--------|--------|
| Watcher uptime | >95% | ___ |
| False approvals triggered | <2% | ___ |
| Tasks completed autonomously | >80% | ___ |
| Security incidents | 0 | ___ |
| All AI in Agent Skills | 100% | ___ |
| Would you run this 24/7? | Yes/No | ___ |

### Success Criteria (Self-Assessment)

At project completion, you should be able to answer "YES" to:

- [ ] **Autonomy:** Can the AI complete a 3-step task (detect → plan → execute) without my intervention?
- [ ] **Safety:** Has the AI NEVER executed a payment/email without my approval?
- [ ] **Reliability:** Have the watchers run for 7+ consecutive days without manual restarts?
- [ ] **Practicality:** Would I trust this system to run while I'm on vacation for a week?
- [ ] **Auditability:** Can I review the last 30 days of AI actions in under 10 minutes?
- [ ] **Skills:** Is all AI functionality implemented as named Agent Skills?

---

## Guiding Principles (When in Doubt)

1. **Privacy First:** If it touches personal data, keep it local.
2. **Human Decides:** If it's irreversible, require approval.
3. **Fail Loudly:** Better to alert than fail silently.
4. **Simplicity Wins:** Markdown files > complex databases.
5. **Iterate Fast:** Working prototype > perfect plan.
6. **Skills Always:** Every AI function = an Agent Skill.
7. **Secrets Secure:** No credential ever enters Git or cloud without explicit decision.

---

## Governance

**Amendment Procedure:** Constitution amendments require documentation of rationale, impact analysis on existing features, and migration plan if changes affect implemented functionality.

**Versioning Policy:** Semantic versioning (MAJOR.MINOR.PATCH):
- MAJOR: Backward incompatible governance/principle removals or redefinitions
- MINOR: New principle/section added or materially expanded guidance
- PATCH: Clarifications, wording, typo fixes, non-semantic refinements

**Compliance Review:** All PRs and code reviews must verify compliance with constitution principles. Complexity must be justified against Principle IV (Agent Skills) and Principle I (Local-First).

**Version**: 1.0.0 | **Ratified**: 2026-02-20 | **Last Amended**: 2026-02-20

---

## Signature & Commitment

By building this project, I commit to:
- Following these architectural principles
- Prioritizing security over convenience
- Building all AI functionality as Agent Skills
- Sharing learnings with the community
- Building responsibly and ethically

**Developer:** Ahmed Raza  
**Date Started:** 2026-02-20  
**Target Completion:** ___________  
**Tier Goal:** [Bronze / Silver / Gold / Platinum]

---

**Remember:** This isn't just a hackathon project — it's a prototype of how we'll work with AI in 2026. Build something you'd trust with your own business. 🚀
