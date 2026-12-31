# Aqua Zain - Developer Notes (docs/ = the live site)

Live: https://hamada-star.github.io/aqua-zain-website/
Source of the live site = this `docs/` folder (index.html + support.js + media/). GitHub Pages serves it from branch `main`, folder `/docs`.

## Change text / layout
- Everything is in `index.html` (one file: CSS + HTML template + JS logic at the bottom). `support.js` is the runtime that renders it - do not edit.
- Template syntax: `{{value}}` holes, `sc-for` / `sc-if` loops and conditions, state in the `Component` class at the bottom.
- Arabic text inside `.eb` eyebrow labels must stay wrapped in the inner span (letter-spacing:0), otherwise Arabic letters get split.

## Upload / replace images and videos
- Put files in `docs/media/`. To replace an image: keep the SAME file name, or search `index.html` for the old name and change the path.
- Use .webp for photos (max ~1600px wide) and .mp4 (H.264) for videos to keep it fast.
- Commit and push to `main`; the site updates in 1-2 minutes.

## Brand
Turquoise #1ABC9C, Orange #F28C28, Gray #6B7280, Beige #E8DCC4, Slate text #2E333B. Fonts: IBM Plex Sans Arabic, Outfit, Inter.

## Moving to real hosting (e.g. aquazain.mohamedsalem.net)
The site is fully static: upload the contents of `docs/` to the public_html of the domain. Nothing else is needed.

## Not done yet (needs client / programmer)
Real contact form backend, English translation review, real partner/client logos, final contact details, tender PDFs.
