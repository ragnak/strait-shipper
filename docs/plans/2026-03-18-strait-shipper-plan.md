# Strait Shipper Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a minesweeper-variant browser game where you navigate a ship west-to-east through the Strait of Hormuz, avoiding hidden sea mines.

**Architecture:** Single-file HTML app using Canvas API. The satellite map (map.png, 1958x1360) is loaded as a background image. At startup, the image is sampled pixel-by-pixel into a grid to classify cells as land or water (blue-ish pixels = water). Mines are placed randomly on water tiles. The player clicks adjacent tiles to move, revealing neighbors with minesweeper numbers. CRT shader effects and Win95-style UI are rendered via CSS and Canvas.

**Tech Stack:** Vanilla HTML/CSS/JS, Canvas 2D API, no dependencies.

---

### Task 1: Scaffold HTML with Canvas and Win95 Chrome

**Files:**
- Create: `index.html`

**Step 1: Create the base HTML file**

Write `index.html` with:
- A full-viewport layout with dark background
- A Win95-style toolbar at the top with: game title "STRAIT SHIPPER v1.0", a difficulty selector (Easy/Medium/Hard dropdown styled as Win95 combobox), a mine counter display, a timer display, and a New Game button
- A centered `<canvas>` element that will hold the game
- Win95 styling: `#c0c0c0` background, 2px beveled borders (white top/left, `#808080` bottom/right for raised; reversed for sunken), MS Sans Serif / system font
- A pixel font via Google Fonts or CSS `font-family: 'Courier New', monospace` as fallback
- CRT overlay via CSS: repeating scanlines (1px transparent, 1px rgba black alternating), slight vignette via radial gradient, and a subtle `brightness(1.1) contrast(1.1)` filter on the canvas container

**Step 2: Open in browser and verify**

Run: `open /Users/raguar/kitty/shipper/index.html`
Expected: See a gray Win95-style toolbar with controls, a dark page with an empty canvas area, CRT scanlines visible over the canvas area.

**Step 3: Commit**

```bash
git init
git add index.html
git commit -m "feat: scaffold HTML with canvas and Win95 chrome"
```

---

### Task 2: Load Map Image and Sample Land/Water Grid

**Files:**
- Modify: `index.html`

**Step 1: Add map loading and grid sampling logic**

In the `<script>` section of `index.html`, add:

1. **Constants per difficulty:**
```javascript
const DIFFICULTIES = {
  easy:   { cols: 20, rows: 15, minePercent: 0.10 },
  medium: { cols: 30, rows: 20, minePercent: 0.15 },
  hard:   { cols: 40, rows: 25, minePercent: 0.20 }
};
```

2. **Map image loader:** Load `map.png` into an offscreen canvas. Once loaded, sample the image to build a 2D boolean grid `isWater[row][col]`.

3. **Sampling algorithm:** For each grid cell, calculate the corresponding rectangle in the source image. Sample the center pixel. A pixel is "water" if its blue channel > 120 AND blue > red AND blue > green. Otherwise it's land. Store results in `isWater[][]`.

4. **Canvas sizing:** Set the game canvas dimensions so each cell is a square. Target cell size: `Math.floor(Math.min(window.innerWidth * 0.9 / cols, (window.innerHeight - 60) * 0.9 / rows))`. Minimum 20px per cell.

5. **Debug render:** Draw the grid on canvas — blue squares for water, tan/brown for land — to verify the sampling is correct.

**Step 2: Open in browser and verify**

