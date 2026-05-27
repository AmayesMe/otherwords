# Feature: Scoring

## Summary
Compute and display each player's score based on the number of board tiles currently showing their color. Score updates at the end of each validated turn.

## Data Model
Each tile on the board has an `owner` field: `player1 | player2`. Score is derived entirely from counting tiles by owner. This means score does not need to be stored separately — it can always be computed from board state.

However, for performance and UI animation purposes, the system should maintain a running score that updates after each turn commit.

## Score Computation
See [`scoring.md`](../game-design/scoring.md) for the full rules and worked examples.

In brief:
- `player1Score` = count of board tiles where `owner === 'player1'`
- `player2Score` = count of board tiles where `owner === 'player2'`
- Intersection tiles are counted once (they have one owner at any time).

## Ownership Changes During a Turn

When a turn is committed, ownership changes occur in this order:

1. **Letter replacements:** The replaced tile is removed from the board. The new tile is added with `owner = currentPlayer`.
2. **New placements:** Each new tile added to an empty space has `owner = currentPlayer`.
3. **Word extensions:** For each word that became longer this turn, scan all tiles in that word and set `owner = currentPlayer` on every tile.

Note: a tile's ownership may be set multiple times if it is part of multiple extended words in the same turn. The final result is always `owner = currentPlayer` for all tiles in any extended word.

## Score Display
- Both scores are shown persistently in the game UI.
- The player going first (Player 1) is always shown on the **left**; Player 2 on the right.
- Score updates animate at the end of a turn: tiles visually flip to the new owner's color, and the score counters animate up/down.

## Turn Replay Score Animation
When a player views their opponent's last turn (on return to the game), the score animation plays out as part of the replay:
- Tiles flip from old color to new color.
- Score counters animate from the pre-turn state to the post-turn state.
- Timing should feel satisfying — not instant, not slow.

## Acceptance Criteria
- [ ] Score correctly counts tiles per owner after each turn.
- [ ] Intersection tiles are counted once.
- [ ] Score reflects ownership changes from replacements.
- [ ] Score reflects ownership changes from extensions (all word tiles flip to current player).
- [ ] Score animates at turn end.
- [ ] Player 1 score always on the left.
- [ ] Score is accurate after complex turns (multiple words, replacements, and extensions in one turn).
