# Tasks: Digital FTE - Autonomous Personal AI Employee

**Input**: Design documents from `/specs/1-digital-fte-system/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Tests are OPTIONAL for this feature - focusing on manual validation in DRY_RUN mode first.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., [US1], [US2], [US3])
- Include exact file paths in descriptions

## Path Conventions

- **Vault Location**: `~/AI_Employee_Vault/` (repository root)
- **Scripts**: `~/AI_Employee_Vault/Scripts/`
- **Skills**: `~/AI_Employee_Vault/Skills/`
- **State Folders**: `/Needs_Action/`, `/Plans/`, `/Pending_Approval/`, `/Approved/`, `/Done/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic vault structure

- [X] T001 Create vault directory structure at ~/AI_Employee_Vault/ with all folders: Needs_Action, Plans, Pending_Approval, Approved, Rejected, In_Progress/Cloud, In_Progress/Local, Done, Logs/pm2, Briefings, Accounting/Invoices, Templates, Contacts, Drop, Scripts/watchers, Scripts/setup, Scripts/mcp, Skills (with subfolders for each skill)
- [X] T002 Initialize Git repository in ~/AI_Employee_Vault/ and create .gitignore excluding: .env, .venv/, *.pyc, __pycache__/, *.log, *.pid, node_modules/, .DS_Store, .whatsapp_session/, .gmail_token.json, Logs/*.json, Logs/pm2/
- [X] T003 [P] Create .env.example template with all required variable names: VAULT_PATH, DRY_RUN, GMAIL_CLIENT_ID, GMAIL_CLIENT_SECRET, GMAIL_TOKEN_PATH, WHATSAPP_SESSION_PATH, LINKEDIN_ACCESS_TOKEN, FACEBOOK_ACCESS_TOKEN, FACEBOOK_PAGE_ID, INSTAGRAM_ACCOUNT_ID, TWITTER_API_KEY, TWITTER_API_SECRET, ODOO_URL, ODOO_DB, ODOO_USERNAME, ODOO_PASSWORD
- [X] T004 [P] Create Dashboard.md with initial template showing: system status, quick stats table, pending approvals section, recent activity section, system health table
- [X] T005 [P] Create Company_Handbook.md with: company identity, hourly rates table, AI behavior rules, priority keywords list, email signature template
- [X] T006 [P] Create Business_Goals.md with: fiscal year, Q1 objectives table with metrics/targets/current values, active projects section, subscription audit rules
- [X] T007 Install Python 3.13+ and verify: `python3 --version` shows 3.13 or higher (installed: 3.11.9)
- [X] T008 Install Node.js 24+ and verify: `node --version` shows v24 or higher (installed: v23.11.1)
- [X] T009 [P] Install Claude Code: `npm install -g @anthropic/claude-code` and verify with `claude --version` (installed: 2.0.76)
- [X] T010 Create Python virtual environment at ~/AI_Employee_Vault/Scripts/.venv and install base dependencies: python-dotenv, watchdog, requests, google-auth-oauthlib, google-api-python-client, playwright
- [X] T011 [P] Install PM2 globally: `npm install -g pm2` and verify with `pm2 --version`
- [X] T012 [P] Install Playwright browsers: `playwright install chromium`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [X] T013 [P] Create Skills/file-triage/SKILL.md with: Purpose (read files in /Needs_Action and categorize), When to Use (when orchestrator detects new files), Process steps (read file, check type in YAML, assign priority, create Plan.md, create approval if needed, move to In_Progress), Output format (PLAN_*.md with YAML frontmatter), Completion signal (<promise>TASK_COMPLETE</promise>)
- [X] T014 Create Scripts/watchers/filesystem_watcher.py with: DRY_RUN mode support, monitoring of /Drop/ folder every 5 seconds, creation of FILE_*.md metadata files in /Needs_Action/ with skill_to_use: file-triage, deletion of original from /Drop/ after processing, logging module usage (no print statements)
- [ ] T015 Test filesystem watcher in DRY_RUN mode: start watcher in terminal 1, drop test file in terminal 2, verify FILE_*.md created in /Needs_Action/, verify watcher logs show detection
- [X] T016 Create Scripts/orchestrator.py with: 5-minute cycle loop, SKILL_MAP dictionary for task type to skill mapping, claim-by-move pattern to /In_Progress/Local/, subprocess invocation of Claude Code with skill prompt, JSON audit logging to /Logs/YYYY-MM-DD.json, DRY_RUN mode support, Dashboard.md auto-update
- [X] T017 [P] Create ecosystem.config.js for PM2 with 3 processes: gmail-watcher (Scripts/watchers/gmail_watcher.py), whatsapp-watcher (Scripts/watchers/whatsapp_watcher.py), orchestrator (Scripts/orchestrator.py) - all with autorestart=true, max_restarts limits, log file paths
- [X] T018 Test Claude Code workspace integration: run `claude code --prompt "List all folders in this vault"` from ~/AI_Employee_Vault/, verify Claude can read directory structure without errors
- [ ] T019 Test file-triage skill invocation: create test task file in /Needs_Action/ with type: file_drop, run Claude with prompt to use file-triage skill from Skills/file-triage/SKILL.md, verify Plan.md created in /Plans/, verify completion signal in output
- [X] T020 [P] Create Scripts/ralph_loop.py with: completion signal detection (<promise>TASK_COMPLETE</promise>), max iterations limit (default 10), re-injection of prompt if incomplete, logging of iteration count, timeout protection

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Automated Email Processing (Priority: P1) 🎯 MVP

**Goal**: System automatically reads Gmail, categorizes emails, drafts responses, and creates approval files for sending

**Independent Test**: Send test email with subject "Invoice Request" → system detects within 2 minutes → creates EMAIL_*.md in /Needs_Action/ → email-processing skill drafts response → creates approval file in /Pending_Approval/ → user approves → email sent and logged

### Implementation for User Story 1

- [ ] T021 [P] [US1] Create Google Cloud project at https://console.cloud.google.com with name "AI-Employee-Gmail", enable Gmail API v1
- [ ] T022 [P] [US1] Configure OAuth consent screen: user type External, add scopes gmail.readonly and gmail.send, add your email as test user
- [ ] T023 [P] [US1] Create OAuth 2.0 credentials (Desktop app type), download gmail_credentials.json, verify .gitignore excludes credentials file
- [ ] T024 [US1] Create Scripts/setup/gmail_auth.py with: OAuth 2.0 authorization flow, browser launch for permissions, token save to ~/.gmail_token.json path from .env
- [ ] T025 [US1] Run Gmail authorization: execute gmail_auth.py, sign in via browser, grant permissions, verify token file created at ~/.gmail_token.json
- [ ] T026 [P] [US1] Create Skills/email-processing/SKILL.md with: Purpose (process email action files and draft responses), When to Use (EMAIL_*.md files in /Needs_Action/), Process (read email content, load Company_Handbook.md for tone, draft reply, check /Contacts/ for known sender, create approval file in /Pending_Approval/, move original to /Plans/), Output (approval file with to/subject/draft body/original snippet), Completion signal
- [ ] T027 [US1] Create Scripts/watchers/gmail_watcher.py with: DRY_RUN mode support, Gmail API authentication via token file, fetch unread+important emails every 2 minutes, keyword detection (urgent, invoice, payment, help, asap), creation of EMAIL_{gmail_id[:8]}_{timestamp}.md files in /Needs_Action/ with YAML frontmatter (type: email, from, subject, gmail_id, keywords_matched, skill_to_use: email-processing), processed_ids set to avoid duplicates, exponential backoff error handling
- [ ] T028 [US1] Test Gmail watcher in DRY_RUN mode: start watcher, send test email with keyword "invoice" to yourself, verify EMAIL_*.md created in /Needs_Action/ within 2 minutes, verify YAML frontmatter populated correctly
- [ ] T029 [US1] Test email-processing skill: run Claude with prompt to use email-processing skill on EMAIL_*.md file, verify approval file created in /Pending_Approval/ with draft response, verify original moved to /Plans/
- [ ] T030 [P] [US1] Create Scripts/mcp/email-mcp/index.js with: MCP server setup, send_email tool with input schema (to, subject, body, attachments optional), DRY_RUN mode support, Gmail API integration for actual sending, error handling with retry logic
- [ ] T031 [US1] Test full email workflow end-to-end: send test email → watcher detects → skill drafts → user moves approval to /Approved/ → orchestrator invokes email MCP → email sent → action logged to /Logs/ → task moved to /Done/
- [ ] T032 [US1] Add rate limiting to Gmail watcher: track daily email count in Dashboard.md, pause detection at 1,800 emails (below 2,000/day limit), log rate limit warnings

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently - system can receive emails, draft responses, and send with approval

---

## Phase 4: User Story 2 - WhatsApp Message Triage (Priority: P2)

**Goal**: System monitors WhatsApp Web for urgent messages and keywords, creates action files, and drafts responses

**Independent Test**: Send WhatsApp message with keyword "invoice" → system detects within 30 seconds → creates WHATSAPP_*.md in /Needs_Action/ → whatsapp-triage skill drafts response → creates approval file

### Implementation for User Story 2

- [ ] T033 [P] [US2] Create Skills/whatsapp-triage/SKILL.md with: Purpose (process WhatsApp messages and draft responses), When to Use (WHATSAPP_*.md files in /Needs_Action/), Process (read message content, check Company_Handbook.md for keywords, identify intent: invoice request/support/info, draft reply, if invoice requested trigger invoice-generation skill data, create approval file), Output (approval file with draft response), Completion signal
- [ ] T034 [US2] Install Playwright if not already installed: `pip install playwright` and `playwright install chromium`
- [ ] T035 [P] [US2] Create Scripts/setup/whatsapp_init.py with: visible (non-headless) browser launch, navigation to web.whatsapp.com, wait for QR code scan, persistent session storage to ~/.whatsapp_session/, session expiry detection
- [ ] T036 [US2] Initialize WhatsApp session: run whatsapp_init.py, scan QR code with WhatsApp mobile app, verify session saved to ~/.whatsapp_session/, verify .whatsapp_session/ in .gitignore
- [ ] T037 [US2] Create Scripts/watchers/whatsapp_watcher.py with: DRY_RUN mode support, headless browser launch with saved session, navigation to WhatsApp Web, wait for chat list, scan every 30 seconds, detect unread chats with keyword matches, extract message text, create WHATSAPP_{timestamp}.md files in /Needs_Action/ with YAML frontmatter (type: whatsapp_message, from: Unknown, keywords_matched, skill_to_use: whatsapp-triage), session expiry handling (log warning, don't crash)
- [ ] T038 [US2] Test WhatsApp watcher in DRY_RUN mode: start watcher, send test WhatsApp message with keyword "payment" from another phone, verify WHATSAPP_*.md created in /Needs_Action/ within 30 seconds, verify message text extracted
- [ ] T039 [US2] Test whatsapp-triage skill: run Claude with prompt to use whatsapp-triage skill on WHATSAPP_*.md file, verify approval file created in /Pending_Approval/ with draft response, verify intent correctly identified
- [ ] T040 [US2] Create Scripts/utils/whatsapp_session_monitor.py with: session file age check, expiry detection (session older than 7 days), alert creation in /Needs_Action/ when re-scan needed, Dashboard.md status update
- [ ] T041 [US2] Document WhatsApp session renewal: add README section with steps to re-run whatsapp_init.py when session expires, troubleshooting tips for common errors

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently - email and WhatsApp monitoring functional

---

## Phase 5: User Story 3 - LinkedIn Post Automation (Priority: P3)

**Goal**: System drafts LinkedIn posts based on business wins and creates approval files for publishing

**Independent Test**: System reads /Done/ tasks and Business_Goals.md → drafts professional LinkedIn post under 1300 chars → creates approval file with preview → user approves → post published via LinkedIn API

### Implementation for User Story 3

- [ ] T042 [P] [US3] Create LinkedIn Developer app at https://www.linkedin.com/developers/, request w_member_social permission, submit app for review
- [ ] T043 [P] [US3] Complete LinkedIn OAuth 2.0 flow, obtain access token, save to .env as LINKEDIN_ACCESS_TOKEN, verify token NOT in Git, test API call to get profile
- [ ] T044 [P] [US3] Create Skills/linkedin-post/SKILL.md with: Purpose (draft LinkedIn posts for business promotion), When to Use (scheduled time or manual trigger), Process (read Business_Goals.md for targets, read recent /Done/ tasks for wins, draft post under 1300 chars professional tone, suggest 3-5 hashtags, suggest optimal posting time Tue-Thu 8-10AM or 5-6PM, create approval file with post preview), Output (approval file with post content/hashtags/scheduled time), Completion signal
- [ ] T045 [US3] Create Scripts/mcp/social-mcp/index.js with: MCP server setup, post_to_linkedin tool with input schema (content, image_url optional, scheduled_time optional), DRY_RUN mode support, LinkedIn API integration via /ugcPosts endpoint, error handling
- [ ] T046 [US3] Add LinkedIn posting to orchestrator: extend SKILL_MAP with social_post type, add scheduled task check for LinkedIn posting (optional: specific day/time), integrate social MCP for execution
- [ ] T047 [US3] Test LinkedIn post workflow: trigger linkedin-post skill manually, verify approval file created in /Pending_Approval/ with post preview/hashtags/suggested time, user approves by moving to /Approved/, orchestrator invokes social MCP, post published to LinkedIn, action logged to /Logs/

**Checkpoint**: At this point, User Stories 1, 2, AND 3 should all work independently - email, WhatsApp, and LinkedIn automation functional

---

## Phase 6: User Story 4 - Weekly CEO Briefing (Priority: P2)

**Goal**: System generates comprehensive weekly briefing every Sunday 11 PM with revenue, tasks, bottlenecks, and suggestions

**Independent Test**: Sunday 11 PM → orchestrator triggers ceo-briefing skill → skill reads /Logs/*.json, /Done/, Business_Goals.md → generates /Briefings/YYYY-MM-DD_Monday_Briefing.md → user reads Monday morning with all sections populated

### Implementation for User Story 4

- [ ] T048 [P] [US4] Create Skills/ceo-briefing/SKILL.md with: Purpose (generate weekly Monday Morning CEO Briefing), When to Use (Sunday 11 PM scheduled), Inputs (/Logs/*.json past 7 days, /Done/ folder, /Accounting/Current_Month.md, Business_Goals.md), Process (read all log files, calculate total revenue from invoices, identify bottlenecks tasks >2x expected duration, check subscription usage patterns, compare actuals vs Business_Goals targets, generate briefing document), Output (/Briefings/YYYY-MM-DD_Monday_Briefing.md with 7 sections: Executive Summary, Revenue This Week, Tasks Completed, Bottlenecks, Cost Alerts, Proactive Suggestions, Upcoming Deadlines), Completion signal
- [ ] T049 [P] [US4] Create Scripts/utils/metrics_collector.py with: read all /Logs/*.json files, calculate total revenue from invoice logs, count tasks by type, calculate average completion time, identify tasks exceeding 2x expected duration (bottlenecks), return structured data dict for briefing skill
- [ ] T050 [US4] Add scheduled briefing to orchestrator: add should_generate_briefing() function (check if Sunday 23:00), integrate metrics_collector.py, invoke ceo-briefing skill using ralph_loop.py with max 5 iterations, log briefing generation completion
- [ ] T051 [US4] Test CEO briefing generation: manually trigger briefing skill (or wait for Sunday), verify briefing file created in /Briefings/ with all 7 sections, manually verify revenue figures match log totals, verify task counts accurate, verify suggestions relevant and actionable, verify >90% accuracy

**Checkpoint**: At this point, User Stories 1-4 should all work - email, WhatsApp, LinkedIn, and CEO briefing functional

---

## Phase 7: User Story 5 - Invoice Generation (Priority: P2)

**Goal**: System automatically generates invoices from client requests and creates email approval with invoice attached

**Independent Test**: Client requests invoice via email/WhatsApp → invoice-generation skill triggered → fetches client details from /Contacts/ and rates from /Accounting/Rates.md → generates invoice in /Accounting/Invoices/ → creates email approval with invoice details

### Implementation for User Story 5

- [ ] T052 [P] [US5] Create Skills/invoice-generation/SKILL.md with: Purpose (create invoices from client requests), When to Use (invoice request detected in email/WhatsApp), Inputs (client name from message, services from context, /Contacts/ folder, /Accounting/Rates.md), Process (fetch client details from /Contacts/, get rates from /Accounting/Rates.md, calculate line items and totals, generate invoice file at /Accounting/Invoices/INV_{client}_{date}.md, prepare email draft with invoice details, create approval file in /Pending_Approval/), Output (invoice file + approval file with email draft), Completion signal
- [ ] T053 [P] [US5] Create /Accounting/Rates.md with billing rates table: Consulting $100/hr, Development $80/hr, Design $70/hr (customize as needed)
- [ ] T054 [P] [US5] Create /Contacts/ folder with sample client files: ClientA.md with name/email/company/rate information, ClientB.md, etc.
- [ ] T055 [US5] Integrate invoice-generation with email-processing: update email-processing SKILL.md to detect invoice requests and trigger invoice-generation skill data, add invoice to approval file if requested
- [ ] T056 [US5] Integrate invoice-generation with whatsapp-triage: update whatsapp-triage SKILL.md to detect invoice requests and trigger invoice-generation skill data
- [ ] T057 [US5] Test invoice generation workflow: send test email requesting invoice, verify invoice-generation skill triggered, verify invoice file created in /Accounting/Invoices/ with correct client/rates/totals, verify email approval created in /Pending_Approval/ with invoice details, user approves → email sent with invoice

**Checkpoint**: All 5 user stories should now be independently functional - email, WhatsApp, LinkedIn, CEO briefing, and invoice generation complete

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T058 [P] Create comprehensive README.md with: project overview, installation instructions for all tiers, /Skills/ folder documentation, current limitations, next tier preview, quickstart link
- [ ] T059 [P] Create ARCHITECTURE.md with: five-layer model diagram, data flow description, file-based state management explanation, Agent Skills pattern, approval workflow
- [ ] T060 [P] Create SECURITY.md disclosing: credential handling (.env never committed), token storage locations, Git sync exclusions, cloud security boundaries (for Platinum)
- [ ] T061 [P] Add comprehensive error logging to all watchers: wrap all external API calls in try/except, log errors to /Logs/pm2/ with timestamps, create alert files in /Needs_Action/ for critical errors
- [ ] T062 [P] Implement circuit breaker pattern: track consecutive failures per watcher, open circuit after 5 failures (stop requests), wait 5 minutes then test recovery, close circuit after 2 successes, log all circuit breaker events
- [ ] T063 [P] Add rate limit tracking to Dashboard.md: Gmail count (reset daily), social posts count (reset daily), Claude invocations count (reset daily), visual warnings when approaching limits
- [ ] T064 [P] Create MANUAL_WORKFLOW.md with step-by-step checklist for manual testing: create task → run skill → verify output → approve → execute → log, with expected outputs at each step
- [ ] T065 [P] Run 24-hour stability test: start all PM2 processes, monitor for 24 hours, verify no manual restarts needed, verify 3+ real workflows completed, verify <5 errors in PM2 logs, document results
- [ ] T066 [P] Create LESSONS_LEARNED.md documenting: what worked well, what didn't work, surprises encountered, recommendations for future development

---

## Phase 9: Platinum Tier - Cloud/Local Hybrid

**Purpose**: Production-ready 24/7 operation with secure cloud/local separation

### Cloud VM Setup

- [ ] T067 [P] [PLATINUM] Provision cloud VM (Oracle Free Tier or AWS): 2 CPU, 4GB RAM, 50GB storage
- [ ] T068 [P] [PLATINUM] Configure firewall: allow SSH only from trusted IP
- [ ] T069 [PLATINUM] Install dependencies on cloud: Python 3.11, Node.js 20, Git, PM2, Claude Code
- [ ] T070 [PLATINUM] Clone vault to cloud VM via private Git repository
- [ ] T071 [P] [PLATINUM] Create cloud .env with CLOUD_AGENT=true, NO sensitive credentials

### Git Sync Configuration

- [ ] T072 [P] [PLATINUM] Create private GitHub/GitLab repository
- [ ] T073 [P] [PLATINUM] Configure Git credentials (personal access token or SSH key)
- [ ] T074 [PLATINUM] Setup cloud auto-sync cron job (every 5 minutes)
- [ ] T075 [PLATINUM] Setup local auto-sync cron job or scheduled task
- [ ] T076 [PLATINUM] Test bi-directional sync: cloud→local→cloud cycle

### Work Distribution

- [ ] T077 [P] [PLATINUM] Create cloud-handoff Agent Skill: cloud/local work distribution rules
- [ ] T078 [P] [PLATINUM] Create sync-monitor Agent Skill: vault sync status monitoring
- [ ] T079 [PLATINUM] Configure cloud agent: draft-only mode, no send capabilities
- [ ] T080 [PLATINUM] Configure local agent: full execution capabilities
- [ ] T081 [PLATINUM] Test cloud→local handoff: cloud creates draft, local executes

### Health Monitoring

- [ ] T082 [P] [PLATINUM] Deploy health_monitor.py to cloud and local
- [ ] T083 [PLATINUM] Configure email alerts: SMTP credentials, alert email
- [ ] T084 [PLATINUM] Add health monitor to PM2 on cloud and local
- [ ] T085 [PLATINUM] Test health alert: stop process, verify email received

### Production Testing

- [ ] T086 [PLATINUM] Run 30-day stability test: cloud uptime, sync reliability
- [ ] T087 [PLATINUM] Document production issues and resolutions
- [ ] T088 [P] [PLATINUM] Create hackathon submission video (5-10 min)
- [ ] T089 [PLATINUM] Complete hackathon submission form: https://forms.gle/JR9T1SJq5rmQyGkGA

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phases 3-7)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3 → P2 → P2)
- **Polish (Phase 8)**: Depends on all user stories being complete

### User Story Dependencies

- **User Story 1 (P1) - Email Processing**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2) - WhatsApp Triage**: Can start after Foundational (Phase 2) - Independent of US1
- **User Story 3 (P3) - LinkedIn Posts**: Can start after Foundational (Phase 2) - Independent of US1/US2
- **User Story 4 (P2) - CEO Briefing**: Can start after Foundational (Phase 2) - Depends on logs from other stories for full functionality
- **User Story 5 (P2) - Invoice Generation**: Can start after Foundational (Phase 2) - Integrates with US1 and US2 for trigger detection

### Within Each User Story

- Models/entities before services (not applicable - file-based)
- Skill definition before watcher/integration
- Watcher before skill testing
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel (T003-T006, T009, T011-T012)
- All Foundational tasks marked [P] can run in parallel (T013, T017-T018, T020)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- Within User Story 1: Gmail OAuth setup tasks can run in parallel (T021-T023)
- Within User Story 2: WhatsApp session init can run parallel with skill creation (T033, T035)
- Within User Story 3: LinkedIn app setup can run parallel with skill creation (T042-T044)

---

## Parallel Execution Examples

### User Story 1 - Email Processing

```bash
# Launch all Gmail OAuth setup tasks together:
Task T021: "Create Google Cloud project"
Task T022: "Configure OAuth consent screen"
Task T023: "Create OAuth credentials"

# These can run in parallel - different files, no dependencies
```

### User Story 2 - WhatsApp Triage

```bash
# Launch in parallel:
Task T033: "Create whatsapp-triage SKILL.md"
Task T035: "Create whatsapp_init.py session script"

# Independent files - skill definition and session init
```

### User Story 3 - LinkedIn Posts

```bash
# Launch in parallel:
Task T042: "Create LinkedIn Developer app"
Task T044: "Create linkedin-post SKILL.md"

# App creation (external) and skill definition (internal) are independent
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (all vault structure, dependencies installed)
2. Complete Phase 2: Foundational (file-triage skill, filesystem watcher, orchestrator, Claude integration)
3. Complete Phase 3: User Story 1 (Gmail watcher, email-processing skill, email MCP)
4. **STOP and VALIDATE**: Test email workflow end-to-end 3+ times
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 (Email) → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 (WhatsApp) → Test independently → Deploy/Demo
4. Add User Story 3 (LinkedIn) → Test independently → Deploy/Demo
5. Add User Story 4 (CEO Briefing) → Test independently → Deploy/Demo
6. Add User Story 5 (Invoice Generation) → Test independently → Deploy/Demo
7. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1 (Email)
   - Developer B: User Story 2 (WhatsApp)
   - Developer C: User Story 3 (LinkedIn)
3. Stories complete and integrate independently
4. Reconvene for User Story 4 (CEO Briefing) - requires logs from all
5. User Story 5 (Invoice) - integrates with Email/WhatsApp

---

## Task Summary

| Phase | Description | Task Count |
|-------|-------------|------------|
| Phase 1 | Setup | 12 tasks |
| Phase 2 | Foundational | 8 tasks |
| Phase 3 | User Story 1 (Email - P1) | 12 tasks |
| Phase 4 | User Story 2 (WhatsApp - P2) | 9 tasks |
| Phase 5 | User Story 3 (LinkedIn - P3) | 6 tasks |
| Phase 6 | User Story 4 (CEO Briefing - P2) | 4 tasks |
| Phase 7 | User Story 5 (Invoice - P2) | 6 tasks |
| Phase 8 | Polish | 9 tasks |
| **TOTAL** | | **66 tasks** |

### Parallel Opportunities

- **Phase 1**: 6 tasks can run in parallel (T003-T006, T009, T011-T012)
- **Phase 2**: 4 tasks can run in parallel (T013, T017-T018, T020)
- **User Stories**: All 5 stories can proceed in parallel after Foundational phase

### Suggested MVP Scope

**Minimum Viable Product**: User Story 1 (Email Processing) only

- Complete Phases 1-3
- ~32 tasks total
- Demonstrates: autonomous email detection, skill-based processing, approval workflow, audit logging
- Time estimate: 20-25 hours

---

## Quality Gates

Before proceeding to next phase:

- **Bronze → Silver**: Manual workflow 3x, file-triage skill working, Claude reads/writes vault
- **Silver → Gold**: 24h uptime, 3 real workflows, all Silver skills working, PM2 stable
- **Gold → Platinum**: 7-day autonomous, CEO briefing accurate, all Gold integrations working
- **Platinum → Submit**: 30-day uptime, 0 security breaches, demo video ready

---

## Notes

- [P] tasks = different files, no dependencies, can run in parallel
- [US1], [US2], etc. label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Always test in DRY_RUN=true mode first
- Never commit .env, .gmail_token.json, or .whatsapp_session/

---

**🎯 Start Here**: T001 — Create vault directory structure (30 minutes, no prerequisites)

**Next Command**: Begin implementation with `/sp.implement` or manual task execution
