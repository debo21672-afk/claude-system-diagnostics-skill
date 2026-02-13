# System Diagnostics Skill for Claude Code

A comprehensive post-fix diagnostic and verification skill that can be applied to any system after changes or fixes.

## Overview

This skill implements a "Fix → Verify → Document" pattern for system maintenance. After fixing any issue, invoke this skill to:

- ✅ Verify the fix was successfully applied
- 🔍 Run comprehensive health checks
- 🧪 Test functionality
- 📊 Check for side effects
- 📝 Generate documented audit reports

## Installation

### For Claude Code

1. Copy the skill to your skills directory:
   ```bash
   mkdir -p ~/.claude/skills/system-diagnostics
   cp SKILL.md ~/.claude/skills/system-diagnostics/
   ```

2. The skill will be automatically available in your next Claude Code session

### For Other Claude Implementations

Place the `SKILL.md` file in your appropriate skills directory based on your setup.

## Usage

### Invoke the Skill

**Slash command:**
```
/system-diagnostics
```

**Natural language:**
- "Run diagnostics on [system-name]"
- "Verify the fix worked"
- "Check if everything is healthy"

**After a fix:**
- "Now diagnose it"
- "Run the audit"

## What It Checks

### Service Health
- Process status (systemd, pm2, docker)
- Port bindings and network connectivity
- Resource usage (CPU, memory, disk)
- Recent error logs

### Configuration Validation
- Config files exist and are valid
- Environment variables set correctly
- File permissions
- Path references

### Functional Testing
- Primary function works
- Integration points operational
- Dependencies accessible

### Side Effects Analysis
- Related systems unaffected
- No cascading issues
- Logs clean of new errors

## Supported Systems

The skill recognizes and has specific checks for:

- **Services/Daemons** (web servers, bots, APIs)
- **Scripts/Automation** (cron jobs, scheduled tasks)
- **API Integrations** (ClickUp, Notion, GitHub, etc.)
- **Server Infrastructure** (nginx, databases, networking)
- **Custom applications** (any system you specify)

## Output

Generates a structured diagnostic report:

```markdown
# Diagnostic Report: [System Name]
**Date**: [timestamp]

## Summary
✅ / ⚠️ / ❌ Overall Status

## Verification Results
- Health Checks
- Functional Tests
- Issues Found
- Recommendations

## Audit Trail
Saved to: ~/.diagnostics/[system]-[timestamp].md
```

Reports are saved to `~/.diagnostics/` for future reference.

## Benefits

1. **Catches Silent Failures**: Finds issues that might not be immediately obvious
2. **Builds Knowledge Base**: Accumulates diagnostic history over time
3. **Standardizes Verification**: Consistent approach across all systems
4. **Documents Changes**: Audit trail of what was changed and verified
5. **Prevents Regressions**: Ensures fixes don't break related functionality

## Customization

The skill is designed to be extensible. You can:

- Add system-specific checks in the SKILL.md
- Modify the report format
- Add custom diagnostic scripts
- Integrate with monitoring tools

## Example Workflow

1. **Issue occurs**: "My bot stopped responding to messages"
2. **Fix applied**: Update webhook configuration
3. **Run diagnostics**: `/system-diagnostics my-bot`
4. **Review report**: Service healthy, webhooks responding, logs clean
5. **Document**: Report saved for future reference

## License

MIT License - feel free to use, modify, and share

## Author

Created by Abdul Omope ([@debo21672-afk](https://github.com/debo21672-afk))

## Contributing

Suggestions and improvements welcome! Open an issue or PR.

---

**Use Case**: Perfect for DevOps, system administration, automation maintenance, and any scenario where you need to verify that fixes actually worked.
