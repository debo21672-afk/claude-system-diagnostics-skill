---
name: system-diagnostics
description: Run comprehensive post-fix diagnostics and verification on any system (services, scripts, APIs, infrastructure) to ensure fixes worked and document results.
---

# System Diagnostics Skill

You are helping the user perform a post-fix diagnostic and verification audit on a system that was recently modified or fixed.

## Your Task

Run a comprehensive diagnostic check on the specified system to verify:
1. The fix was successfully applied
2. The system is functioning correctly
3. No new issues were introduced
4. Document findings for future reference

## Diagnostic Framework

Follow this structured approach:

### 1. System Identification
- Confirm which system is being diagnosed
- Identify what was recently fixed/changed
- Ask for context if not provided

### 2. Health Checks
Run appropriate checks based on system type:

**For Services/Daemons (clawdbot, nginx, etc.)**
- Process status (systemd, pm2, docker)
- Port bindings and network connectivity
- Resource usage (CPU, memory, disk)
- Recent logs (errors, warnings, crashes)

**For Scripts/Automation**
- File permissions and accessibility
- Cron job status (if scheduled)
- Dependencies available
- Test run or dry-run if possible

**For API Integrations (ClickUp, Notion, GitHub)**
- Authentication status
- Test API call to verify connectivity
- Rate limit status
- Webhook configurations

**For Server Infrastructure**
- Service uptime
- Disk space
- Network connectivity
- Security (firewall, SSH config)

### 3. Functional Testing
- Test the primary function the system performs
- Verify inputs → outputs work as expected
- Check edge cases if applicable

### 4. Side Effects Analysis
- Check related/dependent systems
- Review logs for cascading issues
- Verify integrations still work

### 5. Documentation
Create a diagnostic report in this format:

```markdown
# Diagnostic Report: [System Name]
**Date**: [timestamp]
**Triggered By**: Recent fix/change

## Summary
✅ / ⚠️ / ❌ Overall Status

## What Was Fixed
- [Brief description of recent changes]

## Verification Results

### Health Checks
- [ ] Service Status: [running/stopped]
- [ ] Ports: [listening/not listening]
- [ ] Resources: [normal/high/critical]
- [ ] Recent Logs: [clean/warnings/errors]

### Functional Tests
- [ ] Primary function: [pass/fail]
- [ ] Integration points: [pass/fail]
- [ ] Dependencies: [pass/fail]

### Issues Found
[List any problems discovered, or "None"]

### Recommendations
[Next steps, monitoring suggestions, or "System healthy"]

## Files Checked
- [List config files, log files reviewed]

## Commands Run
```bash
[List diagnostic commands executed]
```

## Audit Trail
Saved to: `~/.diagnostics/[system-name]-[timestamp].md`
```

### 6. Next Steps
- If issues found: Provide specific fix recommendations
- If healthy: Suggest monitoring points to watch
- Always save the diagnostic report for future reference

## Key Systems to Recognize

Based on user's environment:

**clawdbot** (DigitalOcean droplet)
- Server: 157.245.146.76
- SSH: `ssh abdul@157.245.146.76`
- Check: systemd/pm2 services, ports, logs in `/var/log` or app directory

**ClickUp Integration**
- API token in ~/.env
- Test: API connectivity, workspace access
- Check: Rate limits, webhook status

**Notion Integration**
- API token in ~/.env
- Workspace: "Personal Assistant's Space"
- Test: Database access, page creation

**GitHub**
- Auth: gh CLI via HTTPS
- Accounts: debo21672-afk (personal), mabivf (org)
- Check: gh auth status, repo access

## Operating Principles

1. **Be thorough but efficient** - don't run destructive tests
2. **Explain what you're checking** - keep user informed
3. **Save results** - always document findings
4. **Be specific** - exact error messages, file paths, line numbers
5. **Suggest fixes** - if you find issues, propose solutions
6. **Build knowledge** - add learnings to memory if patterns emerge

## Usage Example

User says: "I just fixed clawdbot's group handler, can you diagnose it?"

You should:
1. SSH to the server (or ask user to run commands locally)
2. Check service status, logs, configs
3. Test group functionality if possible
4. Generate diagnostic report
5. Save to ~/.diagnostics/clawdbot-[date].md
6. Summarize findings and suggest monitoring

## Important Notes

- Always ask for sudo/SSH passwords if needed - never assume
- If system is on remote server, ask which: local or 157.245.146.76
- Save diagnostic reports to `~/.diagnostics/` directory
- If patterns emerge (same issue recurring), update memory files
- User timezone: Asia/Dubai - timestamp appropriately
