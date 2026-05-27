# Otherwords — Project Overview

> **For AI agents:** Start here. This file is your navigation guide to the full project. Read it before working on any task, then follow the links to the relevant spec files.

## What Is Otherwords?

Otherwords is an original word game designed by Jeremy Mayes. It is inspired by Scrabble — players build crossword-style words on a grid using letter tiles — but introduces several fundamental differences that make it a distinct, strategic, and dynamic game. A physical prototype has been built and play-tested extensively.

The project goal is a **digital version of Otherwords**, beginning with a web-based prototype and ultimately targeting **native macOS and iOS/iPadOS** applications.

## Key Differentiators from Scrabble

- Letter tiles are **two-sided and colored** (one color per player). Area control — not points per letter — determines who is winning.
- Players can make **multiple words in a single turn**.
- Players can **modify existing words** (replace letters, extend words).
- **Extending a word steals all of its tiles**, flipping them to the extending player's color.
- Tiles have **no individual point values**. Score = number of tiles showing your color on the board.

For the full ruleset, see [`game-design/core-rules.md`](game-design/core-rules.md).

## Project Phases

| Phase | Description | Status |
|-------|-------------|--------|
| 1 | Web prototype — playable, two-player async, core rules | 🔲 Not started |
| 2 | Accounts, profiles, game history, turn replay | 🔲 Not started |
| 3 | Native macOS app | 🔲 Not started |
| 4 | Native iOS/iPadOS app | 🔲 Not started |
| 5 | Single-player vs. computer AI | 🔲 Not started |

## Document Map

### Game Design (source of truth for rules & design intent)
- [`game-design/core-rules.md`](game-design/core-rules.md) — Complete ruleset
- [`game-design/scoring.md`](game-design/scoring.md) — How scoring works in detail
- [`game-design/board-config.md`](game-design/board-config.md) — Board layout, bonus spaces, tuning variables
- [`game-design/dictionary.md`](game-design/dictionary.md) — Word validation requirements & open-source dictionary options

### Design (visual direction — read before writing any UI code)
- [`design/visual-design.md`](design/visual-design.md) — Aesthetic direction, typography, color palette, UI quality bar
- [`design/tile-animation.md`](design/tile-animation.md) — Tile flip animation spec, depth rendering, score animations, turn replay

### Feature Specs (for coding agents)
- [`features/01-game-board.md`](features/01-game-board.md) — The grid, tile rendering, bonus spaces
- [`features/02-turn-mechanics.md`](features/02-turn-mechanics.md) — What happens during a player's turn
- [`features/03-word-validation.md`](features/03-word-validation.md) — When and how words are validated
- [`features/04-scoring.md`](features/04-scoring.md) — Real-time score computation
- [`features/05-multiplayer-async.md`](features/05-multiplayer-async.md) — Asynchronous multiplayer, rooms, invitations
- [`features/06-ui-menu.md`](features/06-ui-menu.md) — Menu/lobby screen
- [`features/07-ui-game-screen.md`](features/07-ui-game-screen.md) — In-game UI
- [`features/08-settings-ui.md`](features/08-settings-ui.md) — Settings panel (board editor, tile distribution, timer, etc.)

### Technical
- [`tech/architecture.md`](tech/architecture.md) — Platform strategy, open architectural questions for the architect agent

### Testing
- [`testing/qa-scenarios.md`](testing/qa-scenarios.md) — Test scenarios for QA agents

### Agent Roles
- [`AGENTS.md`](AGENTS.md) — Roles, responsibilities, and orchestration guidance for all AI agents

## Owner & Contact

**Product/Design Owner:** Jeremy Mayes (jeremymayes1976@gmail.com)
Jeremy is a product strategist, game designer, and visual UI/UX designer. He is *not* an engineer and will not specify implementation languages, frameworks, or infrastructure — those decisions belong to the architect and coding agents. He will have strong opinions on game rules, UX, and visual design.
