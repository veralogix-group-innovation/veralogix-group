# veralogix-group-website

## Cursor Cloud specific instructions

This repository is a **static HTML website** — an offline mirror produced by HTTrack
(see `hts-log.txt`). There is no package manager, build step, backend, or test suite.

- Relevant files: `index.html` (site index / landing page) and `external.html`.
- The mirrored site subdirectory (`veralogixjoomla.cpdemo.co.za/...`) referenced by the
  links in `index.html` is **not committed**, so those navigation links 404 when served
  locally. Only `index.html` and `external.html` render. This is expected, not a bug.
- Run (development): serve the directory with any static file server, e.g.
  `python3 -m http.server 8000` from the repo root, then open `http://localhost:8000/index.html`.
- There is nothing to lint, build, or test (no source/config for those toolchains).
