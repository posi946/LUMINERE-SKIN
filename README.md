# Lumière Skin

A botanical skincare concept, built as a single page. Six formulas, a four-step ritual, and one quiet idea: skin that truly glows.

**Live site:** [posi946.github.io/LUMINERE-SKIN](https://posi946.github.io/LUMINERE-SKIN/)

| Light | Dark |
| --- | --- |
| ![Lumière home page in light mode](docs/preview-light.jpg) | ![Lumière home page in dark mode](docs/preview-dark.jpg) |

![The six-product collection](docs/collection.jpg)

## The page

- **Hero** with overlapping arches, a botanical still life, and the 100% botanical badge.
- **Marquee** of credentials, from dermatologist tested to sustainably sourced.
- **Ritual** in four steps: cleanse, tone, treat, seal.
- **Collection** of six products with reveal-on-scroll cards, prices, and stock states.
- **Philosophy** band with the ingredient index and two arch crops.
- **Testimonials**, **newsletter**, and a full footer.

The page is browse-only by design. There is no cart, checkout, or backend.

## Design

| Token | Light | Dark |
| --- | --- | --- |
| Cream | `#FDF8F5` | `#14100E` |
| Ink | `#2C2420` | `#F2E9E2` |
| Coral | `#C97B63` | `#E09880` |
| Blush | `#F7E8E2` | `#241C18` |
| Sage | `#9CAA96` | `#A9B7A2` |

Type is **Ovo** for display and **Jost** for text, both served by Google Fonts. The arch repeats through the hero, product cards, feature crops, and the favicon.

The navigation toggle switches themes instantly. A first visit follows the system preference; the choice is then remembered in `localStorage` under `lumiere-theme`. Layout is a 3-column grid on desktop, 2-column below 900px, and single-column on small screens.

## Run locally

No build step and no dependencies. Open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit [localhost:8000](http://localhost:8000).

If your network blocks `github.io`, [this archived snapshot](https://web.archive.org/web/20261202010255/https://posi946.github.io/LUMINERE-SKIN/) shows the same build.

## Structure

```text
LUMINERE-SKIN/
  index.html          markup, styles, and interaction in one file
  assets/
    favicon.svg       arch mark
    og-cover.jpg      1200x630 social card
    img/              ten local image crops
  docs/               README previews
```

## Notes

- Product photography is re-cropped from the site's own Unsplash plates. Three source images carried other brands' labels; those frames were replaced with clean crops from the same shoot.
- Images are local, compressed, and served from `assets/img`, so the page has no external image requests.
- The newsletter form is a visual element only.
