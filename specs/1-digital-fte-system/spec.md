# Feature Specification: Digital FTE - Autonomous Personal AI Employee

**Feature Branch**: `1-digital-fte-system`
**Created**: 2026-02-20
**Status**: Draft
**Input**: User description: Build a local-first autonomous AI system that operates as a Digital Full-Time Equivalent (FTE), using Claude Code for reasoning, Obsidian for memory, Python watchers for perception, Agent Skills for all AI functionality, and MCP servers for external actions.

---

## Executive Summary

This feature delivers an autonomous AI assistant that proactively manages personal and business operations 24/7. The system monitors communication channels (email, WhatsApp), detects important events, takes intelligent actions with human approval for sensitive operations, and maintains complete audit trails. All AI capabilities are packaged as reusable Agent Skills, ensuring consistency and maintainability.

**Key Value Proposition**: Replace reactive chatbot interactions with proactive employee-like behavior—working while you sleep, handling routine tasks autonomously, and only interrupting for genuinely critical decisions.

**Target Users**: Freelancers, small business owners, consultants who want to automate routine business operations while maintaining full data ownership and privacy.

---

## User Scenarios & Testing

### User Story 1 - Automated Email Processing (Priority: P1) 🎯 MVP

**As a** business owner  
**I want** the system to automatically read, categorize, and draft responses to important emails  
**So that** I can focus on high-value decisions while routine correspondence is handled autonomously

**Why this priority**: Email is the primary communication channel for business. Automating email processing provides immediate time savings and demonstrates the core value of autonomous operation.

**Independent Test**: System can receive an invoice request email, draft an appropriate response, and create an approval file without any manual triggering.

**Acceptance Scenarios**:

1. **Given** an unread email arrives with subject "Invoice Request" from a known client  
   **When** the Gmail watcher detects it within 2 minutes  
   **Then** the system creates an action file in `/Needs_Action/` with proper categorization and priority

2. **Given** an action file exists in `/Needs_Action/`  
   **When** the orchestrator triggers the email-processing Agent Skill  
   **Then** the system drafts a response following Company Handbook tone rules and creates an approval file in `/Pending_Approval/`

3. **Given** a drafted email approval file exists in `/Pending_Approval/`  
   **When** the user moves the file to `/Approved/`  
   **Then** the system sends the email and logs the action to `/Logs/`

---

### User Story 2 - WhatsApp Message Triage (Priority: P2)

**As a** business owner  
**I want** the system to monitor WhatsApp for urgent messages and keywords like "invoice" or "payment"  
**So that** I never miss time-sensitive client communications

**Why this priority**: WhatsApp is increasingly used for business communication. Capturing urgent messages ensures responsiveness without constant manual monitoring.

**Independent Test**: System detects a WhatsApp message containing "Can you send the invoice?" and creates an appropriate action file for invoice generation.

**Acceptance Scenarios**:

1. **Given** a WhatsApp message arrives containing the keyword "invoice"  
   **When** the WhatsApp watcher scans within 30 seconds  
   **Then** the system extracts the message content and creates a WHATSAPP_*.md file in `/Needs_Action/`

2. **Given** a WhatsApp action file exists in `/Needs_Action/`  
   **When** the whatsapp-triage Agent Skill processes it  
   **Then** the system either drafts a response or triggers the invoice-generation skill based on message intent

---

### User Story 3 - LinkedIn Post Automation (Priority: P3)

**As a** business owner  
**I want** the system to draft and schedule LinkedIn posts based on business wins  
**So that** I maintain consistent social media presence without manual effort

**Why this priority**: Social media presence is important for business development but often neglected. Automated drafting with human approval balances consistency with brand control.

**Independent Test**: System reads recent completed tasks from `/Done/`, drafts a professional LinkedIn post, and creates an approval file with preview.

**Acceptance Scenarios**:

1. **Given** it's Monday morning (scheduled time)  
   **When** the social-media-scheduling Agent Skill runs  
   **Then** the system reads Business_Goals.md and recent `/Done/` tasks to identify shareable wins

2. **Given** a LinkedIn post draft is created in `/Pending_Approval/`  
   **When** the user approves by moving to `/Approved/`  
   **Then** the system posts to LinkedIn via official API and logs the action

---

### User Story 4 - Weekly CEO Briefing (Priority: P2)

**As a** business owner  
**I want** a comprehensive weekly briefing every Monday morning  
**So that** I have complete visibility into business performance, bottlenecks, and AI actions

**Why this priority**: Transparency and trust are critical for autonomous systems. The briefing ensures the user stays informed without needing to manually audit logs.

**Independent Test**: System generates a briefing document every Sunday 11 PM containing revenue summary, completed tasks, bottlenecks, and suggestions.

**Acceptance Scenarios**:

1. **Given** it's Sunday at 11:00 PM  
   **When** the orchestrator triggers the ceo-briefing Agent Skill  
   **Then** the system reads all log files from the past week and generates `/Briefings/YYYY-MM-DD_Monday_Briefing.md`

