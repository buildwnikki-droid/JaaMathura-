# District Athletics Association, Mathura — Website

A static website (HTML5 / CSS3 / vanilla JS) for the District Athletics Association, Mathura. No backend or database required — host on GitHub Pages, Netlify, Vercel, or any static host.

## Structure

```
/
├── index.html
├── about.html
├── leadership.html
├── athletes.html
├── events.html
├── results.html
├── news.html
├── gallery.html
├── contact.html
├── css/style.css
├── js/main.js
├── assets/images/
├── assets/news/
├── assets/icons/
└── DATA-TO-VERIFY.md   (internal only — do not publish)
```

## Photographs and clippings

The logo, hero photograph, event photos, and newspaper clippings supplied by the association are in place under `assets/images/` and `assets/news/`. Screenshots that originally included Facebook UI, phone status bars, or unrelated ads have been cropped down to just the photograph/article content.

One event slot on the Events page (Kids Athletics Championship) still has no matching photo and shows "Date to be announced" — add a photo and date once available, without inventing one.

If more photographs or clippings become available later, drop them into `assets/images/` or `assets/news/` and add a corresponding `<img>`/`data-lightbox` entry in the relevant page (`gallery.html`, `news.html`, `events.html`, or `index.html`).

## Content policy followed

- No invented athlete records, statistics, dates, sponsors, or officials.
- All leadership contact details are shown as supplied, flagged for verification before public launch (see `DATA-TO-VERIFY.md`).
- Missing information is labeled "Information will be updated soon" or "Date to be announced" rather than fabricated.

## Before launch

See `DATA-TO-VERIFY.md` for the checklist of items (addresses, PIN codes, photo publication permission, exact dates, official designation) that need confirmation from the association before this goes live.
