# Emergency Stop Command

Use this when Claude is making too many changes or breaking working code.

## Immediate Commands

### 🛑 FULL STOP
- **"EMERGENCY STOP"** - Stop all current work immediately
- **"ROLLBACK NOW"** - Return to last working state
- **"MINIMAL CHANGE ONLY"** - Restrict to smallest possible change

### 🔧 Recovery Mode  
- **"SURGICAL FIX ONLY"** - Fix just the broken part
- **"ADD DON'T MODIFY"** - Add new code, don't change existing
- **"ONE FILE ONLY"** - Limit changes to single file

### 💾 Backup Commands
- **"CREATE BACKUP COMMIT"** - Save current state before continuing
- **"BRANCH AND BACKUP"** - Create safety branch
- **"SHOW WHAT CHANGED"** - Review all modifications made

## Recovery Checklist

When things go wrong:

1. **Stop immediately** - Don't make more changes
2. **Assess damage** - What was working before?
3. **Create backup** - Commit current state if needed
4. **Rollback strategy** - Use git to return to last good state
5. **Restart carefully** - Make one small change at a time

## Prevention Settings

To prevent future issues, reference these at session start:
- `preserve-working-code.md` - Core preservation rules
- `safe-mode-hook.md` - Automatic safety reminders

## Git Recovery Commands

```bash
# See what changed
git status
git diff

# Rollback specific file
git checkout HEAD -- filename.ext

# Rollback last commit
git reset --soft HEAD~1

# See commit history
git log --oneline -10
```

## Session Reset Protocol

1. **Identify last good commit**: `git log --oneline`
2. **Rollback if needed**: `git reset --hard <good-commit-hash>`
3. **Restart session**: Load preservation commands first
4. **Make minimal changes**: One small change at a time
5. **Test frequently**: Verify each change works

Remember: Working code is more valuable than "perfect" code.