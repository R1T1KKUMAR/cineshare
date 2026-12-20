# CineShare — Design Plan (Multi-Quality Links)

## Subject
**Product:** CineShare — ad-free movie link sharing board.
**Audience:** Movie fans who share and watch direct streaming/download links.
**Primary job:** Submit a movie with multiple quality links (720p/1080p/2160p), browse the library, and download a specific quality.

## Data model change
Each movie now stores an array of links instead of a single URL:
```js
{
  title: "...",
  links: [   // was: url: "..."
    { quality: "720p", url: "..." },
    { quality: "1080p", url: "..." },
    { quality: "2160p", url: "..." }
  ],
  genre: "...",
  year: ...,
  poster: "...",
  description: "...",
  createdAt: ...,
  sharedBy: ...
}
```

## Token system — "Neon Reel" (unchanged)
- `void` `#0a0a12`, `surface` `#161626`, `trim` `#2a2a4a`, `magenta` `#ff00ff`, `cyan` `#00ffff`, `ink` `#e8e8ff`
- Display: Rajdhani | Body: Inter

## UI changes

### Share / Edit form
- First link row always present (quality select + URL input)
- "Add quality" button appends another row (quality select + URL + remove)
- Each row: quality pill (720p/1080p/2160p) + URL field + remove button
- Max 3 qualities (one per tier) to keep it disciplined

### Movie card
- Download section shows one button per available link, labeled with quality (e.g., "Download 720p")
- If only one link, shows single "Download" button
- Copy link copies the first/highest-quality URL
- Admin-only Edit/Delete remain

### Watch modal
- Quality selector dropdown (populated from movie's links)
- "Direct Download" button updates href based on selected quality
- Copy link copies selected quality URL

## Principles (unchanged)
1. One marquee hero (featured movie, big Rajdhani type, neon play)
2. Sci-fi vernacular: void + magenta/cyan neon, no SaaS-card kit, no tracked-out eyebrows
3. Directness: no ads, no clutter, links download directly
4. Restraint: max 3 quality tiers, one memorable element

## Review against defaults
| Generic default | My choice | Verdict |
|---|---|---|
| Single URL field per movie | Dynamic multi-row quality fields | Revised — specific to multi-quality brief |
| One Download button per card | Quality-labeled download buttons | Revised — user picks quality |
| Watch modal opens one link | Quality selector + Direct Download | Revised — quality-aware |

Proceeding to build.