# Feature: Menu / Lobby Screen

> Visual design decisions should be reviewed with Jeremy before implementation.

## Summary
The main screen players see when they open the app. It is the hub for starting games, joining games, and seeing active games.

## Screen Elements

### Game Logo
- Prominent display of the **Otherwords logo** at the top.
- Logo design is Jeremy's domain — use a placeholder during development.

### New Game Button
- Opens a flow to create a new game:
  1. Player enters their display name.
  2. System creates a game, draws tiles, and takes the player **directly to the game screen** — no waiting.
  3. Player plays their first move immediately (must cover the center star space).
  4. After submitting the first turn, the room code and share link are shown prominently so the player can send them to their opponent.
  5. The game then sits in the active games list as "Waiting for opponent..." until Player 2 joins and takes their turn.
- Room code display should be large and easy to copy (tap-to-copy on mobile).

### Join Game (Enter Room Code)
- A text field or button to enter a room code received from a friend.
- After entering code:
  1. Player is prompted to enter their display name.
  2. Player joins the game.
  3. If it is their turn, they go directly to the game screen.
  4. If not their turn, they see the waiting state.

### Active Games List
- A scrollable list of all games the player is currently in.
- Each game card shows:
  - Opponent's name.
  - Current score (Player / Opponent).
  - Whose turn it is ("Your turn" or "Waiting for [Opponent]").
  - A **"Play" button** (only active/highlighted when it is the player's turn).
- Games where it is the player's turn should be sorted to the top and visually distinguished.

## Phase 1 Scope

For the web prototype, player identity is lightweight — just a display name entered when creating or joining a game. No accounts, no login, no email. This will be layered in during Phase 2.

## Future: Account System (Phase 2)
- Player registration with email and optionally phone number.
- Profile page with game history, win/loss record.
- Push/email notifications for turn alerts.
- Ability to look up friends and invite them directly.

## Acceptance Criteria
- [ ] Logo displayed at top.
- [ ] "New Game" creates a game, shows room code, prompts for name.
- [ ] Room code is easy to copy.
- [ ] Player can enter a room code to join a game.
- [ ] Joining prompts for display name before entering game.
- [ ] Active games list shows all current games with correct status and score.
- [ ] "Your turn" games are visually distinguished and sorted to top.
- [ ] "Play" button navigates to the game screen.
