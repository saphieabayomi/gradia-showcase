# Gradia

**Learn a language by reading the classics.**

Gradia is a reading app built on progressive translation. You start reading in English with a few words in your new language. As you read, more words switch over and the new language's grammar comes in step by step, in the order you'd learn it in a class. Your progress carries from book to book, so each new story picks up where the last one left you.

Luxembourgish comes first, then French. The product is designed to work for any language.

> **Status:** design for v0.1 is complete; the v0.1 reader is in development. The source code lives in a private repository. This repository presents the product, the design work and the architecture decisions behind it.

![Gradia: Home, Catalogue, Reader with word card, Library](docs/images/hifi-screens.png)

## How it works

- **Read real books.** Classic, public-domain stories people would enjoy anyway, not drills or isolated sentences.
- **Tap any word, never leave the page.** A card shows the meaning, gender, the original English sentence and any grammar rule the word introduces.
- **Calm by design.** No streaks, no scores, no guilt. Progress is one line per book: "18% Luxembourgish now".

## Design case study

The audience, the research behind the level slider, why marked words are never red or green, why your words follow you from book to book, and the visual system.

**→ [Read the case study](docs/case-study.md)**

## Built with

- **Progressive web app:** Vite, React, TypeScript (strict), React Router and Radix, installable and offline-ready, with a path to the App Store and Play Store
- **Styling:** Tailwind CSS v4, with design tokens in OKLCH
- **Testing:** Vitest and Testing Library, Playwright for the key reading journeys
- **Content:** books are prepared offline and reviewed by a native speaker, never generated live

The reasoning behind each choice is written up as architecture decision records in [docs/adr](docs/adr/).

## Roadmap

- [x] Brief, audience and information architecture
- [x] Wireframes, research and two rounds of design iteration
- [x] Visual design system and hi-fi screens
- [ ] v0.1 reader (in development)
- [ ] Usability tests with learners
- [ ] French, after Luxembourgish

---

© 2026 [saphieabayomi](https://github.com/saphieabayomi). All rights reserved.
