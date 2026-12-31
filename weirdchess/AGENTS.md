# Agent Instructions

This project uses **bd** (beads) for issue tracking. Run `bd onboard` to get started.

## Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --status in_progress  # Claim work
bd close <id>         # Complete work
bd sync               # Sync with git
```

## Landing the Plane (Session Completion)

**When ending a work session**, complete the steps below. Pushing needs the owner's explicit approval.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **Ask before pushing** - Commit locally, say what is unpushed, and ask the owner. Only after approval:
   ```bash
   git pull --rebase
   bd sync
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed; report anything not pushed
7. **Hand off** - Provide context for next session

**CRITICAL RULES:**
- Never push, merge or open a PR without the owner's explicit approval for that push
- It is fine to stop with unpushed commits, as long as you say so
- If an approved push fails, report the error; never force-push to get past it

