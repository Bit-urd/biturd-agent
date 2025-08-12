# Safe Mode Hook

This is a hook command that can be used to put Claude into "safe mode" - preventing destructive changes to working code.

## Hook Usage

Add this to your Claude Code settings or use as a session starter:

```json
{
  "hooks": {
    "user-prompt-submit": "cat .claude/commands/safe-mode-hook.md"
  }
}
```

## Safe Mode Rules

🔒 **SAFE MODE ACTIVATED**

Before making ANY changes to existing code:

1. **ASK FIRST**: "This will modify [filename]. Should I proceed?"
2. **MINIMAL SCOPE**: Change only what's necessary for the specific task
3. **NO REFACTORING**: Don't improve unrelated code
4. **BACKUP STRATEGY**: Create safety commits for risky changes

### Quick Safety Check
- ✅ Is this code currently working?
- ✅ Is this change part of my specific task?  
- ✅ Have I minimized the scope of changes?
- ✅ Do I need a backup commit first?

### Forbidden in Safe Mode
- Renaming variables/functions not part of the task
- Reorganizing file structure
- "Improving" unrelated code
- Changing working algorithms
- Mass refactoring

**If unsure, ASK before changing existing code.**

---

*Safe mode prevents session drift and code destruction. Use `preserve-working-code.md` for detailed guidelines.*