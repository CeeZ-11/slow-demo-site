# Slow demo site

A one-page site for a made-up company (Slowpoke Property Co.) that is **slow on purpose**, so the PMW Speed Engine has a public, client-free site to audit in demos. Plain HTML, CSS and JS in `public/`; Node 22+ only for the scripts.

Live: https://ceez-11.github.io/slow-demo-site/ (GitHub Pages, published by `.github/workflows/pages.yml` on every push to `main`).

## Commands

```bash
npm run dev      # serve public/ at http://127.0.0.1:5050
npm run check    # tests that every planted issue is still in place
npm run assets   # regenerate the heavy images and CSS (same output every time)
```

A change is done only when `npm run check` passes.

## The one rule

**Never fix a planted issue** (the answer key in `README.md`: fonts, unused CSS, old jQuery, blocking scripts, the 3.7 MB lazy hero, images without sizes, the eager iframe, the late banner, slow tap handlers, low contrast). They are the point of the site. Adding or changing one means updating the README answer key and `test/planted-issues.test.mjs` in the same change.

## Gotchas

- The repo is **public** and the page is live: no client names, real addresses, keys or personal data, ever. The company and listings are fictional.
- The page must stay `noindex, nofollow`; a test checks it.
- Paths are relative (`css/site.css`, not `/css/site.css`) because Pages serves the site under `/slow-demo-site/`.
- Pushing to `main` publishes; work on a branch and open a PR. Account: CeeZ-11; commit with its noreply email.
- Slow server response (TTFB) is not planted: static hosting answers fast, so don't read TTFB findings as part of the demo.
