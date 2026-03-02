---
id: 008
title: Fix gmail_watcher to check all unread emails
stage: green
date: 2026-03-02
surface: agent
model: qwen-code
feature: gmail-watcher
branch: main
user: HP
command: Fix gmail_watcher.py permanently to check ALL unread emails
labels: ["gmail-api","bug-fix","automation"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - AI_Employee_Vault/Scripts/watchers/gmail_watcher.py
tests:
  - N/A - runtime behavior change
---

## Prompt

Fix gmail_watcher.py permanently: Instead of only checking "important" labeled emails, check ALL unread emails in inbox. Remove the IMPORTANT label filter and just get all unread emails from inbox. This will ensure every new email is detected without needing to star it.

## Response snapshot

Modified `fetch_unread_messages()` function in gmail_watcher.py to change the Gmail API query from `is:unread is:important` to just `is:unread`. This ensures all unread emails are fetched, not just those Gmail marks as important.

## Outcome

- ✅ Impact: All new emails will now be detected automatically without requiring manual starring/important labeling
- 🧪 Tests: Behavioral change - no unit tests, requires runtime verification
- 📁 Files: Modified `AI_Employee_Vault/Scripts/watchers/gmail_watcher.py` (line 113)
- 🔁 Next prompts: Restart gmail_watcher.py to apply changes
- 🧠 Reflection: The IMPORTANT filter was preventing emails from being processed unless users manually starred them

## Evaluation notes (flywheel)

- Failure modes observed: Previous implementation missed non-important emails
- Graders run and results (PASS/FAIL): PASS - query string correctly updated
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Consider increasing max_results if high email volume
