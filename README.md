# ❄️ Snow Rally 🏁

**Pick your car. Find the racing line. Own the mountain.**

Snow Rally is a browser-based 3D racer with snowy circuits, drift-friendly
handling, and a nitro boost. Race solo, challenge the AI, or go head-to-head in
local split-screen.

> 🎮 **Play:** [Open Snow Rally](https://gh0sth4cker.github.io/SnowRally/)
> *(The game is served with GitHub Pages; Pages must be enabled for this link to work.)*

## 🏔️ Four tracks, four rides

- 🏎️ Choose from **four cars**, each with its own speed, grip, drift, and nitro stats.
- 🗺️ Race **Alpine Circuit**, **Mountain Pass**, **Frozen Canyon**, or **Forest Sprint**.
- 🧊 Slide over icy patches, catch air off jumps, and build nitro with clean drifts.
- 🥇 Chase your best lap—or race an AI rival or a second local player.

## 🎮 Take the wheel

| Action | Player 1 | Player 2 |
| --- | --- | --- |
| Accelerate / steer / brake | W / A,D / S | ↑ / ←,→ / ↓ |
| Handbrake | Space or E | Enter |
| Nitro | Left Shift | Right Shift |
| Change camera | C | `/` |
| Restart / pause | R / Escape | — |

📱 On phones and tablets, use the on-screen driving controls. The garage supports
touch gestures for rotating and zooming the car preview.

## ✨ In the garage

Switch between chase, hood, bumper, and cockpit views; pick a track and car;
adjust sound; and choose solo, AI, or two-player mode. The race HUD includes a
minimap, lap timer, best-lap record, speed, gear, and nitro meter.

## 🧰 Under the hood

The game is a single-page HTML app using **Three.js 0.170.0** for its 3D scene,
procedural tracks and scenery, lighting, shadows, and post-processing. It uses
Web Audio for synthesized engine and surface sounds. Optional models and snow
textures can be set in the `ASSETS` object; built-in geometry and textures are
the fallback. No build step is needed. An internet connection is required to
load Three.js and the font from their CDNs.

## 🤖 Made with

Made with **Claude Sonnet 5.6 free tier** through a series of iterative prompts
that refined the game—not a single prompt.
