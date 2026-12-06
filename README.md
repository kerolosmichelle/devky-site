# DEVKY — studio site

Single-page site for DEVKY, a small software studio in Giza, Egypt.

- Live: https://kerolosmichelle.github.io/devky-site/
- Repo: https://github.com/kerolosmichelle/devky-site

## Files

```
index.html          the page (markup, inline SVG artwork)
assets/styles.css   layout, type, colour, motion
assets/main.js      header state, scroll reveals, local clock, copy button
assets/fonts/       optional self-hosted woff2 files (SIL OFL)
```

The published page loads Bricolage Grotesque, Instrument Sans and JetBrains Mono
from Google Fonts. The woff2 files in `assets/fonts/` are the same three families
if the site ever needs to be fully self-hosted: swap the Google Fonts `<link>` for
`@font-face` rules pointing at them.

## Run it

```
cd devky
python3 -m http.server 8000
# open http://localhost:8000
```

## Content

- Contact address: kerolosmichelle171@gmail.com, the account Kerolos confirmed as his main one.
- Work section shows PharmaCore only, at his request. It links to the repository.
- Team: Kerolos Michelle (front-end developer, Giza) and Youssef Hassan (GitHub link only).
  No role was invented for Youssef; the block is easy to extend when he sends more.
- No clients, testimonials, prices or awards are claimed anywhere.

## What was checked

- Chrome 157 at 1440x900, 390x844 and 360x780 against the live URL: no console
  errors, no horizontal overflow, fonts loading.
- axe-core (WCAG 2.1 A/AA + best practice): 0 violations at desktop and mobile.
- Keyboard focus styles, skip link, `prefers-reduced-motion` fallback, and a
  `<noscript>` fallback for the scroll reveals.
