# CineShare — Design Plan (SciFi / Funchy Redesign)

## Subject
**Product:** CineShare — ad-free movie link sharing board.
**Audience:** Movie fans who share and watch direct streaming links.
**Primary job:** Submit a movie link, browse the live library, and open/watch a link directly.

## Token system — "Neon Reel" (retro-futurist drive-in)

### Color (named hex values)
- `void` (base background): `#0a0a12` — deep navy-black with a measured blue tint. Intentional, not the `#0B0B0B` default tell.
- `surface` (cards/surfaces): `#161626` — one step lighter than void.
- `trim` (borders/dividers): `#2a2a4a` — structural, encodes edges.
- `magenta` (primary accent/CTA): `#ff00ff` — electric hot pink. The sole dominant chromatic color.
- `cyan` (secondary accent/interactive): `#00ffff` — electric cyan for hover/active states.
- `ink` (primary text): `#e8e8ff` — cool off-white text.

### Type
- **Display (headlines, hero, brand):** Rajdhani (400, 600, 700) — geometric, futuristic, distinctly sci-fi. Clearly distinct from body.
- **Body (cards, forms, metadata, buttons):** Inter (300, 400, 500, 600) — neutral, highly readable.
- Scale: body 14–16px, line-height 1.5–1.6, line lengths under 80 chars, display sizes 32–64px with tight tracking.

### Layout
Left-aligned as default (reading language). Hero is left-aligned with a strong left edge.

```
┌──────────────────────────────────────────────────────────────┐
│ CineShare     [search …]            [Sign in / Share]        │
├──────────────────────────────────────────────────────────────┤
│  HERO (one memorable element)                                │
│  ┌─────────────────┐  The Big Sleep — Rajdhani, 56px        │
│  │  [poster +      │  Neon • 1946    [Watch] [Copy link]   │
│  │   neon border]  │                                        │
│  └─────────────────┘                                        │
├──────────────────────────────────────────────────────────────┤
│  Now showing    [All][Noir][Sci-Fi][Drama]   12 movies      │
│  [card] [card] [card] [card] [card] [card]                  │
└──────────────────────────────────────────────────────────────┘
```

Cards: sharp/slightly rounded corners with neon trim borders (not uniform rounded-xl SaaS kit). No soft shadows on every card; instead, a single neon glow on hover. Genre pills are real filters.

### Principles
1. **One marquee.** The featured movie hero is the single memorable element (big Rajdhani type + neon play button); everything around it is quiet and disciplined.
2. **Sci-fi vernacular without cliché.** Deep navy void + magenta/cyan neon. No acid-green terminal look, no near-black #0B0B0B, no monospace-for-data-labels tell.
3. **Directness.** Links open directly. No ads = no clutter.

## Review against defaults (self-critique)

| Generic default | My choice for this brief | Verdict |
|---|---|---|
| Cream bg + terracotta | `#0a0a12` void + `#ff00ff` magenta | Revised — sci-fi cinema palette |
| Near-black + acid green | `#0a0a12` + magenta/cyan only | Revised — no acid green |
| SaaS-card kit (uniform rounded-xl, soft grey shadows) | Sharp neon-trim cards, glow on hover only | Revised — no blanket shadows |
| ALL-CAPS tracked-out eyebrows | Sentence-case labels only | Revised |
| Inter everywhere | Rajdhani display + Inter body | Revised — two distinct faces |
| Big number + gradient accent hero | Featured-movie marquee hero (poster + big display title + neon play) | Revised — hero is the subject |
| Fade-and-slide-up on every section | One orchestrated hero entrance only | Revised — restraint |
| Monospace for data labels | Inter for data, Rajdhani for display | Revised |

The plan is specific to CineShare's sci-fi/funky brief. Proceeding to build.