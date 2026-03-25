---
name: git
description: Use git with best practices for commits, branches, PRs, and collaboration. Use when performing any git operations, creating commits, managing branches, or resolving conflicts.
allowed-tools: Bash, Read, Grep, Glob, AskUserQuestion
---

# Git Best Practices Skill

When performing git operations, always follow these best practices:

## 1. Before Any Git Operation

**Always check status first:**
```bash
git status
git branch
```

**Understand what you're committing:**
```bash
git diff                    # Unstaged changes
git diff --staged          # Staged changes
```

## 2. Commit Message Best Practices

Always do small, atomic commits!

**Format:**
```
[{context}] {Commit summary} {commit description} [{ticket number if existing}]
```

**Rules:**
- ✅ Use present tense ("add feature" not "added feature")
- ✅ Keep commit summary under 72 characters
- ✅ Start with lowercase (except proper nouns)
- ✅ No period at end of summary
- ✅ Explain WHY, not WHAT (code shows what)
- ❌ Don't use generic messages like "fix bug" or "update code"

**Examples:**
```
[Authenticaton]: add user authentication with JWT

Implements JWT-based auth to replace session cookies.
Sessions were causing issues with our API-first architecture.

[RJ-1]
```

## 3. Branch Naming Convention

**Format:** `<type>/<short-description>_<ticket-nr if existing>`

**Examples:**
- `feat/user-authentication_RJ-12`
- `fix/login-redirect-loop`
- `refactor/extract-api-client`
- `docs/update-readme`

**Rules:**
- ✅ Use kebab-case (lowercase with hyphens)
- ✅ Keep it short but descriptive
- ✅ Use issue / ticket number if applicable: `fix/login-bug_RJ-12`

## 4. Safe Git Operations

**NEVER run these without explicit user request:**
- `git push --force` or `git push -f`
- `git reset --hard` (loses uncommitted changes)
- `git clean -fd` (deletes untracked files)
- `git rebase` on public branches
- `git commit --amend` on pushed commits
- Any flag that skips hooks: `--no-verify`, `--no-gpg-sign`

**Never do this**
- Never push directly to master / main
- Never push directly to development / dev
- Never perform merges yourself.

**Always ask before:**
- Force pushing anywhere
- Deleting branches
- Stashing changes
- Resetting commits

**Safe practices:**
- ✅ Use `git stash` to save work before switching branches
- ✅ Use `git pull --rebase` to avoid merge commits on personal branches
- ✅ Check `git log --oneline -5` to verify commit history
- ✅ Use `git branch -v` to see branch status

## 5. Common Workflows

### Creating a Feature Branch
```bash
git checkout development
git pull origin development
git checkout -b feat/new-feature
# ... make changes ...
git add .
git commit -m "[Authentication]: add new feature [RJ-12]"
git push -u origin feat/new-feature
```

### Updating Branch with Latest Development
```bash
git checkout development
git pull origin development
git checkout feat/your-branch
git merge development  # or git rebase main for cleaner history
```

### Fixing a Commit Message (before push)
```bash
git commit --amend -m "new message"
```

### Viewing History
```bash
git log --oneline --graph --all -10  # Visual history
git log -p <file>                     # History with diffs for file
git blame <file>                      # See who changed what
```

## 7. Pre-Commit Checklist

Before committing, verify:

- [ ] Code builds/runs without errors.
- [ ] Tests pass.
- [ ] No debug code (console.log, debugger, print statements)
- [ ] No commented-out code
- [ ] No sensitive data (API keys, passwords, tokens)
- [ ] Files are properly formatted (linter if available)
- [ ] Commit message follows conventions
- [ ] Only related changes in one commit

## 8. Pull Request Best Practices

When creating a PR:

1. **Update your branch** with latest development
2. **Run full test suite**
3. **Write descriptive but short PR title** (like commit message)
4. **Include in PR description:**
   - What changed and why
   - How to test
   - Screenshots/videos if UI changed
   - Breaking changes if any
   - Related issues

5. **Keep PRs focused** - one feature/fix per PR

## 9. Red Flags to Prevent

**Immediately warn user if you detect:**
- Files with names like: `.env`, `credentials.json`, `*.pem`, `*.key`, `id_rsa`
- Large binary files (>1MB) unless intentional
- Changes to `.gitignore` that expose sensitive files

