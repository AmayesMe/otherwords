# Feature: Turn Mechanics

## Summary
Everything that happens during a player's turn — placing tiles, replacing letters, extending words, and ending the turn.

## Turn Flow

1. Player's turn begins (either at game start or after opponent completes their turn).
2. If returning to the game, player is shown their **opponent's last turn replay** first (see Feature 07).
3. Player sees their tile rack (7+ tiles) and the current board state.
4. Player drags tiles from rack to board (or taps to select and place). They may:
   - Place tiles on empty cells (forming new words or parts of words).
   - Place a tile on an occupied cell (replacing the existing letter).
   - A combination of both.
5. During the turn, placed tiles are visually differentiated. Stacked replacements show both tiles.
6. Player can **recall any tile** placed during this turn back to their rack at any time before ending their turn.
7. A **"Reset Turn" button** returns all placed tiles to the rack at once.
8. Player clicks **"End Turn"** (or the timer expires).
9. The system validates all words on the board (see Feature 03).
   - If valid: turn is committed, score updates, tiles are drawn, opponent's turn begins.
   - If invalid: the specific invalid word(s) are shown to the player, all placed tiles return to their rack, and it becomes the opponent's turn. The naming of the offending words is the only feedback — no harsher penalty.

## Drag-and-Drop Interaction
- Tiles in the rack can be **clicked and dragged** to a board cell.
- On touch devices (future iOS), this will be a tap-to-select, tap-to-place model.
- A tile being dragged should be visually lifted above the board.
- Dropping onto an occupied cell shows the stack effect immediately.
- Dropping onto an invalid cell (out of bounds, etc.) should snap the tile back to the rack.

## Tile Replacement Rules (enforced during turn)
- A player may place a tile on an occupied cell only if:
  - The new tile represents a **different letter** than the one currently there (you cannot replace A with A).
- The replaced tile is shown in the stack and is returned to the bag when the turn is committed.

## What the Player Sees During Their Turn
- Their own rack of tiles.
- The board with:
  - Settled tiles (from previous turns).
  - Any tiles placed this turn (highlighted).
  - Any stacked replacements.
- Current score (updates speculatively? **TBD** — may confuse player if the move is invalid).
- Reset Turn button.
- End Turn button.
- Timer (if active).

## Speculative Score Display
**Resolved:** During a turn, a smaller secondary number is shown next to each player's main score indicating the score *as it would be* if the current placement were valid and submitted. This updates live as tiles are placed and moved. The main score does not change until the turn is committed. See [`07-ui-game-screen.md`](07-ui-game-screen.md) for display details.

## Acceptance Criteria
- [ ] Player can drag tiles from rack to board.
- [ ] Placed tiles are visually distinct from settled tiles.
- [ ] Replacement tiles show a stacked visual on top of existing tile.
- [ ] Player can drag tiles back from board to rack.
- [ ] "Reset Turn" returns all placed tiles to rack.
- [ ] "End Turn" triggers validation.
- [ ] Timer expiry triggers validation.
- [ ] On invalid move, all placed tiles return to rack.
- [ ] Replaced tile is returned to bag (not rack) on valid submission.
- [ ] Player cannot replace a letter with the same letter.
- [ ] Draw tiles up to minimum rack size at end of successful turn.
- [ ] Bonus tiles drawn correctly if bonus spaces were used.
