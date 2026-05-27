# Otherwords — Tile Animation Specification

> **For coding agents:** Tile animations are a core part of the game experience — not polish added at the end. Implement these correctly from the start. The flip animation in particular is a signature moment in every turn.

---

## Tile Flip Animation

### Approach: CSS 3D Transforms

Tile flips use **CSS 3D transforms** — specifically `rotateY()` with `perspective` on the parent container. This approach:

- Is **GPU-accelerated** by all modern browsers — silky 60fps
- Produces a **genuinely three-dimensional** appearance with zero aliasing or visible polygon edges
- Requires no 3D engine or canvas renderer
- Is the industry-standard approach for card/tile flip animations on the web

Do **not** simulate a flip by scaling X to 0 and back. That looks dated and flat.

### Implementation

```
Container: perspective: 800px (adjust to taste)
Tile inner: transform-style: preserve-3d; transition: transform 400ms ease-in-out
Tile front face: backface-visibility: hidden
Tile back face: transform: rotateY(180deg); backface-visibility: hidden
Flipped state: rotateY(180deg) on the inner element
```

The "front" of the tile is the player's color with their letter. The "back" is the opponent's color with the same letter (since in the physical game, the same letter appears on both sides — just different colors).

### Flip Duration and Easing

- **Standard flip** (ownership change from replacement): `400ms`, `ease-in-out`
- **Confiscation flip** (word extension — all tiles in word flip): stagger each tile's flip by `40–60ms` so they cascade across the word rather than all flipping simultaneously. The cascade should flow in reading order (left to right, or top to bottom for vertical words).
- **Turn replay flips**: same as above, but plays at normal speed as part of the animated replay. The sequence should feel like watching the move happen in real time.

### What the Flip Looks Like

During the flip:
1. Tile rotates around its vertical axis
2. At 90° (edge-on), the face disappears and the back begins to emerge
3. The tile completes rotation to 180°, now showing the new owner's color and letter
4. The tile settles with a very subtle ease-out at the end (no bounce — this is a weighty physical tile, not a rubber card)

---

## Tile Depth / 3D Appearance (at Rest)

Tile depth and the flip animation work together — not against each other — because the tile is built as a proper CSS 3D object from the start.

### Tile DOM Structure

```
.tile-container          ← has perspective; position on board
  .tile-inner            ← transform-style: preserve-3d; rotates during flip
    .tile-face.front     ← Player color + letter; backface-visibility: hidden
    .tile-face.back      ← Opponent color + letter; rotateY(180deg); backface-visibility: hidden
    .tile-edge.top       ← rotateX(90deg) + translateZ; the physical edge
    .tile-edge.bottom    ← rotateX(-90deg) + translateZ
    .tile-edge.left      ← rotateY(-90deg) + translateZ
    .tile-edge.right     ← rotateY(90deg) + translateZ
```

The four edge elements are positioned using CSS 3D transforms to form the sides of a box. They are given a thickness (e.g., `6px`) and a slightly darker/neutral color. Because they are children of `.tile-inner`, they rotate with the tile during the flip — just like a real physical tile would. At the midpoint of the flip (90°), you briefly see the tile's edge face-on, which sells the three-dimensional illusion completely.

**Do not use `box-shadow` on `.tile-inner` for the depth effect** — shadows don't transform correctly in 3D space and will look wrong mid-flip. The edge color and a board-level drop shadow on the container are the correct approach.

The effect reads as: *this tile has ~4–6px of physical thickness, sitting on a board.* Subtle. Not cartoon-exaggerated.

### Board-Level Shadow

A `box-shadow` or `filter: drop-shadow()` on `.tile-container` (which does NOT participate in the 3D transform) gives the tile its ground shadow on the board. This stays stable and correct throughout the flip because it is outside the 3D transform context.

### Stacked Replacement State

