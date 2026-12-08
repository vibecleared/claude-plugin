---
description: Launch check of a live site with VibeCleared — scan, fix the findings, re-check
argument-hint: <public URL of the deployed site>
---

Run a VibeCleared launch check of $ARGUMENTS using the vibecleared-check skill.

If no URL was given, find the project's deployed URL (README, hosting config, package.json homepage, recent deploy output) and confirm it with the user before scanning.

Scan the live site, fix what can be fixed in this project's code (critical and high first, then the quick wins), and list what the user has to change themselves (DNS, dashboards, rotating keys). After the fixes are deployed, re-check and report the Launch Score before → after.
