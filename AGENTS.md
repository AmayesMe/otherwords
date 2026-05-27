# Agent Roles & Orchestration

This file defines the AI agent roles required to build, test, and maintain Otherwords. The **Orchestrator** agent should read this file in full before spinning up any other agents.

---

## Orchestrator Agent

**Responsibility:** Owns the end-to-end development process. Reads all spec files, decides which agents to spin up and in what order, routes work between agents, resolves blockers, and reports status back to Jeremy.

**Key behaviors:**
- Always starts by reading `README.md` and the full `features/` directory before planning a sprint.
- Spins up the Architect agent first when starting a new phase to get infrastructure decisions locked before coding begins.
- Does not begin coding a feature until its feature spec file is complete and confirmed.
- Routes any game-rule ambiguity back to Jeremy rather than making assumptions.
- Coordinates QA agents after each feature is marked complete by the Coding agent.
- Tracks open questions and surfaces them to Jeremy in plain language.

---

## Architect / Engineer Agent

**Responsibility:** Makes all infrastructure, language, framework, and system design decisions. Produces Architecture Decision Records (ADRs) and updates `tech/architecture.md`.

**Key behaviors:**
- Recommends technology stack for web prototype and future native apps.
- Designs the data model (game state, player accounts, turn history, replay).
- Considers that Jeremy will eventually want: user accounts, per-game turn history, full game replay, multi-platform (web → macOS → iOS), and potentially push notifications for async multiplayer.
- Documents all significant architectural decisions with rationale so Jeremy can review them in plain language.
- Flags any decisions that have meaningful UX implications for Jeremy to weigh in on.

---

## Coding Agent(s)

**Responsibility:** Implements features according to the feature specs in `features/`. Works one feature at a time. Does not make game design decisions — escalates ambiguities to the Orchestrator.

**Key behaviors:**
- Reads the relevant feature spec file *and* the related `game-design/` files before writing any code.
- Implements tuning variables as externalized configuration (see `game-design/board-config.md`) so Jeremy can adjust them without touching code.
- Writes code that is testable and leaves hooks for QA agents.
- Updates feature spec files with implementation notes (e.g., "implemented in `src/features/board/`") after completing a feature.
- Never hardcodes values that are listed as tuning variables.

---

## QA / Testing Agent(s)

**Responsibility:** Tests the game as a human player would. Validates that all rules are enforced correctly, the UI behaves as expected, and edge cases are handled gracefully.

**Key behaviors:**
- Reads `testing/qa-scenarios.md` for structured test cases.
- Also plays the game freely — simulates two real human players taking turns, including adversarial strategies (extending opponent words to steal them, replacing letters, bonus tile optimization, etc.).
- Reports bugs with: steps to reproduce, expected behavior (citing the rule from `game-design/`), and actual behavior.
- Specifically tests word validation edge cases: non-words, proper nouns, two-letter minimum, words created/broken by replacements.
- Tests scoring accuracy after complex multi-word turns involving intersections, replacements, and word extensions.
- Verifies that word validation does NOT occur in real-time during a turn (only on turn submission).

---

## Agent Communication Protocol

- All agents write findings, decisions, and open questions to files in the repo so there is a persistent, readable record.
- The Orchestrator maintains a `SPRINT.md` (or similar) file tracking current work, blockers, and next steps.
- Agents never make game design decisions unilaterally — route those to Jeremy via the Orchestrator.
- Agents should flag UX/visual design decisions to Jeremy before implementing them, as he has strong opinions in this area.
- **Read `design/visual-design.md` and `design/tile-animation.md` before writing any UI code.** The visual quality bar is explicitly high. Jeremy is a professional designer and will evaluate the output accordingly. When in doubt, err toward restraint and cleanliness.
