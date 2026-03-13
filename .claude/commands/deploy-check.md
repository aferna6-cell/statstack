# Deploy Check

Pre-deployment validation checklist.

## Steps
1. `npm run build` — must pass
2. `npm run lint` — must pass
3. No hardcoded API keys in source
4. `.env.local` not tracked by git
5. All environment variables documented in `.env.example`
6. No `console.log` in production code (warn only)
7. Check for TODO/FIXME/HACK comments — list them
8. Verify git status is clean (all changes committed)
9. Check current branch

## Output
Print checklist with pass/fail. Block deploy recommendation if any critical checks fail.
