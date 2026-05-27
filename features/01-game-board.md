# Feature: Game Board

## Summary
The game board is a grid of cells where letter tiles are placed. It is the central visual element of the game.

## Board Structure
- Grid of `boardWidth` × `boardHeight` cells (default 13×13 — see [`board-config.md`](../game-design/board-config.md)).
- Each cell can be: empty, occupied by a tile, or a bonus space (occupied or unoccupied).
- Cells are identified by (col, row) with (0,0) at top-left.

## Tile Rendering
- Each tile displays a letter and is colored for the owning player (Black or White by default).
- Tiles have a slight visual thickness/depth — a subtle **orthographic perspective** effect so the tile feels physical. This is not an isometric view — the board stays top-down but tiles have visible edges suggesting depth. This is especially important for the stacked tile effect (see Turn Mechanics).
- Bonus spaces must remain visible **even when a tile is placed on them** — show the bonus indicator underneath/around the tile somehow (e.g., a subtle colored border or icon peeking out).

## Visual States of a Cell (during a turn)
| State | Description |
|---|---|
| Empty | Plain grid cell |
| Occupied (settled) | Tile placed in a previous turn — normal rendering |
| Placed this turn (new) | Tile placed by current player this turn — visually highlighted/differentiated (e.g., glowing border, slightly raised) |
| Replacement in progress | A tile from this turn is stacked on top of an existing tile — show both tiles, top one slightly offset, so the player can see they're replacing a letter |
| Bonus space (unclaimed) | Shows the bonus value (+1, +2, +3) |
| Bonus space (claimed) | Subtly shows it has already been used (e.g., dimmed indicator) |

## Entire Board Must Be Visible
- The full board must fit within the game screen without scrolling or zooming. On small screens, the board should scale down to fit.
- No panning/scrolling the board — the whole thing is always in view.

## Acceptance Criteria
- [ ] Board renders at correct grid size per config.
- [ ] Bonus spaces are visually distinct and labeled.
- [ ] Bonus spaces show as "used" after first use.
- [ ] Tiles render with correct player color.
- [ ] Tiles placed during the current turn are visually differentiated.
- [ ] Stacked replacement tiles are clearly visible as a stack.
- [ ] Full board fits on screen without scrolling.
- [ ] Tile depth/perspective effect is present.
