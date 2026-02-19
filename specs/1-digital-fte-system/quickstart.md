# Quickstart: Digital FTE - Autonomous Personal AI Employee

**Feature**: 1-digital-fte-system  
**Date**: 2026-02-20  
**Purpose**: Get developers running in under 30 minutes

---

## Prerequisites

Before starting, ensure you have:

- [ ] **Python 3.13+**: `python3 --version`
- [ ] **Node.js 24+**: `node --version`
- [ ] **Git**: `git --version`
- [ ] **Claude Code**: `claude --version` (install: `npm install -g @anthropic/claude-code`)
- [ ] **Google Cloud Project**: For Gmail API (see Setup section)

---

## 5-Minute Setup (Bronze Tier Demo)

### Step 1: Clone and Initialize (2 minutes)

```bash
# Navigate to your workspace
cd ~/AI_Employee_Vault

# Verify structure
ls -la
# Should see: Dashboard.md, Company_Handbook.md, Business_Goals.md, .env.example, Skills/, Scripts/
```

### Step 2: Create .env File (1 minute)

```bash
cp .env.example .env
nano .env
```

**Minimum .env for Bronze:**
```bash
VAULT_PATH=~/AI_Employee_Vault
DRY_RUN=true
```

### Step 3: Install Python Dependencies (1 minute)

```bash
cd Scripts
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install python-dotenv watchdog
```

### Step 4: Test Filesystem Watcher (1 minute)

```bash
# Start watcher (terminal 1)
python3 watchers/filesystem_watcher.py

# Create test file (terminal 2)
echo "Test content" > Drop/test_file.txt

# Check output
# Watcher should log: "New file detected: test_file.txt"
# And create: Needs_Action/FILE_test_file_*.md
```

### Step 5: Test Claude Code Integration (1 minute)

```bash
cd ~/AI_Employee_Vault

# Create test task
cat > Needs_Action/FILE_test_2026-02-20.md << 'EOF'
---
type: file_drop
original_name: test.txt
created: 2026-02-20T10:00:00Z
status: pending
skill_to_use: file-triage
---

## File Information
Test file for verifying Claude integration.
EOF

# Ask Claude to process
claude code --prompt "Use the file-triage skill in Skills/file-triage/SKILL.md to process the file in Needs_Action/"
```

**Expected Result**: Plan file created in `Plans/` folder

---

## Full Setup (Silver Tier)

### Step 1: Gmail API Setup (10 minutes)

1. **Create Google Cloud Project**:
   - Go to https://console.cloud.google.com
   - Create project: "AI-Employee-Gmail"
   - Enable Gmail API

2. **Create OAuth Credentials**:
   - APIs & Services → Credentials
   - Create Credentials → OAuth client ID
   - Application type: Desktop app
   - Download `gmail_credentials.json`

3. **Authorize Application**:
   ```bash
   cd ~/AI_Employee_Vault/Scripts
   pip install google-auth-oauthlib google-api-python-client
   python3 setup/gmail_auth.py
   # Browser opens → Sign in → Allow permissions
   # Token saved to ~/.gmail_token.json
   ```

4. **Update .env**:
   ```bash
   GMAIL_CLIENT_ID=your_client_id
   GMAIL_CLIENT_SECRET=your_client_secret
   GMAIL_TOKEN_PATH=~/.gmail_token.json
   ```

### Step 2: Install All Dependencies (3 minutes)

```bash
cd ~/AI_Employee_Vault/Scripts
pip install -r requirements.txt
# requirements.txt includes:
# google-auth-oauthlib>=1.2.0
# google-api-python-client>=2.118.0
# playwright>=1.40.0
# watchdog>=4.0.0
# python-dotenv>=1.0.0
# requests>=2.31.0
```

### Step 3: Install Playwright Browser (2 minutes)

```bash
playwright install chromium
```

### Step 4: Install PM2 (1 minute)

```bash
npm install -g pm2
```

### Step 5: Start All Watchers (2 minutes)