Run: `open /Users/raguar/kitty/shipper/index.html`
Expected: See a blocky grid representation of the strait. Water cells are blue, land cells are brown. The shape should roughly match the satellite image coastlines. Changing the difficulty dropdown should resize the grid.

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: load map image and sample land/water grid"
```

---

### Task 3: Render Map Background with Retro Treatment

**Files:**
- Modify: `index.html`

**Step 1: Draw the satellite image as the canvas background**

Replace the debug solid-color rendering with:

1. Draw the relevant portion of `map.png` scaled to fill the canvas as the base layer.
2. Over land tiles, draw a semi-transparent tan overlay (`rgba(180, 150, 100, 0.4)`) with a dithered pattern (checkerboard of slightly different alpha values to simulate dithering).
3. Over water tiles that are **unrevealed**, draw a dark fog overlay (`rgba(10, 15, 30, 0.85)`) — the ocean is hidden.
4. Over water tiles that are **revealed**, draw a light tinted overlay (`rgba(0, 40, 80, 0.25)`) so the satellite water peeks through.
5. Draw grid lines in a dark semi-transparent color (`rgba(0, 0, 0, 0.3)`), 1px wide.

**Step 2: Verify in browser**

Expected: Satellite image visible through land tiles with retro dithered tint. Water area is dark/fogged. Grid lines visible. CRT scanlines from CSS overlay everything.

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: render satellite background with retro overlays"
```

---

### Task 4: Mine Placement and Minesweeper Number Calculation

**Files:**
- Modify: `index.html`

**Step 1: Implement mine placement**

Add game state data structures and mine placement:

1. **Game state arrays:**
   - `hasMine[row][col]` — boolean, true if mine present
   - `revealed[row][col]` — boolean, true if tile has been revealed
   - `flagged[row][col]` — boolean, true if player flagged it
   - `adjacentMines[row][col]` — number 0-8
   - `shipRow, shipCol` — current ship position

2. **Mine placement algorithm (`initGame()`):**
   - Count total water tiles
   - Calculate mine count = `Math.floor(waterTileCount * minePercent)`
   - Update the mine counter display with this count
   - Build list of all water tile coordinates
   - Exclude "safe zones": the leftmost 2 columns of water tiles and rightmost 2 columns of water tiles (so start and goal areas are safe)
   - Shuffle the eligible list and place mines on the first N tiles

3. **Adjacent mine calculation:**
   - For every water tile, count mines in all 8 neighbors
   - Store in `adjacentMines[][]`

4. **Ship starting position:**
   - Find the leftmost column that has water tiles
   - Pick a water tile in that column near the vertical center
   - Set `shipRow, shipCol` to that position
   - Reveal the starting tile and its neighbors (initial safe reveal)

**Step 2: Add debug logging**

`console.log` the mine count, grid dimensions, and starting position. Temporarily render mines as red dots on the canvas to verify placement looks right (remove before next task).

**Step 3: Verify in browser**

Expected: Console shows mine count matching expected percentage. Red debug dots are scattered across water tiles but NOT in the leftmost/rightmost 2 water columns. Ship starting position is on the left side.

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: mine placement and adjacency number calculation"
```

---

### Task 5: Tile Reveal Mechanic with Minesweeper Cascade

**Files:**
- Modify: `index.html`

**Step 1: Implement the reveal function**

Add `revealTile(row, col)`:

1. If tile is already revealed, flagged, or is land — return.
2. Mark `revealed[row][col] = true`.
3. If `hasMine[row][col]` — trigger game over (handled in Task 7). Return.
4. If `adjacentMines[row][col] === 0` — recursively reveal all 8 neighbors (flood fill, same as minesweeper zero-cascade).
5. After reveal, call `render()` to redraw the canvas.

**Step 2: Render revealed tiles**

Update the render function:
1. Revealed water tiles with 0 adjacent mines: show the satellite image with light blue tint overlay.
2. Revealed water tiles with 1-8 adjacent mines: show the number in classic minesweeper colors (1=blue, 2=green, 3=red, 4=darkblue, 5=darkred, 6=teal, 7=black, 8=gray). Numbers should be drawn in a chunky pixel font, centered in the cell.
3. Unrevealed water tiles: dark fog (already done in Task 3).
4. Flagged tiles: draw a small red flag icon (triangle + pole, pixel art style).

**Step 3: Verify in browser**

Temporarily call `revealTile` on the starting position neighbors. Expected: Starting area shows revealed tiles with numbers, zero-tiles cascade open, the satellite water is visible through revealed areas.

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: tile reveal with minesweeper cascade"
```

