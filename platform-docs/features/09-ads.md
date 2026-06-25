# Feature: Ads & Monetization

## Goal
Build ad infrastructure into the platform from day one so ads can be turned on without retrofitting 20 games later. All ad slots exist in code but are toggled off until Jeremy decides to activate them.

## Ad Types

### Banner / Display Ads (Google AdSense)
- Shown on platform pages (game library, profile pages, leaderboards)
- NOT shown inside games (keeps game experience clean)
- Standard sizes: leaderboard (728x90), medium rectangle (300x250), responsive

### Interstitial Video Ads (Google IMA SDK)
- Shown between game rounds (after round ends, before next round starts)
- Player must watch N seconds before dismissing (per Google standards)
- Cap: max 1 per X minutes per user (configurable in admin)

### Preroll Video Ads (Google IMA SDK)
- Shown when a game first loads (before gameplay begins)
- Standard 15-30 second video
- Cap: max 1 per game session

## Subscription: Remove Ads
- Small monthly subscription (price TBD by Jeremy) removes all ads
- Stored as `subscription_status` on user profile
- Ad components check subscription status before rendering
- Payment processing: Stripe (to be added in Phase 5)

## Implementation Architecture
- Ad slot components are built into the game shell from day one
- A global `adsEnabled` flag (set in admin dashboard) controls all ad rendering
- Individual ad types can be toggled independently
- Games never configure their own ads — the shell handles it

## Admin Controls
- Master on/off switch for all ads
- Per-type toggles (banner, interstitial, preroll)
- Interstitial frequency cap (minutes between ads per user)
- Preroll on/off per game
- View ad performance metrics (impressions, estimated revenue)

## Revenue Priority
In order of expected revenue per impression:
1. Interstitial video (highest)
2. Preroll video
3. Banner/display (lowest, but passive)

## Open Questions
- [ ] Subscription price (Jeremy to decide when ready to activate)
- [ ] Whether to show any ads to free users on first session (grace period?) — Jeremy to decide
- [ ] Rewarded video ads (watch an ad to earn bonus coins) — future consideration
