# The Farmstand 3D — Virtual Cannabis Marketplace

[![Website](https://img.shields.io/website?url=https%3A%2F%2Fmarijuanaunion.com%2Fmarketplace%2F&label=marketplace)](https://marijuanaunion.com/marketplace/)
[![A-Frame](https://img.shields.io/badge/Built%20with-A--Frame%20WebXR-ef2d5e?logo=webxr)](https://aframe.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **The Farmstand 3D** is a walkable 3D cannabis trade show that runs in any browser: one `index.html` with 12 real vendor booths, each linking to that vendor's shop or Instagram.

**[Walk it live →](https://marijuanaunion.com/marketplace/)**

![The Farmstand](screenshot.jpg)

This repo *is* the marketplace. `index.html` here is the exact file serving at the link above, currently **build v27** (see [`version.txt`](version.txt) and `MK_BUILD` in [`index.html`](index.html#L446)).

## What I built

Everything in [`index.html`](index.html) was built by Matt Macosko ([Nice Dreamz](https://github.com/nicedreamzapp)). A-Frame and Three.js are upstream and load from a CDN (see [CREDITS.md](CREDITS.md)).

- **Scene builders**: ground, open-air tent, entrance and decorations built in code by [`buildGround()`](index.html#L578), [`buildTent()`](index.html#L635), [`buildEntrance()`](index.html#L2924) and [`buildDecorations()`](index.html#L3256)
- **Vendor booths**: the [`vendors` array](index.html#L454) plus [`buildBooth()`](index.html#L724), which picks a canopy style per product type and hangs each vendor's `board_*.jpg` logo
- **Golden Jar hunt**: [`buildGoldenHunt()`](index.html#L4447), with a Web Audio chime and a [confetti burst](index.html#L4415)
- **Getting around**: [booth directory with fly-to](index.html#L4138), [guided tour](index.html#L4183), [click-the-ground walk](index.html#L4585)
- **Mobile joystick**: Pointer Events with `setPointerCapture`, a touch fallback that survives `pointercancel`, and [time-based movement](index.html#L4903)
- **Screen fitting**: [`fitScene()`](index.html#L5142) on resize, orientation change and load
- **Stale-tab self-update**: [`version.txt` check](index.html#L4253) that reloads at most once per server build

## About the Project

A complete outdoor convention — vendor booths, a scavenger hunt, a guided tour, a blimp — running entirely in the browser. No app, no headset, no build step, no framework churn. One HTML file, [A-Frame](https://aframe.io), and vanilla JavaScript.

### What's inside

- 🏕️ **An open-air festival grounds** — procedurally built booths, pennant bunting, flag poles, trees, rolling hills, drifting balloons, and a blimp towing a banner
- 🏪 **12 real vendor booths** — click any booth for vendor info and a link to their actual shop or Instagram
- 🖼️ **Real vendor branding** — each booth carries that vendor's logo board and wall art, with per-vendor roof styles (pitched, ridged, flat, canopy, burlap awning) so no two stalls look alike
- 🏺 **Golden Jar scavenger hunt** — five jars hidden around the grounds; find them all to unlock a discount code (confetti and chiptune chime included)
- 🚶 **Walks everywhere** — WASD + mouse on desktop, a virtual joystick on phones, click-the-ground teleport, a guided tour mode, and a booth directory with fly-to
- 📐 **Fits any screen** — the whole scene rescales on resize, orientation change, and load, so phones and ultrawides both get the full grounds
- 🥽 **WebXR ready** — A-Frame's VR button is left on, so headset browsers (Quest, etc.) can enter VR; flat-screen browsers are the main target
- 🔄 **Self-updating** — a dormant tab checks `version.txt` on wake and reloads itself once if the server shipped a newer build

## The two bugs that made mobile walking "impossible" for a month

This project shipped with a walking joystick that *never worked on iPhones* — until two real bugs were found, and both are the kind that waste weeks:

**1. The player had no camera.**
```html
<!-- broken: A-Frame silently injects a separate default camera -->
<a-entity id="player" wasd-controls look-controls></a-entity>

<!-- fixed: the player IS the camera -->
<a-entity id="player" camera wasd-controls look-controls></a-entity>
```
Without `camera` on the rig, A-Frame auto-creates an invisible default camera elsewhere. Desktop WASD "worked" (it moved the auto-camera), the joystick "worked" (it moved the player — which nothing was looking through). Every test passed except the only one that matters: the user's eyes.

**2. iOS steals touch gestures.**
A joystick built on `touchstart/touchmove` dies on iOS WebKit when the browser decides your drag is a scroll: it fires `pointercancel` and takes over. The fix is three layers:
- `touch-action: none` on **every** element of the joystick (not just the container — the icon your finger lands on counts)
- Pointer Events with `setPointerCapture` as the primary path
- A touch-event fallback that survives `pointercancel`

Bonus lesson: movement must be **time-based** (`units/second × dt`), never per-frame — at phone frame rates, per-frame movement is imperceptible and looks exactly like "broken."

## Run it

You need any static file server and an internet connection (A-Frame 1.3.0 and a Three.js add-on load from jsDelivr). It's one HTML file plus the vendor art it hangs on the booths (`board_*.jpg`, `blimp_banner.jpg`) and a one-line `version.txt` the self-update check reads. Serve the folder any way you like:

```bash
git clone https://github.com/nicedreamzapp/the-farmstand-3d.git
cd the-farmstand-3d
python3 -m http.server 8000
# open http://localhost:8000
```

For VR, serve over HTTPS — WebXR requires it. Drop the images and it still runs; the booths just lose their logo boards.

**What doesn't work locally:** on phones, `index.html` POSTs temporary diagnostics to `debug_log.php` on the live server. That endpoint is not in this repo, so those requests fail quietly when you run it yourself. Nothing else depends on it.

Customize the `vendors` array near the top of the script for your own booths, links, and colors. Everything — ground, tent poles, booths, people, decorations — is built by small functions (`build*()`, plus `createPerson()` for the crowd) you can edit live.

## Tech Stack

- [A-Frame](https://aframe.io/) 1.3.0 (WebXR framework, upstream)
- Three.js (3D rendering, bundled inside A-Frame, plus `CSS3DRenderer` from three@0.137.5, upstream)
- Vanilla JavaScript — no build step, no bundler
- Served as static files from MarijuanaUnion.com

## Related Properties

This project is part of the **Divine Tribe / NiceDreamz** web ecosystem:

| Property | URL | Description |
|----------|-----|-------------|
| **iNeedHemp.com** | [ineedhemp.com](https://ineedhemp.com) | Official Divine Tribe store — premium vaporizers, atomizers, and accessories |
| **NiceDreamzWholesale.com** | [nicedreamzwholesale.com](https://nicedreamzwholesale.com) | Wholesale distribution of Divine Tribe products and hemp goods |
| **TribeSeedBank.com** | [tribeseedbank.com](https://tribeseedbank.com) | Premium cannabis seed bank curated by the Divine Tribe community |
| **MarijuanaUnion.com** | [marijuanaunion.com](https://marijuanaunion.com) | Cannabis community hub — news, culture, and advocacy |
| **Disclosure Day** | [disclosureday.nicedreamzwholesale.com](https://disclosureday.nicedreamzwholesale.com) | Fan site for Spielberg's UFO film |
| **The Farmstand 3D** | [marijuanaunion.com/marketplace/](https://marijuanaunion.com/marketplace/) | Immersive 3D virtual cannabis marketplace built with A-Frame WebXR |

## Built with

[A-Frame](https://aframe.io) · vanilla JS

Made by [Nice Dreamz](https://www.youtube.com/@nicedreamzapps) in Humboldt County, California 🌲

## License

MIT — take it, reskin it, throw your own festival. See [LICENSE](LICENSE).

---

*Built with care by the [MarijuanaUnion](https://marijuanaunion.com) team, powered by [Divine Tribe](https://ineedhemp.com).*

<!-- ND-MORE:START -->

---

### More from Nice Dreamz LLC

This project is one of many open source tools, apps and hardware builds from Nice Dreamz LLC.

**[See every project and app →](https://nicedreamzwholesale.com/software/)** · [This project's page](https://nicedreamzwholesale.com/software/the-farmstand-3d/) · [Local AI models](https://nicedreamzwholesale.com/software/local-ai-models/) · [Work with me](https://nicedreamzwholesale.com/software/work-with-me/) · [claude-code-local](https://github.com/nicedreamzapp/claude-code-local)

<!-- ND-MORE:END -->
