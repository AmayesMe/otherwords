# QA Test Scenarios

> For QA agents and human testers. These scenarios validate both game rules and UI behavior. Always read [`game-design/core-rules.md`](../game-design/core-rules.md) before running tests.

---

## Category 1: Word Validation

### QA-V01: Valid new word placed on empty board
- **Setup:** Empty board, Player 1's turn.
- **Action:** Place tiles spelling CAT horizontally.
- **Expected:** Turn is accepted. CAT appears in Player 1's color. Score: P1=3, P2=0.

### QA-V02: Invalid word rejected
- **Setup:** Empty board, Player 1's turn.
- **Action:** Place tiles spelling ZQX horizontally. End turn.
- **Expected:** Turn is rejected. Tiles return to rack. Non-specific error shown. Opponent's turn begins.

### QA-V03: Real-time validation does NOT occur
- **Setup:** Empty board, Player 1's turn.
- **Action:** Place tiles spelling ZQX. Observe UI during placement (before ending turn).
- **Expected:** No validation feedback, no error state, no highlight indicating invalidity during placement. Nothing happens until End Turn is pressed.

### QA-V04: Incidental word formed is invalid
- **Setup:** Board has CAT horizontally. Player 2 adds a tile below the C that forms an invalid vertical sequence.
- **Expected:** Entire turn rejected even though Player 2 may not have intended to form a vertical word.

### QA-V05: Proper noun rejected
- **Setup:** Empty board.
- **Action:** Place tiles spelling JAN.
- **Expected:** Turn rejected (proper noun not in dictionary).

### QA-V06: Two-letter minimum enforced
- **Setup:** Empty board.
- **Action:** Place a single tile to form a 1-letter "word."
- **Expected:** Turn rejected.

### QA-V07: Blank tile validation
- **Setup:** Player has a blank tile. Assign it to 'E'. Place tiles spelling NET.
- **Expected:** NET is valid. Blank tile displays as E. Score reflects tiles correctly.

---

## Category 2: Scoring

