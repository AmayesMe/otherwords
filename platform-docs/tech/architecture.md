# Technical Architecture — Play With Fire Platform

---

## Stack Overview

| Layer | Technology | Notes |
|---|---|---|
| Frontend + API | Next.js 14+ (App Router) | React Server Components, API routes, TypeScript |
| Database | Supabase (PostgreSQL) | Managed, free tier, built-in auth and realtime |
| Auth | Supabase Auth | Google OAuth, Apple Sign-In, email/password, magic links, password reset — all built-in |
| Realtime | Supabase Realtime | Coin balance updates, notifications, leaderboard live updates |
| Hosting | Vercel | Auto-deploy on git push, free tier, edge CDN |
| Styling | Tailwind CSS + CSS custom properties (design tokens) | |
| Analytics | PostHog | Event tracking, funnels, session replay, free tier |
| Ads | Google AdSense + Google IMA SDK | Display + video ads, built in but toggled off |
| Game rendering (DOM) | React + Tailwind | For word games, puzzle games, card games |
| Game rendering (Canvas) | Phaser 3 | For physics games, arcade games — added to shell when first needed |

---

## Repository Architecture

Each game is a **separate Next.js app** deployed independently on Vercel. They share:
- The **Platform SDK** (a TypeScript package in the platform repo, installed as a dependency)
- The **design system** (shared Tailwind config + component library)
- The **game shell** (a fork of the game-shell repo)

Games communicate with the platform via:
1. **Supabase Auth** — shared session, same Supabase project
2. **Platform API** — REST endpoints on the platform Next.js app for leaderboards, coins, friends, etc.
3. **Supabase Realtime** — for live coin balance, notifications

---

## Data Model (Core Tables)

### users (managed by Supabase Auth)
Extended with a `profiles` table:
```
profiles
  id              uuid (FK → auth.users)
  username        text (unique)
  display_name    text
  avatar_url      text
  coin_balance    integer (default 0)
  created_at      timestamp
  updated_at      timestamp
```

### games (platform registry)
```
games
  id              text (slug, e.g. 'hidden-clues')
  name            text
  description     text
  cover_image_url text
  thumbnail_url   text
  category        text
  is_active       boolean
  config          jsonb (game-specific admin-editable config)
  created_at      timestamp
```

### leaderboard_entries
```
leaderboard_entries
  id              uuid
  game_id         text (FK → games)
  user_id         uuid (FK → profiles)
  score           integer
  metadata        jsonb (game-specific extra data)
  played_at       timestamp
```

### friendships
```
friendships
  id              uuid
  requester_id    uuid (FK → profiles)
  addressee_id    uuid (FK → profiles)
  status          enum('pending', 'accepted', 'declined')
  created_at      timestamp
  updated_at      timestamp
```

### notifications
```
notifications
  id              uuid
  user_id         uuid (FK → profiles)
  type            text (e.g. 'friend_request', 'game_invite', 'your_turn')
  payload         jsonb
  read            boolean (default false)
  created_at      timestamp
```

### game_sessions (async multiplayer)
```
game_sessions
  id              uuid
  game_id         text (FK → games)
  initiator_id    uuid (FK → profiles)
  opponent_id     uuid (FK → profiles)
  status          enum('pending', 'active', 'completed', 'expired')
  state           jsonb (game-specific state)
  current_turn_id uuid (FK → profiles)
  expires_at      timestamp
  created_at      timestamp
  updated_at      timestamp
```

### coin_transactions
```
coin_transactions
  id              uuid
  user_id         uuid (FK → profiles)
  amount          integer (positive = earned, negative = spent)
  reason          text (e.g. 'game_completion', 'in_game_collection', 'bonus')
  game_id         text (nullable)
  metadata        jsonb
  created_at      timestamp
```

---

## Platform SDK

The SDK is a TypeScript module games import. It provides:
- `getSession()` — current authenticated user
- `submitScore(gameId, score, metadata)` — post a leaderboard entry
- `awardCoins(amount, reason)` — add coins to current user (server-validated)
- `getLeaderboard(gameId, filter)` — fetch leaderboard data
- `getFriends()` — current user's friend list
- `sendGameInvite(gameId, opponentId)` — initiate async game session
- `trackEvent(eventName, properties)` — analytics event (PostHog)
- `onCoinBalanceChange(callback)` — realtime subscription

