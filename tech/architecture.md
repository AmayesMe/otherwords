# Technical Architecture

> This file is for the **Architect Agent** to read, populate, and maintain. Jeremy does not have strong opinions on technical implementation choices, but does need all significant decisions summarized in plain language so he can understand the tradeoffs.

---

## Product Vision (Technical Summary)

Otherwords needs to support:
- **Web prototype** (Phase 1) — the starting point, used for playtesting and tuning.
- **Native macOS app** (Phase 3).
- **Native iOS/iPadOS app** (Phase 4).
- **Asynchronous multiplayer** with persistent game state — games can span days or weeks.
- **Per-account game history** — every game, potentially every turn, stored for replay/profiles.
- **Future: push/email notifications** when it's a player's turn.
- **Future: single-player vs. computer AI** (complex — deferred to Phase 5).

---

## Open Architectural Questions (for Architect Agent)

The architect agent should research and document recommendations for each of these:

### 1. Frontend Stack
- What framework for the web prototype? (React, Vue, Svelte, vanilla?)
- What rendering approach for the game board? (DOM/CSS, Canvas, WebGL?)
- Consider: the board needs drag-and-drop, smooth tile flip animations, depth/perspective effects, and real-time score updates.
- Consider: the web prototype should share as much code as possible with future native apps.

### 2. Native App Strategy
- What is the best path to native macOS + iOS from a web start?
  - Option A: React Native (write once, deploy to web + iOS + macOS)
  - Option B: Tauri or Electron (wrap web app for desktop)
  - Option C: Swift/SwiftUI (best native feel for Apple platforms, but separate codebase)
  - Option D: Flutter (cross-platform including web)
- Jeremy's priority: best possible visual/interactive experience on each platform.

### 3. Backend / Game State
- Where does game state live?
  - Option A: Serverless (Supabase, Firebase, PlanetScale) — fast to stand up, good for async multiplayer.
  - Option B: Custom backend (Node/Go/etc. + PostgreSQL).
- Game state needs to support: board state, rack state, bag state, turn history, player info, game status.
- Turn history must be complete enough to replay any game from start to finish.

### 4. Real-time vs. Polling
- Async multiplayer doesn't require a WebSocket, but turn notifications (in-app "it's your turn") are better with a real-time connection.
- Recommendation: polling for Phase 1, upgrade to WebSockets or SSE for Phase 2.

### 5. Word List / Dictionary
- See [`game-design/dictionary.md`](../game-design/dictionary.md) for the word list recommendation.
- For web: bundle the ENABLE word list as a static asset (JS module or JSON).
- For native: bundle as a resource file.
- Validate entirely client-side for speed — no server round-trip needed for word validation.

### 6. Configuration / Tuning Variables
- All tuning variables (see [`game-design/board-config.md`](../game-design/board-config.md)) must be externalized.
- A simple JSON config file read at startup is sufficient for Phase 1.
- Future: in-app config editor or admin panel for Jeremy to tune without deployments.

### 7. Accounts & Auth (Phase 2)
- Lightweight auth for Phase 1 (name-only, no account).
- Phase 2: email + password or OAuth (Google, Apple Sign-In). Apple Sign-In required for iOS App Store.
- Consider using an auth provider (Auth0, Supabase Auth, Clerk) rather than building from scratch.

---

## Architecture Decision Records

*The architect agent should add ADRs here as decisions are made.*

### ADR-001: [Title]
- **Date:**
- **Decision:**
- **Rationale:**
- **Tradeoffs:**
- **Plain-language summary for Jeremy:**

---

## Platform Notes

| Platform | Phase | Priority |
|---|---|---|
| Web (browser) | 1 | Highest — start here |
| Native macOS | 3 | High |
| Native iOS/iPadOS | 4 | High |
| Android | — | Not planned |
