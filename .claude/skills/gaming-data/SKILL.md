# Gaming Data Skill

## OverFast API (Overwatch 2)
- Base URL: https://overfast-api.tekrop.fr/
- No API key required (free, community-maintained)
- Player ID format: "Player-1234" (BattleTag with `-` replacing `#`)

### Endpoints
- `GET /players/{player_id}/summary` — Profile summary (username, avatar, endorsement, competitive ranks)
- `GET /players/{player_id}/stats` — Detailed stats (per-hero stats for each game mode)
- `GET /players/{player_id}/stats?gamemode=competitive` — Competitive only
- `GET /heroes` — All hero metadata (name, role, description, abilities)
- `GET /heroes/{hero_key}` — Single hero details

### Response Handling
- 200: Success with player data
- 404: Player not found (invalid BattleTag)
- 403/422: Private profile — display "This profile is set to private. The player needs to set their career profile to public in Overwatch settings."
- 429: Rate limited — exponential backoff starting at 1s
- 500+: API down — serve cached data if available, show maintenance message if not

### Caching Strategy
- Cache key: `ow_stats:{player_id}:{gamemode}`
- TTL: 15 minutes
- Store in Supabase `player_stats` table with `fetched_at` timestamp
- On cache hit within TTL: return cached data
- On cache miss or expired: fetch fresh, update cache, return

## Blizzard Hearthstone API
- Base URL: https://us.api.blizzard.com/hearthstone/
- Auth: OAuth 2.0 client_credentials flow via https://oauth.battle.net/token
- Required env: BLIZZARD_CLIENT_ID, BLIZZARD_CLIENT_SECRET

### OAuth Flow
```typescript
const token = await fetch('https://oauth.battle.net/token', {
  method: 'POST',
  headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
  body: `grant_type=client_credentials&client_id=${id}&client_secret=${secret}`
});
```

### Endpoints
- `GET /cards?locale=en_US&pageSize=20&page=1` — Card search
- `GET /cards/{idOrSlug}` — Single card details
- `GET /deck?code={deckCode}` — Decode a deck code
- `GET /metadata` — Game metadata (sets, types, rarities, classes)

### Caching Strategy
- Card data: 24 hour TTL (cards don't change between patches)
- Metadata: 24 hour TTL
- Refresh on patch days (check Blizzard patch notes)

## HSReplay.net (Hearthstone Meta)
- Community-driven meta statistics
- Deck win rates, archetype matchups, mulligan guides
- Cache TTL: 1 hour (meta shifts throughout the day)

## Manual Entry — Madden NFL/CFB
No EA/Madden stats API exists. Users manually log games.

### Form Fields
- `game_mode`: enum (H2H Online, MUT Champions, MUT Seasons, Franchise, College Football)
- `result`: enum (Win, Loss, OT Win, OT Loss)
- `user_score`: integer (0-99)
- `opponent_score`: integer (0-99)
- `offensive_scheme`: text (e.g., "Spread", "West Coast", "Gun Heavy")
- `defensive_scheme`: text (e.g., "3-4 Odd", "Nickel", "46 Bear")
- `opponent_tendencies`: text (e.g., "Heavy run", "Blitz happy", "Zone coverage")
- `key_plays`: text (notable plays or turning points)
- `playbook_offense`: text (which playbook used)
- `playbook_defense`: text (which playbook used)
- `notes`: text (free-form)

### Validation
- Score range: 0-99
- Result required
- Game mode required
- At least one scheme field recommended

## Manual Entry — EA FC/FIFA
No EA FC stats API exists. Users manually log games.

### Form Fields
- `game_mode`: enum (Division Rivals, FUT Champions, Pro Clubs, Seasons, Volta)
- `result`: enum (Win, Loss, Draw)
- `user_score`: integer (0-30)
- `opponent_score`: integer (0-30)
- `formation_used`: text (e.g., "4-2-3-1", "4-3-3 Attack")
- `opponent_formation`: text
- `division_rank`: text (e.g., "Division 4 Rank II")
- `custom_tactics`: text (e.g., "Long Ball, Press After Possession Loss")
- `key_players`: text (standout performers)
- `notes`: text (free-form)

### Validation
- Score range: 0-30
- Result required
- Game mode required
- Formation recommended

## Edge Cases Reference
- **Private OW profiles:** OverFast returns 403/422, display helpful message about making profile public
- **BattleTag validation:** Must match pattern `^[A-Za-z0-9]+\-[0-9]+$` (after converting # to -)
- **Blizzard maintenance:** Typically Tuesday mornings. Token refresh may fail. Serve cached data.
- **HSReplay scraping:** May change structure. Build resilient parsers with fallbacks.
- **Manual entry abuse:** Validate score ranges, don't allow future dates, rate limit submissions.
