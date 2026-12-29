# BlokAIX - AIX Extension Analyzer & Documenter

![Version](https://img.shields.io/badge/Version-1.0.0-121212?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-121212?style=for-the-badge)

**BlokAIX** is a web tool for analyzing, viewing, and documenting App Inventor, Kodular, and Niotron **extensions** (`.aix`) directly in the browser without importing them into a builder.

Built upon [ai-unchive](https://github.com/Kodular/ai-unchive) and [BlockLens](https://github.com/TechHamara/BlockLens), it focuses specifically on `.aix` extensions and omits `.aia` project files.

---

## Key Features

### Extension Inspection & Block View
- **Block Breakdown**: View methods, events, properties, and designer properties with types and default values.
- **Helper Blocks**: Visualizes property helper blocks such as dropdowns and asset pickers.
- **Ghost Block Toggle**: Show or hide shadow blocks (`Shadows: ON/OFF`) for cleaner views.
- **Search & Filter**: Find blocks and properties in real time by name or description.
- **Multi-Theme Support**: Switch block colors between **App Inventor** (Classic Gold/Yellow), **Kodular** (Modern Purple/Blue), and **Niotron** (Vibrant Green/Android).
- **Responsive UI**: Includes dark mode support and a mobile-friendly layout.

### Documentation & Asset Export
- **Markdown & README Generation**: Generate formatted Markdown documentation or a ready-to-use `README.md` with preview and raw code modes.
- **Individual Block PNGs**: Export high-resolution PNG images of blocks for guides and docs.
- **Component & Designer Previews**: Download standalone images of the component (icon and name) and designer properties controls (checkboxes, color pickers, text fields).
- **PDF & ZIP Export**: Export the documentation as a PDF or download everything together (Markdown, images, and assets) in a ZIP package.

---

## How to Use

1. Open **[BlokAIX](https://blokaix.netlify.app/)**.
2. Upload or drag and drop your `.aix` file.
3. Filter blocks with the **Search** bar, toggle **Shadows: ON/OFF**, and pick your preferred builder theme.
4. Use **Export** to download:
   - `documentation.md` / `README.md`
   - `blocks/` (PNG images for each block)
   - `Component.png` and `DesignerProperties.png`
   - A full `.zip` bundle
5. Click **PDF** to print or save the documentation as a PDF.

---

## Release Notes (v1.0.0)

- Added PDF export and styled component preview images.
- Added designer property visual controls and real-time search.
- Added shadow/ghost block toggling and multi-builder theme switching.
- Fixed getter block colors to be lighter and distinct from setter blocks.
- Improved dark mode contrast, mobile responsiveness, and the credits modal.

---

## Credits

- **Original Library**: [Kodular/ai-unchive](https://github.com/Kodular/ai-unchive)
- **Based on**: [TechHamara/BlockLens](https://github.com/TechHamara/BlockLens)
