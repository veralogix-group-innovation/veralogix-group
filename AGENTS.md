# veralogix-group

## Cursor Cloud specific instructions

This repository is **not a buildable application**. It contains static HTML artifacts produced by an [HTTrack](https://www.httrack.com/) offline website-mirror run of a Joomla corporate site ("Veralogix Group"). There is no package manager, build system, automated tests, or linter, and there are no backend services.

Tracked files: `index.html` (HTTrack local index page), `external.html` (HTTrack "page not retrieved" template), `hts-log.txt` (crawl log), `cookies.txt` (crawl cookie jar), `README.md`.

### Running it (development)

There is nothing to install. Serve the static files with any static HTTP server and open `index.html`:

```
python3 -m http.server 8000   # then open http://localhost:8000/index.html
```

### Caveats

- The mirrored page tree (`veralogixjoomla.cpdemo.co.za/...`) that `index.html` links to was **not committed**, so those links return 404 when served locally. This is expected, not a bug.
- There are no build/test/lint commands. Do not look for `package.json`, a Makefile, or a test runner — they do not exist.
- `cookies.txt` and `hts-log.txt` are leftover crawl artifacts and may contain sensitive-looking session cookies; they are not used by any code.
