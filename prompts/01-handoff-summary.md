# 01 — Handoff Summary (Phase 1)

Output of the Phase 1 brainstorm, produced with the Two-Phase Project Architect workflow. This summary is the only input carried into Phase 2 (build prompt creation).

### Handoff Summary
- **Final Objective:** A simple Android game, built in Google AI Studio, with a split screen where Gemini and Claude each play alone in their own copy of the same world, following a roleplay scenario the user writes and can pause and change at any moment.
- **Must-Haves:**
  - Android app built in Google AI Studio Build mode
  - Split screen: top half Gemini's world, bottom half Claude's world, each playing separately
  - Freeform roleplay setup before the game starts (any scenario the user writes)
  - Pause anytime and inject events or new directions mid-game (e.g. "start fighting," "build a house," "a storm took everything"), sent to both AIs at once
  - Simultaneous turns: both AIs receive the same situation/event; moves are revealed and executed only after both lock in
  - Next turn pre-sent to both AIs while the current turn animates (no visible lag)
  - Stardew-style top-down pixel world with dino-game simplicity
  - Settings screen to paste Gemini and Claude API keys, stored on-device, never hardcoded
  - Terminal-style live log under each half showing that AI's moves and short reasoning
  - Green-on-black "movie hacker" pixel art style
- **Hard Exclusions:**
  - No 3D or Minecraft-style world
  - No real-time reflex gameplay
  - No AIs sharing a world or interacting with each other
  - No PC program or remote access
  - No more than two AIs