See [`tech/platform-sdk.md`](platform-sdk.md) for full API reference.

---

## Auth Flow

1. User hits playwithfire.games
2. If no session → redirect to `/login`
3. Login options: Google, Apple, email + password, magic link
4. On success → Supabase sets session cookie
5. Session is shared across all games (same Supabase project)
6. Games call `getSession()` from SDK — never implement their own auth

Password reset, email verification, magic links all handled by Supabase — zero custom email infrastructure needed.

---

## Deployment Flow

```
Jeremy approves a feature direction
    ↓
Coding agent builds it locally
    ↓
Agent commits + pushes to GitHub (playwithfire-games/platform)
    ↓
Vercel detects push → builds automatically (~2 min)
    ↓
Live at playwithfire.games
```

Jeremy never touches the deployment process.

---

## Environment Strategy

| Environment | URL | Branch | Purpose |
|---|---|---|---|
| Production | playwithfire.games | main | Live site |
| Preview | auto-generated by Vercel | any PR/branch | Review before merging |
| Local | localhost:3000 | any | Development |

---

## Architecture Decision Records

### ADR-001: Supabase for Auth + Database + Realtime
- **Date:** 2026-06-25
- **Decision:** Use Supabase as the single backend service for auth, database, and realtime.
- **Rationale:** Eliminates the need for separate auth service, database host, and WebSocket server. Free tier is generous. Built-in support for Google/Apple OAuth, email auth, magic links, and password reset with zero custom infrastructure. PostgreSQL is a solid foundation that scales.
- **Tradeoffs:** Vendor dependency on Supabase. Mitigation: Supabase is open source and self-hostable if needed.
- **Plain-language summary for Jeremy:** Supabase is like a Swiss Army knife backend — it handles logins, stores all our data, and pushes live updates (like coin balance changes) to the browser. We don't have to build or manage any of that ourselves, and it's free to start.

### ADR-002: Next.js + Vercel for Platform and Games
- **Date:** 2026-06-25
- **Decision:** All web apps (platform + games) use Next.js deployed on Vercel.
- **Rationale:** One framework for everything means one set of skills, one deployment pipeline, shared components. Vercel auto-deploys on every git push — no DevOps work needed. Free tier handles early traffic.
- **Tradeoffs:** Vercel has usage-based pricing that kicks in at scale, but costs are predictable and the free tier is very generous for early-stage.
- **Plain-language summary for Jeremy:** Every time code gets pushed to GitHub, Vercel automatically builds it and puts it live within 2 minutes. No manual deployment steps ever.

### ADR-003: DOM-first, Canvas when needed
- **Date:** 2026-06-25
- **Decision:** Build all games as React/DOM apps first. Add Phaser (canvas) to the game shell only when a specific game requires physics or continuous animation.
- **Rationale:** DOM games are easier to build, fully responsive, accessible, and consistent with platform styling. All of Jeremy's near-term game ideas are DOM-appropriate (word games, puzzles, card games).
- **Tradeoffs:** Some game types (physics, arcade) will need canvas. We'll add the canvas pathway to the shell when the first such game is built.
- **Plain-language summary for Jeremy:** Word games and puzzle games are built like regular web pages — they look great on phone and desktop without extra work. When you want a game with bouncing physics or a scrolling game world, we'll add that capability then.

### ADR-004: Separate repo per game
- **Date:** 2026-06-25
- **Decision:** Each game lives in its own GitHub repository, forked from game-shell.
- **Rationale:** Games can be deployed, versioned, and worked on independently. A bug in one game doesn't affect others. Each game can have its own deployment URL.
- **Tradeoffs:** Shared code (design system, SDK) needs to be kept in sync across repos. Mitigation: publish shared packages from the platform repo.
- **Plain-language summary for Jeremy:** Each game is its own self-contained project. Working on Hidden Clues can't break Otherwords. Each game gets its own web address.
