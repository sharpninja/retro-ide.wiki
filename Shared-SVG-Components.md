# Shared wireframe SVGs

Edit these sources for changes shared across storyboard frames.

| File | Artwork |
| --- | --- |
| [workbench.svg](https://github.com/sharpninja/retro-ide/blob/2d5a7c2ec301b654c0a9ddc7a621fe72d4dd4944/docs/design/components/workbench.svg) | Typography, title bar, menus, toolbar, and workbench layout |
| [docking.svg](https://github.com/sharpninja/retro-ide/blob/2d5a7c2ec301b654c0a9ddc7a621fe72d4dd4944/docs/design/components/docking.svg) | Tool-window headers, tab strips, and docking guide |
| [emulation.svg](https://github.com/sharpninja/retro-ide/blob/2d5a7c2ec301b654c0a9ddc7a621fe72d4dd4944/docs/design/components/emulation.svg) | Guest viewport, player chrome, and slider handles |
| [icons.svg](https://github.com/sharpninja/retro-ide/blob/2d5a7c2ec301b654c0a9ddc7a621fe72d4dd4944/docs/design/components/icons.svg) | Toolbar, tab, docking, and player icons |
| [dialog.svg](https://github.com/sharpninja/retro-ide/blob/2d5a7c2ec301b654c0a9ddc7a621fe72d4dd4944/docs/design/components/dialog.svg) | Confirmation dialog and buttons |
| [debugger.svg](https://github.com/sharpninja/retro-ide/blob/2d5a7c2ec301b654c0a9ddc7a621fe72d4dd4944/docs/design/components/debugger.svg) | Debugger selectors, byte-order controls, and table rows |

Use a unique ID for each element in a source file's `<defs>`. Components can reference one another with `<use href="#id">`. The generator copies only the definitions each frame uses, including nested references. Text and geometry that vary by state, such as time and volume, are supplied by the generator.

Regenerate the standalone frame SVGs from the repository root.

```powershell
pwsh -NoProfile -File ./docs/design/build_wireframes.ps1
```