2. **Given** the briefing is generated  
   **When** the user reads it on Monday morning  
   **Then** it contains: total revenue, tasks completed autonomously, bottlenecks identified, and actionable suggestions

---

### User Story 5 - Invoice Generation from Client Requests (Priority: P2)

**As a** business owner  
**I want** the system to automatically generate invoices when clients request them  
**So that** billing happens promptly without manual intervention

**Why this priority**: Invoicing directly impacts cash flow. Automating this reduces delays and ensures consistent billing.

**Independent Test**: System receives a client request for invoice, fetches client details and rates, generates invoice PDF, and creates email approval.

**Acceptance Scenarios**:

1. **Given** a client requests an invoice via email or WhatsApp  
   **When** the invoice-generation Agent Skill is triggered  
   **Then** the system fetches client details from `/Contacts/` and rates from `/Accounting/Rates.md`

2. **Given** an invoice is generated in `/Accounting/Invoices/`  
   **When** the system creates an email approval file  
   **Then** the email includes the invoice as attachment and appropriate message

---

### Edge Cases

- **What happens when Gmail API is unavailable?** System queues emails locally and processes when connection is restored. User receives notification in Dashboard.md.
- **What happens when WhatsApp session expires?** System alerts user to re-scan QR code in Dashboard.md. Other watchers (Gmail, filesystem) continue operating.
- **What happens when Claude Code returns an error?** Task is logged with error details, queued for manual review in `/Needs_Action/`, and user is notified via Dashboard.md.
- **What happens when MCP server fails to send email?** System retries with exponential backoff (max 3 attempts). If still failing, creates manual notification and alerts user.
- **What happens when duplicate emails arrive?** System tracks processed Gmail IDs to avoid duplicate action files.
- **How does system handle conflicting approvals?** Only files physically moved to `/Approved/` are executed. Files in `/Pending_Approval/` cannot be executed.

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST monitor Gmail inbox every 2 minutes for new emails
- **FR-002**: System MUST detect priority keywords (urgent, invoice, payment, help, asap) in email subject/body
- **FR-003**: System MUST create markdown action files with YAML frontmatter for all detected events
- **FR-004**: System MUST invoke Agent Skills for all AI functionality (no inline prompts)
- **FR-005**: System MUST require human approval before sending emails, posting to social media, or making payments
- **FR-006**: System MUST log all actions to JSON audit files with timestamp, actor, skill_used, and result
- **FR-007**: System MUST update Dashboard.md with current status and pending approvals
- **FR-008**: System MUST generate weekly CEO briefing every Sunday at 11:00 PM
- **FR-009**: System MUST support dry-run mode (DRY_RUN=true) for all actions
- **FR-010**: System MUST implement retry logic for transient errors (network timeouts) with exponential backoff
- **FR-011**: System MUST NEVER auto-retry payment-related API failures
- **FR-012**: System MUST store all credentials in .env file, never in code or Git
- **FR-013**: System MUST enforce rate limits: 10 emails/hour, 20 social posts/day, 3 payments/day
- **FR-014**: System MUST use file-based state management (no databases) with folder transitions: `/Needs_Action/` → `/Plans/` → `/Pending_Approval/` → `/Approved/` → `/Done/`
- **FR-015**: System MUST run continuously via PM2 process management with auto-restart on failure

### Key Entities

- **Action File**: Markdown file with YAML frontmatter representing a task or event. Contains type, created timestamp, status, priority, and content. Moves through workflow folders.
- **Agent Skill**: Folder containing SKILL.md that provides structured instructions to Claude Code for a specific capability (e.g., email-processing, invoice-generation).
- **Approval File**: Action file in `/Pending_Approval/` awaiting human decision. Executed only when physically moved to `/Approved/`.
- **Audit Log**: JSON file per day containing timestamped records of all AI actions, approvals, and outcomes.
- **Vault**: Local Obsidian folder structure containing all system state, logs, templates, and Agent Skills.

---

## Success Criteria

### Measurable Outcomes

- **SC-001**: System processes 80%+ of detected tasks autonomously (without manual triggering) within 10 minutes of detection
- **SC-002**: Watcher processes maintain 95%+ uptime over 7 consecutive days (measured via PM2 logs)
- **SC-003**: Zero security incidents (no unauthorized data transmission, no credentials in Git, no cloud storage of sensitive data)
- **SC-004**: 100% of AI functionality implemented as named Agent Skills (verified by reviewing `/Skills/` folder)
- **SC-005**: User can review last 30 days of AI actions in under 10 minutes via audit logs
- **SC-006**: System generates at least 1 LinkedIn post per week (for Silver tier and above)
- **SC-007**: Weekly CEO briefing accuracy >90% (manually verified: all revenue figures correct, all bottlenecks identified)
- **SC-008**: Zero tasks lost during system operation (all `/Needs_Action/` files reach `/Done/`, `/Rejected/`, or remain in `/Pending_Approval/`)

