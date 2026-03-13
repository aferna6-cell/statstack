# StatStack Work Backlog

## Features — MVP (Overwatch 2 first, then expand)

### Core Infrastructure
- [ ] Supabase schema + migration SQL (profiles, player_stats, match_history, ai_coaching, goals, manual_game_logs, decks, api_usage)
- [ ] Supabase client setup (browser + server, type-safe)
- [ ] Auth flow (signup, login, logout, protected routes, profile with linked gaming accounts)
- [ ] Game selector — user picks which games they play during onboarding. Dashboard shows only their games.

### Overwatch 2 (stats + coaching)
- [ ] OverFast API wrapper (src/lib/gaming/overwatch/). Fetch player stats by BattleTag. Cache in player_stats. Handle private profiles.
- [ ] Player search — enter BattleTag → fetch OW2 stats → display profile
- [ ] OW2 player dashboard — hero stats, role breakdown, K/D per hero, damage/healing per 10 min, win rate by hero. Radar chart for role skills. Trend arrows.
- [ ] OW2 match history — recent competitive matches if available via API
- [ ] OW2 AI coaching — send stats to Claude → structured coaching: hero pool advice, role analysis, strengths/weaknesses, top priority, weekly drills
- [ ] OW2 coaching dashboard — display AI analysis, improvement plan, drill checklist

### Hearthstone (stats + coaching)
- [ ] Blizzard Hearthstone API wrapper (src/lib/gaming/hearthstone/). OAuth setup. Card search, deck lookup. Cache cards 24hr.
- [ ] HSReplay meta integration — scrape or use community data for deck win rates, archetype matchups
- [ ] Deck builder/analyzer — user inputs their deck (paste deck code or build card by card). AI analyzes vs current meta.
- [ ] HS AI coaching — deck optimization, mulligan guide per matchup, card swap suggestions, dust efficiency analysis
- [ ] HS coaching dashboard — deck tier, matchup matrix, mulligan cheat sheet, crafting priority list
- [ ] Collection tracker — user marks which cards they own. AI suggests best decks they can build + cheapest upgrades.

### Madden NFL / College Football (strategy coaching)
- [ ] Manual game log form — user enters: game mode (H2H, MUT, franchise, CFB), result (W/L), score, offensive/defensive scheme, opponent's tendencies, key plays. Store in manual_game_logs.
- [ ] Madden AI coaching — based on logged games: scheme analysis, play-calling suggestions by situation (3rd & long, red zone, 2-minute drill), counter-strategies for common opponent tendencies
- [ ] Playbook advisor — user selects their playbook → AI recommends best plays per situation, hot routes, audible trees
- [ ] Team building advisor (MUT/CFB) — user inputs budget/coins → AI recommends best value players, positions to upgrade first
- [ ] Madden coaching dashboard — W/L trend, scheme strengths, situational play-calling tips, opponent counter guide

### EA FC / FIFA (strategy coaching)
- [ ] Manual game log form — user enters: mode (Rivals, Champions, Pro Clubs), result, score, formation used, Division/rank, opponent's formation. Store in manual_game_logs.
- [ ] FIFA AI coaching — based on logged games: custom tactics optimization, formation suggestions based on play style, skill move recommendations by player type
- [ ] Team chemistry optimizer — user inputs their squad → AI suggests swaps for max chemistry + performance
- [ ] Meta report — AI generates current meta analysis: best formations, most effective custom tactics, overpowered skill moves
- [ ] FIFA coaching dashboard — Rivals rank progress, W/L by formation, tactics breakdown, skill move practice list

### Cross-Game
- [ ] Landing page — gaming aesthetic, "Your AI Gaming Coach" hero, 4 game logos, features grid, pricing, CTA
- [ ] Stripe integration — Free: 1 analysis/day 1 game, Pro $14/mo: unlimited all games
- [ ] Settings page — manage linked accounts (BattleTag for OW, Battle.net for HS), game preferences, subscription

## Features — Growth
- [ ] Goal setting per game ("Reach Diamond in OW2", "Hit Legend in HS", "Win Division 1 in Rivals")
- [ ] Progress timeline — visual chart of rank/stat improvement over weeks
- [ ] Drill tracker — check off daily drills, streak counter
- [ ] Session review — detect burst of new logged games → AI reviews the session
- [ ] Compare with friends (OW2) — two BattleTags → side-by-side → AI analysis
- [ ] Daily tip per game — AI-generated, relevant to player's weaknesses
- [ ] Patch notes analyzer — when a game patches, AI analyzes impact on meta and updates coaching

## Features — Premium
- [ ] Tournament prep mode — AI builds a game plan for upcoming tournament/league based on opponent history
- [ ] Replay/VOD review integration — user pastes YouTube/Twitch link, AI analyzes
- [ ] Team/squad coaching — for Overwatch teams or FIFA Pro Clubs squads
- [ ] Public profile pages (statstack.gg/player/[name]) — shareable stat cards
- [ ] API access $29/mo — for Discord bots, Twitch extensions, content creators
- [ ] Coaching marketplace (future) — connect with human coaches, AI as free tier

## Bugs
- [ ] (none yet)

## Tests
- [ ] OverFast API wrapper (mocked responses, cache, private profile, invalid BattleTag)
- [ ] Blizzard HS API (OAuth flow, card search, deck lookup)
- [ ] AI coaching per game (structured output validation)
- [ ] Manual entry forms (validation, save, retrieve)
- [ ] Auth flow (signup, login, protected routes)
- [ ] Stripe (free tier limit 1/day, pro unlocks all)

## Content
- [ ] Landing page copy — hero, features per game, pricing, FAQ
- [ ] "How StatStack Works" explainer page
- [ ] SEO blog: "Best AI Coaching Tools for Overwatch 2 in 2026"
- [ ] SEO blog: "How to Climb Ranks in Hearthstone with AI Deck Analysis"
- [ ] SEO blog: "Madden Playbook Guide — AI-Powered Play Calling"
- [ ] Discord community plan
- [ ] TikTok/Shorts: "I let AI coach my Overwatch for 30 days — here's what happened"

## Optimization
- [ ] ISR for player profiles (rebuild every 15 min)
- [ ] Loading skeletons with game-themed animations
- [ ] Lazy load charts and match history
- [ ] SEO metadata + OG images per game
- [ ] Edge runtime for stat-fetching API routes
