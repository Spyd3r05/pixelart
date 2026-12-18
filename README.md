# PIXEL ART MAKER
A desktop-first browser app for detailed pixel art, charted crochet patterns, and tapestry-style grid work. It is designed to feel closer to Stitch Fiddle and other pattern-planning tools while staying lightweight and easy to use in a browser.

## What this editor includes
- Large desktop canvas with a grid sized to take up most of the viewport
- Draw mode and progress-tracker mode for project planning and row-by-row tracking
- Custom width and height controls for grid dimensions
- Keyboard shortcuts for undo/redo with Ctrl+Z and Ctrl+Y
- Side and top/bottom numbering with alternating parity for easy pattern tracking
- Artwork persistence when resizing the grid without expanding the original design unexpectedly
- Directional canvas expansion and cropping with 9-anchor positioning
- Image import and conversion modal — upload a PNG/JPG or paste an image from the clipboard (via the Paste Image button or `Ctrl+V`), preview it, set custom or auto-aspect target dimensions, and choose between **Auto-Plot** (fits the full image within the grid without cropping, with a configurable 2–64 color limit) or **Trace Mode** (reference overlay with nudge controls)
- PNG export that includes the pixel art plus the numbered guide sheet for pattern reference
- Accurate pointer editing and trace interactions that stay aligned with grid cells when the canvas or square size changes

## Features
- Pen tool — click and drag to paint cells
- Eraser tool — clear cells back to white
- Fill tool — flood-fill contiguous regions
- Progress tracker — click a row to highlight it and dim the rest of the grid
- Subtle cell guides — hide or show grid lines in the editor; pattern-sheet PNG exports retain their guide lines
- Color palette — preset swatches plus a custom color picker
- Color picker modal — press `C` to open an aligned, labeled palette without scrolling
- Preset and custom grid sizing — 16x16, 32x32, 64x64, 96x96, 128x128, and custom dimensions
- Canvas expansion/cropping — use the 9-anchor selector to expand or crop your canvas from any edge or corner
- Square Size slider — dynamically adjust canvas grid square size (14px to 44px) to seamlessly match pre-pixelated reference art 1:1
- Image import & conversion modal — upload any PNG/JPG or paste an image from the clipboard (via the Paste Image button or `Ctrl+V`), preview it, scale with aspect-ratio locking, and either **Auto-Plot** it directly into pixel art (fitting the complete image without cropping, with a configurable 2–64 color limit, frequency-weighted median-cut grouping, and selectable generated colors) or use **Trace Mode** as a reference overlay with crisp nearest-neighbor scaling and precision nudge support
- Undo/redo history — save the previous artwork state before each editing action
- Local save — keep the project in the browser between sessions until the user explicitly deletes it
- Delete Saved Work — permanently clear the stored artwork and reset to a blank 32x32 grid
- PNG export — download a numbered pattern sheet built for crochet, tapestry, and pixel reference work
- Responsive canvas alignment — pointer selection, painting, and drawing follow the intrinsic canvas grid correctly at every supported square size

## Future pixel art features to explore
The [living feature roadmap](features.md) tracks future work, feature status, and the workflow for planning and shipping one feature at a time.

## Desktop workflow
This project is optimized for laptop and desktop use first. The Square Size control adjusts cells from 14px to 44px, with a 28px default, so the same grid can remain compact or become easier to trace. Larger grids extend beyond the available viewport and can be scrolled horizontally and vertically while keeping the numbered guides visible. Pointer and drawing coordinates are scaled from the displayed canvas to the actual grid, preventing misalignment as the canvas size changes.

## How to run
Clone the repository:
```bash
git clone https://github.com/Spyd3r05/pixelart.github.io.git
```

Open the project folder and run it with a local web server, or open `index.html` in a browser if preferred:
```bash
cd pixel-art-maker
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Keyboard shortcuts
- `P` — pen tool
- `E` — eraser tool
- `F` — fill tool
- `D` — draw mode
- `C` — Color Swatches
- `G` — progress tracker mode
- `Arrow Keys` (in trace mode) — nudge image (hold `Shift` for precision 0.25 cell nudge)
- `+` / `-` (in trace mode) — adjust opacity
- `Ctrl/Cmd + Z` — undo
- `Ctrl/Cmd + Y` — redo
- `Ctrl/Cmd + V` — paste image from clipboard for import

## Notes for pattern work
- Numbers alternate on the grid edges, with odd values on the right and even values on the left; top and bottom rows follow the same alternating pattern.
- When changing grid size, use the anchor selector (the 3x3 grid) to decide which corner or side your artwork should stick to while the rest of the canvas expands or crops.
- Exported PNGs are designed to be printed or referenced while stitching or tracing the pattern.

## License
All rights preserved.
