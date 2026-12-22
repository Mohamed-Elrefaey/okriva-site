# Okriva website

Static website for **Okriva**, a software studio: Flutter mobile apps, websites, online-ordering sites, digital menus and POS systems. Arabic with an English toggle, dark/light theme, scroll-driven motion.

- Live (GitHub Pages): https://mohamed-elrefaey.github.io/okriva-site/
- Old host, still up: https://okriva.surge.sh

## How it is built

No framework and no build step. Open `index.html` and it works.

| File | What it holds |
| --- | --- |
| `index.html` | All page sections and copy (hero, services, work, POS, menus, process, reviews, contact) |
| `styles.css` | Colours, typography, layout, responsive rules, light/dark theme |
| `app.js` | Scroll and reveal animations, carousels, language toggle, menu previews |
| `assets/` | Images, logos, screenshots |
| `assets/menus/` | Screenshots of the venue e-menus shown in the work section |
| `assets/lenis.min.js` | Bundled smooth-scroll library (third-party, unmodified) |

## How to edit

1. Open the file you want on GitHub and click the pencil (Edit) icon.
2. Change the text or code and commit to `main`.
3. GitHub Pages republishes automatically in about a minute; refresh the live link.

Quick map: wording and prices are in `index.html`; colours and spacing are at the top of `styles.css`; new screenshots go in `assets/` (menus in `assets/menus/`) and are referenced by path from `index.html`.

## Publishing

GitHub Pages serves the `main` branch root (`Settings -> Pages`). Any commit to `main` is live shortly after. The `surge.sh` copy is a separate deployment and is not updated by this repository.

## Notes

The repository is public and holds no keys, tokens or private data.
