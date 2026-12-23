# 0003. A small data layer now, a real backend later

- Status: Accepted (15 Dec 2026, written up 22 Dec 2026)

## Context

v0.1 can run on static JSON files. Accounts, sync across devices and reading history will need a real backend. Components shouldn't need rewriting when it arrives.

## Decision

- The app reads data only through a **small data layer** with async functions such as `getBook()` and `getChapter()`. In v0.1 they read static JSON.
- **Milestone 6 adds a backend:** a Node API and Postgres, right after v0.1 and before the AI pipeline. The data layer then calls the API instead, and TanStack Query is adopted for caching and loading states.
- Until then, simple React hooks wrap the data layer.

## Consequences

- Swapping static files for an API changes one layer, not the screens.
- Learner data lives on the device in v0.1 and moves to the backend in milestone 6.

## Rejected alternatives

Fetching JSON directly in components (a rewrite later); building the backend first (slower to a first usable version).
