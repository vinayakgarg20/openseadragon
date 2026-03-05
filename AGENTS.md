# AGENTS.md

## Cursor Cloud specific instructions

**Project:** OpenSeadragon — a pure client-side JavaScript library for zoomable images. No backend, no database, no Docker needed.

**Key commands** (see `CONTRIBUTING.md` for full details):

| Task | Command |
|------|---------|
| Install deps | `npm install` |
| Lint | `grunt eslint` |
| Build | `grunt build` |
| Test (headless) | `grunt test` |
| Dev server + watch | `grunt dev` (serves on `localhost:8000`) |
| Test specific module | `grunt test --module="<name>"` |

**Non-obvious caveats:**

- `grunt-cli` must be installed globally (`npm install -g grunt-cli`) for bare `grunt` commands to work. Alternatively use `npx grunt`.
- The `npm install` step runs `grunt build` automatically via the `prepare` script; so a fresh install already produces `build/openseadragon/openseadragon.js`.
- Tests run via Puppeteer (headless Chromium) which is pulled in as a transitive dependency of `grunt-contrib-qunit`. No separate Chrome install is required.
- Interactive test page: `http://localhost:8000/test/test.html` (after `grunt connect watch` or `grunt dev`).
- Interactive demo page: `http://localhost:8000/test/demo/basic.html`.
- The `(node) Warning: Accessing non-existent property 'VERSION'` message on every grunt invocation is harmless and can be ignored.
