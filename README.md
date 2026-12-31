# dogenado.dev

Static site for [dogenado.dev](https://dogenado.dev), deployed automatically from this repository by Porkbun hosting whenever `main` is pushed.

## Layout

- `index.html` — the links page at `/`
- `readme-gen/` — the README Generator at `/readme-gen/`, including its `ascii/` art and `art-index.json`
- `assets/` — shared static files referenced by both pages:
  - `logo-transparent.png` — logo cutout used by the links page and the README generator
  - `favicon-16x16.png`, `favicon-32x32.png`, `apple-touch-icon.png`, `android-chrome-192x192.png`, `android-chrome-512x512.png` — site icons
  - `manifest.json` — web app manifest (`scope: "/"`, icons relative to `assets/`); uses a `.json` extension so hosts serve it as `application/json`
- `favicon.ico` — kept at the root as a fallback for clients that request `/favicon.ico` implicitly

Both HTML pages link their icons and manifest explicitly, so only `favicon.ico` relies on the root convention.

## Updating the README generator

`readme-gen/` is a copy of the [readme-gen](https://github.com/dogenado/readme-gen) project. After changing that repo, copy `index.html` and `ascii/` (including `art-index.json`) into `readme-gen/`, and adjust the asset paths in `readme-gen/index.html` so it uses the shared files in `assets/` instead of its own copies:

- `/apple-touch-icon.png` → `../assets/apple-touch-icon.png`
- `/favicon-32x32.png` → `../assets/favicon-32x32.png`
- `/favicon-16x16.png` → `../assets/favicon-16x16.png`
- `/site.webmanifest` → `../assets/manifest.json`
- `url('logo-transparent.png')` → `url('../assets/logo-transparent.png')`

The readme-gen repo itself keeps `logo-transparent.png` next to its `index.html` so it still works when served standalone.
