Build an "Emo Album of the Day" widget.

Data: fetch https://raw.githubusercontent.com/maxxcrawford/top-200-emo-albums/main/albums.json, an array of 200 `{ rank, album, artist, image, link }`. `image` is a hotlinkable 640px cover; `link` deep-links to the album's write-up.

Selection (exact formula, do not change):
- `n` = weekdays (Mon–Fri) from 2026-12-01 to the date, local time. Dec 1 is n=0. Sat/Sun use Friday's n.
- `rank = ((143 + 27 * n) % 200) + 1`; show the album with that `rank`. Same for everyone, no repeats for 200 weekdays.
- Must hold: Dec 1 = #144 Riot!, Dec 2 = #171 The Rising Tide, Dec 3 = #198 The Yuppies Are Winning.

History:
- "Previous day" button steps back one weekday at a time. No "Next day" and no future picks, so tomorrow stays a surprise.
- Past picks use the same formula (no storage).
- Earliest day is 2026-12-01; disable "Previous day" there.
- Footer label: "Today · Thu, Dec 3" only on the current day. On a past day show just the date ("Wed, Dec 2"), never "Today".
- Footer order: "‹ Previous day" left, date, then "Back to today ›" right (forward in time). Show "Back to today" only on past days.
- Example: today Thu Dec 3, click "Previous day" once: shows Wed Dec 2 (#171 The Rising Tide), label "Wed, Dec 2".

Content:
- Album art with alt "<album> by <artist>"
- Album, artist, and rank ("#5 of 200"); the rank links to `link` (the write-up)
- "Play on Spotify" button: `https://open.spotify.com/search/<encodeURIComponent(artist + " " + album)>` (no Spotify IDs in the data)

Design:
- Firefox Acorn tokens and components; no hardcoded colors.
- Light and dark mode.
- Accessible: real buttons/links with labels, visible focus, new-tab links with `rel="noopener"`.
- Quiet fallback if the fetch fails.
