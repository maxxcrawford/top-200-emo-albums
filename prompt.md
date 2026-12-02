# Emo Album of the Day widget

Build an "Emo Album of the Day" widget.

## Data source

- Fetch https://raw.githubusercontent.com/maxxcrawford/top-200-emo-albums/main/albums.json
- It is an array of 200 objects: `{ rank, album, artist, image, link }`
  - `image`: raw GitHub URL to a 640px .webp cover (hotlinkable)
  - `link`: deep link to the album's write-up on emokidsanonymous.com

## Selection

- Pick one album per weekday (Mon–Fri). Saturday and Sunday keep Friday's pick.
- The pick must be deterministic: seed by the date, not `Math.random()`, so every user sees the same album on the same day and a reload doesn't change it.
- Avoid repeating an album until all 200 have been shown.

## Content

- Album art (use `image`, with alt text "<album> by <artist>")
- Album name, artist name, and rank ("#5 of 200")
- A "Read the write-up" link to `link`
- A "Play on Spotify" button that opens `https://open.spotify.com/search/<encodeURIComponent(artist + " " + album)>` (the data has no Spotify album IDs, so use a search URL)

## Design

- Follow Firefox Acorn design system tokens and components (colors, spacing, typography, buttons). No hardcoded colors.
- Support light and dark mode with `prefers-color-scheme` / Acorn theme tokens.
- Accessible: real `<a>`/`<button>` elements, visible focus states, and links that open in a new tab with `rel="noopener"`.
- Handle fetch failure with a quiet fallback state, not a broken card.
