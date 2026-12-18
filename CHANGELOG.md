# Changelog

All notable changes to the `DevmateBB` theme extension (VS Code & Zed) will be documented in this file.

## [0.0.8] - 2026-12-18

### Changed

- **More Language Logos:** AppleScript, Assembly, CUDA, Pascal, and Typst file icons now use Material Icon Theme logos (MIT, see `NOTICE`), bringing the logo set to 63 file icons.

## [0.0.7] - 2026-12-18

### Changed

- **Language Logos:** 58 file icons (Swift, C#, Objective-C, C, C++, Python, Kotlin, Dart, TypeScript, JavaScript, Go, Rust, Java, Ruby, PHP, Clojure, D, Elixir, Q#, COBOL, Groovy, LaTeX, Protobuf, and more) now use logos from Devicon, Developer Icons, Material Icon Theme, and the Microsoft QDK (all MIT, see `NOTICE`) recoloured from the palette instead of letter monograms.

## [0.0.6] - 2026-12-18

### Changed

- **Separate Zed Icon Extension:** The Zed icon theme moved to `icon-theme/` and is published as its own extension (`devmatebb-icons`), because Zed does not accept themes and icon themes in one extension. The SVG files moved with it to `icon-theme/icons/`; the VS Code icon themes are unchanged for users.

## [0.0.5] - 2026-12-18

### Added

- **File Icon Theme (`DevmateBB Icons`):** 325 file and folder icons for VS Code and Zed, built from Material Symbols (Apache-2.0, see `NOTICE`) plus language monograms and mapped to 1,000+ file extensions, file names, and folder names (including `.agents`, Spec Kit, Graphify, Xcode, Gradle, and localization folders). Dark and light sets are coloured from `palettes.json` and switch with the editor appearance.
- **Product Icon Theme (`DevmateBB Product Icons`):** Material Symbols based outline icon font for VS Code covering 843 workbench icon ids with 360 glyphs.
- **Shared Icon Generator:** `scripts/icons.py` assembles every icon once from the vendored Material Symbols and its own primitives, and emits the SVG files, the Zed `v0.3.0` icon theme, the VS Code icon themes, and the WOFF font; `npm test` now also checks icon contrast, duplicate associations, and that generated icons are in sync.
- **Selection-Safe Icons:** Each file icon has a thin outline in the side bar colour so it remains visible on accent-coloured selected rows and tabs.

## [0.0.4] - 2026-12-17

### Changed

- **New Preview Screenshots:** README now shows up-to-date previews of the dark (`main.png`) and light (`main-light.png`) variants.

## [0.0.3] - 2026-12-17

### Added

- **New Light Variant (`DevmateBB Light`):** Official Material 3 light theme (`#FEF7FF` surface, `#6750A4` primary accent) for both VS Code and Zed.
- **Single-Source-of-Truth Generator & WCAG Validator:** Added `palettes.json` and `scripts/build.py` (`npm run build` / `npm test`) to generate all 4 VS Code themes and the Zed `v0.2.0` family while enforcing WCAG AA contrast and variant parity.
- **Modern VS Code & Zed UI Coverage:** Added full styling for suggest/hover widgets, quick input, command center, menus, breadcrumbs, sticky scroll, inlay hints, bracket pair colorization, Git decorations, merge conflicts, chat/inline chat panels, and Zed `version_control.*` + `search.active_match_background`.
- **Expanded Syntax Highlighting:** Added 30 TextMate scopes (Markdown, JSON/YAML, CSS/SCSS, operators, punctuation, properties, decorators, diffs) and expanded semantic tokens.

### Fixed

- **Button Hover Contrast:** Fixed unreadable button hover states (1.41:1 → ≥ 10:1) across all dark variants.
- **Active Line & Diff Transparency:** Replaced opaque `#49454f` active line and diff highlights in VS Code with semi-transparent Material 3 tints and semantic green/red diff tints.
- **Terminal ANSI 16 Colors:** Replaced unreadable dark magenta/cyan and duplicated bright colors with distinct, WCAG-verified Material 3 harmonized ANSI palettes in both VS Code and Zed.
- **Variant Surface Parity:** Eliminated `#141218` gutter/minimap/bar strips in `DevmateBB Vibrant` (true `#000000` AMOLED) and `DevmateBB Soft` (`#1E1B22`), and tuned syntax saturation per variant.
- **Packaging Hygiene:** Removed committed `.vsix` binary, ignored `*.vsix`, and excluded preview/build files in `.vscodeignore`.

## [0.0.2] - 2026-11-10

### Added

- **Zed Editor Support:** Added `extension.toml` and `themes/devmatebb.json` adhering to the official Zed theme schema (`https://zed.dev/schema/themes/v0.2.0.json`) for all three variants (`DevmateBB`, `DevmateBB Vibrant`, `DevmateBB Soft`).
- **Dual-Editor Repository Structure:** Moved VS Code theme JSON files to `vscode-themes/` and configured `.vscodeignore` so both VS Marketplace (`vsce`) and Zed extensions work seamlessly from the same repository.

## [0.0.1] - 2026-03-08

### Added

- **Initial Release:** Launched `DevmateBB`, a modern dark VS Code theme.
- **Material 3 Design:** Fully built using the official Android Material 3 dark color palette.
- **Variants:** Includes standard, vibrant, and soft background theme options.
