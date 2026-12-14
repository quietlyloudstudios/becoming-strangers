# Becoming Strangers — launch page

A Quietly Loud Studios release. One file (`index.html`) plus `media/` and `fonts/`. No build step,
same setup as the Channeled site.

## Change words and links
Open `index.html`, find `const CONFIG` near the bottom:
- `studioHome` — the Quietly Loud Studios landing page (header + footer link back to it)
- `studioLogo` — drop a white/transparent logo in `media/` and put its path here
- `formats[].link` — Lulu, ebook and Kindle links. Empty = "Coming soon"
- `releaseLine` — the line under the buttons
- `authorPhoto`, `music`, `socials`
- `formEndpoint` — a Formspree URL turns on the email sign-up
- `SAMPLE: false` when done, to hide the orange note

## Files
| File | What it is |
|---|---|
| `media/cover-front.jpg`, `-600.jpg` | Front cover, from the final Lulu wrap (bleed trimmed) |
| `media/og-image.jpg` | 1200×630 preview for Facebook/Messenger/iMessage links |
| `media/favicon.png` | Tab icon (the cover's star) |
| `fonts/` | Cormorant Garamond + EB Garamond — the same faces as the printed book (OFL) |

## Hosting
Push to GitHub and turn on Pages, or drag the folder onto app.netlify.com/drop.
To sit under the studio site, put this folder at `/becoming-strangers/` in that site's repo.
