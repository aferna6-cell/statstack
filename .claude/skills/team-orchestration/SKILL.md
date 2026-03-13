# Team Orchestration Skill

## Agent Delegation Patterns

### New Game Integration
Sequence: gaming-data → ai-coach → frontend-dev → qa-tester

1. **gaming-data** builds the API wrapper / manual entry form
2. **ai-coach** creates the coaching prompt and output schema
3. **frontend-dev** builds the dashboard and display components
4. **qa-tester** validates everything works end-to-end

### New Coaching Feature
Sequence: gaming-data → ai-coach → frontend-dev → qa-tester

1. **gaming-data** ensures required data is available and cached
2. **ai-coach** designs the analysis logic and prompt
3. **frontend-dev** creates the UI to display coaching output
4. **qa-tester** verifies accuracy and edge cases

### Bug Fix
Sequence: qa-tester → specialist → qa-tester

1. **qa-tester** reproduces and diagnoses the bug
2. Route to appropriate specialist (gaming-data, ai-coach, or frontend-dev)
3. **qa-tester** verifies the fix

### UI Refresh
Sequence: frontend-dev → qa-tester

1. **frontend-dev** implements design changes
2. **qa-tester** verifies across viewports and states

### Data Pipeline Issue
Sequence: gaming-data → qa-tester

1. **gaming-data** investigates and fixes data fetching/caching
2. **qa-tester** verifies data accuracy

## Communication Protocol
- Agents communicate via `.claude/agent-comms/` directory
- Status updates in task-specific files
- Handoff includes: what was done, what's needed next, any blockers
- QA always runs last in any sequence

## Priority Rules
1. Build-breaking bugs → immediate fix
2. Data accuracy issues → high priority (wrong coaching = lost trust)
3. New features → follow backlog order
4. UI polish → after core functionality works
5. Performance → after feature complete
