# Starfield Digipick Solver (`index.html`) - Code Documentation

A standalone, single-file browser utility that solves Starfield digipick locks directly from 16:9 screenshots without external computer vision libraries (such as OpenCV.js).

---

## 1. Architecture & Data Flow

The application loads a screenshot onto a hidden-overflow `1920x1080` HTML5 `<canvas>`, samples pixel brightness around known UI coordinates, solves the ring-and-key puzzle via recursive backtracking, and overlays the visual solution back onto the canvas.

```text
[File Input / Ctrl-V / Clipboard Button]
                  |
                  v
         processImage(file)
                  |
                  v
          clipImage(img)          --> Crops/scales image to 1920x1080 (16:9)
                  |
                  v
          initLockData()
           |-- detectRings()
           |    |-- detectDigipickBox()  --> Scans top border to find lock tier & row count
           |    |-- analyze() (Lock)     --> Finds dark gap slots on concentric lock rings
           |    +-- analyze() (Picks)    --> Finds bright white pins on candidate pick rings
           |-- solveLock()               --> Recursive backtracking solver (16 rotations)
           +-- renderSolution()          --> Outputs text summary & draws solution rings
```

---

## 2. Configuration (`CONFIG`)

All screen coordinates, radii, and pixel brightness thresholds are calibrated for a `1920x1080` canvas and centralized in `CONFIG`:

| Key | Value | Purpose |
| :--- | :--- | :--- |
| `lockX`, `lockY` | `960`, `541` | Center pixel coordinates of the concentric lock rings. |
| `lockRadii` | `[205, 168, 135, 105]` | Radii (in px) of the 4 possible lock rings, ordered outermost (`0`) to innermost (`3`). |
| `centerX` | `1405` | X-coordinate of the top-left pick ring in the right-hand `DIGIPICKS` grid. |
| `solutionX` | `148` | X-coordinate of the top-left overlay ring drawn on the left side of the screen. |
| `offset` | `112` | Base spacing (in px) between adjacent pick rings in the 4x3 grid. |
| `pickRadius` | `40` | Radius (in px) used to sample candidate picks and draw solution overlays. |
| `borderX` | `1500` | X-coordinate where the top horizontal border of the `DIGIPICKS` panel is scanned. |
| `borderScanY` | `[335, 465]` | Vertical scan range (`[yStart, yEnd]`) for detecting the `DIGIPICKS` box top border. |
| `borderThreshold` | `3000` | Minimum RGB sum across a `20x1` horizontal strip required to confirm a lock is present. |
| `lockPctThreshold` | `75` | Brightness percentage cutoff (`< 75%` of neighbors) used to identify open slots on lock rings. |
| `pickSumThreshold` | `12000` | Minimum `7x7` RGB sum (`> 12000`) used to identify active pins on candidate digipicks. |

---

## 3. Core Functions

### Image Loading & Normalization

* **`clipImage(img)`**: Crops the source image to a `16:9` aspect ratio (centering horizontally for ultrawide screens or vertically for taller screens) and draws it onto the `1920x1080` canvas.
* **`processImage(file, clearInput = true)`**: Resets `#sumResult`, clears the canvas, loads the `File` or `Blob` via `FileReader` into an `Image`, calls `clipImage(img)`, hides `#warning`, and triggers `initLockData()`.
* **Input Event Handlers (`document.onpaste`, `imagePaste.onclick`, `imageInput.onchange`)**: All three input methods (desktop paste, mobile Clipboard API button, and `<input type="file">`) route into `processImage()`.

### Computer Vision & Feature Extraction

* **`sumSurroundingSquare(context, x, y, size)`**: Reads a `size x size` (`7x7`) pixel block centered at `(x, y)` and returns the sum of its `R + G + B` channels.
* **`pointsBox(x, y, offset)`**: Generates the 12 `(x, y)` center coordinates for the 4-column x 3-row pick grid (`col * (offset + 1)`, `row * (offset - 2)`).
* **`detectDigipickBox(context)`**: Scans a `20px`-wide vertical strip at `borderX` from `y = 335` to `465` to find the brightest horizontal line (the top white border of the `DIGIPICKS` UI panel):
  * `y ~ 448` -> `tierIndex = 0` (1 row of picks: Novice)
  * `y ~ 398` -> `tierIndex = 1` (2 rows of picks: Advanced)
  * `y ~ 348` -> `tierIndex = 2` (3 rows of picks: Expert or Master)
  * If `bestScore < borderThreshold`, returns `{ found: false }`.
