# Design System — Play With Fire

> **For coding agents:** Read this before writing any UI code. Jeremy is a professional designer with high visual quality standards. When in doubt, err toward restraint and cleanliness. Do not make visual design decisions — flag them to Jeremy.

---

## Design Direction

Clean, simple, typographically strong. The platform and games should feel considered and purposeful — not generic, not cluttered. The aesthetic should work equally well for word games, puzzle games, and eventually more illustrated experiences.

**References / mood:** TBD by Jeremy.  
**Not:** Heavy gradients, drop shadows everywhere, cluttered layouts, neon gaming aesthetics.

---

## Design Tokens (to be defined by Jeremy)

The following tokens need Jeremy's input before any UI is built. Placeholders are marked with `[TBD]`.

### Color Palette
```css
--color-brand-primary: [TBD]       /* Main brand color */
--color-brand-secondary: [TBD]     /* Secondary accent */
--color-surface-bg: [TBD]          /* Page background */
--color-surface-card: [TBD]        /* Card/panel background */
--color-surface-elevated: [TBD]    /* Modals, dropdowns */
--color-text-primary: [TBD]        /* Main body text */
--color-text-secondary: [TBD]      /* Secondary/muted text */
--color-text-on-brand: [TBD]       /* Text on brand color bg */
--color-border: [TBD]              /* Subtle borders */
--color-success: [TBD]
--color-error: [TBD]
--color-warning: [TBD]
--color-coin: [TBD]                /* Coin currency color */
```

### Typography
```css
--font-display: [TBD]    /* Headlines, game titles */
--font-body: [TBD]       /* Body text, UI */
--font-mono: [TBD]       /* Code, scores, counters */
```

### Spacing & Radius
```css
--radius-sm: [TBD]
--radius-md: [TBD]
--radius-lg: [TBD]
--radius-full: 9999px    /* Pills */
```

---

## Component Library (to be built)

These components are shared across the platform and all games. They are built once in the platform repo and available to all games via the game shell.

### Navigation
- `PlatformHeader` — logo, coin balance, notifications, avatar/menu
- `BackToGames` — consistent "← Games" navigation

### Buttons
- `Button` — primary, secondary, ghost, destructive variants
- `IconButton` — icon only, with tooltip

### Feedback
- `Toast` — temporary notification (success, error, info)
- `Modal` — dialog overlay with backdrop
- `LoadingSpinner`
- `EmptyState` — for empty leaderboards, no friends, etc.

### Game-Specific
- `PostGameOverlay` — score reveal, coins earned, leaderboard rank, play again
- `LeaderboardTable` — with time/scope filters
- `CoinBalance` — animated balance display
- `NotificationsBell` — with badge count
- `PlayerAvatar` — with optional online indicator

### Forms
- `TextInput`
- `SearchInput`
- `Toggle`
- `Select`

---

## Game Asset Specs

Each game registered on the platform provides:

| Asset | Size | Format | Purpose |
|---|---|---|---|
| Cover image | 1200×675px (16:9) | WebP | Game page hero |
| Thumbnail | 400×300px (4:3) | WebP | Game library card |
| Icon | 256×256px | WebP/PNG | Small references |
| Category | text | — | e.g. "Word Game", "Puzzle" |
| Short description | max 120 chars | — | Game library card |
| Long description | max 500 chars | — | Game page |

---

## Dark Mode
Platform will support dark mode. All colors defined as CSS custom properties so switching is a single class change. Jeremy to define dark palette when ready.

---

## Open Questions for Jeremy
- [ ] Brand color palette
- [ ] Typography choices (1-2 fonts)
- [ ] Should each game have its own accent color, or all use platform palette?
- [ ] Dark mode: default dark, default light, or system-preference?
- [ ] Coin icon design
- [ ] Logo / wordmark for "Play With Fire"
