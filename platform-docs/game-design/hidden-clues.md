# Game: Hidden Clues

## Overview
Hidden Clues is a word-search/deduction game with two puzzle types. Players are shown a clue, find hidden words in a letter grid by dragging across cells, and then type a final answer word. The twist: you can guess early without finding all words, but finding more words earns more points.

**Status:** Live at https://hidden-clues.vercel.app — needs to be migrated into the playwithfire-games org and integrated with the platform.

**Tech:** DOM-based (React). No canvas.

---

## Puzzle Types

### Type 1: Crossword
- Player sees a cryptic-style clue sentence
- Words from the clue are hidden in a letter grid
- Player drags across grid cells to find the words
- After finding some (or all) words, player types the answer
- Can guess early — rewards sharp thinking

### Type 2: Chain
- A word-chain is shown: WORD1 → WORD2 → ... → WORD7 → ?
- Each consecutive pair forms a two-word phrase
- WORD2–WORD7 are hidden in the grid
- Player finds the hidden words, deduces the 8th word (the answer)
- First word is auto-revealed; last word is the answer

---

## Scoring

### Clue Bonus (max 1000 pts)
Awarded when player submits the correct answer.
Formula: `round(1000 × (N − K) / N)`
Where N = total hidden words, K = words found at answer time.
Reward for early correct guesses.

### Time Bonus (max 1000 pts)
Awarded when player finds ALL hidden words.
Decays from 1000 to 0 over 20 minutes.

### Wrong Guess Penalty
- Crossword: 10-second lockout before guessing again
- Chain: no penalty

---

## Puzzle Content
Puzzles are stored in `src/wordSearch/puzzles.ts` in two arrays: `CROSSWORD_PUZZLES` and `CHAIN_PUZZLES`.

**Migration goal:** Move puzzle content to the Supabase database so Jeremy can add/edit puzzles via the admin dashboard without touching code.

---

## Platform Integration Requirements

### Auth
- Remove any existing in-game auth
- Use platform session via `getSession()` from Platform SDK

### Leaderboards
- Two leaderboards: one for Crossword mode, one for Chain mode
- Score submitted via `submitScore()` after each round
- Compact leaderboard shown in-game after each round
- Full leaderboard on game's platform page

### Coins
- Base payout per round (configurable in admin)
- Bonus coins for high scores (configurable)
- No in-game coin collection mechanic (unless Jeremy decides to add one)

### Analytics
Required events:
```
game_session_started (puzzleType: 'crossword' | 'chain')
game_session_completed (score, durationMs, wordsFound, totalWords, guessedEarly)
game_session_abandoned
game_level_failed (reason: 'wrong_guess' | 'timeout')
game_hint_used (if hints are ever added)
```

### Admin Config (editable without redeploy)
- Coin payout rates
- Time bonus decay rate (currently 20 min)
- Wrong guess lockout duration (currently 10 sec)
- Whether Chain or Crossword mode is active
- Puzzle pool (via admin puzzle editor — future)

---

## Open Questions
- [ ] Should puzzle content be managed via admin dashboard from day one, or migrate later? (Recommended: day one — Jeremy to confirm)
- [ ] Maximum puzzles per session before repeat? (Jeremy to decide)
- [ ] Should there be a "daily puzzle" with a specific curated puzzle each day? (Jeremy to decide — common mechanic in word games, drives daily retention)
