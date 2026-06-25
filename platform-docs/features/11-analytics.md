# Feature: Analytics

## Goal
Collect rich behavioral data from every game to understand how players experience them — where they get stuck, what they replay, what they abandon. Use this data to make games better. AI agents should instrument new game features automatically using the standard event schema below.

## Provider
**PostHog** — self-hostable, free tier, excellent funnel analysis, session replay, and retention analysis. All events flow through PostHog.

## Standard Events (every game must emit these)

### Session Events
```typescript
trackEvent('game_session_started', { gameId, userId, puzzleType? })
trackEvent('game_session_completed', { gameId, userId, score, durationMs, puzzleType? })
trackEvent('game_session_abandoned', { gameId, userId, durationMs, progressPercent? })
trackEvent('game_session_replayed', { gameId, userId }) // user played again immediately
```

### Progression Events
```typescript
trackEvent('game_level_started', { gameId, userId, level, levelId? })
trackEvent('game_level_completed', { gameId, userId, level, score, durationMs })
trackEvent('game_level_failed', { gameId, userId, level, reason? })
trackEvent('game_hint_used', { gameId, userId, hintType })
```

### Engagement Events
```typescript
trackEvent('game_paused', { gameId, userId, durationMs }) // how far in before pause
trackEvent('game_resumed', { gameId, userId })
trackEvent('leaderboard_viewed', { gameId, userId, filter })
trackEvent('share_triggered', { gameId, userId, channel }) // social sharing
trackEvent('coin_collected', { gameId, userId, amount })
```

### Platform Events (not game-specific)
```typescript
trackEvent('user_registered', { method }) // 'google' | 'apple' | 'email' | 'magic_link'
trackEvent('friend_request_sent', { userId })
trackEvent('friend_request_accepted', { userId })
trackEvent('game_invite_sent', { gameId, userId })
trackEvent('notification_clicked', { type })
```

## Implementation Rule for Coding Agents
When implementing any game feature or user flow, automatically add the relevant event from this schema. If a new event type is needed that isn't listed here, add it to this file and use it. Never skip analytics instrumentation.

## Key Metrics to Track Per Game
- **Start rate:** % of visitors who start a game session
- **Completion rate:** % of started sessions that complete
- **Replay rate:** % of completed sessions followed by another session
- **Drop-off by step:** where in the game do people leave?
- **Time to complete:** distribution of session durations
- **Score distribution:** are games too easy or too hard?

## Admin Dashboard Integration
- PostHog dashboards embedded or linked in admin
- Per-game funnels pre-built: session started → level completed → game completed → replayed
- Anomaly detection: flag games with unusual drop-off spikes

## Privacy
- No PII in event properties (use userId, not email or name)
- PostHog configured with appropriate data retention
- Cookie consent banner required (GDPR/CCPA) — built into platform shell