---

### Task 6: Ship Movement and Click Handling

**Files:**
- Modify: `index.html`

**Step 1: Implement click handling**

Add canvas click event listener:

1. Convert click pixel coordinates to grid `(row, col)`.
2. **Left click:**
   - If game is over or won, ignore.
   - If tile is not adjacent to ship (8-directional), ignore. Show a brief visual hint that only adjacent tiles can be selected.
   - If tile is land, ignore.
   - If tile is flagged, ignore (must unflag first).
   - Otherwise: move ship to `(row, col)`, call `revealTile(row, col)`.
   - After moving, check if `col` is in the rightmost water column — if so, trigger victory (Task 7).
3. **Right click (contextmenu event):**
   - Prevent default.
   - If tile is revealed or land, ignore.
   - Toggle `flagged[row][col]`. Update mine counter display (mines remaining = total mines - flags placed).

**Step 2: Draw the ship sprite**

Draw a pixel-art cargo ship at the ship's current grid position:
- 16x16-ish pixel art drawn procedurally on canvas (hull = dark gray rectangle, bridge = smaller lighter rectangle on top, smokestack = small dark rectangle)
- Add a bobbing animation: use `requestAnimationFrame` to offset the ship's Y position by `Math.sin(Date.now() / 300) * 2` pixels.
- The ship should be drawn on top of the revealed tile.

**Step 3: Highlight valid moves**

When the player hovers over a tile adjacent to the ship, highlight it with a subtle pulsing border or glow to indicate it's clickable.

**Step 4: Verify in browser**

Expected: Ship renders on the starting tile with a gentle bob. Clicking adjacent water tiles moves the ship and reveals tiles. Right-clicking toggles flags. Clicking non-adjacent tiles does nothing. Hovering adjacent tiles shows highlight.

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: ship movement and click handling"
```

---

### Task 7: Game Over and Victory States

**Files:**
- Modify: `index.html`

**Step 1: Implement game over (hit a mine)**

When `revealTile` finds a mine:

1. Stop the timer.
2. Set `gameOver = true`.
3. Reveal ALL mines on the board (draw spiky circle mine sprites — black circle with 8 radiating lines).
4. On the tile the ship hit: play an explosion animation — draw expanding orange/red circles over a few frames, then show a "destroyed ship" sprite (broken hull pieces).
5. Show a game-over modal overlay: dark semi-transparent backdrop, Win95-style dialog box with "VESSEL LOST" title, beveled border, the text "Your ship struck a mine!", mine count / tiles explored stats, and a "New Voyage" button.

**Step 2: Implement victory**

When the ship reaches the rightmost water column:

1. Stop the timer.
2. Set `gameWon = true`.
3. Show a victory modal: Win95 dialog with "STRAIT CLEARED!" title, completion time, difficulty, tiles explored / total water tiles, and a "New Voyage" button.
4. Flash the ship's path (all revealed tiles) with a brief golden highlight animation.

**Step 3: Implement New Game button and modal button**

Both the toolbar "New Game" button and the modal "New Voyage" button should:
1. Reset all game state arrays.
2. Re-run mine placement with current difficulty.
3. Clear and re-render canvas.
4. Reset and restart the timer.

**Step 4: Implement the timer**

- Start counting seconds from first click (not from page load).
- Display as `MM:SS` in the sunken toolbar panel.
- Update every second via `setInterval`.
- Stop on game over or victory.

**Step 5: Verify in browser**

Test game over: play until hitting a mine. Expected: explosion animation, all mines revealed, modal appears with stats. Test victory: use browser console to teleport ship near right edge, move to last column. Expected: victory modal with time and stats. Test New Game: click button, board resets.

**Step 6: Commit**

```bash
git add index.html
git commit -m "feat: game over, victory states, timer, and new game"
```

---

### Task 8: Sound Effects

**Files:**
- Modify: `index.html`

**Step 1: Add procedural sound effects using Web Audio API**

Create a `SoundFX` class/object that generates retro sounds without any audio files:

1. **Reveal sound:** Short click/blip — square wave, 800Hz, 50ms duration, quick decay.
2. **Flag sound:** Toggle click — square wave, 600Hz then 400Hz, 30ms each.
3. **Explosion:** White noise burst (1 second) mixed with a low sine wave (80Hz, 500ms) — filter sweep from high to low.
4. **Victory fanfare:** Simple ascending arpeggio — square wave playing C5, E5, G5, C6, each 150ms, with a final sustained C6.
5. **Invalid move:** Low buzz — sawtooth wave, 150Hz, 100ms.

Add a sound toggle button in the toolbar (speaker icon, Win95 style) that mutes/unmutes. Default: on.

**Step 2: Wire sounds to game events**

- `revealTile()` → play reveal sound
- Flag toggle → play flag sound
- Mine hit → play explosion sound
- Victory → play fanfare
- Invalid click (non-adjacent, land) → play invalid sound

**Step 3: Verify in browser**

Expected: Each action produces a retro sound. Mute button silences all sounds. Sounds don't overlap badly.

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: procedural retro sound effects"
```

