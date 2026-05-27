# Feature: Game Screen UI

> This feature has significant visual design requirements. Implementation decisions that affect layout, visual hierarchy, or interaction design should be reviewed with Jeremy.

## Summary
The in-game screen where players play. Everything needed to play a turn, track the game, and manage their experience should be present without scrolling.

---

## Layout Principles

- The **entire board is always visible** — no scrolling or zooming required.
- The layout should scale gracefully across screen sizes (desktop browser first, then mobile web, then native).
- **Player 1 (the player who went first) is always displayed on the left** — this is consistent with how people read (left to right) and establishes natural "ownership" of sides.

---

## Screen Elements

### Game Board
- Center of the screen.
- Full grid, always in view.
- See [`01-game-board.md`](01-game-board.md) for board rendering detail.
- Slight orthographic depth/perspective on tiles.
- Bonus spaces visible even under tiles.

### Score Display
- Both player scores always visible.
- Player 1 on the left, Player 2 on the right.
- Player names displayed alongside scores.
- Animates on turn completion.
- **Speculative score:** During a player's turn, a smaller secondary number is shown next to each player's main score indicating what the score *would be* if the current tile placement were submitted and valid. This updates in real-time as the player places and moves tiles. It disappears (or returns to match the main score) when no tiles are placed. This gives the player a sense of how their draft move is going without waiting until submission.

### Player's Tile Rack
- Shown during the player's turn.
- Displays all tiles currently in the player's hand.
- Tiles can be dragged from the rack to the board.
- During the opponent's turn: hide the rack (it's not this player's turn) — or display it greyed out/disabled.

### Opponent's Tile Count
- Show the number of tiles the opponent currently holds as plain text — e.g., **"7 tiles"**.
- **Do not show which letters the opponent has.**

### Tiles Remaining in Bag
- Visual indicator of how many tiles remain in the shared bag.
- Could be a bag icon with a count, or a visual representation of tiles left.

### Turn / Status Indicator
- Clear indicator of whose turn it is.
- If it is the opponent's turn: "Waiting for [Opponent Name]..." message.

### Timer (when active)
- Countdown timer visible during the player's turn.
- When time expires, auto-submits the turn for validation.
- Should be visually prominent as time runs low.

### Action Buttons (active during player's turn)
- **End Turn** — submits the turn for validation.
- **Reset Turn** — returns all placed tiles this turn back to the rack.
- **Pause** (optional) — hides all letters on the board and in the rack to prevent "buying time" by pretending to pause. The opponent's letters are already hidden; this hides the player's own letters and board tiles. **Flag for Jeremy: is this a needed feature?**

### Room Code
- Discreet but accessible display of the current game's room code (so players can reshare it).
- Could be a small icon that reveals the code on tap/click.

### Navigation
- A way to return to the main menu.
- A way to resign/end the game early (with confirmation prompt).

---

## Opponent's Last Turn Replay

When a player returns to a game and it is their turn, before they can play they are shown an **animated replay of their opponent's last turn**:

- Show the board state **before** the opponent's turn.
- Animate the tiles being placed/changed (letters appear, tiles flip color).
- Animate the score counter changing.
- Show the board state **after** the opponent's turn.
- Provide a "Skip" or "Got it" button to dismiss the replay and begin playing.

The replay should feel like watching the opponent's move happen in real time — not just a before/after comparison.

---

## Pause Behavior
If pause is implemented:
- All letter tiles on board show as blank/hidden.
- Player's rack is hidden.
- "Resume" button shown.
- The game timer (if active) should pause too.

---

## Acceptance Criteria
- [ ] Full board always visible without scrolling.
- [ ] Both scores displayed with player names; Player 1 on left.
- [ ] Speculative score shown as smaller secondary number during active turn, updates in real-time as tiles are placed.
- [ ] Player's rack shown and interactive during their turn.
- [ ] Opponent tile count shown as text (e.g., "7 tiles"), not as letters.
- [ ] Tiles remaining in bag shown.
- [ ] Whose turn it is clearly indicated.
- [ ] Timer shown and functional when enabled.
- [ ] Timer auto-submits turn on expiry.
- [ ] "End Turn" and "Reset Turn" buttons functional.
- [ ] Room code accessible from game screen.
- [ ] Back-to-menu navigation present.
- [ ] Resign option present with confirmation.
- [ ] Opponent's last turn animated replay shown when player returns to their turn.
- [ ] Replay has a skip/dismiss option.
- [ ] Score animation plays at end of turn.
