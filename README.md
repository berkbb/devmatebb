[![VS Marketplace Downloads](https://img.shields.io/visual-studio-marketplace/d/berkbb.devmatebb-vscode-theme)](https://marketplace.visualstudio.com/items?itemName=berkbb.devmatebb-vscode-theme)
[![VS Marketplace Version](https://img.shields.io/visual-studio-marketplace/v/berkbb.devmatebb-vscode-theme?color=informational)](https://marketplace.visualstudio.com/items?itemName=berkbb.devmatebb-vscode-theme)
[![License](https://img.shields.io/github/license/berkbb/devmatebb?color=important)](LICENSE.txt)

# DevmateBB Theme

<p align="center">
  <img src="https://raw.githubusercontent.com/berkbb/devmatebb/refs/heads/main/devmateicon.png" width="128" alt="DevmateBB Icon">
</p>

**DevmateBB** is a modern, clean dark & light theme for **Visual Studio Code** and **Zed**, built around the official **Android Material 3** color palette.

![DevmateBB Dark Preview](https://raw.githubusercontent.com/berkbb/devmatebb/refs/heads/main/main.png)

![DevmateBB Light Preview](https://raw.githubusercontent.com/berkbb/devmatebb/refs/heads/main/main-light.png)

## Features

- **Material You Design:** Built from the ground up using Android Material 3 official surfaces and accents (`#141218`, `#D0BCFF`, `#FEF7FF`, `#6750A4`).
- **Dual-Editor Support (VS Code & Zed):** Works natively as both a Visual Studio Code extension and a Zed theme extension (`v0.2.0` schema) generated from a single source of truth (`palettes.json`).
- **WCAG AA Contrast Verified:** Automated contrast checks across UI controls, hover states, active line highlights, terminal ANSI colors, and syntax tokens.
- **Full Modern Editor Coverage:** Styled suggest/hover widgets, sticky scroll, inlay hints, bracket pair colorization, Git decorations, AI/chat panels, Markdown, JSON/YAML, CSS, and Zed version control indicators.
- **4 Variants:**
  - **DevmateBB:** Standard Material 3 dark surface (`#141218`).
  - **DevmateBB Vibrant:** Deep AMOLED black surface (`#000000`) with high-contrast accents (`#EADDFF`) and tuned syntax highlights.
  - **DevmateBB Soft:** Warmer, low-glare dark surface (`#1E1B22`) with softer accents (`#C0B0DF`) and gentle syntax tones.
  - **DevmateBB Light:** Crisp Material 3 light surface (`#FEF7FF`) with deep purple accents (`#6750A4`).

## Installation

### Visual Studio Code

1. Open the **Extensions** sidebar panel in Visual Studio Code (`View → Extensions`).
2. Search for `DevmateBB`.
3. Click **Install**.
4. Go to `Preferences → Color Theme` (`Cmd+K Cmd+T` / `Ctrl+K Ctrl+T`) and choose `DevmateBB`, `DevmateBB Vibrant`, `DevmateBB Soft`, or `DevmateBB Light`.

### Zed Editor

#### Option 1: Install as a Dev Extension
1. Open **Zed**.
2. Open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`) and run `zed: install dev extension`.
3. Select this repository folder (`devmatebb`).
4. Open the Theme Selector (`Cmd+K Cmd+T` / `Ctrl+K Ctrl+T`) and select `DevmateBB`, `DevmateBB Vibrant`, `DevmateBB Soft`, or `DevmateBB Light`.

#### Option 2: Manual Theme File Copy
Copy `themes/devmatebb.json` directly into your local Zed themes directory:
```bash
mkdir -p ~/.config/zed/themes
cp themes/devmatebb.json ~/.config/zed/themes/
```

## Development & Validation

All VS Code and Zed theme files are generated from `palettes.json` via `scripts/build.py`:

```bash
# Regenerate all VS Code & Zed theme files and run WCAG contrast checks
npm run build

# Verify generated files are in sync and pass all contrast/schema checks
npm test
```

## Repository Structure (VS Code & Zed Coexistence)

- `palettes.json` & `scripts/build.py`: Single source of truth palette definitions, theme generator, and WCAG AA contrast validator.
- `package.json` & `vscode-themes/*.json`: Visual Studio Code extension manifest and generated theme definitions.
- `.vscodeignore`: Excludes Zed-specific files (`extension.toml`, `themes/**`), build scripts, preview images, and `.vsix` bundles when packaging via `vsce`.
- `extension.toml` & `themes/devmatebb.json`: Zed extension manifest and official Zed `v0.2.0` theme family definition.

## License

[MIT License](LICENSE.txt) © 2026 Berk Babadoğan
