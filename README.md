# dogenado.dev

Static site for [dogenado.dev](https://dogenado.dev), served with GitHub Pages.

## Layout

- `index.html` — the links page at `/`
- `logo-transparent.png` — logo cutout used by the links page and the README generator
- `favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png`, `apple-touch-icon.png`, `android-chrome-192x192.png`, `android-chrome-512x512.png`, `site.webmanifest` — site icons and manifest at the root, so both `/` and `/readme-gen/` can reference them with absolute paths
- `readme-gen/` — the README Generator at `/readme-gen/`, including its `ascii/` art and `art-index.json`
- `CNAME` — custom domain for GitHub Pages
- `.nojekyll` — serve all files as static assets without Jekyll processing

## Updating the README generator

`readme-gen/` is a copy of the [readme-gen](https://github.com/dogenado/readme-gen) project. After changing that repo, copy these into `readme-gen/`:

- `index.html`
- `logo-transparent.png`
- `ascii/` (including `art-index.json`)
