# Tree of Life — Stammbaum des Lebens

An interactive, zero-dependency web application exploring **4 billion years of evolution** — from LUCA and early RNA/DNA all the way to modern life and **50,180 species & 5,391 fossils** — built as a pure static HTML/JS/SVG app that runs directly in any browser (desktop, tablet, and mobile).

> **Language note:** The interactive app UI, species names, and the included making-of documentation are in **German** (*Stammbaum des Lebens*).

![Desktop overview of the interactive Tree of Life](stammbaum-daten/making-of/19-rand-symmetrisch-desktop.webp)

## Live Demo (GitHub Pages)

Once GitHub Pages is enabled for this repository:
- **Interactive Tree of Life:** https://sturmju.github.io/stammbaum-des-lebens/
- **Making-of & Development Log:** https://sturmju.github.io/stammbaum-des-lebens/entstehung.html

## Highlights

- **4 billion years on one canvas:** Vertical phylogenetic tree starting from cosmic origins & LUCA at the bottom up to the present day — including endosymbiosis events, mass extinctions, and evolutionary milestones.
- **50,180 species & 5,391 fossils searchable offline:** Instant client-side search across partitioned JSON indexes (`stammbaum-daten/search/`) and on-demand taxonomic chunks (`stammbaum-daten/chunks/`), backed by GBIF, PBDB, and German Wikipedia.
- **Switchable time scales:** Toggle between logarithmic, detail-logarithmic, and linear timelines — plus optional historical **biomass spindles** (based on Bar-On et al., 2018).
- **Relationship comparison ("Verwandtschafts-Vergleich"):** Pick any two organisms or groups to highlight their last common ancestor (LCA) and divergence time.
- **344 curated Wikimedia Commons photos:** Fast local thumbnails with full-resolution lightbox view on click and complete CC/Public Domain attribution built directly into the app.
- **Poster export:** Export views as print-ready layouts, SVG, or PNG.
- **Privacy-first & zero backend:** No cookies, no tracking, no analytics, strict Content-Security-Policy (`connect-src 'self'`). Works completely offline except when actively opening full-resolution Wikimedia images or external Wikipedia links.
- **Responsive touch & desktop UI:** Smooth pan/zoom with fisheye/cable-bundle edge routing calibrated for iPhone, iPad, and desktop screens.

<p align="center">
  <img src="stammbaum-daten/making-of/22-ipad-hochkant.webp" alt="iPad portrait view" width="46%">
  <img src="stammbaum-daten/making-of/20-iphone-hochkant.webp" alt="iPhone portrait view" width="24%">
</p>

## Running Locally

Because the app loads taxonomic JSON chunks via `fetch()`, serve the folder with any static HTTP server (opening `index.html` directly via `file://` is blocked by browser CORS policies):

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/ in your browser.

## Repository Structure

```text
.
├── index.html                  # Main interactive application (HTML + CSS + JS)
├── entstehung.html             # Making-of log with timestamps & development screenshots
├── stammbaum-daten/
│   ├── meta.json               # Summary metadata (50,180 species, 5,391 fossils, 86 chunks)
│   ├── chunks/                 # 86 lazy-loaded taxonomic JSON chunks
│   ├── search/                 # 27 alphabetical client-side search index files
│   ├── thumbs/                 # 344 local preview thumbnails (Wikimedia Commons)
│   ├── thumbs.json             # Thumbnail mapping
│   ├── thumbs_meta.json        # Per-image author, license & Wikimedia Commons URL
│   └── making-of/              # 23 WebP screenshots from development & testing
├── ATTRIBUTION.md              # Full scientific references & all 344 image credits
├── LICENSE                     # MIT License (code) + data/image license notes
└── .nojekyll                   # Serve directly on GitHub Pages without Jekyll
```

## Making-of

[`entstehung.html`](entstehung.html) documents the entire iterative creation process — from the initial prompt through layout algorithms, biomass spindles, 50k-species data integration, fisheye/edge-bundling experiments, and mobile/iPad calibration tests.

## Licensing & Attribution

- **Source code** (`index.html`, `entstehung.html`): licensed under the **MIT License** — see [`LICENSE`](LICENSE).
- **Taxonomic dataset** (`stammbaum-daten/meta.json`, `chunks/`, `search/`): compiled from the **GBIF Backbone Taxonomy** (CC BY 4.0), **Paleobiology Database (PBDB)** (CC BY 4.0), and **German Wikipedia** (CC BY-SA 4.0) — shared under **CC BY-SA 4.0**.
- **Thumbnails** (`stammbaum-daten/thumbs/`): 344 photos from **Wikimedia Commons**, each under its own free license (Public Domain, CC0, CC BY, CC BY-SA, GFDL). Complete per-file credits are listed in [`ATTRIBUTION.md`](ATTRIBUTION.md) and inside the app's *Impressum & Quellen* dialog.
