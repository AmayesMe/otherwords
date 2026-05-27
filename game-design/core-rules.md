# Otherwords — Core Rules

> **Source of truth for all game mechanics.** Coding agents and QA agents should treat this file as authoritative. Any ambiguity should be flagged to Jeremy before implementing.

Also see: [`reference/`](../reference/) for physical prototype instructions (PDF).

---

## Overview

Otherwords is a two-player word game played on a grid board. Players take turns building and modifying crossword-style words using letter tiles. The winner is the player whose color covers more tiles on the board when the game ends.

---

## The Tiles

- Each letter tile has **two sides**: one side colored for Player 1, the other for Player 2.
- Default colors: **Player 1 = Black** (black tile, white letter), **Player 2 = White** (white tile, black letter).
- Custom colors may be supported in a future version.
- Tiles are placed **color-side-up** for the player who places them.
- Some tiles are **blank (wild)** — they can represent any letter. The player designates the letter when placing the tile. Unlike Scrabble, wild tiles can be **re-designated by any player** on any subsequent turn (see Wild Tile Re-designation below).

---

## The Rack

- Each player maintains a rack of letter tiles drawn from a shared bag.
- Players start each game with **7 tiles** (configurable — see [`board-config.md`](board-config.md)).
- At the end of each turn, a player draws back up to 7 tiles (or their minimum, if bonus tiles have raised it temporarily — see Bonus Spaces below).
- Players can see their own rack but **cannot see their opponent's tiles** — only the count of tiles their opponent holds.

---

## Turn Structure

On a player's turn they may do any combination of the following (subject to the validity rules below):

1. **Place new tiles** from their rack onto empty board spaces to form new words.
2. **Replace existing letters** on the board by placing a tile from their rack on top of an occupied space.
3. **Extend existing words** by adding one or more letters before or after them.
4. **Re-designate a wild tile** already on the board (change what letter it represents), provided all affected words remain valid.
5. **Pass** — end the turn without placing any tiles.
6. **Exchange tiles** — forfeit the turn entirely to blindly swap one or more tiles from the rack with the bag. No tiles are placed on the board. (See Tile Exchange below.)

A turn can involve **multiple words and multiple actions simultaneously** — a player can place tiles that form a new word, modify an existing word, and extend another word all in the same turn, as long as the resulting board state is fully valid.

When a player ends their turn (manually or when the timer expires), the system validates the resulting board. If validation fails, **the player is shown which specific word(s) were invalid**, all placed tiles are returned to their rack, and it becomes the opponent's turn.

---

## Word Rules

Words must follow these constraints (matching standard Scrabble dictionary rules):

- Words must read **left to right** or **top to bottom** only. Right-to-left and bottom-to-top are never valid.
- Minimum word length: **2 letters**.
- No proper nouns (names, places, etc.).
- All words — including any incidentally formed by adjacent tiles — must be valid entries in the official word list (see [`dictionary.md`](dictionary.md)).
- A word must consist of **connected, adjacent tiles** in a straight line with no gaps.

## First Play Rule

- The very first play of the game **must include the center star space** — cell (6,6) on a 13×13 grid. At least one tile must be placed on that space.
- On the first turn, only new word creation is allowed (there are no existing words to extend or replace yet).

## Connectivity Rule

- After the first play, **every subsequent play must connect to the existing mass of words on the board**. You cannot place tiles that have no adjacency (horizontal or vertical) to any already-placed tile.
- A "word island" — a group of tiles with no connection to the rest of the board — is never a valid play.
- Connectivity is enforced at turn submission, not during placement, so players can draft their move freely before committing.

---

## Replacing Letters

