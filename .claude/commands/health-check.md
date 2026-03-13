# Health Check

Validate project integrity.

## Checks
1. `npm run build` — must pass
2. `npm run lint` — must pass
3. Search for hardcoded keys: grep for patterns like `sk-`, `pk_`, `sbp_`, API keys in source files (exclude .env*)
4. TypeScript audit: grep for `any` type usage in src/
5. Verify `.env.local` is in `.gitignore`
6. Verify no secrets in git history: `git log --diff-filter=A --name-only | grep -i env`
7. Check all imports resolve: build output

## Output
Print pass/fail for each check. If any fail, provide fix instructions.
