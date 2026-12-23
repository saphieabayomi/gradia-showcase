# 0001. Gradia is a progressive web app built with React

- Status: Accepted (15 Dec 2026, written up 22 Dec 2026; store path added 22 Dec 2026)

## Context

Gradia is a reading app. People read on phones and iPads, often offline (commutes, flights), and trying it should take nothing more than a link.

## Decision

- Build one **progressive web app** (PWA): installable from the browser, works offline once a book is downloaded, one codebase for phone, tablet and desktop, including an iPad layout.
- **Stack:** Vite, React with TypeScript (strict), React Router, Radix primitives for accessible components, `vite-plugin-pwa` for the service worker and install manifest.
- **Plain React, without Next.js.** Next.js is best at pages that are built on a server and found through Google. Gradia's reader needs neither: people read their own books after signing in, often offline. If Gradia is later adapted for the app stores, those Next.js features wouldn't work there anyway.

## Consequences

- No app-store review or native builds; a link is enough to try it.
- iOS limits PWAs (storage can be cleared, push is limited), so learner data must also sync to the backend once it exists (ADR 0003).
- **Path to the app stores:** when Gradia launches as a product, the same React app is wrapped with Capacitor into App Store and Play Store apps (store presence, in-app purchases, notifications). No rewrite.
- Core logic (content format, schema, renderer, data layer) stays plain TypeScript with no browser-only APIs, so a fully native app would only need new screens.

## Rejected alternatives

Native apps (two codebases, store reviews, slower to share); React Native / Expo (more setup than a reader needs at this stage); Next.js (see the Decision above; a public marketing website could still use it later, separately from the app).
