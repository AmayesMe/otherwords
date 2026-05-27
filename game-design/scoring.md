# Otherwords — Scoring System

> For the coding agent implementing score computation. Always read alongside [`core-rules.md`](core-rules.md).

---

## Core Principle

A player's score equals the **number of board tiles currently showing their color**. There are no letter values, no multipliers, no end-game bonuses. The score is purely area control.

---

## Counting Rules

- Each tile on the board is owned by exactly one player at any moment (the player whose color is face-up).
- A tile at the **intersection of two words** is counted **once**, not once per word.
- Blank (wild) tiles count the same as any other tile — they are worth 1 point to whoever's color is showing.
- Tiles still in the bag or in a player's rack do not contribute to score.

---

## When Score Changes

Score changes happen at the **end of a validated turn**, never mid-turn. Specifically:

| Event | Score Effect |
|---|---|
| Player places new tile(s) on empty space(s) | +1 per tile placed, for the placing player |
| Player replaces an opponent tile | Placing player +1, opponent -1 |
| Player extends a word (making it longer) | All tiles in the extended word flip to placing player's color. Opponent loses those points; placing player gains them. |
| Opponent's turn is recalled (invalid move) | Score does not change |

---

## Extension Scoring Detail

When a word is extended:

1. Count the total number of tiles in the *new, longer word* (including the newly placed tiles).
2. Of those, count how many were previously showing the opponent's color — call this `flipped`.
3. How many were already showing the extending player's color — call this `already_owned`.
4. How many are new tiles placed this turn — call this `new_tiles`.

Score delta for extending player: `+flipped + new_tiles`
Score delta for opponent: `-flipped`

(Tiles already owned by the extending player don't change ownership, they just stay.)

---

## Double Flip Scoring

A Double Flip occurs when a player's move combines two separate existing words into one longer word. All tiles from *both* original words flip to the current player's color.

- Count the total tiles across both original words (minus any shared intersection tile, counted once).
- All of those tiles become `owner = currentPlayer`.
- Any newly placed tiles also become `owner = currentPlayer`.
- Score delta is calculated across the combined set.

## Board Buster Bonus

When a player creates a 13-letter word (full board span), they earn +3 bonus tiles at the end of their turn in addition to confiscation and any regular bonus spaces triggered. This is tracked separately from the score but should be noted in the game event log.

---

## Replacement Scoring Detail

When a single letter is replaced (without extending the word):

- The replaced tile leaves the board (goes to bag) — neither player loses a point for the removal.
- The replacement tile is placed in the replacing player's color.
- Net effect: if the replaced tile was the opponent's, opponent -1, replacing player +1. If it was the replacing player's own tile (swapping own tile), no score change.

---

## Score Display

- Both scores should always be visible during a game.
- Score should animate/update visually at the end of each validated turn to reflect changes.
- When returning to a game mid-session (after opponent has played), the player should see an animated replay of how the score changed during the opponent's last turn.

---

## Worked Examples

### Example 1: New word on empty board
- Player 1 (Black) plays STIR on an empty board.
- Score: Black 4, White 0.

### Example 2: New crossing word
- Player 2 (White) plays HAT, crossing the T in STIR.
- White tiles: H, A, and the T (now White, previously Black).
- Black tiles: S, I, R (the T flipped to White).
- Score: Black 3, White 3. (T counted once, as White.)

Wait — the T was Black's. White replaced it with their own T? No — in Otherwords, you don't need to replace a letter to cross it. Crossing uses the existing tile. The existing T in STIR (Black) is also the T in HAT. Ownership of that T doesn't change just because a new word crosses it. Only replacement or extension changes ownership.

### Corrected Example 2: New crossing word
- Player 2 (White) plays HA, crossing the existing T in STIR (Black).
- H and A are new White tiles. T stays Black.
- Score: Black 4, White 2.

### Example 3: Word extension / steal
- Board: STIR (all Black). Score: Black 4, White 0.
- Player 2 (White) replaces I with A and adds T to end → START (all 5 tiles become White).
- Score: Black 0, White 5.

### Example 4: Intersection tile in two stolen words
- Tile at grid position (5,5) is at the intersection of two words, both of which get extended in the same turn.
- The tile flips once. It is counted once in the score for the extending player.
