# Feature: Word Validation

## Summary
After a player ends their turn, the system validates all words on the board. This is a critical rule: validation happens **only at turn submission**, never in real-time.

## Why No Real-Time Validation
Real-time validation would allow a player to test whether a string of letters forms a valid word by watching the system's response. This would defeat the game's challenge. **The system must never give any signal about word validity during a turn.**

## What Gets Validated

On turn submission, the system scans the entire board for all words (contiguous runs of 2+ tiles in a horizontal or vertical direction). Every word found must be valid.

This includes:
- Words the player explicitly created or modified.
- Words **incidentally formed** by tiles the player placed (e.g., placing a tile next to an existing tile in a perpendicular direction may create an unintended word — that word must also be valid).

## Validation Algorithm (high level)

1. Take a snapshot of the board state at turn submission.
2. Identify all contiguous horizontal tile runs of length ≥ 2.
3. Identify all contiguous vertical tile runs of length ≥ 2.
4. For each run, look up the word formed in the dictionary (see [`dictionary.md`](../game-design/dictionary.md)).
5. If any word is not found: **entire turn is invalid**. Recall all placed tiles to the player's rack.
6. If all words are valid: commit the turn.

## Blank (Wild) Tile Handling
- A blank tile is assigned a letter when placed. Validation uses the **assigned letter**.
- Wild tiles can be **re-designated** (their letter changed) by any player on any subsequent turn. When a player re-designates a wild tile, all words containing that tile must be re-validated at turn submission.
- Re-designating a wild tile does not trigger a confiscation.
- Wild tiles cannot be physically replaced with a different tile — only re-designated.

## Word Rules Enforced
- Minimum length: 2 letters.
- Maximum length: 13 letters (the full board width/height on a 13×13 grid).
- No proper nouns (enforced by the word list — the dictionary only contains common words).
- Left-to-right and top-to-bottom only (never reversed).
- No gaps in a word (all tiles in the run must be adjacent).

## Error Feedback
When a turn is invalid:
- All placed tiles return to the player's rack.
- The system **highlights or lists the specific word(s) that failed** — e.g., *"Invalid words: ZQRT, FOW. Your tiles have been returned."*
- This feedback is shown after the turn is submitted, never during placement. Seeing the result after commitment is fine — it doesn't let players test words in real-time.
- It becomes the opponent's turn after the player acknowledges the error.

## Edge Cases
- A player replaces a letter mid-word, changing it to a different valid word — that new word must be in the dictionary.
- A player extends a word and the resulting longer word must be in the dictionary (even if the shorter version was valid before).
- Multiple intersecting words — every word at every intersection must be valid.
- A player places a tile that creates an accidental adjacent word — that accidental word must also be valid, or the entire turn is recalled.

## Additional Validation Rules

- **First play** must include at least one tile on the center star space.
- **All plays after the first** must connect to the existing word mass — no isolated tile groups allowed.
- Both of these are validated at turn submission.

## Acceptance Criteria
- [ ] Validation runs only on "End Turn" or timer expiry, never during the turn.
- [ ] All horizontal and vertical words on board are checked.
- [ ] Turn is rejected if any word is invalid.
- [ ] On rejection, all placed tiles return to player's rack.
- [ ] Invalid word(s) are named in the error message shown to the player.
- [ ] Error is shown after submission, not during placement.
- [ ] Blank tiles are validated using their assigned letter.
- [ ] Words formed incidentally by placement are also validated.
- [ ] Minimum 2-letter rule enforced.
- [ ] First play rejected if it doesn't cover the center star space.
- [ ] Subsequent plays rejected if they form an isolated word island.
