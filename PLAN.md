# CineShare — Design Plan

## Subject
**Product:** CineShare — a board for sharing direct, ad-free movie links.
**Audience:** Movie fans who want to post and watch streaming links without ads, popups, or clutter.
**Primary job:** Submit a movie link, browse the live library by genre, and open/watch a link directly.

## Token system

### Color (named hex values) — "Projection Booth"
- `screen` (base background): `#0b0b0f` — deep near-black, slightly cool, like a darkened auditorium. Intentional, not the `#0B0B0B` default tell: it has a measured blue tint and is used as the single ground tone everywhere.
- `curtain` (card/surface): `#15151f` — one step lighter than screen, for cards and modals.
- `trim` (border/divider): `#2e2e3c` — structural, encodes edges; never decorative.
- `marquee` (single accent): `#fbbf24` — film-leader gold. Used sparingly: the primary CTA, active genre pill, the marquee hero play button. The only chromatic color on the page besides ink.
- `ink` (primary text): `#f3f4f6` — near-white body text.
- `dim` (secondary text): `#94a3b8` — metadata, captions, placeholders.

### Type
- **Display (headlines, marquee hero, brand):** Oswald (400, 600, 700) — a reworked classic gothic with a marquee/poster personality, clearly distinct from the body face.
- **Body (cards, forms, metadata, buttons):** Inter (300, 400, 500, 600) — highly readable, neutral, lets the display face carry personality.
- Scale: follows The Elements of Typographic Style — body at 14–16px, line-height 1.5–1.6, line lengths under 80 chars, display sizes 32–64px with tight tracking.

### Layout
Left-aligned as default (reading language); the marquee hero title is left-aligned with a strong left edge; the poster sits left of text on desktop, stacked on mobile.

```
┌──────────────────────────────────────────────────────────────┐
│ CineShare        [search …]            [Share a movie]      │
├──────────────────────────────────────────────────────────────┤
│  MARQUEE HERO (one memorable element)                        │
│  ┌─────────────────┐  The Big Sleep — Oswald, 48px          │
│  │  [poster]       │  Noir • 1946    [Watch] [Copy link]   │
│  └─────────────────┘                                        │
├──────────────────────────────────────────────────────────────┤
│  Now showing    [All][Noir][Sci-Fi][Drama]   12 movies      │
│  [card] [card] [card] [card] [card] [card]                  │
└──────────────────────────────────────────────────────────────┘
```

Cards: sharp/slightly rounded corners (not uniform rounded-xl), hairline `trim` borders, no soft shadows on every card. Genre pills are real filters (sequence-like state, not decoration).

### Principles
1. **One marquee.** The featured movie hero is the single memorable element; everything around it is quiet and disciplined.
2. **Cinema vernacular without cliché.** Film-leader gold on deep black, Oswald display type, ticket-stub metadata — no gradient washes, no SaaS-card kit, no ALL-CAPS eyebrows.
3. **Directness.** Links open directly. No ads = no clutter. Empty and error states are invitations to act, not moods.

## Review against defaults (self-critique)

| Generic default | My choice for this brief | Verdict |
|---|---|---|
| Warm cream bg + terracotta accent | Deep near-black + film-leader gold | Revised — palette grounded in cinema, not the AI default |
| Near-black + acid green | `#0b0b0f` + `#fbbf24` gold only | Revised — no acid green; gold is the sole accent |
| SaaS-card kit (identical rounded-xl cards, soft shadows) | Sharp-corner grid cards with hairline borders; one large hero | Revised — corner radius varies by hierarchy; no blanket shadows |
| ALL-CAPS tracked-out eyebrows | Sentence-case labels, only where they encode real info | Revised — removed "Browse by Genre" style eyebrows |
| Inter everywhere | Oswald display + Inter body, clearly distinct | Revised — deliberate two-face system |
| Big number + gradient accent hero | Featured-movie marquee hero (poster + big title + play) | Revised — hero is the subject itself, not a metric |
| Fade-and-slide-up on every section | One orchestrated entrance on the hero only | Revised — restraint |

The plan now reads as specific to CineShare, not a generic SaaS page. Proceeding to build.