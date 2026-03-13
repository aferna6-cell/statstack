# Feature Build Skill

## Standard Feature Workflow

### Step 1: Schema Check
- Run schema-guard to verify types match database
- If new tables/columns needed, create migration first
- Update TypeScript interfaces to match

### Step 2: Create Types
- Define TypeScript interfaces in appropriate `src/lib/` directory
- Export from barrel file
- Ensure types match API response shapes

### Step 3: Build API Route
- Create route in `src/app/api/`
- Handle authentication (check Supabase session)
- Validate input (zod or manual)
- Implement business logic
- Return typed JSON response
- Handle errors with appropriate status codes

### Step 4: Build UI
- Create component in `src/components/`
- Follow gaming dark theme design system
- Use correct game accent color
- Implement with shadcn/ui base components
- Add Recharts for any data visualization

### Step 5: Add States
- Loading: Skeleton with gaming pulse animation
- Error: Clear message with retry button
- Empty: Helpful message with CTA
- Success: Display data with proper formatting

### Step 6: Verify Build
- `npm run build` passes
- `npm run lint` passes
- No TypeScript errors
- No hardcoded keys
- Loading/error/empty states all handled

## Checklist Template
```markdown
- [ ] Schema verified / migration created
- [ ] TypeScript types defined
- [ ] API route created and tested
- [ ] UI component built
- [ ] Loading state implemented
- [ ] Error state implemented
- [ ] Empty state implemented
- [ ] Build passes
- [ ] Lint passes
```
