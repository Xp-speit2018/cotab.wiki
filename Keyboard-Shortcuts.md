# Keyboard Shortcuts

This document describes all keyboard shortcuts available in CoTab.

Shortcuts use **platform-adaptive modifiers**: on macOS the primary modifier is **⌘ Cmd**, while on Windows / Linux it is **Ctrl**. The tables below show both variants side by side.

> **Legend**
>
> | Symbol | macOS     | Windows / Linux |
> |--------|-----------|-----------------|
> | Mod    | ⌘ Cmd     | Ctrl            |
> | Opt    | ⌥ Option  | Alt             |
> | Shift  | ⇧ Shift   | Shift           |
> | Del    | ⌫ Delete  | Backspace       |

---

## Basic Actions

Everyday shortcuts for playback, navigation, and simple edits.

### Playback

| Action       | macOS        | Windows / Linux | Notes                      |
|-------------|--------------|-----------------|----------------------------|
| Play / Pause | `Space`      | `Space`         | Toggles playback           |
| Stop         | `Mod+.`      | `Mod+.`         | Stops and resets to cursor  |

### File

| Action     | macOS     | Windows / Linux |
|-----------|-----------|-----------------|
| Open File  | `Mod+O`   | `Mod+O`         |

### Navigation

| Action              | macOS       | Windows / Linux |
|--------------------|-------------|-----------------|
| Next Beat           | `→`         | `→`             |
| Previous Beat       | `←`         | `←`             |
| Next Bar            | `Mod+→`     | `Mod+→`         |
| Previous Bar        | `Mod+←`     | `Mod+←`         |
| Next Track          | `Opt+↓`     | `Opt+↓`         |
| Previous Track      | `Opt+↑`     | `Opt+↑`         |
| Move Up (String)    | `↑`         | `↑`             |
| Move Down (String)  | `↓`         | `↓`             |

### Basic Editing

| Action            | macOS        | Windows / Linux |
|------------------|--------------|-----------------|
| Place Note        | `0`–`9`      | `0`–`9`         |
| Delete Note       | `Del`        | `Del`           |
| Undo              | `Mod+Z`      | `Mod+Z`         |
| Redo              | `Mod+Shift+Z`| `Mod+Shift+Z`   |
| Toggle Rest       | `R`          | `R`             |

### View

| Action           | macOS         | Windows / Linux |
|-----------------|---------------|-----------------|
| Zoom In          | `Mod+=`       | `Mod+=`         |
| Zoom Out         | `Mod+-`       | `Mod+-`         |
| Toggle Sidebar   | `Mod+B`       | `Mod+B`         |

---

## Advanced Actions

Shortcuts for power users who work with bars, tracks, note properties, and effects.

### Note Duration

| Action            | macOS | Windows / Linux | Mnemonic         |
|------------------|-------|-----------------|------------------|
| Whole Note        | `W`   | `W`             | **W**hole        |
| Half Note         | `H`   | `H`             | **H**alf         |
| Quarter Note      | `Q`   | `Q`             | **Q**uarter      |
| Eighth Note       | `E`   | `E`             | **E**ighth       |
| Sixteenth Note    | `S`   | `S`             | **S**ixteenth    |
| Thirty-second     | `T`   | `T`             | **T**hirty-second|
| Sixty-fourth      | `Y`   | `Y`             | Adjacent to T    |
| Toggle Dotted     | `.`   | `.`             |                  |

### Bar Operations

| Action             | macOS          | Windows / Linux |
|-------------------|----------------|-----------------|
| Insert Bar Before  | `Mod+Shift+[`  | `Mod+Shift+[`   |
| Insert Bar After   | `Mod+Shift+]`  | `Mod+Shift+]`   |
| Delete Bar         | `Mod+Del`      | `Mod+Del`       |
| Insert Rest Before | `Shift+[`      | `Shift+[`       |
| Insert Rest After  | `Shift+]`      | `Shift+]`       |

### Track Operations

| Action        | macOS             | Windows / Linux   |
|--------------|-------------------|-------------------|
| Add Track     | `Mod+Shift+T`     | `Mod+Shift+T`     |
| Delete Track  | `Mod+Shift+Del`   | `Mod+Shift+Del`   |

### Note Articulations

| Action           | macOS         | Windows / Linux |
|-----------------|---------------|-----------------|
| Ghost Note       | `G`           | `G`             |
| Dead Note        | `X`           | `X`             |
| Accent           | `A`           | `A`             |
| Staccato         | `Shift+S`     | `Shift+S`       |
| Tie              | `L`           | `L`             |
| Let Ring         | `I`           | `I`             |
| Palm Mute        | `P`           | `P`             |
| Hammer-on / Pull-off | `Shift+H` | `Shift+H`       |

### Effects

| Action              | macOS       | Windows / Linux |
|--------------------|-------------|-----------------|
| Vibrato (Slight)    | `V`         | `V`             |
| Vibrato (Wide)      | `Shift+V`   | `Shift+V`       |
| Bend                | `B`         | `B`             |
| Slide Out           | `/`         | `/`             |
| Grace Note          | `Shift+G`   | `Shift+G`       |

### Editor & Debug

| Action              | macOS       | Windows / Linux |
|--------------------|-------------|-----------------|
| Cycle Editor Mode   | `Mod+E`     | `Mod+E`         |
| Toggle FPS Monitor  | `Shift+F`   | `Shift+F`       |

---

## Shortcut Design Principles

1. **Platform parity** — Every shortcut must have a Mac and a Windows/Linux equivalent. Use `Mod` as an abstraction over `⌘ Cmd` / `Ctrl`.
2. **Mnemonic keys** — Single-letter shortcuts use the first letter of the action when possible (Q for Quarter, H for Half).
3. **Shift for variants** — `Shift` modifies a shortcut into a related but different action (e.g. `V` = slight vibrato, `Shift+V` = wide vibrato).
4. **Mod for destructive / structural actions** — Deleting bars, inserting bars, and file operations require the `Mod` key to prevent accidental activation.
5. **No conflicts** — Single-key shortcuts (letters, numbers) are only active when focus is on the score viewport, not on text inputs.

---

## Customisation (Planned)

In a future release, users will be able to:

- Remap any shortcut via a settings panel.
- Export and import shortcut profiles (JSON).
- Reset individual or all shortcuts to defaults.

---

## Contributing Translations

This wiki is maintained in multiple languages. Each language lives under `documentation/<lang>/`.

To add a new language:

1. Copy `documentation/en/shortcuts.md` to `documentation/<lang-code>/shortcuts.md`.
2. Translate the prose and action names. **Do not translate key names** (`Mod`, `Shift`, `Space`, etc.) — these are universal identifiers.
3. Ensure the file structure and heading hierarchy matches the English version to keep cross-language linking consistent.

Currently supported: **English** (`en`), **简体中文** (`zh-CN`).
