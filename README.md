# AI Appointment Setter — Revenue OS

A self-contained, single-page web app exported from Claude Design.

The entire UI is bundled into [`index.html`](index.html): an inline manifest + template
that unpacks in the browser at load time. React and Babel are loaded from public CDNs at
runtime, so there is **no build step** — it deploys as a fully static site.

## Local preview

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
# or
python -m http.server 8000
```

## Deploy to Vercel

This is a static site with `index.html` at the repo root. In Vercel:

- **Framework Preset:** Other
- **Build Command:** _(leave empty)_
- **Output Directory:** `.` (root)

Vercel serves `index.html` automatically — no configuration needed.
