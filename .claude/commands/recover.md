# Recover

Restore context after conversation compaction.

## Process
1. Read `CLAUDE.md` for project overview
2. Read `.claude/agent-comms/checkpoint.md` for last session state
3. Read `.claude/agent-comms/backlog.md` for current task list
4. Read `docs/dev-knowledge/bug-patterns.md` for known issues
5. Run `git log --oneline -10` for recent history
6. Run `git status` for current state
7. Run `npm run build` to verify health

## Output
Print recovered context:
- Project: StatStack
- Last checkpoint: [date]
- Build status: [pass/fail]
- Current task: [from checkpoint]
- Next steps: [from checkpoint]
- Ready to continue.
