# Feature: Coins (Virtual Currency)

## Goal
Players earn coins by playing games. Coins are always visible (platform header + inside games). Balance updates in realtime. The system is extensible — coins may eventually be spendable, but for now they are purely earned and displayed.

## How Coins Are Earned
1. **Game completion bonus** — earned when a game/round ends, based on score
2. **In-game collection** — some games will have coins appear during gameplay that the player clicks/taps to collect
3. **Bonus events** — platform-level bonuses (daily login, streaks, special events) — future feature

## Payout Rules
Payout rates are configurable per game via the admin dashboard. Default structure:
- Base payout: X coins per game played (regardless of score)
- Score multiplier: higher scores earn more coins
- Perfect/bonus: games can award bonus coins for exceptional performance

The exact payout matrix for each game is set by Jeremy in the admin dashboard — never hardcoded.

## In-Game Coin Collection
For games that support it:
- Coins appear as collectible objects during gameplay
- Player clicks/taps to collect them
- Game emits `collectCoin()` to the Platform SDK
- Platform SDK validates and credits the coin server-side (client cannot self-report)
- Coin balance in the header updates in realtime via Supabase Realtime subscription

## Anti-Cheat
- All coin awards go through the platform API — games never directly write to the coin balance
- Server validates the award is reasonable for the game context
- Rate limiting prevents rapid duplicate requests

## Display
- Coin balance shown in platform header at all times (when logged in)
- Coin balance shown inside games (injected by game shell)
- Balance animates when coins are awarded (satisfying +N animation)
- Coin icon: TBD by Jeremy (design decision)

## Platform SDK
```typescript
awardCoins(amount: number, reason: string, gameId?: string) // server-side validation
collectCoin(gameId: string) // for in-game coin pickups
onCoinBalanceChange(callback: (newBalance: number) => void) // realtime subscription
```

## Data
All coin awards are logged in `coin_transactions` table for full audit trail.

## Admin Controls (in admin dashboard)
- Set base payout per game
- Set score multiplier curve per game
- Set bonus coin amounts
- View coin economy stats (total coins in circulation, average earned per session)
- Adjust payout rates globally or per game

## Open Questions
- [ ] Will coins ever be spendable? On what? (Jeremy to decide — shop, power-ups, cosmetics?)
- [ ] Daily login bonus? (Jeremy to decide)
- [ ] Coin icon design (Jeremy to design)
- [ ] Should coin balance be shown on public player profiles? (Jeremy to decide)
