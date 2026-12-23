# 0006. Feature-based folders in the web app

- Status: Accepted (15 Dec 2026, written up 22 Dec 2026)

## Context

The web app will grow several distinct areas (library, reader, word card, words met). Grouping files by type (all components together, all hooks together) gets hard to navigate as it grows.

## Decision

Organise `apps/web/src` by feature:

```
app/            routing, providers, app shell
features/
  library/      catalogue, library, book sheet
  reader/       reading screen, rendering
  word-sheet/   word card
  words-met/    resources: glossary, grammar
components/ui/  shared UI pieces
data/           the data layer (ADR 0003)
hooks/  lib/  styles/
```

Each feature keeps its own components, hooks and tests together.

## Consequences

- Everything about one feature is in one place, which makes it easier to understand and to delete or change.
- Shared code must be moved to `components/ui`, `hooks` or `lib` on purpose.

## Rejected alternatives

Folders by file type (`components/`, `hooks/`, `pages/`), which scatter one feature across many folders.