### QA-S01: Basic scoring
- **Setup:** Player 1 plays TIMER (5 tiles). Player 2 plays HAT crossing the T in TIMER.
- **Expected:** 
  - TIMER tiles: all Player 1 (T is shared with HAT but stays Player 1's).
  - HAT tiles: H and A are Player 2. T stays Player 1 (just crossed, not replaced or extended).
  - Score: P1=5, P2=2.

### QA-S02: Letter replacement scoring
- **Setup:** Player 1 has played CAT (score P1=3, P2=0). Player 2 replaces the A with O to make COT.
- **Expected:** O tile is Player 2's. A returns to bag. Score: P1=2, P2=1.

### QA-S03: Word extension / steal
- **Setup:** Player 1 played STIR (4 tiles, score P1=4, P2=0). Player 2 replaces I with A and adds T → START (5 tiles).
- **Expected:** All 5 tiles of START flip to Player 2. Score: P1=0, P2=5.

### QA-S04: Intersection counted once
- **Setup:** Two words share a tile at an intersection. Both words are entirely one player's color.
- **Expected:** The intersection tile counts as 1 point for that player, not 2.

### QA-S05: Complex multi-action turn scoring
- **Setup:** Player 1 has STIR (4) and CAT (3) on the board. Score: P1=7, P2=0.
- **Action (Player 2):** In one turn, extend STIR → START (steal 5) and replace A in CAT with O → COT.
- **Expected:** Score: P1=2 (CO of COT remain — wait, COT is now modified. The T in COT stays P1 unless it was part of an extended word — it wasn't, it was replaced.) 
  - START: all 5 tiles P2. (+5 for P2, -4 for P1 from STIR)
  - COT: C and T stay P1 (not extended, only A replaced). O is P2.
  - Score: P1=2 (C, T in COT), P2=6 (START×5 + O in COT).
- **Note to QA agent:** Work through this carefully. Document your calculation if the result differs.

---

## Category 3: Turn Mechanics

### QA-T01: Tile drag and drop
- **Action:** Drag a tile from rack to empty board cell.
- **Expected:** Tile appears on board in highlighted (current-turn) state. Rack shows tile removed.

### QA-T02: Tile replacement visual
- **Action:** Drag a tile from rack onto an occupied cell.
- **Expected:** Stacked tile effect — both tiles visible, new on top. Both tiles shown as part of this turn's placement.

### QA-T03: Recall individual tile
- **Action:** Place a tile on the board, then drag it back to the rack.
- **Expected:** Tile returns to rack. Board cell returns to its previous state.

### QA-T04: Reset Turn button
- **Action:** Place 3 tiles on the board. Click "Reset Turn."
- **Expected:** All 3 tiles return to rack. Board returns to its state at the start of the turn.

### QA-T05: Same letter replacement blocked
- **Action:** Try to place an A tile on top of an existing A tile.
- **Expected:** Move rejected (prevented during placement or on End Turn).

### QA-T06: Timer auto-submit
- **Setup:** Timer enabled, short duration (e.g., 10 seconds for testing).
- **Action:** Begin placing tiles but do not end turn. Wait for timer to expire.
- **Expected:** Board state at timer expiry is submitted for validation. If valid, turn commits. If not, recalled.

---

## Category 4: Bonus Spaces

### QA-B01: Bonus tile award
- **Setup:** A +2 bonus space exists at (3,3). Player 1 places a tile there.
- **Expected:** At turn end, Player 1 draws 2 extra tiles (draws up to 7+2=9 tiles).

### QA-B02: Bonus space used only once
- **Setup:** Player 1 used the +2 bonus space at (3,3) last turn.
- **Action:** Player 2 plays a tile on (3,3) (replacing Player 1's tile).
- **Expected:** Player 2 does NOT receive bonus tiles. The space is marked as used.

### QA-B03: Bonus space visible under tile
- **Action:** Place a tile on a bonus space.
- **Expected:** The bonus space indicator is still subtly visible beneath/around the tile.

---

## Category 5: Multiplayer

### QA-M01: Create and join game
- **Action:** Player 1 creates a game, enters their name. System takes them directly to the game screen.
- **Expected:** Player 1 can play their first move immediately. After submitting, room code is shown.
- **Action (continued):** Player 2 opens the link/enters the room code and enters their name.
- **Expected:** Player 2 sees the board with Player 1's first move played. It is Player 2's turn.

### QA-M02: Async turn flow
- **Action:** Player 1 completes a turn. Close the browser. Open as Player 2 (different session).
- **Expected:** Player 2 sees the game with "Your turn" status. Menu screen reflects current game state.

### QA-M03: Last turn replay
- **Action:** Player 1 plays a turn. Player 2 opens the game.
- **Expected:** Before Player 2 can play, they see an animated replay of Player 1's last move. Tiles animate into position, score animates.

### QA-M04: Multiple simultaneous games
- **Action:** Player creates 3 separate games with 3 different opponents (or simulated opponents).
- **Expected:** All 3 appear on the menu screen with correct status and scores.

---

## Category 6: Edge Cases & Adversarial Play

### QA-E01: Empty bag, player cannot move
- **Setup:** Bag is empty. Player has tiles but cannot form any valid word.
- **Expected:** Game end condition triggered (TBD per `board-config.md`).

### QA-E02: Word both extended and has letter replaced in same turn
- **Action:** Extend a word AND replace one of its internal letters in the same move.
- **Example:** STIR → START (A replaces I, T added at end).
- **Expected:** All tiles of resulting word flip to current player. Turn is valid if START is in dictionary.

### QA-E03: Two words extended in same turn sharing a tile
- **Setup:** Two crossing words both get extended in the same turn. They share an intersection tile.
- **Expected:** Intersection tile flips once and is counted once in the score.

### QA-E04: Resigned game
- **Action:** Player clicks "Resign" and confirms.
- **Expected:** Game ends immediately. Opponent wins. Game archived with outcome.

### QA-E05: Double Flip
- **Setup:** ANGLE (5 tiles, Player 1) and MENTS (5 tiles, Player 1) exist as separate words with a gap between them.
- **Action:** Player 2 fills in the gap to create ENTANGLEMENTS.
- **Expected:** All tiles from both original words flip to Player 2. Score reflects full confiscation of both words plus new tiles.

### QA-E06: Board Buster (13-letter word)
- **Action:** A player creates a valid 13-letter word spanning the full board width.
- **Expected:** All tiles confiscated (flip to current player). Player earns +3 bonus tiles at end of turn in addition to any regular bonus spaces used.

### QA-E07: Wild tile re-designation by original player
- **Setup:** Player 1 placed a wild tile as E (used in TEAM).
- **Action:** On Player 1's next turn, they re-designate the wild as R (making TRAM), without extending the word.
- **Expected:** Turn is valid if TRAM is in dictionary. No confiscation occurs. Wild tile ownership does not change.

### QA-E08: Wild tile re-designation by opponent
- **Setup:** Player 1 placed a wild tile as E (used in TEAM, Player 1 owns all tiles).
- **Action:** Player 2 re-designates the wild as R (making TRAM) as part of their turn.
- **Expected:** Re-designation is valid. No confiscation from the re-designation alone. Wild tile ownership does not change (still Player 1's color). If Player 2 also extended the word in the same turn, confiscation would apply to the extension.

### QA-E09: Wild tile cannot be replaced
- **Action:** Player attempts to place a regular tile on top of a wild tile on the board.
- **Expected:** Move rejected. Wild tiles can only be re-designated, not physically replaced.

### QA-E10: Tile exchange
- **Action:** Player selects 3 tiles from their rack and triggers tile exchange.
- **Expected:** Turn ends (opponent's turn begins). Player receives 3 new tiles drawn blindly from bag. No board changes. No score change.

### QA-E11: Tile exchange not allowed during game-end sequence
- **Setup:** Bag is empty (game-end sequence active).
- **Action:** Player attempts to exchange tiles.
- **Expected:** Exchange option is unavailable or blocked.

### QA-E12: Game creator goes first immediately
- **Setup:** Player 1 creates a new game and enters their name.
- **Expected:** Player 1 is taken directly to the game screen and can play their first turn without waiting. Room code is shown after first turn is submitted.

---

## Category 7: Game-End Sequence

### QA-G01: Final turn after bag empties
- **Setup:** Last tile is drawn from the bag during Player 1's turn.
- **Expected:** Both players complete one more turn. Game does not end immediately when bag empties.

### QA-G02: Game ends when a player empties their rack post-bag
- **Setup:** Bag is empty. Both players have completed their final turn. Player 1 still has 2 tiles; Player 2 places their last tile.
- **Expected:** Game ends immediately when Player 2 empties their rack. Final score tallied.

### QA-G03: No tiles drawn at end of turn during game-end sequence
- **Setup:** Bag is empty, game-end sequence active.
- **Action:** Player submits a valid turn.
- **Expected:** Player does not draw any replacement tiles. Rack count decreases.

### QA-G04: Replaced tiles cannot be re-drawn during game-end sequence
- **Setup:** Bag is empty, game-end sequence active. Player replaces a letter on the board — that tile returns to the bag.
- **Expected:** The returned tile is NOT drawable. It is gone for the remainder of the game. Players cannot exploit replacement to indefinitely cycle tiles and avoid emptying their rack.
