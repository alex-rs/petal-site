# Petal website

The project page for Petal, a fast, native, keyboard-first desktop client for Trilium Notes.

It is a single static page: `index.html` and `styles.css`, with fonts, icons and screenshots
in the repository. There is no build step, no JavaScript and no request to any other host;
a strict Content-Security-Policy in the page enforces that.

## Preview locally

```sh
python3 -m http.server 8000
```

Then open http://127.0.0.1:8000/. Use a local server rather than opening the file directly,
so the fonts and the CSP behave as they will on GitHub Pages.

## Publish

GitHub Pages, deployed from a branch: Settings → Pages → Source "Deploy from a branch",
branch `main`, folder `/ (root)`. `.nojekyll` tells Pages to serve the files as they are.
All URLs in the page are relative, so it works at `https://<user>.github.io/petal-site/`.

## Rules for changes

- Screenshots only from Petal's built-in synthetic demo notes; strip metadata
  (`magick in.png -strip -quality 82 out.webp`).
- Nothing loaded from another host: vendor it and list it in `VENDOR.md`.
- No inline `style` or `<script>`: the CSP blocks them.
- Only claim what the app does today; plans go under "Coming next".
