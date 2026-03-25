# Good Commit Message Examples

## Feature Addition

```
[PasswordReset] add password reset functionality

Implements password reset via email verification.
Users can now request a reset link that expires after 1 hour.

[RJ-12]
```

## Bug Fix

```
[Fix] prevent duplicate form submissions

Added loading state and disabled submit button after first click.
Previously, rapid clicks could create duplicate orders.
```

## Bad Examples (What NOT to Do)

❌ `git commit -m "fixed bug"` - Too vague, what bug?

❌ `git commit -m "WIP"` - Work in progress should not be committed

❌ `git commit -m "changes"` - Meaningless

❌ `git commit -m "Updated files"` - What files? Why?

❌ `git commit -m "asdf"` - Keyboard mashing

❌ `git commit -m "Added feature, fixed bug, updated docs"` - Too many things in one commit

❌ `git commit -m "Fixed the stupid login bug that John caused"` - Unprofessional

❌ `git commit -m "I hate this codebase"` - Never vent in commits

## Tips

1. **Atomic commmits** Keep commits atomic.
2. **If you can't describe it clearly, maybe split the commit** - atomic changes are better
