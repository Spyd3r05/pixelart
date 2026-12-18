# UX Research: Stitch Fiddle and Aseprite

**Research date:** November 30, 2026  
**Research time:** 20+ minutes  
**Scope:** Public Stitch Fiddle product/help pages, its chart-creation flow, official Aseprite documentation, and the current Pixel Art Maker workspace and roadmap.

> I interpreted “asperite” as **Aseprite**, the pixel-art editor. I did not sign in, upload an image, or create a chart in Stitch Fiddle. I followed its public creation wizard through craft, yarn, starting method, and grid setup; editor behavior below is based on its official help pages. Some Stitch Fiddle features are plan- or chart-type-dependent, so check the current plan and chart type before treating any one feature as universal.

## The short version

Stitch Fiddle is strongest when it understands the *craft task*: it asks what kind of chart you need, lets you choose yarn colors and gauge, and then supports reading and tracking that chart as you work. Aseprite is strongest as a *precision drawing workspace*: it gives the artist a large, navigable canvas, many tools, context-sensitive controls, layers, and a customizable interface.

For Pixel Art Maker, the opportunity is not to copy either interface. It is to combine a simple pixel-art creation experience with a genuinely useful tapestry workflow: a guided setup, a canvas that is easy to navigate at any size, and a separate, safe-to-use pattern-reading and row-tracking mode. The largest gap is workflow continuity—not simply a lack of drawing tools.

## 1. Stitch Fiddle: what makes it useful

### It starts with the user's job, not a blank grid

The public “Create new chart” flow starts by asking what the user is making. Options include crochet, cross stitch, knitting, diamond painting, fuse beads, pixel macrame, latch hook, quilting, Pixelhobby, and pixel art/other. Crochet then branches into techniques such as corner-to-corner, colorwork (including tapestry and pixel crochet), filet, overlay mosaic, stitch-symbol charts, freeform, and Tunisian crochet. That vocabulary helps a newcomer choose a sensible starting point without already knowing the editor.

In the crochet colorwork path I inspected, the next steps were:

1. Choose a yarn palette (including searchable manufacturer palettes or “My own colors”).
2. Choose a starting method: design from scratch, start from a picture, make a QR code, or import an `.oxs` or 1-pixel-per-stitch PNG pattern.
3. Set grid width and height in stitches. The setup shows the stitch count, units for project size, and gauge controls.

