# CSS Drift Detector

![Overlapping wireframe UI layout grids showing subtle pixel alignment drift in electric coral against silver-white](assets/og-cover.jpg)

A zero-infrastructure browser audit tool that compares a live DOM component's computed CSS against expected design-token values. It catches drift without uploading source code or adding a build plugin.

**Live demo:** https://sunzzx.github.io/css-drift-detector/

## How it works

![Isometric diagram of a live browser card passing through a comparator lens into matching green tokens and offset red drift bars](assets/diagram-flow.jpg)

## Use
Open `index.html`, enter a CSS selector and JSON object of computed-style expectations, then run an audit. Five audits are free per browser profile; the UI exposes a Pro waitlist/upgrade CTA for unlimited audits, saved baselines, and CI workflows.

## Why it is useful
- Uses `getComputedStyle`, so it sees the browser's actual cascade result.
- Handles any component selector and any computed CSS property.
- Runs entirely client-side; sensitive markup and tokens stay local.
- Keyboard shortcut: `Cmd/Ctrl + Enter`.

## Development
No dependencies are required. Serve locally with `python3 -m http.server 8080` and visit `http://localhost:8080`.

## License
MIT
