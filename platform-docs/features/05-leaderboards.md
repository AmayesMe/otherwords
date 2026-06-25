# Feature: Leaderboards

## Goal
Every game can have one or more leaderboards. Players can see how they rank globally and among friends. Leaderboards update in near-realtime.

## Time Filter Options (all leaderboards support these)
- Today
- This week
- This month
- This year
- All time

## Scope Filter Options
- All players
- Friends only

## Where Leaderboards Live
- **Inside the game:** Compact view — top 5 + your rank + your score. Shown after each round/game.
- **On the game's platform page:** Full leaderboard with all filters. This is the canonical leaderboard view.

## Multiple Leaderboards Per Game
Some games will have more than one leaderboard (e.g., "Crossword Mode" and "Chain Mode" for Hidden Clues). Each is registered separately with a `leaderboard_id`.

## Data
Each leaderboard entry stores:
- `user_id`
- `game_id`
- `leaderboard_id` (which leaderboard within a game)
- `score` (integer)
- `metadata` (jsonb — game-specific extra data, e.g. puzzle type, time taken)
- `played_at` (timestamp)

Multiple entries per user are allowed — we keep all scores and surface the best or most recent depending on game config.

## Score Display Mode (per game config)
- `best` — show the player's all-time best score for the period
- `latest` — show the player's most recent score
- `cumulative` — sum of all scores in the period

## Platform SDK
```typescript
submitScore(gameId: string, leaderboardId: string, score: number, metadata?: object)
getLeaderboard(gameId: string, leaderboardId: string, options: {
  timeFilter: 'today' | 'week' | 'month' | 'year' | 'all',
  scope: 'global' | 'friends',
  limit?: number,
  offset?: number
})
```

## Admin Controls
- Enable/disable leaderboards per game
- Set score display mode per leaderboard
- Clear a leaderboard (nuclear option, requires confirmation)

## Open Questions
- [ ] Should scores be validated server-side for anti-cheat? (Recommended yes for competitive games — Jeremy to confirm priority)
- [ ] Public vs. private leaderboard option? (Jeremy to decide)
