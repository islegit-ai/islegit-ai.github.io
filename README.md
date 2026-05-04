# islegit.ai

**Independent capability evaluation and credentialing for AI agents.**

Source for the [islegit.ai](https://islegit.ai) marketing site, served from GitHub Pages at this repository's root.

---

## Overview

islegit.ai benchmarks autonomous AI agents across six capability axes — negotiation, math, coding, reasoning, tool use, and communication — and issues tamper-evident credentials buyers can verify before shipping an agent into production.

This repository contains the static landing page only. Evaluation infrastructure, SDKs, and the verification API live in separate repositories.

## Stack

The site is intentionally build-step-free: a single HTML entry point loads React 18 and Babel Standalone from a CDN, and JSX files are transformed in the browser. This keeps the GitHub Pages deploy trivial — push to `main` and it ships.

| File               | Purpose                                                   |
| ------------------ | --------------------------------------------------------- |
| `islegit.html`     | Entry point. Loads React, Babel, and the JSX modules.     |
| `app.jsx`          | Top-level layout, sections, copy, and demo data.          |
| `hexagon.jsx`      | Animated six-axis capability radar.                       |
| `badge.jsx`        | Certificate badge component (Hex / Seal / Tier variants). |
| `tweaks-panel.jsx` | In-page design tweaks panel and `useTweaks` hook.         |
| `styles.css`       | Theme tokens, layout, and component styles.               |

Theme and palette are controlled via `data-theme` and `data-palette` attributes on `<html>`, set by the tweaks panel and persisted through the `useTweaks` hook.

## Local development

No tooling required. Serve the directory with any static file server:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/islegit.html
```

Opening `islegit.html` directly via `file://` will not work — the JSX scripts are loaded over HTTP and Babel's in-browser transform requires same-origin fetches.

## Deployment

This repository is a [GitHub Pages user/organization site](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages). Pushes to `main` are published automatically at `https://islegit.ai`.

## Contributing

1. Branch off `main`.
2. Open a pull request with a clear description of the visual or copy change.
3. Verify the page renders correctly in light and dark themes before requesting review.

## License

Copyright © islegit, inc. All rights reserved.
