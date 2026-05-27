# Feature: Asynchronous Multiplayer

## Summary
Otherwords is an asynchronous multiplayer game — players do not need to be online simultaneously. Think Words With Friends or online chess: you play your turn when you have time, and the game waits for your opponent to do the same.

## Game Lifecycle

```
Player 1 creates game → enters their name → receives room code/link
     ↓
Player 1 plays their first move IMMEDIATELY (no waiting)
     ↓
Player 1 shares code/link with Player 2
     ↓
Player 2 opens link/enters code → enters their name → joins game
     ↓
Player 2 sees the board with Player 1's first move already played
     ↓
Player 2 takes their turn → system notifies Player 1
     ↓
... (async back and forth) ...
     ↓
Game ends → winner shown → game archived
```

## Creating a Game

- Player 1 clicks "New Game" on the menu screen.
- Player 1 enters their display name.
- The system creates a game, draws tiles, and takes Player 1 directly to the game screen — **ready to play their first move immediately**.
- Player 1 plays their first word (must cover the center star space).
- After submitting their first turn, Player 1 is shown the room code and share link to send to their opponent.
- The system generates:
  - A **room code** (short, shareable — e.g., `WXYZ-1234`, similar to Jackbox games).
  - A **direct join link** (URL) that opens the game directly.
- Player 1 can share the room code or link via any channel (copy/paste, share sheet on iOS, etc.).

## Joining a Game

- Player 2 opens the link or enters the room code on the menu screen.
- Player 2 is prompted to enter their display name before joining.
- Once both players have names, the game initializes: tiles are drawn, the first player (determined randomly or by convention) takes their turn.

## Turn Notification

- When it becomes a player's turn, the system should alert them.
- Phase 1 (web prototype): browser notifications or an in-app notification when they return to the game.
- Phase 2 (future): email and/or push notifications (SMS/phone number optional).
- The menu screen shows active games with their current status (whose turn, current score).

## Returning to a Game

When a player opens a game where it is their turn:
- They are first shown an **animated replay of their opponent's last turn** (see Feature 07).
- After the replay (or a skip option), their rack is shown and they can play.

## Multiple Simultaneous Games

- A player can be in multiple active games at once.
- The menu screen shows all active games as a list with: opponent name, current score, whose turn it is, and a "Play" button.

## Room Code Visibility In-Game

- The room code should be accessible from within the game screen so players can reshare it if their opponent loses it (similar to Jackbox games showing the room code throughout).

## Game Abandonment / Expiry

- **Open question for Jeremy:** Should games expire after a period of inactivity? If so, how long? Should the abandoning player forfeit?

## Phase 1 Scope (Web Prototype)

For the initial prototype, the minimum viable multiplayer flow is:
- Create game, get room code.
- Join game via code.
- Both players enter names.
- Async turn-taking.
- Basic UI indicator of whose turn it is.
- Notifications: in-app only (no email/push yet).

## Acceptance Criteria
- [ ] Game creator is taken directly to the game screen and can play their first move immediately after entering their name.
- [ ] Room code and share link are shown after the creator submits their first turn.
- [ ] Player can join a game via room code or link and enter a display name.
- [ ] Joining player sees the board with creator's first move already played, and it is their turn.
- [ ] After a player submits a turn, it becomes the other player's turn.
- [ ] Menu screen shows all active games with status and score.
- [ ] Player returning to an active game sees opponent's last turn replay before playing.
- [ ] Room code is visible in-game.
- [ ] Multiple simultaneous games supported per player.
