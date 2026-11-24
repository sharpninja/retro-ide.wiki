# Retro IDE

Retro IDE is a shared Windows and Linux development environment for retrocomputing emulators. The current design checkpoint contains architecture, versioned C4 diagrams, wireframes, storyboards, and target presets. The planned desktop includes Project Explorer, Git integration, an AvaloniaEdit source editor with language servers, an Emulation player, and a bundle manager. MCP tools use the ViewModels as public context contracts.

The initial target presets are [UAE](https://github.com/sharpninja/retro-ide/blob/fecb1622ac493f51e86612ddb30522d8d64b131b/profiles/uae.json), [VICE](https://github.com/sharpninja/retro-ide/blob/fecb1622ac493f51e86612ddb30522d8d64b131b/profiles/vice.json), and [ViceSharp](https://github.com/sharpninja/retro-ide/blob/fecb1622ac493f51e86612ddb30522d8d64b131b/profiles/vice-sharp.json). Each selects an emulator bundle from the planned **Emulators** manager. The [bundle publishing and adapter design](Architecture#emulator-bundles-and-buckets) describes the catalog, package lifecycle, and integration for each target.

- [Wireframe and storyboard manifest](Wireframes-and-Storyboards)
- [Shared SVG components](Shared-SVG-Components)
- [Architecture overview](Architecture)
- [Git integration](Git-Integration)
- [Language server support](Language-Server-Support)
- [MCP tools](MCP-Tools)
- [QBrain requirement ownership](Requirement-Ownership)
- [Emulator adapter contract](Emulator-Adapter-Contract)
- [Structurizr C4 model](C4-Model)

## Review the design

Regenerate the screen SVGs and review them locally from the repository root with PowerShell and AssetReview installed.

```powershell
pwsh -NoProfile -File ./docs/design/build_wireframes.ps1
asset-review --asset-root docs/design --title "Retro IDE"
```
