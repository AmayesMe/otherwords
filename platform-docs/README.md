# Play With Fire — Platform Documentation

> **For all AI agents:** Start here. Read this file completely before doing any work. Then follow links to relevant spec files. Never make game design, UX, or business decisions without checking the relevant doc or escalating to Jeremy.

---

## What Is Play With Fire?

Play With Fire is a web-based games platform at **playwithfire.games**, built and owned by Jeremy Mayes. Players create free accounts and play original games designed by Jeremy. The platform handles everything shared across games: authentication, profiles, friends, leaderboards, notifications, a virtual coin currency, async multiplayer, ads, and an admin dashboard.

Jeremy is a **product strategist, game designer, and UI/UX designer — not an engineer.** He will direct all design, feature, and game decisions. AI agents handle all code and infrastructure decisions.

---

## Owner

**Jeremy Mayes** — jeremymayes1976@gmail.com  
Product, design, game design, feature direction. Strong opinions on UX and visual quality. Does not write code. Will edit small config/variable files in VS Code.

---

## Platform Name & Brand

- **Platform name:** Play With Fire
- **Domain:** playwithfire.games
- **GitHub Organization:** playwithfire-games (github.com/playwithfire-games)
- **Design direction:** Clean, simple, typographically strong. Not heavy art/animation. Word games and original mechanics are the primary genre.

---

## Repository Structure

```
playwithfire-games/
  platform        ← This repo. The website, API, auth, leaderboards, coins, admin dashboard.
  game-shell      ← Reusable template every new game forks from.
  hidden-clues    ← Word-search/deduction game. First game to integrate with platform.
  otherwords      ← Scrabble-variant word game. Designed, not yet built.
  [future games]  ← Each game is its own repo, forked from game-shell.
```

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Platform frontend + API | Next.js (App Router) on Vercel | Full-stack React, auto-deploy, free tier |
| Database + Auth + Realtime | Supabase | Handles auth (Google, Apple, email), PostgreSQL, realtime subscriptions, free tier |
| Game rendering | React + DOM (non-canvas) for word/puzzle games; Phaser/Canvas for physics games | DOM games are simpler, responsive, consistent with platform styling |
| Analytics | PostHog | Free tier, funnel analysis, session replay, event schema |
| Ads | Google AdSense (display) + Google IMA SDK (video) | Built in from day one, toggled off until ready |
| Deployment | Vercel | Auto-deploys on every GitHub push, free tier |
| Styling | Tailwind CSS + design tokens | Utility-first, consistent, easy to theme per-game |

**Cost to start:** ~$0/month. Supabase free tier, Vercel free tier, PostHog free tier.

---

## Document Map

### Platform
- [`README.md`](README.md) — This file. Start here.
- [`tech/architecture.md`](tech/architecture.md) — Full technical architecture, ADRs, data models
- [`tech/platform-sdk.md`](tech/platform-sdk.md) — The JS SDK games use to talk to the platform
- [`tech/deployment.md`](tech/deployment.md) — How deployment works (Vercel, GitHub, environments)
- [`design/design-system.md`](design/design-system.md) — Colors, typography, component library, design tokens
- [`design/game-assets.md`](design/game-assets.md) — Standard asset specs for each game (cover image, thumbnail, metadata)

### Features
- [`features/01-auth.md`](features/01-auth.md) — Registration, login, OAuth, password reset
- [`features/02-profiles.md`](features/02-profiles.md) — Public player profiles
- [`features/03-friends.md`](features/03-friends.md) — Friend requests, friend lists
- [`features/04-notifications.md`](features/04-notifications.md) — In-app, browser, email notifications
- [`features/05-leaderboards.md`](features/05-leaderboards.md) — Time filters, friends filter, per-game
- [`features/06-coins.md`](features/06-coins.md) — Virtual currency, payout rules, in-game collection
- [`features/07-multiplayer.md`](features/07-multiplayer.md) — Async game invitations, active games, timeouts
- [`features/08-rivalries.md`](features/08-rivalries.md) — Head-to-head stats between players
- [`features/09-ads.md`](features/09-ads.md) — Ad slot architecture, types, subscription to disable
- [`features/10-admin.md`](features/10-admin.md) — Admin dashboard spec
- [`features/11-analytics.md`](features/11-analytics.md) — Analytics event schema, AI-assisted instrumentation

### Games
- [`game-design/hidden-clues.md`](game-design/hidden-clues.md) — Hidden Clues game spec
- [`game-design/otherwords.md`](game-design/otherwords.md) — Otherwords (Scrabble-variant) game spec
- [`game-design/game-shell.md`](game-design/game-shell.md) — Game shell/template spec

### Agents
- [`agents/AGENTS.md`](agents/AGENTS.md) — All agent roles, responsibilities, orchestration rules

---

## Build Phases

### Phase 1 — Platform Foundation
Auth, user profiles, Supabase setup, Next.js app on Vercel, basic design system. Nothing works without this.

### Phase 2 — Core Social
Friends, notifications, basic admin dashboard (user counts, basic metrics).

### Phase 3 — First Game Integration
Hidden Clues integrated with platform. Leaderboards. Coins system. Game shell established.

### Phase 4 — Existing Games
Otherwords built and integrated. Additional games migrated/built using game shell.

### Phase 5 — Monetization
Ad slots activated. Subscription (disable ads). Advanced analytics dashboards. Rivalries.

---

## Key Principles

1. **Jeremy owns all product, design, and game decisions.** Agents never make these unilaterally.
2. **Build for scale, but don't over-engineer for today.** Free tiers first. Upgrade when needed.
3. **One tech stack.** Next.js + Supabase + Vercel everywhere. No exceptions without discussion.
4. **Every game forks from game-shell.** Common problems (auth handoff, coins, ads, analytics, leaderboard submission) are solved once.
5. **Config over code for Jeremy's controls.** Anything Jeremy might want to adjust (colors, coin payouts, puzzle content, game copy) must be editable without code changes — via admin dashboard or config files.
6. **Document everything.** Every significant decision goes in a doc file. Agents read docs before acting.
