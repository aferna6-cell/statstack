# Architecture Decisions — StatStack

### Next.js monolith
One codebase, one deploy on Vercel. API routes handle backend logic.

### Supabase for auth + data
Auth built-in. PostgreSQL for stats caching + manual game logs. RLS for player data isolation.

### Four games at launch with two coaching models
Overwatch 2 and Hearthstone have APIs — coaching is data-driven (pull stats, analyze, compare to averages).
Madden NFL/CFB and EA FC/FIFA have NO public stats APIs — coaching is knowledge-driven (strategy guides, formation counters, meta advice) with manual stat entry forms.

### OverFast API for Overwatch 2
Free, no key needed. Player stats by BattleTag. Returns hero stats, role breakdowns, competitive rank. 15 min cache TTL.

### Blizzard API + HSReplay for Hearthstone
Blizzard official API for card/deck data (OAuth required). HSReplay.net community data for meta win rates and matchup stats. Cards cached 24hr, meta cached 1hr.

### Manual entry for Madden/FIFA
No EA API exists for player match stats. Users log their own results: W/L, scores, formations used, opponent tendencies. AI coaches based on reported patterns + deep game knowledge.

### AI coaching must be specific and actionable
Never generic advice. Always compare to rank/meta averages. Always include practice routines with time estimates. Different JSON structure per game.

### Gaming-themed dark UI
Dark backgrounds, neon accents. Each game gets its own accent color: Overwatch (orange #f97316), Hearthstone (amber #f59e0b), Madden (blue #3b82f6), FIFA (green #22c55e). Esports aesthetic. Radar charts for Overwatch skills. Card displays for Hearthstone decks. Playbook layouts for Madden. Formation diagrams for FIFA.

### Cache-first for all API games
OverFast API is free but we still cache to be respectful. Blizzard API requires OAuth and has rate limits. Cache everything.

### SaaS with Stripe
Free: 1 coaching analysis/day, 1 game. Pro $14/mo: unlimited analyses, all 4 games, goal tracking, progress history.
