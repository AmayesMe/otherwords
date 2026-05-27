# Otherwords — Dictionary & Word Validation

---

## Requirements

- The game needs an authoritative word list to determine valid plays.
- The list should match the **official Scrabble dictionary** as closely as possible.
- It must be **open source or freely usable** in a commercial product.
- It must be **queryable at runtime** (fast lookups — ideally O(1) or O(log n)).
- It must support the full English Scrabble word set including 2-letter words.

---

## Recommended Open-Source Word Lists

### 1. SOWPODS / Collins Scrabble Words (CSW)
- The international Scrabble tournament word list, covering both TWL (North American) and SOWPODS (international).
- Freely available as plain text files from multiple community sources.
- ~279,000 words.
- **Best match** for "official Scrabble dictionary" intent.
- ⚠️ Licensing: technically proprietary but widely redistributed. Legal use in a commercial app should be verified.

### 2. TWL06 / TWL (Tournament Word List)
- The official North American Scrabble tournament word list.
- ~178,000 words.
- Same licensing considerations as SOWPODS.

### 3. ENABLE (Enhanced North American Benchmark LExicon)
- Public domain word list commonly used as a Scrabble-compatible alternative.
- ~172,000 words.
- **Recommended for the web prototype** — no licensing concerns.
- Available at: https://www.wordgamedictionary.com/enable/

### 4. OSPD (Official Scrabble Players Dictionary)
- Hasbro/Merriam-Webster licensed list. Not freely redistributable.
- **Do not use** unless a commercial license is obtained.

### 5. Scrabble Word Checker APIs
- Third-party APIs exist (e.g., Collins, Merriam-Webster) but introduce latency, costs, and runtime dependencies.
- **Not recommended** for a game requiring fast local validation.

---

## Recommendation

Use **ENABLE** for the initial web prototype — it is public domain, Scrabble-compatible, and can be bundled with the app. If a more complete word list is needed (especially for the native app phases), evaluate SOWPODS with legal review.

Store the word list as a **hash set** (or trie) for O(1) lookups. The full ENABLE list as a trie is approximately 1–2 MB in memory, which is acceptable for all target platforms.

---

## Validation Rules (implemented by the Word Validation feature)

See [`features/03-word-validation.md`](../features/03-word-validation.md) for the full validation spec.

In brief:
- A word is valid if it appears in the word list.
- Minimum length: 2 letters.
- No proper nouns (the word list handles this).
- Blank/wild tiles can represent any letter — validate the word using the letter the blank was assigned.
- Validation runs **only at turn submission**, never in real-time during a turn.
