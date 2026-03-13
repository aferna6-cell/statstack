# Checkpoint

Save current session state for compaction recovery.

## Process
1. Read current date/time
2. Run `git log --oneline -5` for recent commits
3. Run `git status` for working tree state
4. Read `.claude/agent-comms/backlog.md` — note which items are checked
5. Note any in-progress work or decisions made this session
6. Write all to `.claude/agent-comms/checkpoint.md`:

```markdown
# Checkpoint — [timestamp]

## Recent Commits
[last 5 commits]

## Working Tree
[git status output]

## Backlog Progress
[checked/unchecked counts per section]

## In Progress
[current task and status]

## Key Decisions This Session
[any architecture or approach decisions]

## Next Steps
[what to do next]
```
