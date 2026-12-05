# Neon Run — Pocket Racer

A small, self-contained arcade driving game: **2D lane-based gameplay with a pseudo-3D road**, perspective traffic, animated cars, neon road lighting, and original artwork drawn at runtime. There are no build tools, packages, image downloads, or external game assets to install.

## Features

- Endless three-lane driving with perspective road markings and a gently curving road.
- Dodge oncoming traffic and collect coin trails. Speed and traffic pressure increase as your distance grows.
- Earn permanent coins, set a personal best, and unlock/select five cars in the garage.
- Progress (wallet, best distance, unlocked cars, selected car, and sound preference) is saved in browser `localStorage`.
- Keyboard, touch buttons, and swipe controls; pause/resume, restart, and sound toggle.
- Responsive layout, generated scenery, and simple synthesized sound effects. No third-party assets or dependencies.

## Play locally

### Option 1: Open the game directly

1. Download or clone this repository.
2. Open `index.html` in a current desktop or mobile browser.
3. Press **START YOUR ENGINE**. Use **← / →** or **A / D** to steer. On touchscreens, tap the arrows or swipe across the road.

Most browsers allow the game to run directly from a file. If your browser restricts local storage or audio for `file://` pages, use a local web server instead.

### Option 2: Run a local web server

From the repository directory, choose one of the following commands:

**Python 3**

```bash
python -m http.server 8000
```

**Node.js (no install required)**

```bash
npx serve .
```

Then visit `http://localhost:8000` (Python) or the URL printed by `serve`.

## Controls

| Action | Control |
| --- | --- |
| Steer left/right | `←` / `→` or `A` / `D` |
| Pause / resume | `P` or `Escape`, or the on-screen button |
| Start from the title screen | **START YOUR ENGINE** or `Space` |
| Mobile steering | Tap the arrow buttons or swipe left/right |
| Open the car collection | **Garage** |

## Coins and cars

Coins collected during a run are added to your wallet when that run ends. The garage lets you select an owned car or spend wallet coins to unlock another one. The starter car is free; additional cars cost 60, 140, 260, and 450 coins. Progress is local to the current browser and device. Clearing this site's browser data resets it.

## Project structure

- `index.html` — complete game, styling, generated canvas art, controls, and save logic.
- `README.md` — setup and gameplay instructions.

## Customization

The car roster and unlock prices are in the `cars` array near the top of the script in `index.html`. The renderer creates the road, city skyline, coins, and cars with Canvas 2D primitives, so no asset pipeline is needed. This is a lightweight browser arcade game rather than a full 3D engine: the road and traffic use perspective to create a 3D-animated look while steering remains simple 2D lane gameplay.

## Troubleshooting

- **My progress disappeared:** progress uses browser `localStorage`; it is separate per browser/profile/device and can be removed when site data is cleared.
- **No sound:** sound is enabled by default, but browsers require a user gesture before playing audio. Start a run or interact with the sound toggle to enable it; check the device volume.
- **The page looks too large or small:** the game adapts to the browser window. Refresh after changing the window size if the canvas does not resize correctly.
