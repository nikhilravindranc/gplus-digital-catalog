# Gplus Digital Catalog

Static product catalog for Gplus Fitness Equipments.

- Deploy: Vercel uses `vercel.json` (serves the `site/` folder). On GitHub Pages or other hosts, the root `index.html` redirects to `site/`.
- `site/index.html` – the catalog website (open directly in a browser, or host the `site/` folder on any static host).
  - Category tabs, search, product detail pages with share buttons, and a quote list that sends a request to Gplus on WhatsApp.
- `GPlus-Product-Catalog.pdf` – the same catalog as a PDF.

## Notes
- Heading font: the site expects `site/assets/zuume-bold.otf` (Zuume Rough Bold). That file is not committed because only a demo licence is held; without it the site falls back to Big Shoulders Display.
- The quote list is stored in the visitor's browser and sent via WhatsApp (+91 90613 85111). A back-end can be added later.
