<div align="center">
  <img src="assets/icon.png" width="88" height="88" alt="Andra Shadcn Theme icon" />
  <h1>Andra Shadcn Theme</h1>
  <p><strong>A dark charcoal editor theme with electric lime, warm orange, purple, and cyan accents — built for Visual Studio Code and Orca.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/VS%20Code-%5E1.90.0-007ACC?style=flat-square" alt="VS Code ^1.90.0" />
    <img src="https://img.shields.io/badge/Orca-%3E%3D1.4.246-1E1E23?style=flat-square" alt="Orca >=1.4.246" />
    <img src="https://img.shields.io/badge/Version-1.0.0-161614?style=flat-square" alt="Version 1.0.0" />
    <img src="https://img.shields.io/badge/UI%20Tokens-181-D7EF34?style=flat-square" alt="181 UI Tokens" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2563EB?style=flat-square" alt="MIT License" /></a>
  </p>
</div>

---

![Andra Shadcn Theme preview](assets/preview.png)

## Design Philosophy

Andra Shadcn Theme pairs layered charcoal surfaces (`#1E1E23`, `#22232D`, `#2B2C39`) with high-legibility syntax highlights so long coding sessions stay easy on the eyes. Instead of pure `#000000` contrast spikes, chrome elements sit in muted slate-charcoal while strings, keywords, types, and diagnostics pop cleanly with deliberate color separation.

- **181 Scoped UI Tokens & 30 Syntax Rules** with `semanticHighlighting` enabled.
- **Readable Comments** (`#858995`) tuned for balanced contrast against `#1E1E23`.
- **Two Platforms, One Palette** — ships a full VS Code color theme at the root and a native [Orca](orca/) app + ANSI terminal plugin inside `orca/`.
- **Non-Intrusive** — bundles no fonts, icon packs, keybindings, or `settings.json` overrides.

## Two Editions in One Repository

| Platform | Location | Coverage |
| --- | --- | --- |
| **Visual Studio Code** | Root ([themes/andra-shadcn-color-theme.json](themes/andra-shadcn-color-theme.json)) | Editor, sidebar, activity/title/status bars, panels, terminal, and semantic syntax |
| **Orca** | [`orca/`](orca) | Native Orca UI theme, TextMate syntax highlighting, and ANSI terminal palette |

## Color System

### Surfaces & Chrome

| Surface | Hex | Usage |
| --- | --- | --- |
| Editor | `#1E1E23` | Main code canvas & gutter |
| Sidebar | `#2B2C39` | File explorer, command center & editor tabs |
| Chrome Bar | `#22232D` | Activity bar, title bar & status bar |
| Widgets | `#262732` | Hover cards, autocomplete & command palettes |
| Focus / Cursor | `#AABB3A` / `#D7EF34` | Keyboard focus ring, cursor & bracket match |

### Syntax & Diagnostics

| Token / State | Hex | Role |
| --- | --- | --- |
| Default Text | `#E2E6ED` | Identifiers & variables |
| Strings & Markdown Headings | `#D7EF34` | String literals & headings |
| Definitions & Inline Code | `#F6A66D` | Functions, declarations & inline code |
| Keywords | `#BF94E7` | Control flow & language keywords |
| Types & Classes | `#68D1F1` | Types, interfaces & info diagnostics |
| Namespaces & Modules | `#77A9ED` | Imports, modules & git modified gutter |
| Operators & Escapes | `#ED93CA` | Operators, regex escapes |
| Numbers & Constants | `#E8D27B` | Literals, constants & warnings |
| Annotations & Regex | `#73D9BC` | Decorators, hints & regex |
| Comments | `#858995` | Line & block comments |
| Errors | `#EC8293` | Syntax/runtime errors & git deletions |

## Installation

### Visual Studio Code

Requires **Node.js >= 22** to package the `.vsix` locally:

```bash
npm ci
npm run package
```

1. Open VS Code and run **Extensions: Install from VSIX...** on the generated `.vsix` file.
2. Open **Preferences: Color Theme** (`Cmd+K Cmd+T` / `Ctrl+K Ctrl+T`).
3. Select **Andra Shadcn Theme (Unofficial Reconstruction)**.

### Orca

Requires **Orca >= 1.4.246**:

```bash
cd orca
orca plugin validate . --json
orca plugin install "$PWD" --json
```

1. Open **Settings → Appearance** and select **Andra Shadcn Theme**.
2. Select **Andra Shadcn Theme** as your terminal theme to apply the matching ANSI palette.
3. If plugins are disabled, enable them under **Settings → Plugins** first.

## Repository Structure

```text
andra-shadcn-theme/
├── themes/
│   └── andra-shadcn-color-theme.json   # VS Code color & semantic token definitions
├── orca/
│   ├── orca-plugin.json                # Orca plugin manifest
│   ├── themes/dark.json                # Orca UI & syntax theme
│   ├── terminal/dark.json              # Orca ANSI terminal palette
│   └── README.md                       # Orca-specific install instructions
├── assets/
│   ├── icon.png                        # Extension icon
│   └── preview.png                     # Editor screenshot preview
├── package.json                        # VS Code extension manifest
├── CHANGELOG.md                        # Release history
└── LICENSE                             # MIT License
```

## License

Licensed under the [MIT License](LICENSE). Palette and theme labels are an independent unofficial creation; no proprietary assets from shadcn/ui or Visual Studio Code are included.
