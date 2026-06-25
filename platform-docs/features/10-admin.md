# Feature: Admin Dashboard

## Goal
A private dashboard (Jeremy only) for managing the platform and all games without touching code. Live connection to production data.

## Access
- URL: playwithfire.games/admin
- Protected by Supabase role — only Jeremy's account has admin access
- No other users can access this area

## Sections

### Overview (home screen)
- Total registered users
- Active users today / this week / this month
- Total games played today / this week / this month
- Total coins in circulation
- Recent signups (list)
- Any system alerts

### Users
- Search users by username or email
- View any user's profile, coin balance, game history
- Manually adjust coin balance (with required reason note)
- Suspend or delete accounts

### Games
- List of all registered games (active/inactive toggle)
- Per-game config editor (live, no redeploy needed):
  - Game name, description, cover image, thumbnail
  - Color overrides (if game supports theming)
  - Coin payout matrix (base, multiplier, bonuses)
  - Any game-specific config values
- Per-game leaderboard management:
  - View full leaderboard
  - Clear leaderboard
  - Remove specific entries

### Leaderboards
- Cross-game leaderboard view
- Time filter controls
- Export to CSV

### Coins
- Economy overview (total coins awarded, per game breakdown)
- Adjust global or per-game payout rates
- Award coins to specific user (manual bonus)
- View transaction history

### Ads
- Master on/off for all ads
- Per-type toggles
- Frequency cap settings
- Revenue metrics (from AdSense/IMA)

### Analytics
- High-level funnel: visits → registrations → first game played → retained users
- Per-game analytics: starts, completions, replays, drop-off points
- PostHog dashboard embed or link

### Notifications
- Send a platform-wide notification to all users (or filtered subset)
- View notification delivery stats

### Design / Theme (future)
- Site-wide color palette controls
- Toggle dark/light mode default

## Technical Notes
- Admin routes protected at middleware level (not just UI)
- All admin actions are logged with timestamp and actor
- Config changes take effect immediately via Supabase — no redeploy needed
- Admin dashboard is a section of the platform Next.js app, not a separate service
