# nopressurelab.com

Minimal static landing page for **No Pressure Lab**.

## Preview

Open `index.html` directly in a browser, or serve the folder with any static server:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Deploy

The whole site is one `index.html` file. Drop it on any static host.

For GitHub Pages:

1. Push the contents of this folder to a repository.
2. Settings → Pages → Source: **Deploy from a branch** → `main` / `/ (root)`.
3. Set the custom domain to `nopressurelab.com` (the `CNAME` file pins it).
4. Point DNS at GitHub Pages:
   - `nopressurelab.com` → the four GitHub Pages `A` records.
   - `www.nopressurelab.com` → `CNAME` to `<username>.github.io`.

## Editing

Each project is an `<article class="project">` block in `index.html`. Update the
title, description, tags and links there. The list order is the display order.

Project links currently point at:

- **peakit** — peakit.io, App Store, `nopressurelab/peakit`
- **SurfIt** — surfit.app, `nopressurelabs/surfit`
- **Aragón Datacenter Map** — `nopressurelab/dc-map`
- **Climate-Silent Coverage** — `nopressurelab/summer-2026`

Swap any URL if a project moves.
