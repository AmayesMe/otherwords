# Otherwords — Visual Design Direction

> **For coding agents:** This is not a suggestion — it is a requirement. Jeremy Mayes is a professional designer and product strategist with 25+ years of experience. The visual quality bar is high. Do not ship UI that looks like a default component library. Every element should feel considered and intentional. If you are unsure whether something meets this bar, it probably doesn't.

> **Figma MCP note:** Jeremy may supply Figma designs at a later stage. If a Figma file or component spec is provided, it takes precedence over everything in this document. Until then, this document is the design authority.

---

## Overall Aesthetic

**Clean. Confident. Premium.**

Think: a beautifully designed physical product brought into digital form. The game has a strong conceptual identity — black and white tiles, two players, territory control — and the UI should be an expression of that, not decoration on top of it.

Reference points (for mood, not imitation):
- The tactile quality of well-designed board game apps (e.g., Carcassonne iOS, Ticket to Ride)
- The typographic confidence of a Swiss design publication
- The restraint and spatial clarity of Apple's own app design language

**What this means in practice:**
- Generous whitespace. Don't crowd elements.
- Very limited color palette — the game's black/white tile dichotomy should dominate. Accent color (if any) used sparingly and purposefully.
- No drop shadows used decoratively. Shadows serve depth, not decoration.
- No gradients unless they serve a specific functional purpose.
- No rounded corners that are too large (pill shapes feel casual; this game is not casual).
- No unnecessary borders or dividers — use spacing to separate elements.

---

## Typography

- Use a single high-quality sans-serif typeface throughout. Recommended options: **Inter**, **DM Sans**, **Geist**, or **Plus Jakarta Sans**. All are free, widely available, and render beautifully on screen.
- Tile letters should use a **bold, geometric letterform** that reads clearly at small sizes and looks great on the tile face. Consider a slightly different weight or style than the UI type to give tiles their own visual identity.
- Type sizes should follow a clear hierarchy. Do not use more than 3–4 distinct sizes in the UI.
- Letter spacing (tracking) on uppercase UI labels should be slightly open — it reads more refined.
- **Never** use system fonts (San Francisco, Segoe UI, etc.) — they lack the intentionality this game deserves.

---

## Color

The game's core palette is defined by the game mechanics:

| Role | Color | Notes |
|---|---|---|
| Player 1 tiles | **#111111** (near-black) | Tile surface; white letter on top |
| Player 2 tiles | **#F5F5F5** (near-white) | Tile surface; dark letter on top |
| Tile letter (on black tile) | **#FFFFFF** | |
| Tile letter (on white tile) | **#111111** | |
| Board background | A warm, neutral tone | Not pure white — try **#E8E4DC** or similar off-white/light stone. The board should feel like a physical surface, not a screen. |
| Board grid lines | Subtle — very low contrast against board background | Grid should be felt, not seen |
| UI chrome (background behind board) | Very dark or very light — Jeremy to decide direction | Two options: light (airy, day) or dark (focused, night). Consider supporting both as themes later. |
| Accent / star space | A single warm or cool accent | Used only for the center star and possibly active-state highlights. Should be distinct from black and white without competing. |
| Bonus spaces | Three distinct but harmonious tints | +1, +2, +3 should be clearly differentiated. Consider a single hue at three saturations/values. |

**Do not introduce colors beyond this palette without reason.** Color additions should be discussed with Jeremy.

---

## The Game Board

- The board should feel like a **physical object** — not a flat grid drawn on a screen.
- A very subtle texture or noise on the board surface is acceptable if it enhances the physical feeling without looking digital-gimmicky.
- Grid lines should be minimal — the spaces between tiles, not drawn lines.
- The center star space (6,6) should have a clear, elegant marker even when covered by a tile. A subtle star or asterisk motif, consistent with the overall design language.
- Bonus spaces should display their value (+1, +2, +3) clearly in their empty state. When covered by a tile, a small indicator (color pip, number, or icon) should peek out from the tile edge or corner to show the space was used.

---

## The Tiles

See [`design/tile-animation.md`](tile-animation.md) for full animation specification.

Visual design:
- Tiles should feel **three-dimensional** — not flat rectangles. They have physical presence on the board.
- The depth/edge of the tile should be visible (CSS 3D treatment) and colored consistently — either a slightly darker/lighter version of the face color, or a neutral edge.
- Tile corners: **slightly rounded** but not aggressive. Radius should feel physical, like a real tile, not like a UI button.
- The letter on each tile should be large, legible, and centered. It is the primary content of the tile.
- Tile states have distinct visual treatments (see [`features/01-game-board.md`](../features/01-game-board.md)):
  - **Settled tile:** Standard rendering. Casts a subtle shadow on the board.
  - **Placed this turn (new):** Slightly elevated — larger shadow, possibly a subtle glow or highlight on the edge. Clearly "placed but not committed."
  - **Replacement in progress (stacked):** Two tiles visible, one slightly offset and elevated above the other. Both letters readable. This is a key interaction moment — it should feel satisfying and clear.
  - **Bonus space under tile:** Subtle indicator persists beneath/around the tile.

---

## UI Chrome & Layout

- The game screen should feel like you are **looking down at a board on a table**. The board is the star. Everything else (scores, rack, controls) is supporting cast.
- Controls and scores should be clean, minimal, and out of the way when not needed.
- **No visual noise.** Every element earns its place.
- Buttons: flat or very slightly raised. No skeuomorphic button styles. Clear hover/active states. Generous tap targets (min 44px on mobile).
- Score display: large, confident numbers. Player names smaller, above or below. Current player indicated clearly but without shouting.
- Animations throughout the UI should be **purposeful and fast** — not decorative and slow. Enter/exit transitions: 150–200ms. Score updates: slightly longer (300ms) to register. Tile flip: 400–600ms (see animation spec).

---

## What "Professional Designer" Means Here

Jeremy will evaluate the UI as a senior designer. Common AI-generated UI mistakes to avoid:

- Generic card layouts with too many borders
- Default blue as a primary color
- Inconsistent spacing (use an 8px base grid)
- Mixing multiple font weights inconsistently
- Placeholder-looking empty states
- Transitions that feel "web-default" (instant or janky)
- Anything that looks like it came from a component library without being customized

The goal is UI that, if shown to a design professional without context, they would assume was designed by a human designer. That bar is achievable with careful execution.
