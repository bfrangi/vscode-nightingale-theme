# Changelog

All notable changes to the `nightingale` theme extension will be documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 2026-12-02
### Fixed
- Fixed invisible text selection highlight on inserted/removed changes in the diff editor ([#1](https://github.com/bfrangi/vscode-nightingale-theme/issues/1)) by using translucent diff line/text backgrounds (`diffEditor.insertedLineBackground`, `diffEditor.insertedTextBackground`, `diffEditor.removedLineBackground`, `diffEditor.removedTextBackground`) paired with a distinct slate-blue `editor.selectionBackground`.
- Fixed opaque `editor.findMatchHighlightBackground` and `editor.selectionHighlightBackground` hiding underlying selections and decorations.
- Fixed `editor.wordHighlightStrongBackground` being dimmer than `editor.wordHighlightBackground` (write/assignment occurrences now stand out clearly).
- Fixed `editorCursor.background` matching `editorCursor.foreground` (`#DCD7BA`), which made characters underneath a block cursor invisible.
- Fixed invisible `#000080` `header` token color (`1.02:1` contrast) and low-contrast `#646695` `constant.regexp` token color.
- Fixed duplicate/conflicting `variable.other.enummember` scope that caused enum members to inherit numeric italic styling instead of constant styling.
- Fixed `menu.separatorBackground` (`#202020`) being nearly invisible against menus, and replaced deprecated `editorIndentGuide.background` / `editorIndentGuide.activeBackground` keys with `editorIndentGuide.background1` / `editorIndentGuide.activeBackground1`.

### Changed
- Improved WCAG AA contrast across workbench UI and syntax tokens:
  - Activity bar badges, badges, primary buttons, and debugging status bar (`>6.0:1` foreground/background contrast, up from `2.05:1`–`3.94:1`).
  - Comments (`#8c8b82`, `4.77:1`), inlay hints (`#9e9b8f`, `5.17:1`), line numbers, error diagnostics (`#FF6B70`), ignored Git resources, XML/HTML tag brackets, and diff markup (`markup.inserted` / `markup.deleted`).
  - Terminal `ansiBrightBlack` (`#85847c`, `4.68:1`, up from `1.23:1`) and `ansiRed` (`#ec5f5f`, `5.42:1`) so CLI hints, test output, and shell autosuggestions are clearly legible.
- Consolidated `themes/miscellaneous.json` into `themes/Nightingale-color-theme.json` as strict, self-contained RFC 8259 JSON with `"type": "dark"` for broader editor/highlighter compatibility.
- Expanded workbench theming for modern VS Code surfaces: full Git file decorations, 3-way merge & merge editor, sticky scroll, command center, breadcrumbs, quick input / command palette, notifications, inputs, and menus.
- Updated `package.json` (`GPL-3.0-only` SPDX license, `galleryBanner`, keywords) and `.vscodeignore` to exclude `code_examples/` and `media/code_examples/` screenshots from packaged `.vsix` builds (~98% smaller extension archive).

## [1.0.1] - 2023-02-17
### Changed
- Added color for new scope `"punctuation.separator.annotation.result"`.
- Update `README.md` image for django templates.

## [1.0.0] - 2022-10-28
### Changed
- Update `colors`.
- Update `tokenColors`.
- Update `README.md` with example code images for different languages.

### Added
- Example code used for the images of the `README.md`

## [0.0.2] - 2022-10-26
### Changed
- Update color scheme.
- Update `README.md`.

## [0.0.1] - 2022-10-26
### Added
- Initial commit with the theme extension by [@bfrangi](https://github.com/bfrangi/). It is heavily based on the [Kanagawa](https://marketplace.visualstudio.com/items?itemName=BeeverFeever.kanagawa-vscode) theme by [BeeverFeever](https://marketplace.visualstudio.com/publishers/BeeverFeever).
- This `CHANGELOG.md` file to keep track of the changes and new features of this extension.
- `README.md` file to show an overview of the features, an installation guide and some use examples of this extension.

[Unreleased]: https://github.com/bfrangi/vscode-nightingale-theme/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/bfrangi/vscode-nightingale-theme/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/bfrangi/vscode-nightingale-theme/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/bfrangi/vscode-nightingale-theme/compare/v0.0.2...v1.0.0
[0.0.2]: https://github.com/bfrangi/vscode-nightingale-theme/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/bfrangi/vscode-nightingale-theme/releases/tag/v0.0.1
