# Code Preservation Command

This command establishes strict rules to prevent Claude from breaking working code during development sessions.

## Core Principles

### 🚨 NEVER TOUCH WORKING CODE
- If a feature works correctly, DO NOT refactor it "while we're here"
- DO NOT "improve" code that isn't part of the current task
- DO NOT change variable names, function signatures, or file structure unless explicitly requested

### 📍 Surgical Changes Only
- Make the MINIMUM change required to fix the issue or add the feature
- Touch ONLY the files and functions directly related to the current task
- Preserve existing patterns, naming conventions, and code style

### 🔒 Backup Strategy
- Before making ANY changes, ask: "Should I create a backup branch first?"
- For risky changes, always create a safety commit with message: "BACKUP: before [task description]"
- Never delete or rename files without explicit permission

## Pre-Change Checklist

Before modifying ANY existing code, ask these questions:

1. **Is this code currently working?** → If YES, minimize changes
2. **Is this change part of my specific task?** → If NO, don't touch it
3. **Will this affect other features?** → If MAYBE, create backup first
4. **Can I add rather than modify?** → Prefer additive changes

## Forbidden Actions (Unless Explicitly Requested)

- ❌ "Let me refactor this while I'm here"
- ❌ "I notice we can improve this function"  
- ❌ "Let me update the naming convention"
- ❌ "This could be more efficient"
- ❌ "Let me reorganize the file structure"

## Safe Change Patterns

### ✅ Adding New Code
- New functions/classes/files
- New test cases
- New configuration options
- New documentation

### ✅ Minimal Bug Fixes  
- Change only the broken line(s)
- Add missing null checks
- Fix obvious typos
- Correct logic errors

### ✅ Feature Additions
- Add new endpoints/routes
- Add new database fields
- Add new UI components
- Extend existing interfaces (don't replace)

## Emergency Stop Phrases

If Claude starts over-refactoring, use these commands:

- **"STOP - preserve existing code"**
- **"Minimum change only"**
- **"Don't touch working features"**
- **"Surgical fix only"**

## Session Recovery

If code gets broken during a session:

1. **Immediate rollback**: `git checkout HEAD~1` (or backup commit)
2. **Identify what was working**: Review the last known good state
3. **Restart with preservation mode**: Reference this command file
4. **Make one small change at a time**: Test after each change

## Implementation Guidelines

### For Bug Fixes
```
1. Reproduce the bug
2. Identify the exact failing code
3. Fix ONLY that code
4. Test the fix
5. STOP - don't "improve" anything else
```

### For New Features
```
1. Add new code in new files when possible
2. Extend existing interfaces, don't replace them
3. Use existing patterns and conventions
4. Test only the new functionality
5. Leave working code untouched
```

## Warning Signs

Stop immediately if you hear:
- "While we're at it, let me also..."
- "I notice this could be cleaner..."
- "Let me refactor this section..."
- "We should update the architecture..."

## File Location
This command is located at: `.claude/commands/preserve-working-code.md`

Use this command at the start of any session where existing code is working properly.