---

### Task 9: Visual Polish and CRT Effects

**Files:**
- Modify: `index.html`

**Step 1: Enhance the CRT/retro aesthetic**

1. **Scanlines:** Already in CSS from Task 1, but verify they're visible and adjust opacity if needed.
2. **Vignette:** Radial gradient darkening the edges of the canvas area.
3. **Color shift:** Slight RGB channel offset (1-2px) on the canvas container using CSS `text-shadow`-like technique or a very subtle CSS filter.
4. **Screen flicker:** Very subtle, random opacity fluctuation (between 0.98 and 1.0) every few frames on the canvas container.
5. **Pixelation:** Set `canvas { image-rendering: pixelated; }` and consider rendering at a slightly lower resolution then scaling up for that chunky pixel look.
6. **Boot screen:** When the page loads, show a brief (2 second) fake "boot" sequence in the canvas: black screen, then green monospace text appearing line by line: `"STRAIT NAV SYSTEM v1.0"`, `"Loading satellite data..."`, `"Calibrating sensors..."`, `"READY."`, then fade to game.

**Step 2: Polish the toolbar**

- Ensure the mine counter shows a 3-digit LED-style display (like classic minesweeper's red seven-segment numbers) — draw with CSS using a monospace font, dark red background, bright red text.
- Timer same style.
- Add a small ship icon (emoji or drawn) next to the title.

**Step 3: Verify in browser**

Expected: Boot sequence plays on load. CRT effects are visible but not overwhelming. Toolbar looks like a proper Win95 app. Mine counter and timer have retro LED style.

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: CRT visual effects and polish"
```

---

### Task 10: Responsive Layout and Final Integration

**Files:**
- Modify: `index.html`

**Step 1: Responsive sizing**

1. On window resize, recalculate cell size and canvas dimensions. Re-render.
2. Ensure the game is playable on screens from 1024x768 up to 4K.
3. If viewport is too small for the grid, reduce cell size (minimum 16px) and allow horizontal scrolling as last resort.

**Step 2: Difficulty change handling**

When the player changes difficulty in the dropdown:
- Show a confirmation if game is in progress ("Changing difficulty will start a new game. Continue?")
- Reset and reinitialize with new grid dimensions.

**Step 3: Keyboard shortcuts**

- `N` — New game
- `M` — Toggle mute
- `1/2/3` — Set difficulty to easy/medium/hard

**Step 4: Final cleanup**

- Remove any debug logging or temporary rendering code.
- Ensure no console errors.
- Test full game loop: select difficulty → boot sequence → play → win or lose → new game.

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: responsive layout, keyboard shortcuts, final polish"
```
