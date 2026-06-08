# Apne — Character Bots Product Thesis (STAGE)

A single-page site presenting the product thesis for STAGE's Character Bots:
**a companion, and a living world, inside the stories you love.**

It walks a clear argument:
1. **The proof** — the MVP already showed real demand
2. **Why rethink** — we shipped a chat box, not a companion or a world
3. **The product** — two pillars: the Companion + the World
4. **The moat & model** — why only STAGE can build it, and how the bond compounds
5. **How we build** — responsibly, in phases

## View locally
Just open `index.html` in a browser, or serve it:
```bash
cd site
python3 -m http.server 8000   # then open http://localhost:8000
```

## Publish on GitHub Pages
1. Create a repo and push these files (with `index.html` at the repo root, or in `/docs`).
2. Repo → **Settings → Pages**.
3. **Source:** Deploy from a branch → branch `main`, folder `/ (root)` (or `/docs`).
4. Save. The site goes live at `https://<user>.github.io/<repo>/` within a minute or two.

No build step, no dependencies — it's a single static `index.html` (fonts load from Google Fonts).

> Internal discussion document. Synthesised from 14 studies, a review of the live feature, and a joint Research × Product working session.
