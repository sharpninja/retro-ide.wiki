# Retro IDE

Retro IDE is a shared Windows and Linux development environment for retrocomputing emulators. The initial Avalonia workbench has docked and floating tools, document tabs including Emulation, and a focus command shared by the menu, command bar, shortcut, and MCP clients. Project browsing, editing, Git, and emulator integration are planned in the [implementation plan](Implementation-Plan).

The Phase 01 candidate remains under independent review. See the [verified Windows and Linux results](Phase-01-Verification).

The initial target presets are [UAE](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/profiles/uae.json), [VICE](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/profiles/vice.json), and [ViceSharp](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/profiles/vice-sharp.json). Each selects an emulator bundle from the planned **Emulators** manager. The [bundle publishing and adapter design](Architecture#emulator-bundles-and-buckets) describes the catalog, package lifecycle, and integration for each target.

- [Wireframe and storyboard manifest](Wireframes-and-Storyboards)
- [Shared SVG components](Shared-SVG-Components)
- [Architecture overview](Architecture)
- [Git integration](Git-Integration)
- [Language server support](Language-Server-Support)
- [MCP tools](MCP-Tools)
- [QBrain requirement ownership](Requirement-Ownership)
- [Emulator adapter contract](Emulator-Adapter-Contract)
- [Structurizr C4 model](C4-Model)

## Run the workbench

```sh
dotnet build RetroIde.sln -c Release
dotnet run --project src/RetroIde.Workbench -c Release --no-build
```

Start the desktop with `-- --mcp` to issue an observer attachment or `-- --mcp-mutate` to allow the attached client to focus tools. The workbench shows the path to its private attachment file. A stdio client can launch `dotnet` with the built `RetroIde.Mcp.Stdio.dll` and that file path as arguments. A Streamable HTTP client uses the loopback endpoint and bearer token from the same file. Call `workbench_get_context` to capture the public ViewModel context, then supply that context with a tool ID such as `registers` to `workbench_focus_tool`.

Run `dotnet test RetroIde.sln -c Release --no-build` for the managed tests. The UI suite drives the workbench through SharpNinja.Avalonia.RemoteControl on Avalonia Headless and needs no physical keyboard or mouse. RemoteControl is loaded only by the test projects. Run `pwsh -File eng/Verify-Phase01Trace.ps1 -QBrainExport docs/requirements/phase-01-test-criteria.yaml` to verify the compiled requirement trace.

The Windows build also runs `dotnet run --project tests/RetroIde.NativeTests -c Release --no-build -- --remote-control` to focus a real Win32 workbench and verify distinct main and floating windows through Dock’s float and redock operations.

The separate native smoke test checks platform cursor rendering and the interactive tear-away and redock gestures. Run `dotnet run --project tests/RetroIde.NativeTests -c Release --no-build` from an available Windows desktop. The Windows CI job runs this smoke test when `RETRO_IDE_RUN_NATIVE_POINTER_TESTS` is set to `1`. Linux CI runs it on an isolated Xvfb display with the static X11 core cursor.

## Review the design

Regenerate the screen SVGs and review them locally from the repository root with PowerShell and AssetReview installed.

```powershell
pwsh -NoProfile -File ./docs/design/build_wireframes.ps1
asset-review --asset-root docs/design --title "Retro IDE"
```
