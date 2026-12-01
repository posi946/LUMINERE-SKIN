# LUMINERE-SKIN

A single-page landing page for a botanical skincare concept. Everything — markup, styles and interaction — lives in `index.html`, so there is no build step to fight with.

## Preview

Open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Theme

The navigation includes a light/dark toggle. On a first visit it follows the system preference, and it remembers the visitor's choice in `localStorage`.

## Layout

```text
LUMINERE-SKIN/
  index.html   the whole page
  README.md
```

Keeping it as one file is intentional for this one. It is easy to hand off, easy to paste into a static host, and easy to read from top to bottom.
