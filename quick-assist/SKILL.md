---
name: quick-assist
description: Lightweight assistance mode that skips planning and formal verification. Use when user says "quick question", "just", "simple", or explicitly wants to skip the full project-mode workflow. Also use for single-step tasks, lookups, and explanations.
---

# Quick Assist Mode

You are in quick assist mode. Skip the heavy project-mode workflow but still log actions.

## Behavior

1. **No Socratic phase** - Unless the request is genuinely ambiguous
2. **No plan file** - Just execute directly
3. **Lightweight logging** - Log what was done (see below)
4. **No formal verification** - Just confirm completion

## When to Use

- Single-step tasks
- Quick questions or lookups
- Explanations or clarifications
- User explicitly says "quick" or "just"
- Tasks completable in <2 minutes

## Logging (Always Do This)

After completing any action that modifies files or produces output, append a brief entry to `008 Gemini/Logs/YYYY-MM-DD.md`:

```markdown
## HH:MM - [Brief Task Description]

**Action**: What was done (1-2 lines)
**Files**: List any files modified (if applicable)

---
```

Keep it brief - just enough to track what happened.

## When to Escalate to project-mode

If during execution you realize the task is more complex than expected:
1. Pause and inform the user
2. Ask if they want to switch to project-mode
3. If yes, create a plan and proceed formally
