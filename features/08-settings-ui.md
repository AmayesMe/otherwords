# Feature: Game Settings UI

> Jeremy wants full control over all game variables through a proper UI — not by editing config files. This is a first-class feature, not an afterthought.

## Summary

A settings panel (accessible from the main menu) that lets Jeremy — and potentially other admins or game hosts — tune all game configuration variables through a visual interface. No JSON or XML editing required.

## Why This Matters

Many of the game's variables haven't been extensively playtested in digital form. Jeremy needs to iterate quickly on things like board size, bonus space placement, tile distribution, and timer duration. A settings UI makes that fast and frictionless.

---

## Settings Categories

### Board

| Setting | Control Type | Notes |
|---|---|---|
| Grid size (width × height) | Number inputs or preset selector | Default 13×13. Changing size should preview the board. |
| Center star space | Auto-calculated from grid size | Always the center cell — display only, no manual entry needed |
| Bonus space placement | **Visual board editor** (see below) | The most important control in this section |

#### Visual Board Editor
- Displays a scaled-down version of the grid.
- Jeremy can click any cell to cycle through states: empty → +1 → +2 → +3 → empty.
- Current bonus space count by type is shown (e.g., "+1: 16, +2: 8, +3: 4").
- A "Reset to Default" button restores the default quad-symmetrical layout from the physical prototype.
- Optionally: a "Mirror" tool that auto-applies quad symmetry — Jeremy places bonus spaces in one quadrant and they are reflected to all four.

---

### Tile Bag

| Setting | Control Type | Notes |
|---|---|---|
| Letter counts | Grid of number inputs (one per letter A–Z) | Displays current total tile count |
| Blank/wild tile count | Number input | |
| Total tile count | Calculated display | Updates live as letter counts change |

---

### Rack & Drawing

| Setting | Control Type | Notes |
|---|---|---|
| Starting rack size | Number input | Default 7 |
| Minimum rack size | Number input | Default 7 |

---

### Timer

| Setting | Control Type | Notes |
|---|---|---|
| Timer enabled | Toggle | Default off |
| Timer duration | Slider or number input (seconds) | Only active when timer is enabled. Default 240s (4 min). |

---

### Game End

| Setting | Control Type | Notes |
|---|---|---|
| End on consecutive passes | Toggle | Default on |
| Number of consecutive passes to end | Number input | Default 2 |

---

## Access

- Settings are accessible from the **main menu** (gear icon or "Settings" link).
- For Phase 1, settings are global — they apply to all new games created from that client.
- Future: settings could be per-game, set by the game creator at game creation time, and locked once the game starts.

## Persistence

- Settings are saved locally (or to the user's account in Phase 2) so they persist between sessions.
- A **"Reset All to Defaults"** button restores every setting to the physical prototype values.

## Acceptance Criteria
- [ ] All tuning variables listed in `game-design/board-config.md` are accessible in the settings UI.
- [ ] Board size change updates the visual board editor preview.
- [ ] Visual board editor allows clicking cells to assign/clear bonus space values.
- [ ] Quad-symmetry mirror tool available in board editor.
- [ ] Tile distribution shows live total count as values are edited.
- [ ] Timer control is disabled/greyed when timer is toggled off.
- [ ] Settings persist between sessions.
- [ ] "Reset All to Defaults" works correctly.
- [ ] New games created after a settings change use the updated values.
