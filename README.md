# NeuralKinetics — cybernetics made organic

**Live demo:** https://zenithzenithzenith.github.io/neuralkinetics-offline/

A concept landing page for a fictional cybernetics company. Full-bleed hero
footage, oversized display type set in Outfit, and a short editorial sequence
covering the company's three pillars — advanced bionics, cognitive AI, adaptive
systems.

React, Tailwind and the icons are compiled into a single `index.html`, so the
page has no build step and makes no network requests: the stylesheet, the
runtime, the fonts and the footage are all local.

## Run

Double-click `index.html`, or serve the folder with any static server.

## Structure

| Path | Contents |
| --- | --- |
| `index.html` | markup, inlined CSS (Tailwind 4 output) and React runtime, page logic |
| `fonts/` | Inter and Outfit + OFL license texts |
| `media/` | hero video and its poster frame |
| `favicon.svg` | inline squircle mark |

## Tech

React 19.3.1 · Tailwind CSS 4.3.5 · Lucide icons.

## License

Code is MIT — see [LICENSE](LICENSE).

Bundled libraries, fonts and footage keep their own terms, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). The hero footage is not
MIT-licensed; swap in your own clip if you reuse the page.
