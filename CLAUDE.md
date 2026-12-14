# For Claude Code working on this repo

- Static site, no build. Everything editable lives in `const CONFIG` in `index.html`.
- Visual language: plain black background (#000) to match Ben's other sites, dawn ember (#f0a35a), cream (#f3ead8); Cormorant Garamond for display, EB Garamond for body. Matches the printed book.
- Optional hilltop photos (Sladdin) go in `CONFIG.photos`; they show dimmed behind the page. Never use the book cover as the background.
- The hilltop soundscape (wind, a soft open D drone, birds, a plane now and then) is made in the browser with Web Audio. It starts by itself, fades in over about 15 seconds, and the button is a mute. Browsers only allow sound after the visitor's first click or tap, so it starts then if it was held back. Keep that behaviour.
- Book text on the page (tagline, excerpt — Chapters Two and Three, author bio) is locked text from the final master. Don't reword it. Never put the hidden track (the end-of-book scene) on the web.
- The header/footer link back to the Quietly Loud Studios landing page. When styling, match that site's header and footer.
- Ben's working rule: show proposed changes as numbered WAS/NOW items and wait for "lock" before changing book text.
- The "About the book" section has seven single letters in <i> tags (styled as a faint warm tint, not italic) that spell LEITNER. It is deliberate and hidden: keep them, and never remove or "fix" them.
- Listen section: The Flats (single, out Fri 18 Dec 2026) plays from media/the-flats.mp3 and fades the hilltop sound down while it plays. Streaming links go in CONFIG.flats; other music in CONFIG.music.
