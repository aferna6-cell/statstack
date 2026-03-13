# Morning

Daily startup routine.

## Steps
1. Run `/health-check` — verify project integrity
2. Read `.claude/agent-comms/backlog.md` — review priorities
3. Read `docs/dev-knowledge/bug-patterns.md` — check for recurring issues
4. Run `git log --oneline --since="1 day ago"` — review yesterday's work
5. Identify top 3 tasks for today based on backlog priority:
   - Features > Bugs > Tests > Content > Optimization
6. Print today's plan
7. Begin executing first task

## Output
```
Good morning! Here's today's plan:

Health: [PASS/FAIL]
Yesterday: [X commits — summary]

Today's Focus:
1. [Task 1]
2. [Task 2]
3. [Task 3]

Starting with: [Task 1]
```
