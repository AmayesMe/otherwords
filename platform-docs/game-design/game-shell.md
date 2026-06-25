# Game Shell — Template Spec

## What Is the Game Shell?
The game shell is a Next.js app template that every new game forks from. It has all platform integration pre-built. Starting a new game means forking the shell and building only the game-specific logic.

## What the Shell Provides (Out of the Box)

### Platform Integration
- Platform SDK installed and configured
- Auth check on load — redirects to platform login if no session
- Current user data available to game components
- Score submission wired up
- Coin award wired up
- Analytics event hooks in place

### UI Chrome (shown around the game)
- Platform header: Play With Fire logo, coin balance, profile avatar, notifications bell
- Game title and description
- "Back to games" navigation
- Post-game overlay: score, coins earned, leaderboard position, play again button

### Ad Slots (built in, toggled off by default)
- Preroll slot: shown before game loads (when ads enabled)
- Interstitial slot: shown between rounds (when ads enabled)
- Banner slot: shown on game page outside the game viewport

### Analytics
- Session tracking auto-wired (start, end, abandon)
- Standard events fire automatically for shell-level actions
- Game-specific events are added by the game's code

### Responsive Layout
- Works on desktop, tablet, and mobile
- Touch input and mouse input both supported
- Game viewport scales to available space

### Design System
- Tailwind config with platform design tokens pre-loaded
- Shared UI components available (buttons, modals, overlays, etc.)

## What the Shell Does NOT Provide
- Any game logic — that's the developer's job
- Game-specific UI — designed per game
- Game-specific analytics events — added per game

## Shell Structure
```
game-shell/
  app/
    layout.tsx          ← Platform header, ad slots, session check
    page.tsx            ← Game entry point (replace with game)
    game/
      GameShell.tsx     ← Wraps the game, provides SDK context
      PostGameOverlay.tsx
      PrerollSlot.tsx
      InterstitialSlot.tsx
  lib/
    platform-sdk.ts     ← Configured SDK instance
    analytics.ts        ← Pre-wired PostHog
  components/
    PlatformHeader.tsx
    CoinBalance.tsx
    NotificationsBell.tsx
  public/
    [game assets go here]
  game-config.ts        ← Game metadata (name, id, leaderboard ids, coin rates)
```

## Starting a New Game
1. Fork this repo into playwithfire-games/[game-name]
2. Update `game-config.ts` with game metadata
3. Replace `app/page.tsx` with the game's entry component
4. Build game logic inside `app/game/` or `src/`
5. Add game-specific analytics events
6. Connect to Vercel for auto-deployment

## Common Problems Already Solved
- **Audio in web browsers:** AudioContext requires user gesture to start. Shell handles this with a one-time "tap to start" overlay that initializes audio.
- **Touch vs. mouse input:** Shell uses unified pointer events (works for both).
- **Viewport sizing:** Game viewport uses CSS container queries + viewport units to fill available space correctly on all screen sizes.
- **Session handling:** Auth is checked before the game mounts. Games never deal with unauthenticated state.
- **Coin balance realtime updates:** Platform header subscribes to balance changes automatically.