For the **stacked replacement state** (a tile placed on top of an existing tile during a turn):
- The incoming tile sits visibly above the original using `transform: translateZ()` within the board's 3D context, or simply `position: absolute` with a Y offset
- Both letters are visible — the top one dominant, the bottom one peeking
- The stack communicates "I am replacing this letter" without any tooltip or label needed
- The top tile has a larger board shadow, reinforcing its elevated position

---

## Score Counter Animation

When scores change at the end of a validated turn:

- Numbers count up/down using a fast numerical animation (not an instant jump)
- Duration: ~500ms for the count, with a brief pause after landing
- If the delta is large (e.g., a confiscation of 7 tiles), the number should feel like it "rolls" — satisfying to watch
- Each player's score animates independently

---

## Turn Replay Sequence

When a player opens a game and views their opponent's last turn:

1. **Show board state before opponent's turn** — a brief moment (500ms) so the player registers "this is how it was when I left"
2. **New tiles appear** — each newly placed tile drops onto the board with a subtle scale-in + shadow animation (`200ms`, staggered `30ms` per tile)
3. **Replacements**: the old tile flips/swaps to show the new tile — use a quick version of the standard flip
4. **Confiscations**: word tiles cascade-flip to the opponent's color (left to right / top to bottom, `40ms` stagger)
5. **Score counters animate** to reflect the new state
6. **Settle**: brief pause (~800ms) on the final board state
7. Player is shown their rack and the "your turn" state

The entire replay for a typical turn should take **3–5 seconds** at normal speed. Provide a "Skip" button that jumps to step 7 immediately.

---

## Other Animations

| Element | Animation | Duration |
|---|---|---|
| Tile dragged from rack | Slight scale-up (1.05×) + shadow increase | 100ms |
| Tile dropped on board | Scale back to 1.0 + shadow settle | 150ms |
| Tile snapped back to rack (invalid drop) | Spring/bounce back to rack position | 200ms |
| Invalid turn feedback | Offending tiles briefly highlight red, then return to rack | 600ms total |
| Bonus space earned indicator | Brief pulse/glow on the space when earned | 400ms |
| Screen transitions (menu → game) | Fade or slide — clean and fast | 200ms |

---

## Rendering Architecture — Keep the Door Open for 3D

The CSS 3D approach is the starting point. If a future decision is made to switch to a full 3D renderer (Three.js, WebGL, etc.), that should be a contained swap — not a rewrite.

**Requirement:** The tile must be built as a fully encapsulated component (e.g., a `<Tile>` React component or equivalent). It receives only data props:
- `letter` — the letter to display
- `owner` — `'player1' | 'player2' | null`
- `isFlipping` — boolean, triggers the flip animation
- `isNew` — boolean, tile was placed this turn (highlighted state)
- `isStacked` — boolean, tile is a replacement-in-progress (stacked state)
- `bonusValue` — `1 | 2 | 3 | null`, whether this cell is a bonus space

The component is entirely responsible for its own visual rendering. No rendering logic lives outside it. The game board, game engine, scoring, and UI know nothing about how a tile is drawn — only that a `<Tile>` exists at a given position.

This means: swapping from CSS 3D to a Canvas or WebGL renderer later is a contained rewrite of the `<Tile>` component internals only. Everything else in the codebase stays untouched.

---

## Performance Requirements

- All tile animations must maintain **60fps** on modern hardware
- CSS 3D transforms are GPU-composited — do not add layout-triggering properties (width, height, top, left) to animated elements; use `transform` and `opacity` only
- Test on mobile Safari (most restrictive) — perspective and backface-visibility behavior varies slightly; test and adjust
- No animation should ever feel laggy or janky. If it does, reduce complexity, not quality.

---

## Accessibility

- All animations should **respect `prefers-reduced-motion`** — if the user has reduced motion enabled, skip or minimize animations (instant flips, no cascades)
- Score changes must still be communicated when animations are disabled — use text updates
