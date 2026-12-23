# 0004. Styling with Tailwind CSS v4

- Status: Accepted (15 Dec 2026, written up 22 Dec 2026)

## Context

Gradia has a small, carefully designed visual system (OKLCH colour tokens, three fonts, word-mark styles) that needs to stay consistent across screens.

## Decision

- Use **Tailwind CSS v4**, with the design tokens (colours, fonts, spacing, shadows) defined once as theme variables.
- Reusable UI pieces live in `components/ui` and combine Tailwind classes with Radix primitives.

## Consequences

- Styles sit next to the markup, which makes components easy to read and change.
- Tokens in one place keep the palette and marking rules consistent (for example: marked words never use red, orange, pink or green).
- Long class lists can get noisy; extract components when that happens.

## Rejected alternatives

CSS Modules (more files, tokens harder to share); CSS-in-JS (runtime cost, less common with modern React).
