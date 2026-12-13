<h1 align="center">Fontlab - Font Editor and OpenType Export for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-23a5d5?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Fontlab - font editor, OpenType export, contour editing, type design</i></p>

<p align="center"><img src="./assets/cover.png" alt="Fontlab on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Quick Setup for Windows</h2>

<p align="center">
  <a href="https://carolyn-online.github.io/fontlab/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Fontlab
​
Fontlab is a type design application from Fontlab Ltd. for drawing and editing glyph outlines, managing font families, and exporting OpenType fonts. It is used by type designers and studios to build and maintain production fonts.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| GPU | OpenGL 2.0 capable | Dedicated GPU, OpenGL 4.x |
| Storage | 1 GB free space | 2 GB SSD free space |
| Glyph set | Single-master encoding | Multi-master (VFC) projects |

## Recipes

### Recipe 1: Draw a glyph from scratch

Build a new letterform with the pen and drawing tools before any hinting.

1. Double-click a cell in the Font window to open a glyph in the Glyph window.
2. Select the Pen tool and click to place on-curve and off-curve points.
3. Hold Alt and drag a handle to break or adjust curve symmetry.
4. Switch to the Select tool and nudge points against the preview.

**Gotcha:** Points placed off the grid snap on export, so check coordinates in the Properties panel before saving.

### Recipe 2: Import vector outlines from an Illustrator file

Bring existing artwork in as editable contours rather than a flat image.

1. In the destination glyph, choose File > Import > EPS or SVG.
2. Pick the source file and confirm the import scale.
3. In the import dialog, set the outline conversion mode and glyph mapping.
4. Inspect the result in the Glyph window and close open contours.
​
**Gotcha:** SVG files exported with strokes produce no fill outlines, so convert strokes to paths in the source app first.

### Recipe 3: Interpolate a new weight from two masters

Generate an intermediate style using compatible masters and a blend.

1. Open the Masters panel and confirm both masters share compatible point structures.
2. Choose Window > Interpolation to open the interpolation controls.
3. Add an instance between the masters and set the axis position.
4. Generate the instance and review the result for broken contours.

**Gotcha:** Incompatible point order between masters blocks interpolation, so run Tools > Contour > Compatibility first.

### Recipe 4: Fix overlapping contours in a glyph

Clean up self-intersections and overlapping shapes before export.

1. Select the glyph and choose Contour > Remove Overlap.
2. Pick the correct fill rule (nonzero or even-odd) in the dialog.
3. Review the removed points in the Glyph window.
4. Re-run on the affected glyphs across the font.

**Gotcha:** Remove Overlap flattens hints and some curve directions, so apply it before adding TrueType hinting.

### Recipe 5: Auto-generate OpenType features

Create kerning and ligature code without hand-writing the syntax.

1. Open the OpenType panel and choose the feature set to generate.
2. Run the feature generator, mapping classes to the intended glyphs.
3. Review the generated code in the Features panel editor.
4. Compile the features to check for errors before export.

**Gotcha:** Class kerning generated from auto-features overrides manual pairs, so lock manual pairs or regenerate last.

### Recipe 6: Export the font to OpenType

Produce the final OTF or TTF with the correct naming and flags.

1. Choose File > Export Font and select the OpenType format.
2. Set the family name, style name, and font info in the export dialog.
3. Pick hinting and naming table options appropriate for the target platform.
4. Export and test the file in a font viewer or on a system install.

**Gotcha:** Reusing an old family name without changing the internal version string can collide on Windows font cache.

## FAQ

### Does Fontlab edit existing TTF and OTF files?

Yes. Open a compiled font, edit its glyphs and metadata, and export a new file. Original tables outside Fontlab's scope are preserved only when the format allows it.

### Can Fontlab handle variable fonts?

Fontlab builds variable fonts through masters and interpolation axes. You define axis ranges, generate instances, and export a variable OpenType file with the variation tables.

### How does Fontlab handle kerning for OpenType?

Kerning is stored as pairs and classes, then converted to feature code. You can generate class-based kerning automatically or edit pairs by hand before compiling the features.

### What does the Fontlab source file format contain?

VFC (Fontlab source) files keep masters, glyphs, guides, and feature code in one project. Unlike OTF, a VFC retains unexported editing data and is the format to archive.

## Notes

Fontlab is a trademark of Fontlab Ltd. Windows is a trademark of Microsoft Corporation. This page is an independent guide and is not affiliated with or endorsed by Fontlab Ltd. Feature behavior can differ between Fontlab 8 builds.

<!-- m:c5732c0560 -->
