# 0005. Testing: Vitest and Testing Library, Playwright for key journeys

- Status: Accepted (15 Dec 2026, written up 22 Dec 2026)

## Context

Gradia's core is logic that must be exactly right every time: content validation, the rendering of mixed-language pages, and learner progress. A mistake there is invisible until a reader sees a broken sentence. The UI also has a few journeys that must never break: starting a book, reading and tapping a word, and coming back to the same place.

## Decision

- **Unit tests with Vitest** for the pure logic: schemas, content checks and rendering. Each validation rule gets a failing example as well as a passing one, so the tests document what "valid content" means.
- **Component tests with Testing Library**, written from the user's point of view (what is on screen, what a tap does), not from component internals.
- **End-to-end tests with Playwright** for three key journeys only: onboarding into the first book, reading with the word card, and resuming where you left off. Run on a phone-sized and a tablet-sized screen.
- All tests run in CI on every push, along with type checks, linting and formatting (Prettier).

## Consequences

- Most confidence comes from fast unit tests on pure functions, which keep core logic free of UI and browser code.
- A small, stable set of end-to-end tests avoids slow, flaky suites while still guarding what readers rely on.
- Content files are tested like code: a broken file fails the build before it can reach a reader.

## Rejected alternatives

Jest (slower and needs extra setup with Vite); Cypress (Playwright covers more browsers, including WebKit for iPhone and iPad); end-to-end tests for everything (slow and brittle).
