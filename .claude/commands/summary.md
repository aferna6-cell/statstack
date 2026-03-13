# Summary

Review current project status.

## Steps
1. Run `git log --oneline -20` to see recent commits
2. Categorize commits by type (feat, fix, refactor, docs, chore)
3. Run `npm run build` to check build health
4. Read `.claude/agent-comms/backlog.md` for remaining work
5. Count completed vs remaining backlog items
6. Print summary:
   - Recent commits grouped by category
   - Build status (PASS/FAIL)
   - Backlog: X done / Y total
   - Top 3 priorities from backlog
