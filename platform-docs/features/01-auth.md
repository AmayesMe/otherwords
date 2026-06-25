# Feature: Authentication & Registration

## Goal
Players must have accounts to access any game, leaderboard, or social feature. Account creation must be fast, low-friction, and require zero customer service from Jeremy.

## Login Methods (all required)
- **Google OAuth** — one tap, most common
- **Apple Sign-In** — required for iOS App Store compliance later
- **Email + Password** — traditional fallback
- **Magic Link** — passwordless email login (great for users who forget passwords)

## Self-Service Account Management (all handled by Supabase — no custom code)
- Password reset via email
- Email verification
- Change email address
- Change password
- Delete account

## Registration Flow
1. New user lands on playwithfire.games
2. Prompted to create account or log in
3. Chooses Google, Apple, or email
4. On first login → prompted to choose a username and display name
5. Lands on platform home / game library

## Rules
- Username must be unique, 3-20 characters, alphanumeric + underscores only
- Display name is separate from username (what other players see)
- Email is never shown publicly
- Avatar: default generated avatar on signup, can upload custom

## What Games See
Games never handle auth. They call `getSession()` from the Platform SDK and receive:
```typescript
{
  userId: string,
  username: string,
  displayName: string,
  avatarUrl: string,
  coinBalance: number
}
```
If no session, the platform redirects to login before the game loads.

## Implementation Notes
- Use Supabase Auth entirely — do not build custom auth
- `profiles` table stores username, display_name, avatar_url, coin_balance
- Profile is created automatically on first login via Supabase trigger
- Username selection happens in a post-auth onboarding step

## Open Questions
- [ ] Should guest/anonymous play be allowed for a limited trial? (Jeremy to decide)
- [ ] Age verification requirements? (Jeremy to decide based on content rating goals)
