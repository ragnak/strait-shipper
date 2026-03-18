# Strait Shipper - Game Design

## Core Concept
A minesweeper-variant browser game where you navigate a cargo ship west-to-east through the Strait of Hormuz, avoiding sea mines hidden in the water tiles. The satellite map is the backdrop, rendered with heavy retro CRT filters and a pixelated grid overlay.

## Grid & Map
- The satellite image (map.png) is sampled to classify each grid cell as **land** (impassable, always visible) or **water** (playable, initially hidden)
- Grid sizes per difficulty:
  - **Easy**: ~20x15, 10% mines
  - **Medium**: ~30x20, 15% mines
  - **Hard**: ~40x25, 20% mines
- Mines are randomly placed on water tiles, excluding a safe zone around the start column and the goal column
- The ship starts on a water tile on the left edge; goal is to reach any water tile on the right edge

## Gameplay Loop
1. All water tiles start fogged/hidden. Land is always visible (styled retro).
2. Player clicks an adjacent water tile to move the ship there.
3. That tile and its neighbors are revealed, minesweeper-style — numbers show adjacent mine count, zeroes cascade open.
4. Hit a mine = game over (explosion animation, restart prompt).
5. Reach the right edge = victory screen.
6. Player can **flag** suspected mine tiles (right-click) to help plan routes — purely visual aid, no gameplay effect.

## Visual Style (90s Hybrid)
- **Background**: map.png with CRT scanline overlay, slight color distortion, vignette
- **Grid**: chunky pixel borders, revealed water tiles show a semi-transparent tinted overlay so the satellite image peeks through
- **Land tiles**: dithered brown/tan pixel art treatment over the satellite
- **Ship**: 16x16-style pixel art cargo ship sprite, animated bobbing
- **Mines**: classic spiky circle sprite when revealed (game over)
- **UI chrome**: beveled gray toolbar (Windows 95 style), pixel font, sunken panel for timer/mine counter
- **Sound**: optional retro beeps for reveal, explosion, victory fanfare

## Tech Stack
- Single `index.html` file with inline CSS + JS (no build tools)
- Canvas for the game grid rendering over the map image
- Vanilla JS — no frameworks
