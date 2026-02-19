# Technical Research: Digital FTE - Autonomous Personal AI Employee

**Feature**: 1-digital-fte-system  
**Date**: 2026-02-20  
**Purpose**: Resolve all technical unknowns and document decisions with rationale

---

## Research Task 1: Python Version and Dependencies

**Decision**: Python 3.13+  
**Rationale**: Latest stable version with improved type hints, performance optimizations, and long-term support. All required libraries (google-auth-oauthlib, google-api-python-client, playwright, watchdog) support Python 3.13.  
**Alternatives Considered**: 
- Python 3.11: LTS but missing latest features
- Python 3.12: Good middle ground but 3.13 preferred for new projects

**Required Packages**:
```
google-auth-oauthlib>=1.2.0
google-api-python-client>=2.118.0
playwright>=1.40.0
watchdog>=4.0.0
python-dotenv>=1.0.0
requests>=2.31.0
```

---

## Research Task 2: Node.js Version for MCP Servers

**Decision**: Node.js 24+  
**Rationale**: Latest LTS with improved async performance, native fetch API, and best MCP SDK compatibility. Required for running Email MCP, Browser MCP, and Odoo MCP servers.  
**Alternatives Considered**:
- Node.js 20 LTS: Stable but missing latest features
- Node.js 22: Good alternative if 24 has compatibility issues

---

## Research Task 3: Gmail API Authentication Flow

**Decision**: OAuth 2.0 with token refresh  
**Rationale**: Industry standard for Gmail integration. Provides secure, revocable access without storing passwords. Token refresh ensures continuous operation.  
**Implementation**:
1. Create OAuth 2.0 credentials in Google Cloud Console
2. Download `gmail_credentials.json` (never commit)
3. Run authorization script to generate `~/.gmail_token.json`
4. Token auto-refreshes via google-auth library

**Scopes Required**:
- `https://www.googleapis.com/auth/gmail.readonly`
- `https://www.googleapis.com/auth/gmail.send`

---

## Research Task 4: WhatsApp Integration Approach

**Decision**: Playwright for hackathon, WhatsApp Business API for production  
**Rationale**: 
- Playwright: Quick setup for hackathon/demo, but may violate ToS
- Business API: Official, production-safe, but requires business verification

**Hackathon Approach**: Use Playwright with persistent session storage, acknowledge ToS risk per constitution Section 3.1  
**Production Approach**: Migrate to WhatsApp Business API (cloud.whatsapp.com)

---

## Research Task 5: LinkedIn API Integration

**Decision**: LinkedIn Marketing Developer Platform API  
**Rationale**: Official API, ToS-compliant, supports programmatic posting  
**Setup**:
1. Create app at https://www.linkedin.com/developers/
2. Request `w_member_social` permission
3. OAuth 2.0 flow for access token
4. POST to `/ugcPosts` endpoint

**Rate Limits**: 50 posts per 24 hours per user (sufficient for use case)

---

## Research Task 6: Social Media API Best Practices

**Facebook/Instagram (Meta Graph API)**:
- Rate limit: 200 calls/hour per user
- Requires Facebook Page and Instagram Business account
- Two-step process: create media container → publish

**Twitter/X API v2**:
- Free tier: 1,500 tweets/month
- Requires developer account approval
- OAuth 1.0a or OAuth 2.0 authentication

**Best Practice**: Implement rate limit tracking in social-media-scheduling skill, queue posts if approaching limits

---

## Research Task 7: Odoo ERP Integration Pattern

**Decision**: JSON-RPC over XML-RPC for Odoo 19+  
**Rationale**: JSON-RPC is faster, more efficient, and preferred in Odoo 19+ documentation  
**Endpoint**: `http://localhost:8069/jsonrpc`  
**Methods**:
- `/jsonrpc` for all RPC calls
- Authenticate → get UID → execute methods

**Alternative**: XML-RPC (slower, more verbose, but works if JSON-RPC fails)

---

## Research Task 8: PM2 Process Management

**Decision**: PM2 for 24/7 process management  
**Rationale**: Industry standard for Node.js/Python process management, auto-restart, log aggregation, startup scripts  
**Configuration**:
- `autorestart: true`
- `max_restarts: 10` (prevent restart loops)
- `restart_delay: 5000` (5 seconds between restarts)
- Separate log files per process

**Alternative**: systemd (more complex, OS-specific)

---

## Research Task 9: File-Based State Management Pattern

**Decision**: Folder transition workflow  
**Rationale**: Simple, auditable, no database required, Git-compatible  
**Workflow**:
```
/Needs_Action/ → /Plans/ → /Pending_Approval/ → /Approved/ → /Done/
                      ↓
                  /Rejected/
```

**Claim Pattern**: Move to `/In_Progress/{agent}/` to prevent double-processing

---

## Research Task 10: Agent Skills Structure

