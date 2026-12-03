# Gazette — Typora Theme

A clean, newspaper-inspired theme for [Typora](https://typora.io/), forked from Typora's built-in **Newsprint** theme, with both **Light** and **Dark** variants.

> **Attribution**: This theme is forked from the official [Newsprint](https://theme.typora.io/theme/Newsprint/) theme for Typora.

## Changes from Newsprint

- **Dark Mode (`gazette-dark.css`)**: Added a warm charcoal dark variant (`#1c1b18` canvas, `#e6e1d6` warm off-white text, muted editorial syntax highlighting) that imports `gazette.css` for consistent typography.
- **Nested Unordered List Bullets**: Differentiated multi-level unordered list markers instead of using solid discs for every level:
  - Level 1: `disc` (`•`)
  - Level 2: `circle` (`◦`)
  - Level 3+: `square` (`▪`)
- **Self-Contained Assets**: Updated font paths in `gazette.css` to reference `./gazette/`.

## Installation

1. Download `gazette.css`, `gazette-dark.css`, and the `gazette/` folder from this repository.
2. Open Typora, go to **Preferences → Appearance → Open Theme Folder**.
3. Copy `gazette.css`, `gazette-dark.css`, and the `gazette/` folder into the Typora `themes` directory:
   - **macOS**: `~/Library/Application Support/abnerworks.Typora/themes`
   - **Windows**: `%APPDATA%\Typora\themes`
   - **Linux**: `~/.config/Typora/themes`
4. Restart Typora and select **Gazette** (light) or **Gazette Dark** (dark) from the **Themes** menu.

### Tip: Auto Light/Dark Switching (macOS)

In **Typora → Preferences → Appearance**, enable separate themes for light/dark mode and select **Gazette** for Light and **Gazette Dark** for Dark.
