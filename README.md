<h1 align="center">Robofont - UFO Font Editor and Interpolation Tool on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-1f6feb?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Robofont - UFO editor, glyph editing, interpolation, Python scripting, font design</i></p>

<p align="center"><img src="./assets/cover.png" alt="Robofont on Windows, reference page banner" width="100%"></p>

<h2 align="center">Install on Windows 10/11</h2>

<p align="center">
  <a href="https://andr3ssullivan.github.io/robofont/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Robofont

Robofont is a UFO-based font editor from Type Supply for macOS and Windows, built for drawing glyphs, managing spacing and kerning, and running Python scripts inside the editing environment.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 16 GB |
| GPU | OpenGL 2.1 capable | Dedicated GPU with current drivers |
| Storage | 300 MB free | 1 GB free SSD space |
| Product-specific | Python 3.9 available for scripting | Python 3.11 plus defcon and fontTools installed |

## Recipes

### Recipe 1: Open a UFO and edit a glyph

Load an existing UFO source and adjust a single glyph outline.

1. Choose File > Open and select the `.ufo` package folder.
2. Double-click the glyph in the Font window to open its Edit window.
3. Drag points or use the Pen tool to redraw the contour.
4. Press Cmd/Ctrl+S to save the change back to the UFO.

**Gotcha:** Saving writes directly into the UFO packages on disk, so commit or back up the source before editing.

### Recipe 2: Draw contours with the pen and pencil tools
​
Build a new glyph from scratch using the drawing tools in an empty cell.

1. In the Font window, double-click an empty glyph cell to open an Edit window.
2. Select the Pen tool and click to place on-curve points, dragging to pull handles.
3. Switch to the Pencil tool to sketch freehand and let Robofont fit curves.
4. Close the contour and check point order with the Contour inspector.

**Gotcha:** Overlapping open contours must be merged with the Remove Overlap command before export.

### Recipe 3: Run a Python script from the Scripting window

Execute a short Python snippet against the open font.

1. Open the Scripting window from the Window menu.
2. Paste a snippet that iterates `CurrentFont()` and edits glyph widths.
3. Set the script's target to the open font in the pop-up.
4. Click Run and read output in the console pane below.

**Gotcha:** Scripts that open files or import `fontTools` fail silently if the Python path is not set in Preferences > Python.
​
### Recipe 4: Set up interpolation between masters

Define compatible masters and preview intermediate weights.

1. Save each master as its own UFO and add them in File > Font Info > Masters.
2. Confirm contour and point compatibility with the Compatibility Checker.
3. Open the Preview window and switch interpolation on.
4. Move the interpolation slider to inspect a target weight.

**Gotcha:** Adding or removing a point in one master breaks interpolation until the other masters are updated to match.

### Recipe 5: Edit kerning pairs with the Kerning window

Adjust spacing between two glyphs and see the result live.

1. Open Window > Kerning and pick the master from the source selector.
2. Type two glyph names or drag glyphs into the pair fields.
3. Nudge the value with the arrow buttons or type a number.
4. Click Add Pair to commit the value to the kerning data.

**Gotcha:** Kerning lives per master, so a pair set on Regular does not carry into Bold without an interpolation setup.

### Recipe 6: Export an OpenType font from the source

Compile the UFO masters into a finished OTF or TTF file.
​
1. Fill in names, metrics, and vertical metrics under File > Font Info.
2. Check that all glyphs validate, fixing any contour errors reported.
3. Choose File > Generate Fonts and select the OpenType format.
4. Pick a destination folder and confirm the export.

**Gotcha:** Unnamed glyphs and duplicate Unicode values are dropped or merged during export, so review the log after generating.

## FAQ

### Does Robofont run natively on Windows?

Yes. The Windows build ships as a standard installer and uses the same UFO-based editing core as the macOS version.

### Which file formats can Robofont read and write?

It reads and writes UFO packages, plus it generates OpenType fonts and imports common interchange formats through its scripting API.

### Can I use my own Python libraries inside Robofont?

Yes, provided you point Robofont at a Python installation in Preferences > Python and install the libraries into that environment.

### How do I keep two masters in sync while drawing?

Use the Compatibility Checker from the Font menu and keep point counts and contour order identical across masters before interpolating.

## Notes

Robofont is developed by Type Supply. UFO, OpenType, Python, fontTools, defcon, Windows, and macOS are trademarks or projects of their respective owners. Robofont is not affiliated with those projects beyond standard file format and language support.

<!-- m:12956db1ac -->