**Decision**: SKILL.md folder pattern  
**Rationale**: Claude Code native format, version-controllable, human-readable  
**Structure**:
```
/Skills/{skill-name}/
└── SKILL.md
```

**SKILL.md Sections**:
- Purpose (one sentence)
- When to Use (trigger conditions)
- Inputs (list)
- Process (step-by-step)
- Outputs (file paths and formats)
- Example (brief I/O example)

---

## Research Task 11: Error Handling Strategy

**Decision**: Exponential backoff with circuit breaker  
**Rationale**: Prevents cascading failures, allows recovery time  
**Implementation**:
- Transient errors: Retry with backoff (1s, 2s, 4s, 8s, 16s) → max 5 attempts
- Authentication errors: Alert user, pause operations
- Payment errors: NEVER retry automatically
- Circuit breaker: Open after 5 consecutive failures, test recovery after 5 minutes

---

## Research Task 12: Security Best Practices for Credentials

**Decision**: .env files with file permissions  
**Rationale**: Separation from code, easy rotation, Git-excludable  
**Implementation**:
- `.env` file: 600 permissions (owner read/write only)
- `.env.example`: Commit template without values
- Never log credential values
- Rotate credentials quarterly

**Cloud Security** (Platinum):
- Cloud VM: Gmail credentials ONLY
- Local machine: WhatsApp, banking, payment credentials
- Never sync sensitive credentials to cloud

---

## Research Task 13: Rate Limiting Strategy

**Decision**: Per-service rate limits enforced in code  
**Rationale**: Prevents API bans, ensures fair usage  
**Limits**:
- Gmail: 10 emails/hour (well below 2,000/day limit)
- Social posts: 20/day combined (all platforms)
- Payments: 3/day maximum, always require fresh approval
- Claude Code invocations: 100/day (cost control)

**Implementation**: Track counts in Dashboard.md, pause if approaching limits

---

## Research Task 14: Audit Logging Format

**Decision**: Daily JSON files  
**Rationale**: Machine-parseable, append-friendly, easy to archive  
**Schema**:
```json
{
  "date": "2026-02-20",
  "actions": [
    {
      "timestamp": "2026-02-20T14:30:00Z",
      "action_type": "email_send",
      "actor": "claude_code",
      "skill_used": "email-processing",
      "target": "client@example.com",
      "approval_status": "approved",
      "approved_by": "human",
      "execution_status": "success",
      "revenue_impact": 1500.00
    }
  ]
}
```

---

## Research Task 15: Git Sync Strategy for Cloud/Local Hybrid

**Decision**: 5-minute cron sync with folder separation  
**Rationale**: Balances freshness with conflict avoidance  
**Cloud writes**: `/Needs_Action/`, `/Pending_Approval/`, `/Plans/`  
**Local writes**: `/Approved/`, `/Rejected/`, `/Done/`  
**Both write**: `/Logs/`, `/Dashboard.md` (low conflict risk)

**Cron Command**:
```bash
*/5 * * * * cd ~/AI_Employee_Vault && git pull --rebase && git add ... && git commit -m "Auto-sync" && git push
```

---

## Constitution Check (Post-Research)

| Principle | Compliance | Notes |
|-----------|------------|-------|
| I. Local-First Architecture | ✅ Pass | All data in local vault, cloud only for Gmail drafts |
| II. Human-in-the-Loop Safety | ✅ Pass | Approval file pattern enforced for all sensitive actions |
| III. Proactive, Not Reactive | ✅ Pass | Watchers + orchestrator enable continuous monitoring |
| IV. All AI Functionality = Agent Skills | ✅ Pass | All AI capabilities documented as SKILL.md files |
| V. Fail-Safe by Design | ✅ Pass | DRY_RUN default, exponential backoff, circuit breaker |

**GATE STATUS**: ✅ PASSED — All constitution principles satisfied

---

## Technology Summary Table

| Component | Technology | Version | Purpose |
|-----------|------------|---------|---------|
| Reasoning Engine | Claude Code | Latest | AI decision-making |
| Memory/GUI | Obsidian | v1.10.6+ | Local markdown vault |
| AI Functionality | Agent Skills | Latest | Packaged AI capabilities |
| Watchers | Python | 3.13+ | Event detection |
| Actions | Node.js MCP | v24+ | External integrations |
| Process Management | PM2 | Latest | 24/7 operation |
| Automation | Playwright | Latest | Web interactions |
| ERP (Gold tier) | Odoo Community | 19+ | Accounting/business |
| Email | Gmail API | v1 | Email reading/sending |
| Social (Silver+) | LinkedIn API | v2 | Business posting |
| Social (Gold) | Meta Graph API | v19.0 | Facebook/Instagram |
| Social (Gold) | Twitter API v2 | v2 | Twitter posting |

---

**Research Status**: ✅ COMPLETE  
**All NEEDS CLARIFICATION markers resolved**: Yes  
**Ready for Phase 1 Design**: Yes
