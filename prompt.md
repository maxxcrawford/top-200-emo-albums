Build an "Emo Album of the Day" widget.

Data: fetch https://raw.githubusercontent.com/maxxcrawford/top-200-emo-albums/main/albums.json, an array of 200 `{ rank, album, artist, image, link }`. `image` is a hotlinkable 640px cover; `link` deep-links to the album's write-up.

Selection:
- One album per weekday; Sat/Sun keep Friday's pick.
- Deterministic, seeded by date (not `Math.random()`), so everyone sees the same album and reloads don't change it.
- No repeats until all 200 are shown.

History:
- "Previous day" button steps back one weekday at a time. No "Next day" and no future picks, so tomorrow stays a surprise.
- Past picks use the same selection function (no storage).
- Keep the existing algorithm; these live picks must not change:
  - Tue 2026-12-01: #144 Riot! by Paramore
  - Wed 2026-12-02: #171 The Rising Tide by Sunny Day Real Estate
- Earliest day is 2026-12-01; disable "Previous day" there.
- Show the viewed date (e.g. "Tue, Dec 1") and a "Back to today" button when viewing history.

Content:
- Album art with alt "<album> by <artist>"
- Album, artist, and rank ("#5 of 200")
- "Read the write-up" link to `link`
- "Play on Spotify" button: `https://open.spotify.com/search/<encodeURIComponent(artist + " " + album)>` (no Spotify IDs in the data)

Design:
- Firefox Acorn tokens and components; no hardcoded colors.
- Light and dark mode.
- Accessible: real buttons/links with labels, visible focus, new-tab links with `rel="noopener"`.
- Quiet fallback if the fetch fails.