The blank-chart setup displayed a live total (for example, 20 × 20 = 400 stitches). This is a helpful pattern: show the consequence of a setting while the user is making it, rather than making them calculate it later. Sources: [Create a chart](https://www.stitchfiddle.com/en/chart/create), [Crochet chart setup](https://www.stitchfiddle.com/en/chart/create/crochet), [Gauge proportions](https://www.stitchfiddle.com/en/help/1pe1-ftobtg/gauge-proportions).

### The editor keeps chart-related information close to the chart

Stitch Fiddle's help describes the active chart as the center of editing, with the current chart's colors and symbols listed on the left. That palette appears in editing mode, and a `+1` control adds entries. Users can change the color or symbol, and those changes update cells already using that entry. A symbol can be paired with a color, which helps charts remain distinguishable when colors are similar or when the chart is printed. Used entries must be merged into another entry before removal, avoiding orphaned chart cells. Users can also import a palette/legend from another chart.

The editor uses menus and contextual actions as well as that palette: chart settings live in menus; right-clicking a palette item opens editing options; selecting chart areas exposes actions. On touch devices, several mouse actions become tap-and-hold. This keeps the canvas as the main work area while allowing deeper chart controls to appear when relevant. Source: [Colors & Symbols](https://www.stitchfiddle.com/en/help/1pe0-hs5364/colors-symbols).

### The canvas is a chart, not just colored squares

The grid has row and column numbering, and its lines can be styled—including different emphasis for every 5th or 10th line, or custom intervals. Users can insert or delete rows and columns, including selected groups; select and crop to a region; and set the grid's stitch proportions when the physical stitches are not square. These details make a chart easier to count, size, and use as a real-world pattern.

Navigation has multiple paths: Ctrl/Command plus mouse wheel, keyboard `+`/`-`, a View-menu zoom slider, scroll bars, keyboard scrolling, mouse-drag panning, and touch pinch/pan. Users can sample a cell's color/symbol with the middle mouse button. This variety is useful because chart work alternates between pixel-level editing and seeing the whole design. Sources: [Grid size and rows/columns](https://www.stitchfiddle.com/en/help/1pdu-83sepg/rows-and-columns), [Grid lines](https://www.stitchfiddle.com/en/help/1pdw-7v0u6b/lines), [Scroll and zoom](https://www.stitchfiddle.com/en/help/1pep-8f683s/scroll-zoom), [Using the mouse](https://www.stitchfiddle.com/en/help/1peg-997ebs/using-the-mouse).

### Editing tools support pattern-shaped work

Documented grid-chart actions include drawing/recoloring cells, selection, fill, crop, horizontal and vertical mirroring, copy/paste, and drawing lines. Keyboard users can move a cursor and draw with Space; number keys select the first ten palette entries; Shift plus arrow keys makes a selection; and selection shortcuts include fill, crop, mirror, and clear. For knitting charts, drawn lines can mark repeats, which can then feed into written instructions. In cross-stitch charts, lines can represent backstitches. The toolset is adapted to chart tasks rather than being a generic painting toolbox.

There are chart-specific checks too. For knitting, “Check chart” reports row stitch counts, stitches used/produced, mismatches, and the number of unique stitch types in each row. Written instructions can be generated from supported chart types, with options for knitting direction and C2C starting corner. Sources: [Keyboard use](https://www.stitchfiddle.com/en/help/1peh-inbxx5/using-the-keyboard), [Mirroring](https://www.stitchfiddle.com/en/help/1pe2-a7em7t/mirroring), [Copy and paste](https://www.stitchfiddle.com/en/help/1pdv-h7hmko/copy-paste), [Chart check](https://www.stitchfiddle.com/en/help/1pem-8ycy8n), [Written instructions](https://www.stitchfiddle.com/en/help/1pen-80n7rh/written-instructions).

### Progress tracking is a separate way to use the chart

The tracker supports horizontal, vertical, and diagonal progress directions. Users can change direction, adjust brightness, and choose whether to darken work-to-do, work-done, everything except the current row, or nothing. The tracker position and settings are personal to each person who can access a shared chart. This is a particularly useful idea: the chart is shared, but each maker keeps their own place.

The help guide describes using a computer to design and a phone or tablet to track while working. It also documents a limitation: its progress tracker is not available for cross-stitch charts in that help article. So the useful principle is “tracking behavior should match the project type,” not “one tracker automatically fits every chart.” Source: [Progress tracker](https://www.stitchfiddle.com/en/help/1pdx-98nqe4/progress-tracker).

### Outputs and storage are part of the workflow

Stitch Fiddle treats a chart as something people will use away from the editor. Its documented exports include printable PDFs, multiple-page layouts for large charts, selected-area exports, a legend/key, vector formats, and spreadsheet/document formats for supported chart types. SVG exports separate chart symbols, grid lines, emphasized grid lines, drawn lines, row/column numbers, and the legend into editable layers.

Charts can be organized into folders, are private by default, and can be shared with view or edit access. The service describes account-based synchronization across devices. Deleted charts can be restored for one week. These are small product details, but they reduce the fear of losing work and make it practical to design on one device and follow the chart on another. Sources: [Download and print](https://www.stitchfiddle.com/en/help/1pe3-3svb1t), [Files and folders](https://www.stitchfiddle.com/en/help/1pe4-g37ds3/files-folders), [Sharing](https://www.stitchfiddle.com/en/help/1pe5-3dwbxb/sharing), [Devices and synchronization](https://www.stitchfiddle.com/en/help/1pe6-4yrdj8/app-android-and-ios).

### Caveats worth learning from

- Some advanced options depend on the plan or chart type. The pricing page identifies limits and paid features, so the UX should make feature availability clear before users invest time in a workflow. See [Premium comparison](https://www.stitchfiddle.com/en/premium/pricing).
- Mobile support is not identical for every operation: individual help pages call out phone limitations for actions such as mirroring, drawing lines, and some selection/copy operations. A general “works on mobile” claim should not be mistaken for perfect feature parity.
- The palette, settings, and actions are powerful, but some require a menu, right-click, or a long press. For our app, important row-tracking controls should be visible without needing users to discover a hidden gesture.

## 2. Aseprite: what makes its editor useful

### A workspace organized around the canvas

Aseprite's official default-workspace documentation identifies the sprite editor, tool bar, color bar/color pickers, preview window, status bar, menus, and timeline. The canvas is the primary surface; the other areas support drawing, color choice, project status, and animation. The timeline can be hidden with Tab and appears automatically when a frame or layer is added. Panels can be docked, moved, or arranged in saved layouts, including a mirrored default. Sources: [Workspace](https://aseprite.org/docs/workspace/), [Workspace layouts](https://aseprite.org/docs/workspace-layout/).

### Canvas navigation is deliberately precise

The sprite editor supports drawing with a mouse or stylus, zooming with the wheel or zoom tool, and panning with Space-drag. Zoom can also be set with number keys or a status-bar slider. Preferences include zoom behavior, fit-to-screen, auto-scroll when drawing near the editor edge, pixel-grid visibility, and UI scaling. A separate reference layer can hold an image above the canvas without letting the user draw on it. Sources: [Sprite editor](https://aseprite.org/docs/sprite-editor/), [Zoom](https://aseprite.org/docs/zoom/), [Preferences](https://aseprite.org/docs/preferences/), [Reference layer](https://aseprite.org/docs/reference-layer/).

### Tools have their own relevant controls

The documented tool set includes pencil, line, curve, rectangle, ellipse, contour, polygon, eraser, eyedropper, rectangular selection, move-cel, slice, and zoom. Paint bucket and gradient tools have additional settings. Rather than putting every option everywhere, Aseprite's context bar changes with the active tool and task. Depending on the tool, options include brush size/type, custom brushes, angle, opacity, pixel-perfect drawing, selection behavior, and bucket tolerance/contiguous fill.

This is a strong interaction pattern for a focused editor: keep the common tool choices easy to reach, and show adjustments that make sense for the selected tool. Sources: [Drawing](https://aseprite.org/docs/drawing/), [Tool bar](https://aseprite.org/docs/tool-bar/), [Context bar](https://aseprite.org/docs/context-bar/), [Brushes](https://aseprite.org/docs/brushes/).

### Colors and shortcuts are designed for fast iteration

The color bar has foreground and background colors. Left/right click selects or paints with them, and `X` swaps them. The eyedropper samples color from the canvas; Alt-click can temporarily sample a color without abandoning the current tool. Keyboard shortcuts are configurable, and the shortcut system supports “quick” tools that are active only while a key is held—for example, Space temporarily switches to panning. A printable quick reference and searchable shortcut dialog help users learn and customize those interactions. Sources: [Color bar](https://aseprite.org/docs/color-bar/), [Eyedropper](https://aseprite.org/docs/eyedropper/), [Keyboard shortcuts](https://aseprite.org/docs/keyboard-shortcuts/), [Aseprite docs and quick reference](https://aseprite.org/docs/).

### Layers, frames, previews, and reusable patterns

The timeline represents frames and layers; each frame/layer intersection is a cel that can be changed without affecting other cels. Layers can be named, hidden, locked, grouped, and reordered. Animation features include playback, frame tags, onion skinning, and a realtime preview window. For repeating visual patterns, Aseprite has tiled mode and symmetry controls. Its native project format preserves editing information, while export can produce PNG/GIF sequences and sprite sheets.

These are not all features Pixel Art Maker should adopt. They show how Aseprite keeps complex work organized and offers specialized aids without turning the canvas itself into a one-purpose output. Sources: [Basics](https://aseprite.org/docs/basics/), [Layers](https://aseprite.org/docs/layers/), [Timeline](https://aseprite.org/docs/timeline/), [Animation](https://aseprite.org/docs/animation/), [Preview window](https://aseprite.org/docs/preview-window/), [Tiled mode](https://aseprite.org/docs/tiled-mode/), [Symmetry](https://aseprite.org/docs/symmetry/), [Save](https://aseprite.org/docs/save/), [Export](https://aseprite.org/docs/exporting/).

### Customization is there when needed

Users can choose light/dark themes, change UI-element scaling separately from canvas pixel scaling, customize shortcuts, and save different workspace layouts. The interface has depth, but optional panels and settings let experienced users tune it rather than forcing every control into the default workspace. This is valuable inspiration for progressive disclosure; Aseprite's dense desktop toolset itself is not a good template for a beginner-friendly tapestry tracker.

## 3. Where Pixel Art Maker is today

The current app already has a solid base: a left-side toolbar grouped into Import, Mode, Tools, Colors, View, Grid Size, History, and Export; a large cell-based canvas; pen, eraser, fill, a palette and custom color picker; image Auto-Plot and Trace modes; undo/redo; grid-size presets and custom dimensions; anchor-based resizing; cell guides; coordinate numbers; and PNG export. These controls are visible in [index.html](./index.html), with drawing, row focus, canvas rendering, and local persistence in [script.js](./script.js). The project's stated behavior is summarized in [README.md](./README.md).

The app's current progress mode focuses one selected row and dims the others. It is a useful start, but the code tracks a selected row rather than a durable sequence of completed work; selecting progress mode clears that row selection. Artwork is stored under a single local-storage key and the saved payload contains the grid and dimensions, not a named project collection or tracker position. The canvas can be made larger or smaller through cell size, and large grids require scrolling; there is not yet a separate zoom-and-pan workspace. PNG is the current pattern export.

Many relevant ideas are already on the roadmap in [features.md](./features.md)—including used-color management, row instructions, toolbar organization, mobile workflow, project storage, selection, eyedropper, zoom/pan, guides, and project-file export. The research suggests connecting those items into coherent creation and making workflows, rather than implementing them as unrelated buttons.

## 4. Recommendations for a more useful tapestry workflow

### Priority 1: make “Create” and “Work the pattern” distinct experiences

Keep the existing editor, but add an explicit **Create** mode and **Follow pattern** mode. In Follow mode, default to read-only so an accidental tap cannot recolor a stitch. Put the current row, direction, previous/next controls, and a clear completion action in a compact control strip that remains available on small screens. Let users undo a progress action without undoing their artwork.

This builds on Stitch Fiddle's separate tracker and Aseprite's ability to hide or surface panels. It should be much simpler than either product's full feature set.

### Priority 2: make row progress meaningful and persistent

Offer a user-configurable starting edge and direction. For turned rows, show the next row's direction clearly and alternate it where the user has chosen that behavior; do not assume every tapestry project is worked in the same direction. Track **not started / current / complete** separately from the artwork, and save tracker position independently so it survives a refresh without changing the chart.

While tracking a row, show a strong but adjustable current-row highlight, a direction arrow, the row number, and optionally the adjacent rows. Give users a simple choice for how completed and upcoming rows appear (dim, hide, or leave unchanged). Add next/previous row controls that are easy to hit on a tablet and keyboard shortcuts for desktop.

### Priority 3: turn a grid into usable colorwork instructions

For the selected row, show its stitch count and a left-to-right or right-to-left sequence of color runs—for example, “3 dark, 2 light, 1 dark”—based on the chosen work direction. Show the palette key beside it, with user-entered yarn names, brand/color codes, and optional notes. Make it easy to see which colors are used in a row and to replace a color across the full chart.

Do not promise yarn-quantity estimates from pixel counts alone. Gauge, yarn, and tension affect real material use; if quantity estimates are added later, explain their assumptions and let users enter their own gauge.

### Priority 4: improve creation and image conversion as one guided flow

Start with a small number of friendly choices: blank chart, image-to-chart, or continue a project. Let users set width/height and color limit, choose an optional yarn palette, and see an immediate before/after preview with stitch count and resulting colors. Preserve the existing useful behaviors—fit the whole image, offer Auto-Plot versus Trace, and let users adjust the palette—but make destructive outcomes and the difference between “import pixels” and “use as a reference” explicit before applying them.

### Priority 5: make the canvas comfortable at every scale

Add **Fit**, **zoom**, and **pan** controls separately from the cell-size setting. Keep row/column labels visible and legible while the canvas moves, provide optional heavier guide lines at regular intervals, and offer display presets such as color blocks, symbols plus colors, and high-contrast symbols. A collapsible or compact tool panel can give the canvas more room without hiding key tracking controls.

Borrow the principle of Aseprite's temporary hand/eyedropper shortcuts and contextual tool options, not its full professional toolbar. Borrow Stitch Fiddle's chart-specific numbering and guide-line controls, but make the most-used options easy to see.

### Priority 6: protect projects and make patterns portable

Move from one implicit saved canvas toward named projects with a visible save status, a deliberate delete confirmation, and a backup/export path for the editable project. Keep the existing PNG pattern sheet, then consider a printable, paginated export with a color key and optional row instructions. The exported page should remain useful without the app: clear row numbers, readable grid, palette labels, and enough contrast to print.

## What I would *not* copy

- Do not reproduce Aseprite's advanced animation timeline, dense tool inventory, or professional drawing settings just because they are powerful.
- Do not hide essential progress controls behind right-clicks, menus, or long-press gestures.
- Do not force users through fiber-specific setup when they only want pixel art. Make craft-aware setup optional and let the default path stay lightweight.
- Do not make a tablet-only tracker depend on signing into a service or buying a feature tier before the core work can be saved and resumed.

**Bottom line:** Build around the whole tapestry loop—**set up the chart → create or convert it → understand each row → follow it safely → resume later → print or share it**. Stitch Fiddle shows what craft-aware charting and tracking can mean; Aseprite shows how a precise canvas can stay flexible. Pixel Art Maker can make the combination simpler and more focused on the maker's hands-on work.

## TL;DR

Stitch Fiddle is user-friendly because it understands crafts, yarn palettes, chart sizing, written instructions, export, and row tracking. Aseprite is user-friendly for pixel artists because its canvas, tools, colors, zoom/pan, previews, layers, shortcuts, and workspace can be tuned to the task. For this app, the biggest wins are a safe and persistent **Follow pattern** mode, configurable row direction, row-by-row color-run instructions, a guided image/chart setup, and proper zoom/pan plus print-ready exports. Use their ideas, not their full interfaces.
