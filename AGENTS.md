# Loop Engineering

A single-file, fully client-side web app (`index.html`) — a stock analysis tool that
loads Chart.js from a CDN and (client-side) calls Yahoo Finance endpoints. There is no
package manager, lockfile, build step, backend, or automated test/lint suite.

## Cursor Cloud specific instructions

- This repo is just static `index.html`. There are no dependencies to install and no
  build/lint/test commands. "Running" the app means serving the file over HTTP.
- Serve it with the preinstalled Python: `python3 -m http.server 8000` from the repo
  root, then open `http://localhost:8000/index.html`. (Opening the file over `file://`
  also renders, but serving over HTTP is closer to how it's used.)
- Non-obvious runtime caveat: Step 1 ("Fetch Data & Generate Prompts") calls Yahoo
  Finance (`query1.finance.yahoo.com`) directly from the browser. Those endpoints do not
  return CORS headers to arbitrary origins (and `quoteSummary` now returns HTTP 401), so
  the in-browser fetch fails even though the host is reachable server-side. Live data
  fetching from the browser is therefore not expected to work without a proxy.
- Current-state caveat: as committed, `index.html` is truncated mid-`<script>` (it ends
  inside `buildPrompt()` with an unterminated template literal and no closing
  `</script>`/`</body>`/`</html>`). This makes the inline script a fatal parse error, so
  none of the JS runs and UI buttons throw `ReferenceError`. If the interactive features
  don't work, verify the source is complete before debugging deeper. Do not "fix" this as
  part of environment setup.
