# Compounding Coffee — Landing Page Prototype

An awwwards-style editorial landing page concept for [compoundingcoffee.com](https://compoundingcoffee.com), the cause-driven coffee venture affiliated with [Compounding Love](https://compoundinglove.com).

**Grown with love. Returned with interest.** — 100% of profits reinvested at origin, verified in the open.

## What's inside

A fully self-contained static site (no build step):

- `index.html` — the page. Editorial dark/cream design (Newsreader serif + Archivo + IBM Plex Mono), GSAP scroll reveals, and a Three.js hero scene: ~700 drifting photoreal green coffee beans (click one to roast it, click again to reset) plus five floating impact-location photo cards with hover tooltips.
- Interactive sections: the compounding loop diagram (scroll-driven), a drag-anywhere 36-month compounding timeline with live counters and milestone tooltips, shop cards with a working cart counter, FAQ accordion, newsletter form.
- `support.js` / `image-slot.js` — the prototype runtime (template bindings + drag-and-drop image slots).
- `.image-slots.state.json` — persisted slot imagery (committed; required for several photos).
- `uploads/`, `assets/` — photography and bean cutout textures.

All impact figures shown are illustrative launch goals, not results.

## Run locally

Any static file server works:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

GSAP, Three.js, and Google Fonts load from CDNs, so an internet connection is required.

## Provenance

Designed in Claude Design (claude.ai/design) and exported as a handoff bundle; deployed here as-is per project decision (prototype-fidelity over a production rebuild).
