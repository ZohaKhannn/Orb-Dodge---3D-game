# Orb Dodge — 3D Game

A fast-paced 3D dodging game built with vanilla JavaScript and [Three.js](https://threejs.org/). Dodge incoming blocks, grab power-ups, and chase your best score — all running in a single HTML file, no installs required.

**Play it live:** https://zohakhannn.github.io/Orb-Dodge---3D-game/

## How to play

- **Arrow keys** or **A / D** — move left and right
- Dodge the red blocks flying toward you
- Grab the glowing orbs for power-ups
- Survive as long as you can and beat your best score

## Power-ups

| Power-up | Effect |
|---|---|
| Shield (blue) | Absorbs your next hit instead of ending the game |
| Slow-mo (purple) | Halves obstacle speed for 5 seconds |
| x2 score (gold) | Doubles points earned for 8 seconds |

## Features

- Full 3D scene, lighting, and camera built with Three.js
- Combo counter for chained dodges
- Particle effects on hits and power-up pickups
- Screen shake and flash feedback on game over
- Best score tracking for the current session
- Live theme switcher — four color themes (Neon, Sunset, Ocean, Matrix) you can swap between instantly

## Running it locally

No build tools or installs needed:

1. Clone or download this repo
2. Open `index.html` directly in any browser, or use the VS Code "Live Server" extension for auto-reload while editing

## Tech stack

- JavaScript (single file, no framework)
- [Three.js](https://threejs.org/) loaded via CDN
- Plain HTML/CSS for the UI overlay (score, theme picker, game over screen)

## License

Feel free to fork, modify, and build on this project.
