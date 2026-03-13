# StatStack — AI Gaming Coach SaaS

## Project
AI-powered gaming analytics and coaching platform. Four games at launch:
- **Overwatch 2** — Stats + AI Coaching (OverFast API)
- **Hearthstone** — Stats + AI Coaching (Blizzard API + HSReplay)
- **Madden NFL/CFB** — Strategy AI Coaching (manual entry, no API)
- **EA FC/FIFA** — Strategy AI Coaching (manual entry, no API)

## Stack
Next.js 14 (App Router), TypeScript, Tailwind CSS, shadcn/ui, Supabase (auth + DB), Claude API (coaching), Stripe (subscriptions), Vercel (hosting)

## External APIs
- **OverFast API** (https://overfast-api.tekrop.fr/) — Free, no key. OW2 player stats by BattleTag.
- **Blizzard Hearthstone API** (us.api.blizzard.com) — OAuth required. Card/deck data.
- **HSReplay.net** — Community meta data, deck win rates, matchups.
- No public API for Madden or FIFA stats.

## Key Directories
- `src/app/` — Pages and layouts (App Router)
- `src/app/api/` — API routes (backend logic)
- `src/components/` — UI components
- `src/lib/gaming/overwatch/` — OverFast API wrapper, OW2 data
- `src/lib/gaming/hearthstone/` — Blizzard API wrapper, HS data
- `src/lib/gaming/madden/` — Madden coaching logic, manual entry
- `src/lib/gaming/fifa/` — FIFA coaching logic, manual entry
- `src/lib/ai/` — Claude API integration, coaching prompts
- `src/lib/supabase/` — Supabase client, types
- `src/lib/stripe/` — Stripe integration

## Game-Specific Coaching
- **Overwatch 2:** Hero pool analysis, role performance (tank/DPS/support), damage/healing per 10 min vs rank average, death rate, ultimate economy, map picks, counter-picking. Data-driven.
- **Hearthstone:** Deck win rate vs meta, mulligan optimization per matchup, card substitutions, dust efficiency, archetype matchup matrix. Data-driven.
- **Madden:** Playbook strategy, formation counters, play-calling by situation, draft/team-building, salary cap. Users input W/L, scores, tendencies. Knowledge-driven.
- **FIFA:** Custom tactics, formation meta, skill moves, chemistry optimization, market tips. Users input Rivals rank, W/L. Knowledge-driven.

## Database Tables
profiles, player_stats, match_history, ai_coaching, goals, manual_game_logs, decks, api_usage

## Agents
- `gaming-data` — API integration, stats fetching, caching, manual entry
- `ai-coach` — Claude coaching, analysis, structured output per game
- `frontend-dev` — UI, dashboards, charts, gaming theme
- `qa-tester` — Build validation, type checking, edge cases

## Skills
gaming-data, ai-coaching, schema-guard, feature-build, team-orchestration

## Critical Rules
- No hardcoded API keys — all in .env.local
- Cache OW stats 15 min, HS cards 24hr, HS meta 1hr in Supabase
- Coaching must be SPECIFIC and ACTIONABLE — never generic advice
- Every coaching output is structured JSON with game-specific schema
- Dark gaming theme: bg #0a0a0f, neon accents per game
- Player data private by default (Supabase RLS)
- For no-API games: manual stat entry forms + strategy coaching

## Game Accent Colors
- Overwatch 2: Orange #f97316
- Hearthstone: Amber #f59e0b
- Madden: Blue #3b82f6
- FIFA: Green #22c55e
- Brand accents: Cyan #00f0ff, Purple #a855f7

## Pricing
- **Free:** 1 coaching analysis/day, 1 game
- **Pro ($14/mo):** Unlimited analyses, all 4 games, goal tracking, progress history

## Cache TTLs
- Overwatch stats: 15 minutes
- Hearthstone cards: 24 hours
- Hearthstone meta: 1 hour
- Manual game logs: immediate write

## Edge Cases to Handle
- Private Overwatch profiles
- Invalid BattleTag format (must be "Player-1234")
- Blizzard API maintenance (Tuesdays)
- Rate limits on all external APIs
- Empty/new player profiles with no stats
