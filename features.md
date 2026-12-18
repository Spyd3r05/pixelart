# Feature Roadmap

This is the living roadmap for growing Pixel Art Maker into an integrated, approachable tool for pixel art and stitch-pattern planning. Update a feature's status only after its implementation is complete and verified.

## Workflow

Work on one feature at a time:

1. Pick one backlog item and agree on its scope and acceptance criteria before coding.
2. Check the current branch and working tree, then create a focused feature branch from the latest `main`.
3. Implement the agreed change, keeping unrelated work out of the branch.
4. Run the smallest relevant checks and manually verify the user-facing behavior.
5. Update the README to match the shipped behavior.
6. Mark the feature **Done** here only after implementation and verification; otherwise leave it **Backlog**.

## In progress

No features are currently in progress.

## Backlog

### Color and image import

- **Backlog — Used-color palette:** After Auto-Plot, show canvas colors first with clear labels, while keeping other swatches available.
- **Backlog — Replace a color everywhere:** Choose a canvas color and replace every matching cell with another color.
- **Backlog — Reusable custom swatches:** Save and reselect exact custom colors without having to recreate or guess them.
- **Backlog — Color picker accuracy:** Investigate and fix the reported color-picker mismatch, including possible modal-overlay or darkening effects.

### Pattern and export

- **Backlog — Text pattern generator:** Generate a labeled, color-keyed row pattern, starting at the bottom-right and moving upward; agree on row direction and notation before implementation.
- **Backlog — Downloadable text pattern:** Export the generated row pattern as a usable file in addition to the existing PNG pattern sheet.
- **Backlog — Clearer grid numbers:** Improve the visibility and legibility of canvas and exported numbering.
- **Backlog — Text-to-grid patterns:** Turn entered text into a grid using a selectable font.

### Workspace and usability

- **Backlog — Toolbar organization:** Improve tool alignment and labels, group related controls, and add collapse/expand behavior.
- **Backlog — Mobile and large-grid workflow:** Improve small-screen controls and investigate practical navigation and performance for large graphs.
- **Backlog — Project storage:** Review how artwork is saved and provide clearer, safer project storage and management.

### Additional pixel-art tools

- **Backlog — Mirror and flip:** Mirror or flip selected pixels or the full canvas horizontally, vertically, or diagonally.
- **Backlog — Symmetry drawing:** Paint with horizontal, vertical, or quadrant symmetry.
- **Backlog — Shape tools:** Draw rectangles, ellipses, lines, and circles with adjustable strokes.
- **Backlog — Selection tools:** Select an area to move, copy, duplicate, or clear it.
- **Backlog — Eyedropper:** Sample a color from a painted cell.
- **Backlog — Layers:** Separate art, shading, and guide overlays into editable layers.
- **Backlog — Animation frames:** Create and export short pixel-art frame sequences.
- **Backlog — Palette management:** Save named palettes and import or export them.
- **Backlog — Zoom and pan:** Navigate large canvases while preserving precise editing.
- **Backlog — Guides and overlays:** Add rulers, alignment guides, and reference-image overlays.
- **Backlog — Transparency:** Support checkerboard backgrounds and alpha-aware editing.
- **Backlog — Tile patterns:** Preview and create seamless repeating patterns.
- **Backlog — Dithering and gradients:** Add texture and gradient-fill options.
- **Backlog — Project-file export:** Import and export project data in a portable format.

## Done

- **Done — Accurate canvas pointer alignment:** Map pointer input through the canvas display bounds into intrinsic grid coordinates and keep the canvas from stretching in flex layouts. Painting, row selection, and trace interaction remain aligned across supported grid sizes and square-size settings.
- **Done — Auto-Plot color limit:** Let users set a maximum of 2–64 colors (default 16) and group nearby image colors with frequency-weighted median-cut quantization. Transparent pixels remain white and count toward the limit; generated colors are available in the palette. Trace mode is unchanged.
- **Done — Preserve full image in small Auto-Plot grids:** Fit the source image inside the target grid without cropping or distorting its aspect ratio; center it and leave unused cells white.
- **Done — Subtle, toggleable cell guides:** Keep guides available, make their editor rendering less prominent, and allow temporary hiding. PNG pattern exports continue to include the guide grid.