---

## Assumptions

1. **User Environment**: User has Python 3.13+, Node.js 24+, and Git installed on their machine
2. **API Access**: User can obtain OAuth credentials for Gmail API, LinkedIn API, and other required services
3. **Vault Location**: User has write access to the designated vault directory (e.g., `~/AI_Employee_Vault/`)
4. **Claude Code Access**: User has valid Claude Code installation and API access
5. **Business Data**: User maintains client information and rate cards in structured format (or will migrate to `/Contacts/` and `/Accounting/`)
6. **Legal Acknowledgment**: User acknowledges WhatsApp Playwright automation may violate ToS and accepts responsibility (or will use official WhatsApp Business API)

---

## Out of Scope

- Building a graphical user interface (GUI) for the system
- Mobile app development
- Multi-user support (single-user only)
- Real-time collaboration features
- Custom database development (file-based only)
- Voice assistant integration
- Video call automation
- CRM system replacement (integrates with existing tools only)

---

## Dependencies

### External Services

- **Gmail API**: Required for email reading and sending (Silver tier+)
- **LinkedIn API**: Required for automated posting (Silver tier)
- **WhatsApp Business API** (recommended) or Playwright automation (Silver tier+)
- **Facebook/Instagram Graph API**: Required for social media posting (Gold tier)
- **Twitter/X API**: Required for Twitter posting (Gold tier)
- **Odoo ERP**: Required for invoice generation and accounting (Gold tier)

### Technical Dependencies

- **Claude Code**: Core reasoning engine
- **Obsidian**: Local markdown vault (v1.10.6+)
- **Python 3.13+**: Watcher scripts and orchestrator
- **Node.js 24+**: MCP servers
- **PM2**: Process management for 24/7 operation
- **Playwright**: Web automation (WhatsApp watcher)

---

## Non-Functional Requirements

### Performance

- **NFR-001**: Email detection latency <2 minutes from arrival to action file creation
- **NFR-002**: WhatsApp message detection latency <30 seconds
- **NFR-003**: Orchestrator loop completes within 5 minutes
- **NFR-004**: Agent Skill execution completes within 2 minutes for standard tasks

### Reliability

- **NFR-005**: System recovers automatically from transient network failures
- **NFR-006**: Circuit breaker activates after 5 consecutive failures to prevent cascading errors
- **NFR-007**: Graceful degradation: if one watcher fails, others continue operating

### Security

- **NFR-008**: All credentials stored in `.env` file with 600 permissions (owner read/write only)
- **NFR-009**: Sensitive folders (containing financial data) encrypted at rest
- **NFR-010**: No credentials ever committed to Git (enforced via `.gitignore`)
- **NFR-011**: Cloud agent (Platinum tier) cannot execute payments or access WhatsApp session

### Usability

- **NFR-012**: All approval files contain human-readable preview of action before execution
- **NFR-013**: Dashboard.md updated in real-time with system status and pending approvals
- **NFR-014**: Audit logs readable by humans (formatted JSON with clear field names)

---

## Tier Progression

### Bronze Tier (8-12 hours)
- Vault structure created
- Filesystem watcher operational
- Manual Claude Code triggering with file-triage skill
- Basic approval workflow tested

### Silver Tier (20-30 hours)
- Gmail API integration
- WhatsApp watcher (with ToS acknowledgment)
- Email MCP server
- LinkedIn posting via official API
- Orchestrator running continuously via PM2
- Agent Skills: email-processing, whatsapp-triage, linkedin-post

### Gold Tier (40+ hours)
- Odoo ERP integration
- Facebook/Instagram/Twitter posting
- CEO briefing automation
- Invoice generation
- Bank audit skill
- 7-day autonomous operation test

### Platinum Tier (60+ hours)
- Cloud/Local hybrid deployment
- Vault sync via Git every 5 minutes
- Claim-by-move pattern for cloud/local coordination
- Health monitoring and alerting
- 30-day production test

---

## Legal & Compliance Notes

- **WhatsApp Automation**: Using Playwright to automate WhatsApp Web may violate WhatsApp's Terms of Service. Users must acknowledge this risk or use the official WhatsApp Business API.
- **Social Media APIs**: All social media posting must use official APIs (LinkedIn Marketing API, Meta Graph API, Twitter API v2) to comply with platform Terms of Service.
- **Data Privacy**: System stores all data locally. Users are responsible for compliance with applicable data protection regulations (GDPR, CCPA, etc.).
- **Financial Actions**: Payment execution requires explicit human approval. System never auto-executes payments.

---

## Document Status

**Status**: Complete and ready for planning phase  
**Estimated Implementation Time**: 60-80 hours (8 weeks)  
**Complexity Level**: Intermediate to Advanced  
**Prerequisites**: Python, Node.js, basic API knowledge, command line comfort

---

**Remember**: Start with Bronze tier, validate thoroughly, then progress. Every AI function must be an Agent Skill. Build something you'd trust with your own business! 🚀
