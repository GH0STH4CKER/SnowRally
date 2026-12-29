# Snow Rally

Snow Rally is a browser-based 3D rally game set across four snowy and alpine
tracks. Choose a car, race three laps, drift to refill nitro, and switch between
chase, hood, bumper, and driver camera views.

## Features

- Four circuits: Alpine Circuit, Mountain Pass, Frozen Canyon, and Forest Sprint.
- Four cars with distinct handling, speed, grip, drift, and nitro characteristics.
- Single-player, AI opponent, and local two-player modes.
- Keyboard and touch controls, lap timing, best-lap records, a minimap, and
  synthesized engine and surface sounds.
- Responsive garage and race HUD, including multiple camera perspectives.

## Play

Open [the GitHub Pages site](https://gh0sth4cker.github.io/SnowRally/) after
Pages has finished deploying. The game loads Three.js and fonts from CDNs, so
an internet connection is required.

## Controls

**Player 1:** W/A/S/D to accelerate, steer, and brake; Space or E for handbrake;
Left Shift for nitro; C to change camera; R to restart; Escape to pause.

**Player 2:** Arrow keys to accelerate, steer, and brake; Enter for handbrake;
Right Shift for nitro; `/` to change camera.

On touch devices, use the on-screen controls.

## Implementation

The game is a single-page HTML application. It uses Three.js 0.170.0 for the
WebGL scene, procedural track and scenery generation, vehicle models, lighting,
shadows, and post-processing. Car and snow assets can optionally be configured
in the `ASSETS` object in `index.html`; built-in geometry and textures provide
fallbacks. No build step is required.

## Created with

Made with Claude Sonnet 5.6 free tier through an iterative series of prompts
that refined the game, rather than a single prompt.