- A player may place a tile from their rack on top of an **existing tile** (own or opponent's) to replace the letter.
- The replaced tile is returned to the bag at the end of the turn.
- **You cannot replace a letter with the same letter** (e.g., replacing an A with another A is not a legal move).
- **Wild tiles cannot be replaced** — they can only be re-designated (see Wild Tile Re-designation below).
- The new tile is placed in the player's own color.
- Replacing a letter changes the word it belongs to; the resulting word must still be valid.
- Score changes accordingly: the new tile shows the replacing player's color.

---

## Extending Words (and Stealing Them)

This is the game's signature mechanic.

- If a player adds **one or more letters to either end of an existing word** (making it longer), they **flip all tiles in that word to their own color** — including any tiles that were previously the opponent's color.
- Score is recalculated immediately: the opponent loses all tiles in that word, the player gains all tiles in that word.
- Example:
  - Player 1 (Black) played STIR (4 tiles). Score: Black 4, White 0.
  - Player 2 (White) has A and T. They replace the I with A and add T to the end, changing STIR → START.
  - All 5 tiles of START flip to White. Score: Black 0, White 5.
- A word extension can be combined with a letter replacement in the same move (as in the START example above).
- Note: the extension rule applies to the *final, resulting word*. If the result is longer than the original, it counts as an extension.

## Double Flip (special confiscation)

- If a player's move **combines two existing words into a single longer word**, they confiscate all tiles from *both* original words — flipping every tile to their color.
- Example: if ANGLE and MENT are separate words and a player connects them into ENTANGLEMENT, all tiles from both original words flip to that player's color.
- This is a high-value, high-skill play that can dramatically swing the score.

## Board Buster (special confiscation)

- A **Board Buster** is any word that spans the full width (or height) of the board — **13 letters** on a 13×13 grid.
- In addition to confiscating all tiles in the word, the player earns a **+3 bonus tile reward** (on top of any regular bonus spaces used).
- Board Busters are rare, high-prestige plays. The example from the physical prototype shows a word that evolved across multiple turns: ANGLE → TANGLE → ENTANGLE → ENTANGLEMENTS.

---

## Wild Tile Re-designation

- Wild tiles on the board can be **re-designated** (their assigned letter changed) by *any player* on any subsequent turn, as long as all affected words remain valid after the change.
- Re-designating a wild tile **does not trigger a confiscation** — ownership of the wild tile does not change, and no tiles are flipped.
- Wild tiles cannot be physically replaced with another tile — only re-designated.
- Example: A wild tile was placed as an E to make TEAM. On a later turn, any player can re-designate it as an R to make TRAM, provided TRAM is valid and no other affected words become invalid.

---

## Tile Exchange

- Instead of playing tiles, a player may choose to **exchange** one or more tiles from their rack with the bag.
- The player announces they are exchanging, places the chosen tiles face-down, draws the same number of replacement tiles blindly from the bag, then returns the original tiles to the bag.
- This forfeits the turn — no tiles are placed on the board, no score changes.
- Tile exchange is **not allowed during the game-end sequence** (after the last tile has been drawn from the bag).

---

## Bonus Spaces

- The board contains bonus spaces at specific locations (see [`board-config.md`](board-config.md) for layout and count).
- Bonus space types: **+1**, **+2**, **+3** (extra tiles drawn at end of turn).
- A bonus space **only pays out the first time** it is used (i.e., the first time any tile is placed on it, regardless of color).
- If a player's turn uses one or more bonus spaces, they draw the additional tiles at the end of their turn.
- Bonus tiles are drawn on top of the standard draw-to-7, not instead of it (e.g., using a +2 space means you draw up to 9 tiles total that turn).

---

## Scoring

- Score = total number of board tiles currently showing a player's color.
- Tiles at **word intersections** are counted **once**, not twice.
- Score updates after every validated turn.
- See [`scoring.md`](scoring.md) for detailed scoring logic and edge cases.

---

## End of Game

The game-end sequence begins when the **last tile is drawn from the bag**:

1. All players complete one more turn.
2. After those turns: if any player has zero tiles in their rack, the game ends.
3. If both players still hold tiles, play continues — alternating turns until one player empties their rack or neither player can make a valid move.
4. **The bag is now closed.** Tile exchanges are no longer allowed. Players do not draw tiles at the end of their turns.
5. Replaced tiles during this sequence still physically return to the bag (as per the normal rule), but **they cannot be drawn back out** — they are gone for the remainder of the game. This prevents players from exploiting the end sequence by repeatedly replacing the same letters to avoid running out of tiles.

A player may also end the game at any point by **resigning**.

The player with the **most tiles showing their color** at the end of the game wins. Ties are possible.

## Determining First Player

**The player who creates the game goes first.** They can play their first move immediately after creating the game, without waiting for their opponent to accept the invitation. When the invited player joins, they see the board with the first move already played and it is their turn to respond. This matches the UX pattern established by Words with Friends and is the right model for Otherwords — if you're in the mood to play, you shouldn't have to wait.

The physical prototype used a tile-draw mechanic (closest to A wins, blank beats all) to determine first player. This is not needed in the digital version since the game creator always goes first, but it is preserved in the physical rules for reference.

---

## Multiplayer Variants (future)

The physical game supports 3 and 4 player team games (two teams, black and white). Players can use individual racks or shared team racks. This is noted here for future feature planning but is out of scope for the digital Phase 1.

---

## What Is NOT in Otherwords (vs. Scrabble)

- No per-letter point values.
- No double/triple letter/word score spaces (replaced by bonus tile spaces that award extra tiles).
- No manual word challenges — the digital system enforces validity automatically at turn submission.
- Wild tiles are re-designatable by any player (unlike Scrabble where blanks are locked).
- Players can make multiple words in one turn.
- Players can steal entire words by extending them.
