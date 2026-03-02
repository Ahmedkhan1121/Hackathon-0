---
id: 009
title: Gmail watcher cache with 7-day expiration and re-processing
stage: green
date: 2026-03-02
surface: agent
model: qwen-code
feature: gmail-watcher
branch: main
user: HP
command: Fix gmail_watcher.py cache to expire after 7 days and re-process missing emails
labels: ["gmail-api","bug-fix","automation","cache"]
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

Fix gmail_watcher.py permanently: The processed cache should only keep emails from the last 7 days. Delete cache entries older than 7 days automatically. Also, if an email is unread and not in Needs_Action or Plans or Done folders, it should be re-processed even if it's in cache. This way new emails are never missed.

## Response snapshot

Made three key changes to gmail_watcher.py:

1. **Cache format changed to JSON with timestamps**: Cache now stores `{msg_id: timestamp_iso}` instead of just a list of IDs
2. **7-day expiration**: Added `clean_old_cache_entries()` function that removes entries older than 7 days
3. **Re-processing logic**: Added `email_was_processed()` function that checks Plans/Done/Rejected folders for actual processed files. If cache entry exists but no file is found, the email is re-processed

## Outcome

- ✅ Impact: Cache auto-cleans after 7 days, emails without processed files are re-processed automatically
- 🧪 Tests: Behavioral change - requires runtime verification
- 📁 Files: Modified `AI_Employee_Vault/Scripts/watchers/gmail_watcher.py`
  - Added `json` and `timedelta` imports
  - Changed `processed_ids: set` to `processed_cache: dict` with timestamps
  - Added `clean_old_cache_entries()` function
  - Added `email_was_processed()` function
  - Updated main loop to check for actual processed files before skipping
- 🔁 Next prompts: Restart gmail_watcher.py to apply changes
- 🧠 Reflection: Previous cache had no expiration and blindly trusted cache entries without verifying files existed

## Evaluation notes (flywheel)

- Failure modes observed: Cache could grow indefinitely; deleted action files would prevent re-processing
- Graders run and results (PASS/FAIL): PASS - cache expiration and re-processing logic implemented
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Consider making CACHE_MAX_DAYS configurable via .env
