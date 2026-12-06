# KlipScen website (redesign prototype)

Static preview of the new KlipScen site: plain HTML, CSS and a little vanilla JS, no build step.

| Page | File |
|---|---|
| Home | `index.html` |
| Services | `services.html` |
| Portfolio | `portfolio.html` |
| Process | `process.html` |
| Contact | `contact.html` |

- `assets/site.js`: Work page filters and the contact form confirmation (the form does not send anything yet).
- Brand: black `#0A0A0A`, deep gold `#A67C2E`, ivory `#F6F3EC`, background near black `#090909`, gold and white throughout (no other accent colours); typeface Proxima Nova (Figtree loads as the free fallback until an Adobe Fonts kit is added).
- Preview locally: `python3 -m http.server 8000` in this folder, then open http://localhost:8000.

Open items: real showreel and project thumbnails, WhatsApp, Instagram and privacy links, and the bracketed placeholders (turnaround, revision rounds).

## Adding portfolio videos and social links

- In `portfolio.html`, each video slot is a `<div class="kc-yt" data-youtube="">`. Put a YouTube link or video ID between the quotes, for example `data-youtube="https://youtu.be/VIDEO_ID"`, and the slot becomes a player. Replace `[Video title]` with the title.
- YouTube, TikTok and Instagram link to @Klipscen. The WhatsApp buttons still use `href="#"` as a placeholder.

## Languages

- English pages live in the root, German pages in `de/` (`de/index.html`, `de/services.html`, ...).
- Every page has an EN | DE switch in the nav that opens the same page in the other language, plus `hreflang` alternates.
- German copy uses the informal "du". Software menus and code in the illustrated app scenes stay in English.
