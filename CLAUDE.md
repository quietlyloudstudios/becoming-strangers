# For Claude Code working on this repo

- Static site, no build. Everything editable lives in `const CONFIG` in `index.html`.
- Visual language: plain black background (#000) to match Ben's other sites, dawn ember (#f0a35a), cream (#f3ead8); Cormorant Garamond for display, EB Garamond for body. Matches the printed book.
- Optional hilltop photos (Sladdin) go in `CONFIG.photos`; they show dimmed behind the page. Never use the book cover as the background.
- The only sound on the page is The Flats (media/the-flats.mp3), looping in the background. It starts by itself at 50% volume (the song has its own fade-in); browsers only allow sound after the visitor's first click, tap or key, so it starts then if held back. The top-bar button is a mute; the Listen play button controls the same song. Keep that behaviour. (The old generated hilltop soundscape was removed at Ben's request.)
- Book text on the page (tagline, excerpt — Chapters Two and Three, author bio) is locked text from the final master. Don't reword it. Never put the hidden track (the end-of-book scene) on the web.
- The header/footer link back to the Quietly Loud Studios landing page. When styling, match that site's header and footer.
- Ben's working rule: show proposed changes as numbered WAS/NOW items and wait for "lock" before changing book text.
- The "About the book" section has seven single letters in <i> tags (styled as a faint warm tint, not italic) that spell LEITNER. It is deliberate and hidden: keep them, and never remove or "fix" them.
- Listen section: The Flats (single, released Fri 18 Dec 2026, shown as "Out now"). Streaming links go in CONFIG.flats; other music in CONFIG.music.
- "Also by Ben" (This Chaotic Sea): cover, plain track listing (no "Start here"), Spotify/Apple Music/YouTube Music/Instagram buttons, the Muzic.NZ review quote and link, and a link to benruegg.quietlyloudstudios.com. Channeled is linked only from the footer's "See also" logos (Channeled and Ben Ruegg), bottom centre.
- The Flats blurb is locked: "A song from inside the story: where Theo and Cara find each other, and more than they came looking for." Never mention Nora (not announced yet) and never state God.
- `moments.html` is the "Moments" page: photos from Ben's life, linked from the About the author section. Captions stay plain and factual, never explaining how a photo ties to the book. Don't publish photos showing other people, students or magazine covers without Ben's OK. Photos live in media/moments, resized and with metadata stripped.
- About the author photo (CONFIG.authorPhoto, media/ben.jpg): Ben at the Count 2.99 pro-wrestling bar in Osaka, shown in full, uncropped, so you can see him standing there. Ben chose it.
- Under the About the author text, a row of three square photos in media/author: the crouching launch portrait in black and white, Ben and his wife on the train in Japan, and the family under the torii gates.
