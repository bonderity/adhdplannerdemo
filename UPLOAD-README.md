# Demo deploy — what to upload

Everything in **this folder** goes to the demo's GitHub repo → Vercel. Nothing else.

```
index.html                 ← the demo (5-min lock + sample data). MUST be named index.html
manifest.webmanifest
icon-180.png
icon-192.png
icon-512.png
icon-maskable-512.png
```

(You don't need to upload this README — it's just notes for you.)

## The one rule that matters

**Create a NEW, SEPARATE Vercel project for the demo.** Do not put it in the repo or
project that serves the paid app.

Why: browsers scope saved data to the *domain*. If the demo shared a domain with the
real app, a paying customer who clicked the demo link would see **their own real planner
data** inside the preview — and then hit the lock screen on that domain. A separate
domain keeps the two completely isolated.

## Steps

1. On GitHub: **New repository** (e.g. `adhd-planner-demo`), Public or Private both work.
2. Upload the 6 files above — drag them straight into the upload area (they all sit at
   the root, no folders to preserve).
3. On Vercel: **Add New → Project → Import** that repo.
   - Framework Preset: **Other**
   - Build Command: *(leave empty)*
   - Output Directory: *(leave empty)*
   - Deploy.
4. You get a URL like `adhd-planner-demo.vercel.app` — that's the link for the Etsy listing.
   The demo loads at the root, so the plain URL is all you share.

## Updating it later

The demo is built from the paid app, so after you ship a new version:

1. In `demo-build/`, point `BASE` in `build_demo.js` at the new `ADHD_Dashboard_vNN.html`
2. `node build_demo.js`
3. Copy the resulting `demo.html` over `demo-deploy/index.html`
4. Re-upload `index.html` to the demo repo (the icons never change)

## Why there's no sw.js here

The paid app ships a service worker for offline use. The demo deliberately does **not**:

- it would cache the demo, so visitors could get a stale copy after you update it
- it would make a 5-minute locked preview installable and offline-capable, which is
  confusing for a trial

`index.html` still tries to register one; it fails silently and is caught. Harmless.