* **`analyze(x, y, r, context, fn)`**: Samples 32 evenly spaced points (`11.25 deg` apart) around a circle of radius `r`. Even indices (`0, 2, ..., 30`) represent the 16 angular positions (`0` = 3 o'clock / `45 deg` offset, moving clockwise), while odd indices represent spaces between positions. Compares each even sample's `7x7` brightness sum against its two odd neighbors (`pct = 100 * sum / avg`) and collects indices where `fn({ pct, sum })` returns `true`.
* **`detectRings(context)`**: Coordinates lock and pick detection. Calls `detectDigipickBox()` (rendering `WARNING: Lock not found!` if missing), computes `centerY = 461 + [100, 50, 0][box.tierIndex]`, samples `lockRadii` and `pointsBox()`, and trims `pickRings` and `lockRings` to the detected tier:
  * **Novice (`box.tierIndex === 0`):** 4 picks, 2 lock rings.
  * **Advanced (`box.tierIndex === 1`):** 6 picks, 2 lock rings.
  * **Expert (`box.tierIndex === 2` with empty trailing picks):** 9 picks, 3 lock rings.
  * **Master (`box.tierIndex === 2` with all 12 picks populated):** 12 picks, 4 lock rings.

### Solver & Rendering

* **`solveLock(pickRings, lockRings)`**: Recursive depth-first backtracking solver. Iterates through each pick, lock ring, and clockwise rotation (`0..15`), checks whether every pin `(key + rotateIndex) % 16` fits an open slot on `currentLockRing`, removes matched slots from a cloned `nextLocks` array, and recurses until all lock rings are empty. Returns `{ solution, count }`.
* **`renderSolution(context, solution, pickCount, centerY, count, elapsed)`**: Maps each pick index to its assigned lock ring and rotated pin positions, formats a text readout in `#sumResult` (using `\u00f8` for unused picks and translating 3-o'clock angles to 12-o'clock pin numbers via `(k + 4) % 16`), and calls `drawCircles()` along `solutionX = 148`.
* **`drawCircles(x, y, r, context, db, pick)`**: Draws yellow debug rings and pin markers on the canvas. When `'flag' in db[pick]` is set (solution overlays), draws a full outer circle, fills active pin dots in black, and writes the target lock ring index (`0` to `3`) in the center.
* **`initLockData()`**: Top-level entry point called after image load. Runs `detectRings()`, times `solveLock()`, displays `WARNING: No solution!` if `solution` is empty, and otherwise calls `renderSolution()`.

---

## 4. Coordinate & Angle Conventions

* **Internal Angle Indexing (`0` to `15`):** Index `0` starts at `0` radians (3 o'clock), incrementing clockwise by `22.5 deg` (`2 * pi / 16` radians) per step.
* **Display Pin Indexing (`0` to `15`):** Before printing to `#sumResult`, indices are shifted by `(k + 4) % 16` so `0` corresponds to 12 o'clock (top) for easier human reading.
* **Lock Ring Indexing (`0` to `3`):** `0` is the outermost ring (`R = 205`), and `3` is the innermost ring (`R = 105`).

---

## 5. Usage

1. Open `index.html` in a desktop or mobile browser (no local server required).
2. Load a Starfield digipick screenshot using any of three methods:
   * **File Picker:** Click **Choose File** and select a saved screenshot.
   * **Desktop Paste:** Take a full-screen screenshot (`PrtScr` or `Win+Shift+S`) and press `Ctrl+V` or `Shift+Insert`.
   * **Mobile Paste:** Tap **Paste Clipboard** and grant clipboard permission when prompted.
3. Read the solution on the left side of the canvas:
   * The number inside each pick circle (`0` to `3`) tells you which lock ring (`0` = outermost) that pick solves.
   * The black dots on each circle show the exact rotated pin positions to align before slotting the pick.
   * Picks without a center number (`\u00f8` in the text summary) are unused decoys.

---

## 6. Troubleshooting

* **`WARNING: Lock not found!`**: The image does not contain a recognizable `DIGIPICKS` UI border at the expected 16:9 coordinates. Ensure the screenshot was captured full-screen in Starfield without cropping the margins.
* **`WARNING: No solution!`**: A border was detected, but no combination of picks cleared all lock rings. This happens if the screenshot was taken after some picks were already slotted, if a bright background object triggered a false border match, or if picks were highlighted/moved off their default grid centers.
* **Wrong lock tier detected (e.g., Expert treated as Master):** Check the browser console (`F12`) for `DIGIPICKS border y=... score=...`. If the score is below `3000` or a false positive occurs on bright scenes, adjust `borderThreshold` (such as `5000` to `8000`) in `CONFIG`.
* **Ultrawide (21:9 / 32:9) or 16:10 screenshots:** `clipImage()` automatically center-crops any aspect ratio to 16:9 before sampling. If Starfield's HUD scales differently at your resolution, inspect the yellow debug rings drawn on the canvas and tweak `lockX`, `lockY`, `lockRadii`, or `centerX` in `CONFIG`.
* **Garbled `\u00f8` or degree characters:** Always save `index.html` and `code-doc.md` as **UTF-8** (in Sublime Text: **File > Save with Encoding > UTF-8**).
