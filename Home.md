# Language Cards Wiki

Welcome to the **Language Cards** wiki. Language Cards is a flashcard app for learning vocabulary in English ↔ French, English ↔ Spanish, and English ↔ German. It is built with Kotlin Multiplatform and Compose Multiplatform, and runs on Android and iOS.

---

## Quick Links

- [Installation](Installation) — Prerequisites and getting started
- [Building](Building) — How to build the app for Android and iOS
- [Project Structure](Project-Structure) — Architecture and codebase layout
- [Contributing](Contributing) — How to report bugs, propose features, and submit PRs

---

## Features

- **Bidirectional practice** — Practice in both directions (e.g. English → French and French → English) for each language combination.
- **Per-card, per-direction stats** — Track hits and misses separately for each card and direction to prioritize difficult material.
- **Stats screen by language and direction** — See overall accuracy plus a breakdown by practice direction for the currently selected language combination.
- **Session summary** — See accuracy and progress after each practice round.
- **Deck management** — Add, delete, and restore decks; import custom decks from JSON with overwrite prompts on duplicates.
- **Built-in decks** — French (Basics, Past Tense, Conversation); Spanish (Basics, Conversation); German (Basics, Conversation).

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Kotlin |
| UI | Compose Multiplatform |
| Persistence | SQLDelight (SQLite) |
| Platforms | Android, iOS |

---

## License

© 2026 John True. Licensed under MIT.
