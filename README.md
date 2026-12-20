# CineShare

A single-file, ad-free movie link sharing board. Share direct streaming links, browse by genre, and watch them inline or in a new tab — no popups, no tracking.

## Design

Built with the [frontend-design skill](https://github.com/omacom/omarchy) mindset: one memorable element (the marquee hero featuring the latest shared film), film-leader gold on a deep-cinema black, Oswald display type paired with Inter body, sharp hairline-border cards instead of the rounded SaaS-kit, and sentence-case copy throughout.

## No code edits needed

Manage your library entirely through the UI — open the page and click **Share a movie** to add a link. Every card has **Watch**, **Copy**, **Edit**, and **Delete** buttons, so you can fix or remove any link without touching the code.

Your library is saved to your browser's `localStorage`, so it persists across refreshes but is per-device/per-browser (no cross-device sync on the free static host).

## Deploy

Static HTML — drop `index.html` on any static host. (The original Firebase real-time sync can be re-layered in behind a `__firebase_config`.)

Live: https://R1T1KKUMAR.github.io/cineshare/