```bash
cd ~/AI_Employee_Vault

# Create ecosystem.config.js (see plan.md for full config)
# Or use minimal version:

cat > ecosystem.config.js << 'EOF'
module.exports = {
  apps: [{
    name: "gmail-watcher",
    script: "Scripts/watchers/gmail_watcher.py",
    interpreter: "python3",
    autorestart: true,
    max_restarts: 10
  }, {
    name: "orchestrator",
    script: "Scripts/orchestrator.py",
    interpreter: "python3",
    autorestart: true,
    max_restarts: 20
  }]
}
EOF

# Start processes
pm2 start ecosystem.config.js
pm2 status  # Should show "online"
pm2 save
pm2 startup  # Enable on boot
```

### Step 6: Verify Integration (5 minutes)

```bash
# Send yourself a test email with subject "Test Invoice"
# Wait 2 minutes
# Check Needs_Action folder
ls Needs_Action/

# Should see: EMAIL_*.md file created

# Check Dashboard.md
cat Dashboard.md
# Should show updated stats
```

---

## Common Issues & Solutions

### Issue: Gmail Watcher Not Starting

**Symptoms**: PM2 shows "errored" status

**Solutions**:
1. Check token exists: `ls ~/.gmail_token.json`
2. Re-run auth: `python3 setup/gmail_auth.py`
3. Check logs: `pm2 logs gmail-watcher`

### Issue: Claude Code Not Found

**Symptoms**: `claude: command not found`

**Solution**:
```bash
npm install -g @anthropic/claude-code
# Verify
claude --version
```

### Issue: Python Import Errors

**Symptoms**: `ModuleNotFoundError: No module named 'dotenv'`

**Solution**:
```bash
cd ~/AI_Employee_Vault/Scripts
source .venv/bin/activate
pip install -r requirements.txt
```

### Issue: WhatsApp Session Expired

**Symptoms**: "WhatsApp not loaded or session expired"

**Solution**:
```bash
# Delete old session
rm -rf ~/.whatsapp_session

# Run WhatsApp watcher manually to re-scan QR
python3 Scripts/watchers/whatsapp_watcher.py
# Scan QR code with WhatsApp mobile app
```

### Issue: Git Sync Conflicts (Platinum)

**Symptoms**: `error: failed to push some refs`

**Solution**:
```bash
cd ~/AI_Employee_Vault
git pull --rebase
git push
# If still failing:
git reset --hard origin/main  # WARNING: Loses uncommitted changes
```

---

## Development Workflow

### Daily Routine

```bash
# Morning (15 min)
cd ~/AI_Employee_Vault
git pull
pm2 status
cat Dashboard.md

# Work session
# Implement ONE task from tasks.md
# Test in DRY_RUN mode first

# Evening (15 min)
git add .
git commit -m "[TASK-ID] Description"
git push
```

### Testing Changes

```bash
# Always test in DRY_RUN mode first
export DRY_RUN=true

# Run watcher manually
python3 Scripts/watchers/gmail_watcher.py

# Check logs
tail -f Logs/pm2/gmail-out.log

# If working, disable DRY_RUN
export DRY_RUN=false
pm2 restart all
```

### Debugging

```bash
# View all PM2 logs
pm2 logs

# View specific process logs
pm2 logs gmail-watcher --lines 100

# Monitor process resources
pm2 monit

# Restart failed process
pm2 restart gmail-watcher

# Stop all processes
pm2 stop all
```

---

## Next Steps

After completing quickstart:

1. **Bronze Tier**: Complete manual workflow test 3x
2. **Silver Tier**: Set up LinkedIn API, test email sending
3. **Gold Tier**: Install Odoo, configure social media
4. **Platinum Tier**: Deploy cloud VM, configure Git sync

---

## Resources

- **Spec**: `specs/1-digital-fte-system/spec.md`
- **Plan**: `specs/1-digital-fte-system/plan.md`
- **Constitution**: `.specify/memory/constitution.md`
- **Agent Skills**: `/Skills/*/SKILL.md`
- **Claude Code Docs**: https://agentfactory.panaversity.org
- **Hackathon Submission**: https://forms.gle/JR9T1SJq5rmQyGkGA

---

## Getting Help

- **Technical Issues**: Hackathon Discord/Slack
- **Architecture Questions**: Wednesday meetings (10 PM PKT, Zoom: 871 8870 7642)
- **Security Concerns**: Email faculty immediately

---

**Quickstart Status**: ✅ COMPLETE  
**Estimated Time**: 30 minutes (Bronze), 60 minutes (Silver)  
**Next Command**: Run `/sp.tasks` to generate implementation tasks
