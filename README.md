# Tree of Life — Stammbaum des Lebens

An interactive, zero-dependency web application exploring **4 billion years of evolution** — from LUCA and early RNA/DNA all the way to modern life and **50,180 species & 5,391 fossils** — built as a pure static HTML/JS/SVG app that runs directly in any browser (desktop, tablet, and mobile).

**Live Demo:**
- **Interactive Tree of Life:** https://sturmju.github.io/stammbaum-des-lebens/
- **Making-of & Development Log:** https://sturmju.github.io/stammbaum-des-lebens/entstehung.html

> **Language note:** The interactive app UI, species names, and the included making-of documentation are in **German** (*Stammbaum des Lebens*).

![Desktop overview of the interactive Tree of Life](stammbaum-daten/making-of/19-rand-symmetrisch-desktop.webp)

## Backstory

A few days before Christmas, our son was studying for his 6th-grade biology exam on vertebrates — and one small footnote in his class notes stuck with us: vertebrates make up only about 5% of all living species on Earth.

That sparked a simple question at home: could we visualize the entire Tree of Life — from early DNA and the first single-celled organisms all the way to vertebrates, mammals, and humans — on one interactive timeline? Maybe even print it out as a poster?

Long story short: it quickly grew way past the 6th-grade syllabus (honestly, it didn't really match his exam prep anymore 😄). Over a few evenings of iterating, it turned into an interactive Tree of Life covering 4 billion years of evolution, 50,180 species and 5,391 fossils (from GBIF, PBDB, and Wikipedia), historical biomass spindles, a "how closely related are these two species?" comparison mode, and 344 Wikimedia Commons photos — all running as a lightweight static web app with zero backend and zero tracking.

On Christmas Eve, I dropped the link into our class parent chat just in case other families might enjoy exploring it over the holidays. The response blew me away — and one parent immediately asked the question on everyone's mind right now:

> *"How do you actually go from a first idea to a result like this?"*

The honest answer: with a lot of help from AI. Rather than keeping the process behind a curtain, I asked the AI to publish our entire development conversation right next to the app ([`entstehung.html`](https://sturmju.github.io/stammbaum-des-lebens/entstehung.html)) — every prompt, layout experiment, mobile calibration test, and bugfix along the way. I built this with Gemini and the Antigravity CLI, though other frontier coding agents could pull this off just as well.

What surprised me most wasn't even the app itself — it was the conversation that followed in the parent chat:

- Another parent shared an award-winning AI learning-game project for schools.
- Others joked about how computer science class still sometimes has kids practicing exercises like *"create a file and hide it"* — when the tools right in front of us make completely different kinds of learning possible.

It really got me thinking about the future of education. We're at a point where building a tailored, interactive learning app often takes just a handful of well-aimed prompts. Imagine if a class — teachers and students together — could co-create their own custom learning apps for whatever topic they're studying that week: sometimes an interactive map, sometimes an evolutionary tree, sometimes a quiz or mini-game. Not replacing teachers or critical thinking, but turning passive worksheets into active exploration — while kids learn how to guide and question AI along the way.

I still need to think it through a bit more, but I'm seriously tempted to pitch a small pilot project to our school after the holidays. I had a blast building this — thank you, AI! What an exciting time we live in!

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

## Author, Licensing & Attribution

- **Author:** Jürgen Sturm — https://jsturm.de/
- **Source code** (`index.html`, `entstehung.html`): licensed under the **MIT License** — see [`LICENSE`](LICENSE).
- **Taxonomic dataset** (`stammbaum-daten/meta.json`, `chunks/`, `search/`): compiled from the **GBIF Backbone Taxonomy** (CC BY 4.0), **Paleobiology Database (PBDB)** (CC BY 4.0), and **German Wikipedia** (CC BY-SA 4.0) — shared under **CC BY-SA 4.0**.
- **Thumbnails** (`stammbaum-daten/thumbs/`): 344 photos from **Wikimedia Commons**, each under its own free license (Public Domain, CC0, CC BY, CC BY-SA, GFDL). Complete per-file credits are listed in [`ATTRIBUTION.md`](ATTRIBUTION.md) and inside the app's *Impressum & Quellen* dialog.
