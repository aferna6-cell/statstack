# Schema Guard Skill

## Purpose
Verify TypeScript interfaces match Supabase database schema before any database work.

## Process
1. Read the current Supabase migration SQL or schema definition
2. Read the TypeScript interface files in `src/lib/supabase/`
3. Compare column names, types, nullability, and defaults
4. Report any mismatches

## Type Mapping (PostgreSQL → TypeScript)
- `text`, `varchar` → `string`
- `integer`, `bigint` → `number`
- `boolean` → `boolean`
- `timestamp`, `timestamptz` → `string` (ISO format)
- `jsonb`, `json` → typed interface or `Record<string, unknown>`
- `uuid` → `string`
- `real`, `double precision` → `number`
- `text[]` → `string[]`
- nullable columns → `type | null`

## Validation Checklist
- [ ] Every DB table has a corresponding TypeScript interface
- [ ] Column names match (snake_case in DB, camelCase in TS with mapping)
- [ ] Types match per mapping above
- [ ] Nullable columns are `| null` in TS
- [ ] Default values documented
- [ ] Foreign keys have correct reference types
- [ ] Enums in DB match union types in TS
- [ ] created_at/updated_at handled consistently

## When to Run
- Before any new migration
- After changing TypeScript interfaces
- Before any new Supabase query
- During PR review
