# Otherwords — Board Configuration & Tuning Variables

> These values are **design tuning variables** — they have not all been extensively playtested in digital form. They must be externalized in a configuration file so Jeremy can adjust them without touching code. See `tech/architecture.md` for implementation guidance.

---

## Philosophy

The physical prototype established the base ruleset, but some variables need digital playtesting to tune. All of the values below should live in a single, human-readable config file (e.g., `game.config.json` or `game.config.ts`) that is easy to edit.

---

## Board Size

| Variable | Default | Notes |
|---|---|---|
| `boardWidth` | 13 | Number of columns — confirmed from physical prototype |
| `boardHeight` | 13 | Number of rows — confirmed from physical prototype |

The board is a 13×13 square grid. Cells are identified by (column, row) with (0,0) at the top-left. The center star space is (6,6). The maximum possible word length is 13 letters (a full row or column — see Board Buster in core-rules).

---

## Tile Bag Composition

The bag is a shared pool from which both players draw. The physical prototype used the standard Scrabble letter distribution as a starting point. Since Otherwords has no per-letter point values, the specific Hasbro IP is not at risk — but Jeremy wants to tune the distribution for digital play anyway, as multi-word turns and the steal mechanic affect letter throughput differently than Scrabble.

| Variable | Default | Notes |
|---|---|---|
| `tileBagDistribution` | See below | Object mapping each letter to its count |
| `blankTileCount` | 2 | Blank/wild tiles — can be re-designated by any player |

Starting distribution (from physical prototype — treat as baseline, subject to playtesting):
```
A×9, B×2, C×2, D×4, E×12, F×2, G×3, H×2, I×9, J×1, K×1,
L×4, M×2, N×6, O×8, P×2, Q×1, R×6, S×4, T×6, U×4, V×2,
W×2, X×1, Y×2, Z×1, Blank×2
```
Total: 100 tiles.

> **Tuning note:** This distribution was used in the physical prototype. Digital playtesting should evaluate whether the 13×13 board and multi-word/steal mechanics require adjustments (e.g., fewer rare letters, more vowels, more or fewer blanks).

---

## Rack Size

| Variable | Default | Notes |
|---|---|---|
| `startingRackSize` | 7 | Tiles each player starts the game with |
| `minimumRackSize` | 7 | Minimum tiles a player draws back up to after a turn |

After a turn, a player draws tiles until they hold `minimumRackSize` tiles (or the bag is empty). Bonus tiles can temporarily increase tiles held above this number.

---

## Bonus Spaces

Bonus spaces award extra tiles at end of turn the **first time** they are used.

| Variable | Default | Notes |
|---|---|---|
| `bonusSpaces` | See layout below | Array of `{ col, row, bonus }` objects |

### Default Bonus Space Layout (from physical prototype)

The physical prototype uses a **quad-symmetrical** layout. Coordinates use (col, row), 0-indexed from top-left. Center star is (6,6).

| Type | Count | Bonus |
|---|---|---|
| Single Bonus Space | 16 | +1 extra tile |
| Double Bonus Space | 8 | +2 extra tiles |
| Triple Bonus Space | 4 | +3 extra tiles |
| **Total** | **28** | |

#### Triple Bonus Spaces — 4 (read from physical board images, high confidence)
```
(0,0)  (12,0)
(0,12) (12,12)
```
The four corners.

#### Double Bonus Spaces — 8 (read from physical board images, high confidence)
```
(4,0)  (8,0)
(0,4)          (12,4)
(0,8)          (12,8)
(4,12) (8,12)
```
Along each edge at columns/rows 4 and 8.

#### Single Bonus Spaces — 16 (best estimate from physical board images — adjust via board editor during playtesting)
```
(1,1)   (11,1)   (1,11)   (11,11)   ← just inside each corner
(3,3)   (9,3)    (3,9)    (9,9)     ← inner quadrant diagonal
(2,6)   (6,2)    (10,6)   (6,10)    ← midpoint of each inner half-side
(5,5)   (7,5)    (5,7)    (7,7)     ← ring around center
```

> **Note:** Triple and double positions are read directly from the physical game instruction PDF with high confidence. Single positions are a best estimate from the same images and may need adjustment. Use the in-game visual board editor (Feature 08) to tune these once the game is playable.

> **For coding agents:** Implement the visual board editor from Feature 08 — this is the primary tool for Jeremy to adjust bonus space positions without touching config files.

---

## Turn Timer

| Variable | Default | Notes |
|---|---|---|
| `timerEnabled` | `false` | Whether turns have a time limit |
| `timerDurationSeconds` | 240 | Per-turn time limit when timer is on (4 minutes — matches physical prototype default) |

When the timer expires, the current board state (tiles placed so far that turn) is submitted for validation. If invalid, the turn is recalled.

---

## Game End Conditions

| Variable | Default | Notes |
|---|---|---|
| `endOnBagEmpty` | `true` | Game ends when bag is empty and active player cannot move |
| `endOnConsecutivePasses` | `true` | Game ends after both players pass consecutively |
| `maxConsecutivePasses` | 2 | Number of consecutive passes that trigger game end |
