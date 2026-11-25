# Retro IDE C4 model

[workspace.dsl](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/workspace.dsl) is the current Structurizr model. [Design snapshot `design-12-mcp-viewmodel-context`](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/design-12-mcp-viewmodel-context/manifest.json) defines ViewModels as public MCP context contracts. Earlier snapshots record [the IDE MCP host](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/design-11-ide-mcp-tools/manifest.json), [language servers](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/design-10-language-servers/manifest.json), [Git integration](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/design-09-git-integration/manifest.json), [Project Explorer](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/design-08-workspace-explorer/manifest.json), the [source editor](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/design-07-source-editor/manifest.json), [emulator integration](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/design-06-emulator-integration/manifest.json), the [system wait cursor](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/design-05-system-wait-cursor/manifest.json), [controller ownership and tabbed editing](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/design-04-controller-ownership/manifest.json), [MVVM Toolkit and view events](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/design-03-mvvm-view-events/manifest.json), [command localization](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/design-02-command-localization/manifest.json), [SimpleMVC and CQRS](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/design-01-mvc-commanding/manifest.json), and [the IDE migration](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/design-00-ide-split/manifest.json). The [Phase 01 candidate](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/manifest.json) records the implemented workbench and scoped MCP focus. Independent acceptance remains open. Components tagged `Planned` describe later work.

| View | What it shows |
| --- | --- |
| [System context](#system-context) | Developers, build tools, agents, QBrain, emulator backends, and bucket and artifact sources |
| [Containers](#containers) | Desktop, MCP stdio bridge, workspace content and settings, and local emulator bundle storage |
| [Desktop components](#desktop-components) | Workbench, Project Explorer, source editor, Language Services, Source Control, emulator management, and the IDE MCP host |
| [Adapter components](#adapter-components) | Resolution of pinned bundle versions and the three backend boundaries |
| [Emulator bundle install](#emulator-bundle-install) | Select, verify, and install a bucket release, then resolve a project's pinned entry points |
| [Emulator session contract](#emulator-session-contract) | Negotiate a session, use typed capability ports, and receive separate control and media streams |
| [Command dispatch](#command-dispatch) | Workbench command through its registered owner, CQRS, and result delivery on the Avalonia UI thread |
| [Workbench focus through UI and MCP](#workbench-focus-through-ui-and-mcp) | Toolbar, menu, shortcut, stdio and HTTP use one typed focus operation |
| [MCP tool dispatch](#mcp-tool-dispatch) | Read the public editor ViewModel context, dispatch the scoped operation through CQRS, and return the result to the calling agent |
| [Tabbed document save](#tabbed-document-save) | An editor tab registers with the document controller, which owns save dispatch and result delivery |
| [Source editor workflow](#source-editor-workflow) | Open a diagnostic's source location in the AvaloniaEdit tab |
| [Language server completion](#language-server-completion) | Synchronize an unsaved document, request completion, and return results to the originating editor version |
| [Workspace explorer workflow](#workspace-explorer-workflow) | Browse project and folder roots and open or activate the selected file's editor tab |
| [Git stage, commit, and push](#git-stage-commit-and-push) | Run separate staging, commit, and push actions in the selected worktree using native Git |
| [System wait cursor](#system-wait-cursor) | The workbench applies and clears the native wait cursor based on interaction blocks |
| [Command localization](#command-localization) | Display language selection, preference persistence, and typed slug resolution for text and icons |
| [Build, launch, and debug](#build-launch-and-debug) | Build-before-launch workflow through the controller and Unit of Work, using UAE as an example |
| [Windows deployment](#windows-deployment) | Planned Windows developer workstation with selectable local targets |
| [Linux deployment](#linux-deployment) | Planned Linux developer workstation with selectable local targets |

## Migrated design

The former UAE Developer `Avalonia Desktop` container is now the Retro IDE Desktop. The former pane list is represented as workbench and docking, Emulation and replay, debugger and guest inspectors, media, tests and diagnostics, and agent session and activity. The launch workflow and adapter catalog generalize the former UAE-only desktop client link. The model links the new components to the [Retro IDE requirement ownership](Requirement-Ownership) and [storyboard manifest](Wireframes-and-Storyboards).

Retro IDE owns the desktop workflow, bundle management, and the [shared emulator adapter contract](Emulator-Adapter-Contract). UAE Developer owns its UAE40 profile, native worker and IPC, control service, backend MCP boundary, and supporting evidence. The UAE desktop-facing bridge is pending. VICE and ViceSharp are external systems with independent adapter capabilities. The workstation views show all three choices. A project selects an installed bundle version and target preset.

## Keeping the model current

Revise the live DSL and validate it with the same local Structurizr CLI used for the baseline. Export a new version directory with its manifest when the design reaches a new checkpoint. Keep earlier snapshots and their exports intact.

For local validation from this directory with the existing CLI image:

```powershell
docker run --rm --pull=never --network none -v "${PWD}:/workspace:ro" structurizr/cli:2025.11.09 validate -workspace /workspace/workspace.dsl
```

See the [Structurizr DSL reference](https://docs.structurizr.com/dsl/language) and [Mermaid export documentation](https://docs.structurizr.com/export/mermaid).

## Current diagrams

### System context

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-SystemContext.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["System Context View: Retro IDE"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    2("<div style='font-weight: bold'>Retro IDE</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Shared cross-platform<br />development environment and<br />capability-driven emulator<br />integrations.</div>")
    style 2 fill:#275c60,stroke:#1b4043,color:#ffffff
    39("<div style='font-weight: bold'>UAE Developer</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns the UAE40 profile,<br />control service, isolated<br />worker and UAE-specific<br />protocol and diagnostics. The<br />desktop-facing interface is<br />pending.</div>")
    click 39 https://github.com/sharpninja/uae-developer "https://github.com/sharpninja/uae-developer"
    style 39 fill:#57636b,stroke:#3c454a,color:#ffffff
    40("<div style='font-weight: bold'>VICE</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External x64sc process and<br />Commodore 64 runtime. Its<br />binary monitor is the<br />documented debugger<br />interface.</div>")
    click 40 https://vice-emu.sourceforge.io/vice_2.html "https://vice-emu.sourceforge.io/vice_2.html"
    style 40 fill:#57636b,stroke:#3c454a,color:#ffffff
    41("<div style='font-weight: bold'>ViceSharp</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External .NET Commodore<br />emulator host with published<br />gRPC contracts.</div>")
    click 41 https://github.com/sharpninja/vice-sharp "https://github.com/sharpninja/vice-sharp"
    style 41 fill:#57636b,stroke:#3c454a,color:#ffffff
    42("<div style='font-weight: bold'>Project Build Toolchain</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Operator-configured compiler,<br />assembler, or build task that<br />produces artifacts and<br />diagnostics for the current<br />project.</div>")
    style 42 fill:#57636b,stroke:#3c454a,color:#ffffff
    43("<div style='font-weight: bold'>Configured CLI or Desktop Agent</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Uses available scoped MCP<br />resources and commands; its<br />lifetime is independent of<br />the emulator session.</div>")
    style 43 fill:#57636b,stroke:#3c454a,color:#ffffff
    44("<div style='font-weight: bold'>Emulator Bucket Repositories</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Configured Git sources<br />publish per-emulator JSON<br />manifests pointing to<br />versioned release archives.</div>")
    style 44 fill:#57636b,stroke:#3c454a,color:#ffffff
    45("<div style='font-weight: bold'>Emulator Release Artifact Hosting</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts the versioned platform<br />archives referenced by the<br />bucket manifests.</div>")
    style 45 fill:#57636b,stroke:#3c454a,color:#ffffff
    46("<div style='font-weight: bold'>Git Remotes</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts workspace repositories<br />for clone, fetch, pull, and<br />push using the user's<br />configured Git<br />authentication.</div>")
    style 46 fill:#57636b,stroke:#3c454a,color:#ffffff
    47("<div style='font-weight: bold'>Configured Language Servers</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Installed processes such as<br />clangd and rust-analyzer that<br />supply language analysis<br />through negotiated LSP<br />features.</div>")
    style 47 fill:#57636b,stroke:#3c454a,color:#ffffff
    48("<div style='font-weight: bold'>QBrain Retro IDE Workspace</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns FR-RETRO-001 through<br />FR-RETRO-015 and their linked<br />technical requirements and<br />verification records.</div>")
    style 48 fill:#57636b,stroke:#3c454a,color:#ffffff

    47-. "<div>Returns results and sends<br />diagnostics and workspace<br />requests</div><div style='font-size: 70%'>[JSON-RPC over stdio]</div>" .->2
    2-. "<div>Uses native Git for<br />repository transfer and<br />remote updates</div><div style='font-size: 70%'>[HTTPS or SSH]</div>" .->46
    2-. "<div>Runs the configured build and<br />collects diagnostics and<br />outputs</div><div style='font-size: 70%'>[Configured process]</div>" .->42
    2-. "<div>Starts or attaches a<br />configured scoped agent</div><div style='font-size: 70%'>[Configured process and MCP stdio where supported]</div>" .->43
    43-. "<div>Discovers and invokes IDE<br />tools on the selected<br />workbench</div><div style='font-size: 70%'>[MCP Streamable HTTP on loopback]</div>" .->2
    43-. "<div>Uses the scoped UAE MCP<br />boundary when available</div><div style='font-size: 70%'>[Planned MCP]</div>" .->39
    2-. "<div>Fetches configured Git<br />sources and reads versioned<br />manifests</div><div style='font-size: 70%'>[Git and JSON]</div>" .->44
    2-. "<div>Downloads the archive named<br />for the compatible host<br />target</div><div style='font-size: 70%'>[HTTPS]</div>" .->45
    2-. "<div>Launches or attaches through<br />UAE control when a<br />desktop-facing bridge is<br />available</div><div style='font-size: 70%'>[Planned UAE control bridge]</div>" .->39
    2-. "<div>Starts x64sc and exchanges<br />supported debugger commands<br />and events</div><div style='font-size: 70%'>[Local process and loopback binary monitor]</div>" .->40
    2-. "<div>Attaches to a configured host<br />and uses its published<br />session services</div><div style='font-size: 70%'>[gRPC]</div>" .->41
    41-. "<div>Returns session data and<br />streams available events and<br />frames</div><div style='font-size: 70%'>[gRPC]</div>" .->2
    1-. "<div>Works with projects,<br />documents, and docked tools</div><div style='font-size: 70%'></div>" .->2
    1-. "<div>Reviews IDE requirements and<br />traceability</div><div style='font-size: 70%'>[Project workflow]</div>" .->48
    2-. "<div>Starts and manages server<br />processes, synchronizes<br />documents, and sends<br />negotiated LSP requests</div><div style='font-size: 70%'>[JSON-RPC over stdio]</div>" .->47

  end
```

### Containers

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-Containers.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Container View: Retro IDE"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    39("<div style='font-weight: bold'>UAE Developer</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns the UAE40 profile,<br />control service, isolated<br />worker and UAE-specific<br />protocol and diagnostics. The<br />desktop-facing interface is<br />pending.</div>")
    click 39 https://github.com/sharpninja/uae-developer "https://github.com/sharpninja/uae-developer"
    style 39 fill:#57636b,stroke:#3c454a,color:#ffffff
    40("<div style='font-weight: bold'>VICE</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External x64sc process and<br />Commodore 64 runtime. Its<br />binary monitor is the<br />documented debugger<br />interface.</div>")
    click 40 https://vice-emu.sourceforge.io/vice_2.html "https://vice-emu.sourceforge.io/vice_2.html"
    style 40 fill:#57636b,stroke:#3c454a,color:#ffffff
    41("<div style='font-weight: bold'>ViceSharp</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External .NET Commodore<br />emulator host with published<br />gRPC contracts.</div>")
    click 41 https://github.com/sharpninja/vice-sharp "https://github.com/sharpninja/vice-sharp"
    style 41 fill:#57636b,stroke:#3c454a,color:#ffffff
    42("<div style='font-weight: bold'>Project Build Toolchain</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Operator-configured compiler,<br />assembler, or build task that<br />produces artifacts and<br />diagnostics for the current<br />project.</div>")
    style 42 fill:#57636b,stroke:#3c454a,color:#ffffff
    43("<div style='font-weight: bold'>Configured CLI or Desktop Agent</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Uses available scoped MCP<br />resources and commands; its<br />lifetime is independent of<br />the emulator session.</div>")
    style 43 fill:#57636b,stroke:#3c454a,color:#ffffff
    44("<div style='font-weight: bold'>Emulator Bucket Repositories</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Configured Git sources<br />publish per-emulator JSON<br />manifests pointing to<br />versioned release archives.</div>")
    style 44 fill:#57636b,stroke:#3c454a,color:#ffffff
    45("<div style='font-weight: bold'>Emulator Release Artifact Hosting</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts the versioned platform<br />archives referenced by the<br />bucket manifests.</div>")
    style 45 fill:#57636b,stroke:#3c454a,color:#ffffff
    46("<div style='font-weight: bold'>Git Remotes</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts workspace repositories<br />for clone, fetch, pull, and<br />push using the user's<br />configured Git<br />authentication.</div>")
    style 46 fill:#57636b,stroke:#3c454a,color:#ffffff
    47("<div style='font-weight: bold'>Configured Language Servers</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Installed processes such as<br />clangd and rust-analyzer that<br />supply language analysis<br />through negotiated LSP<br />features.</div>")
    style 47 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      3("<div style='font-weight: bold'>Retro IDE Desktop</div><div style='font-size: 70%; margin-top: 0px'>[Container: .NET, Avalonia, Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Owns the workbench, user<br />workflows, selected-session<br />state, and emulator adapter<br />components.</div>")
      style 3 fill:#275c60,stroke:#4eb9aa,color:#ffffff
      35[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout, workspace<br />roots and explorer state,<br />preferences, language server<br />registrations, bucket<br />configuration, and project<br />settings with target preset,<br />pinned bundle, and artifact<br />references.</div>")]
      style 35 fill:#275c60,stroke:#d9a669,color:#ffffff
      36[("<div style='font-weight: bold'>Workspace Project and Folder Files</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local filesystem]</div><div style='font-size: 80%; margin-top:10px'>Contains selected projects,<br />source files, artifacts, and<br />Git worktrees and metadata<br />where present.</div>")]
      style 36 fill:#275c60,stroke:#1b4043,color:#ffffff
      37[("<div style='font-weight: bold'>Local Emulator Bundle Store</div><div style='font-size: 70%; margin-top: 0px'>[Container: Per-user filesystem]</div><div style='font-size: 80%; margin-top:10px'>Holds verified, versioned<br />emulator archives and<br />expanded binaries, bindings,<br />install receipts, and the<br />last valid bucket metadata<br />for offline use.</div>")]
      style 37 fill:#275c60,stroke:#d9a669,color:#ffffff
      38("<div style='font-weight: bold'>MCP Stdio Bridge</div><div style='font-size: 70%; margin-top: 0px'>[Container: .NET, ModelContextProtocol]</div><div style='font-size: 80%; margin-top:10px'>Launched by CLI clients to<br />attach MCP tools to the<br />selected running Retro IDE<br />instance.</div>")
      style 38 fill:#235c49,stroke:#184033,color:#ffffff
    end

    47-. "<div>Returns results and sends<br />diagnostics and workspace<br />requests</div><div style='font-size: 70%'>[JSON-RPC over stdio]</div>" .->3
    3-. "<div>Uses native Git for<br />repository transfer and<br />remote updates</div><div style='font-size: 70%'>[HTTPS or SSH]</div>" .->46
    3-. "<div>Runs the configured build and<br />collects diagnostics and<br />outputs</div><div style='font-size: 70%'>[Configured process]</div>" .->42
    3-. "<div>Starts or attaches a<br />configured scoped agent</div><div style='font-size: 70%'>[Configured process and MCP stdio where supported]</div>" .->43
    43-. "<div>Discovers and invokes IDE<br />tools on the selected<br />workbench</div><div style='font-size: 70%'>[MCP Streamable HTTP on loopback]</div>" .->3
    43-. "<div>Discovers and invokes IDE<br />tools through the CLI<br />attachment</div><div style='font-size: 70%'>[MCP stdio]</div>" .->38
    38-. "<div>Attaches to the same<br />registered IDE instance with<br />the client's granted context</div><div style='font-size: 70%'></div>" .->3
    43-. "<div>Uses the scoped UAE MCP<br />boundary when available</div><div style='font-size: 70%'>[Planned MCP]</div>" .->39
    3-. "<div>Fetches configured Git<br />sources and reads versioned<br />manifests</div><div style='font-size: 70%'>[Git and JSON]</div>" .->44
    3-. "<div>Downloads the archive named<br />for the compatible host<br />target</div><div style='font-size: 70%'>[HTTPS]</div>" .->45
    3-. "<div>Installs verified files and<br />receipts atomically and<br />caches valid catalog metadata</div><div style='font-size: 70%'></div>" .->37
    3-. "<div>Launches or attaches through<br />UAE control when a<br />desktop-facing bridge is<br />available</div><div style='font-size: 70%'>[Planned UAE control bridge]</div>" .->39
    3-. "<div>Starts x64sc and exchanges<br />supported debugger commands<br />and events</div><div style='font-size: 70%'>[Local process and loopback binary monitor]</div>" .->40
    3-. "<div>Attaches to a configured host<br />and uses its published<br />session services</div><div style='font-size: 70%'>[gRPC]</div>" .->41
    41-. "<div>Returns session data and<br />streams available events and<br />frames</div><div style='font-size: 70%'>[gRPC]</div>" .->3
    1-. "<div>Works with projects,<br />documents, and docked tools</div><div style='font-size: 70%'></div>" .->3
    3-. "<div>Reads and writes workspace<br />settings and layouts through<br />handlers</div><div style='font-size: 70%'>[Local files]</div>" .->35
    3-. "<div>Resolves workspace roots,<br />enumerates directories, and<br />opens the selected files</div><div style='font-size: 70%'>[Local filesystem]</div>" .->36
    3-. "<div>Starts and manages server<br />processes, synchronizes<br />documents, and sends<br />negotiated LSP requests</div><div style='font-size: 70%'>[JSON-RPC over stdio]</div>" .->47

  end
```

### Desktop components

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-DesktopComponents.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Component View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    42("<div style='font-weight: bold'>Project Build Toolchain</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Operator-configured compiler,<br />assembler, or build task that<br />produces artifacts and<br />diagnostics for the current<br />project.</div>")
    style 42 fill:#57636b,stroke:#3c454a,color:#ffffff
    43("<div style='font-weight: bold'>Configured CLI or Desktop Agent</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Uses available scoped MCP<br />resources and commands; its<br />lifetime is independent of<br />the emulator session.</div>")
    style 43 fill:#57636b,stroke:#3c454a,color:#ffffff
    44("<div style='font-weight: bold'>Emulator Bucket Repositories</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Configured Git sources<br />publish per-emulator JSON<br />manifests pointing to<br />versioned release archives.</div>")
    style 44 fill:#57636b,stroke:#3c454a,color:#ffffff
    45("<div style='font-weight: bold'>Emulator Release Artifact Hosting</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts the versioned platform<br />archives referenced by the<br />bucket manifests.</div>")
    style 45 fill:#57636b,stroke:#3c454a,color:#ffffff
    46("<div style='font-weight: bold'>Git Remotes</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts workspace repositories<br />for clone, fetch, pull, and<br />push using the user's<br />configured Git<br />authentication.</div>")
    style 46 fill:#57636b,stroke:#3c454a,color:#ffffff
    47("<div style='font-weight: bold'>Configured Language Servers</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Installed processes such as<br />clangd and rust-analyzer that<br />supply language analysis<br />through negotiated LSP<br />features.</div>")
    style 47 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        12("<div style='font-weight: bold'>Editor Tab ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>One observable IView per<br />editor tab. The ViewModel<br />defines the public MCP<br />context for its workspace,<br />document, view key, and<br />revision.</div>")
        style 12 fill:#275c60,stroke:#d9a669,color:#ffffff
        13("<div style='font-weight: bold'>Language Services</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET, LSP JSON-RPC client]</div><div style='font-size: 80%; margin-top:10px'>Manages configured language<br />server sessions by workspace<br />and language. Synchronizes<br />versioned editor buffers,<br />negotiates capabilities, and<br />correlates completion,<br />navigation, diagnostics, and<br />edits.</div>")
        style 13 fill:#275c60,stroke:#d9a669,color:#ffffff
        14("<div style='font-weight: bold'>Project Explorer</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Dockable tree of project and<br />folder roots. Loads children<br />on demand, shows changes, and<br />offers Open and Reveal<br />commands for the active<br />workspace.</div>")
        style 14 fill:#275c60,stroke:#d9a669,color:#ffffff
        15("<div style='font-weight: bold'>Source Control</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Dockable repository and<br />worktree view for status,<br />diffs, staging, history,<br />branches, remotes, and<br />conflict workflows. Binds<br />registered Git commands.</div>")
        style 15 fill:#275c60,stroke:#d9a669,color:#ffffff
        16("<div style='font-weight: bold'>Git Service</div><div style='font-size: 70%; margin-top: 0px'>[Component: Native Git CLI]</div><div style='font-size: 80%; margin-top:10px'>Runs native Git for a<br />captured repository and<br />worktree. Projects status and<br />diffs, dispatches mutations<br />in context, and reports Git<br />outcomes and operation state.</div>")
        style 16 fill:#275c60,stroke:#d9a669,color:#ffffff
        17("<div style='font-weight: bold'>Integrated Terminal</div><div style='font-size: 70%; margin-top: 0px'>[Component: Interactive terminal]</div><div style='font-size: 80%; margin-top:10px'>Opens an interactive shell in<br />the selected repository or<br />worktree for advanced Git<br />commands and extensions.</div>")
        style 17 fill:#275c60,stroke:#d9a669,color:#ffffff
        18("<div style='font-weight: bold'>Source Editor</div><div style='font-size: 70%; margin-top: 0px'>[Component: AvaloniaEdit.TextEditor]</div><div style='font-size: 80%; margin-top:10px'>Renders the per-tab buffer,<br />caret, selection, undo<br />history, highlighting,<br />diagnostics links, and<br />breakpoint markers. Keeps<br />document and debugger<br />commands on the registered<br />view's dispatch path.</div>")
        style 18 fill:#275c60,stroke:#d9a669,color:#ffffff
        19("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 19 fill:#235c49,stroke:#184033,color:#ffffff
        20("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 20 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        21("<div style='font-weight: bold'>Project and Launch Workflow</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Selects the target preset,<br />runs the configured build,<br />opens source diagnostics, and<br />launches or attaches after a<br />successful build.</div>")
        style 21 fill:#275c60,stroke:#d9a669,color:#ffffff
        22("<div style='font-weight: bold'>Session Coordinator</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Opens a versioned adapter<br />session, owns its lifetime<br />and bundle lease, routes<br />typed capability requests,<br />and projects state, control<br />events, and bounded media<br />streams.</div>")
        style 22 fill:#275c60,stroke:#d9a669,color:#ffffff
        23("<div style='font-weight: bold'>Emulation and Replay View</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Presents video, input<br />capture, host volume, and<br />available frame capture. A<br />seekable recording drives the<br />replay playhead; live<br />emulation shows elapsed time.</div>")
        style 23 fill:#275c60,stroke:#d9a669,color:#ffffff
        24("<div style='font-weight: bold'>Debugger and Guest Inspectors</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Displays target-aware<br />registers, address spaces,<br />disassembly, source,<br />breakpoints, console, logs,<br />and optional guest tools.<br />Keeps raw views available<br />when symbols or guest<br />features are unavailable.</div>")
        style 24 fill:#275c60,stroke:#d9a669,color:#ffffff
        25("<div style='font-weight: bold'>Media, Tests, and Diagnostics</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Presents media and snapshot<br />workflows, test results,<br />operation progress, and<br />failure evidence with<br />adapter-provided identity and<br />compatibility.</div>")
        style 25 fill:#275c60,stroke:#d9a669,color:#ffffff
        26("<div style='font-weight: bold'>Agent Session and Activity</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Presents agent launch and<br />attach commands, scoped<br />operations, denials,<br />transport failures, and<br />reattachment state.</div>")
        style 26 fill:#275c60,stroke:#d9a669,color:#ffffff
        27("<div style='font-weight: bold'>Agent Gateway</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET and MCP]</div><div style='font-size: 80%; margin-top:10px'>Handles configured process<br />launch and attach for<br />authorized agent workflows.</div>")
        style 27 fill:#275c60,stroke:#d9a669,color:#ffffff
        28("<div style='font-weight: bold'>Retro IDE MCP Host</div><div style='font-size: 70%; margin-top: 0px'>[Component: Official MCP C# SDK, Microsoft.Extensions.Hosting, ASP.NET Core]</div><div style='font-size: 80%; margin-top:10px'>Exposes tools for every<br />supported IDE feature.<br />Generates context schemas<br />from the declared public<br />ViewModel members, validates<br />scope and live context, and<br />uses shared CQRS dispatch.</div>")
        style 28 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        29("<div style='font-weight: bold'>Emulators Management View</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Browses buckets, compatible<br />releases, and installed<br />versions. Presents refresh,<br />install, update, rollback,<br />and remove actions and their<br />outcomes.</div>")
        style 29 fill:#275c60,stroke:#d9a669,color:#ffffff
        30("<div style='font-weight: bold'>Emulator Bundle Manager</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET, Git, JSON, SHA-256]</div><div style='font-size: 80%; margin-top:10px'>Reads Git bucket manifests at<br />a recorded commit, selects a<br />compatible host target,<br />verifies release archives,<br />and installs immutable<br />bundles with receipts.</div>")
        style 30 fill:#275c60,stroke:#d9a669,color:#ffffff
        31("<div style='font-weight: bold'>Adapter Catalog and Host Contract</div><div style='font-size: 70%; margin-top: 0px'>[Component: Versioned .NET contracts]</div><div style='font-size: 80%; margin-top:10px'>Loads the selected installed<br />binding and its factory.<br />Defines .NET session<br />identity, version<br />negotiation, capability<br />ports, typed results,<br />resumable events, and<br />separate media streams.</div>")
        style 31 fill:#275c60,stroke:#d9a669,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm and typed .NET requests]</div><div style='font-size: 80%; margin-top:10px'>Registers typed IDE commands<br />and queries with stable IDs<br />and required capabilities.<br />Pairs UI commands with<br />Toolkit bindings and<br />localized metadata. Supplies<br />the MCP tool registry.</div>")
        style 5 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        6("<div style='font-weight: bold'>Localization Service</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET localization]</div><div style='font-size: 80%; margin-top:10px'>Resolves typed text and image<br />slugs through exact locale,<br />parent locales, and bundled<br />English. Formats messages and<br />refreshes workbench<br />presentation when the UI<br />culture changes.</div>")
        style 6 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        7[("<div style='font-weight: bold'>Locale Catalogs</div><div style='font-size: 70%; margin-top: 0px'>[Component: BCP 47 locale tags]</div><div style='font-size: 80%; margin-top:10px'>Supplies versioned catalogs<br />of strings, message patterns,<br />and local SVG or PNG<br />resources. Includes the<br />bundled default catalog and<br />validated language packs.</div>")]
        style 7 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        9("<div style='font-weight: bold'>Document Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch for editor<br />views that register directly<br />with it. Receives their<br />events, dispatches typed<br />document requests through the<br />shared CQRS entry point, and<br />delivers results to the<br />originating tab.</div>")
        style 9 fill:#275c60,stroke:#d9a669,color:#ffffff
      end

      35[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout, workspace<br />roots and explorer state,<br />preferences, language server<br />registrations, bucket<br />configuration, and project<br />settings with target preset,<br />pinned bundle, and artifact<br />references.</div>")]
      style 35 fill:#275c60,stroke:#d9a669,color:#ffffff
      36[("<div style='font-weight: bold'>Workspace Project and Folder Files</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local filesystem]</div><div style='font-size: 80%; margin-top:10px'>Contains selected projects,<br />source files, artifacts, and<br />Git worktrees and metadata<br />where present.</div>")]
      style 36 fill:#275c60,stroke:#1b4043,color:#ffffff
      37[("<div style='font-weight: bold'>Local Emulator Bundle Store</div><div style='font-size: 70%; margin-top: 0px'>[Container: Per-user filesystem]</div><div style='font-size: 80%; margin-top:10px'>Holds verified, versioned<br />emulator archives and<br />expanded binaries, bindings,<br />install receipts, and the<br />last valid bucket metadata<br />for offline use.</div>")]
      style 37 fill:#275c60,stroke:#d9a669,color:#ffffff
      38("<div style='font-weight: bold'>MCP Stdio Bridge</div><div style='font-size: 70%; margin-top: 0px'>[Container: .NET, ModelContextProtocol]</div><div style='font-size: 80%; margin-top:10px'>Launched by CLI clients to<br />attach MCP tools to the<br />selected running Retro IDE<br />instance.</div>")
      style 38 fill:#235c49,stroke:#184033,color:#ffffff
    end

    13-. "<div>Routes typed<br />server-originated edits and<br />diagnostics through the main<br />MVC controller</div><div style='font-size: 70%'></div>" .->8
    10-. "<div>Opens an interactive terminal<br />for the selected workspace<br />context</div><div style='font-size: 70%'></div>" .->17
    16-. "<div>Reads or updates the selected<br />worktree, index, refs, and<br />Git objects</div><div style='font-size: 70%'></div>" .->36
    16-. "<div>Uses native Git for<br />repository transfer and<br />remote updates</div><div style='font-size: 70%'>[HTTPS or SSH]</div>" .->46
    17-. "<div>Runs the user's shell in the<br />selected worktree</div><div style='font-size: 70%'></div>" .->36
    22-. "<div>Publishes normalized session<br />state and capability changes</div><div style='font-size: 70%'></div>" .->20
    22-. "<div>Supplies negotiated media<br />streams independently of<br />control traffic</div><div style='font-size: 70%'></div>" .->23
    4-. "<div>Opens the Emulation document</div><div style='font-size: 70%'></div>" .->23
    4-. "<div>Opens debugging and console<br />tools</div><div style='font-size: 70%'></div>" .->24
    4-. "<div>Opens media, snapshot, test,<br />and diagnostic panels</div><div style='font-size: 70%'></div>" .->25
    4-. "<div>Opens the scoped agent<br />activity view</div><div style='font-size: 70%'></div>" .->26
    4-. "<div>Opens the Emulators manager</div><div style='font-size: 70%'></div>" .->29
    29-. "<div>Binds bundle management<br />actions to registered<br />commands</div><div style='font-size: 70%'></div>" .->5
    21-. "<div>Loads project configuration<br />and target presets</div><div style='font-size: 70%'>[Local files]</div>" .->35
    21-. "<div>Runs the configured build and<br />collects diagnostics and<br />outputs</div><div style='font-size: 70%'>[Configured process]</div>" .->42
    21-. "<div>Requests launch or attach<br />using resolved artifacts</div><div style='font-size: 70%'></div>" .->22
    23-. "<div>Binds registered views for<br />selected-session media and<br />input requests</div><div style='font-size: 70%'></div>" .->11
    24-. "<div>Binds registered views for<br />debugger queries and commands</div><div style='font-size: 70%'></div>" .->11
    25-. "<div>Binds registered views for<br />media, snapshot, test, and<br />diagnostic requests</div><div style='font-size: 70%'></div>" .->11
    26-. "<div>Binds registered views for<br />scoped agent requests</div><div style='font-size: 70%'></div>" .->11
    27-. "<div>Starts or attaches a<br />configured scoped agent</div><div style='font-size: 70%'>[Configured process and MCP stdio where supported]</div>" .->43
    43-. "<div>Discovers and invokes IDE<br />tools on the selected<br />workbench</div><div style='font-size: 70%'>[MCP Streamable HTTP on loopback]</div>" .->28
    43-. "<div>Discovers and invokes IDE<br />tools through the CLI<br />attachment</div><div style='font-size: 70%'>[MCP stdio]</div>" .->38
    38-. "<div>Attaches to the same<br />registered IDE instance with<br />the client's granted context</div><div style='font-size: 70%'></div>" .->28
    28-. "<div>Builds tool schemas for the<br />registered IDE features</div><div style='font-size: 70%'></div>" .->5
    28-. "<div>Uses the declared ViewModel<br />context contracts for scoped<br />tool requests</div><div style='font-size: 70%'></div>" .->11
    28-. "<div>Reads and resolves the public<br />editor ViewModel context<br />snapshot</div><div style='font-size: 70%'></div>" .->12
    28-. "<div>Submits the authorized typed<br />request with workspace and<br />target context</div><div style='font-size: 70%'></div>" .->8
    8-. "<div>Returns the typed result for<br />the originating tool<br />invocation</div><div style='font-size: 70%'></div>" .->28
    28-. "<div>Returns structured tool<br />results and supported<br />progress</div><div style='font-size: 70%'>[MCP]</div>" .->43
    22-. "<div>Resolves the selected adapter<br />and invokes normalized<br />operations</div><div style='font-size: 70%'></div>" .->31
    31-. "<div>Exposes the negotiated<br />session and optional<br />capability ports</div><div style='font-size: 70%'></div>" .->22
    30-. "<div>Fetches configured Git<br />sources and reads versioned<br />manifests</div><div style='font-size: 70%'>[Git and JSON]</div>" .->44
    30-. "<div>Downloads the archive named<br />for the compatible host<br />target</div><div style='font-size: 70%'>[HTTPS]</div>" .->45
    30-. "<div>Installs verified files and<br />receipts atomically and<br />caches valid catalog metadata</div><div style='font-size: 70%'></div>" .->37
    31-. "<div>Reads the project's pinned<br />bundle version and manifest<br />revision</div><div style='font-size: 70%'></div>" .->35
    31-. "<div>Resolves verified local entry<br />points and holds the selected<br />version for the session</div><div style='font-size: 70%'></div>" .->37
    1-. "<div>Works with projects,<br />documents, and docked tools</div><div style='font-size: 70%'></div>" .->4
    1-. "<div>Views and operates the<br />selected Emulation tab</div><div style='font-size: 70%'></div>" .->23
    1-. "<div>Edits source in the selected<br />document tab</div><div style='font-size: 70%'></div>" .->18
    4-. "<div>Reads descriptors and binds<br />menus, command bars, and<br />shortcuts to the same<br />predefined command</div><div style='font-size: 70%'>[ICommand]</div>" .->5
    4-. "<div>Observes logical interaction<br />blocks and presents the<br />native wait cursor over<br />affected UI</div><div style='font-size: 70%'></div>" .->20
    4-. "<div>Resolves labels, accessible<br />names, and icon slugs for<br />rendering</div><div style='font-size: 70%'></div>" .->6
    6-. "<div>Observes the current<br />presentation culture</div><div style='font-size: 70%'></div>" .->20
    6-. "<div>Finds typed resources using<br />the locale fallback chain</div><div style='font-size: 70%'></div>" .->7
    6-. "<div>Notifies open windows to<br />refresh localized<br />presentation</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>Binds to the registered<br />workspace, document, and tool<br />ViewModels</div><div style='font-size: 70%'>[Avalonia bindings]</div>" .->11
    4-. "<div>Binds the active editor tab<br />and its scoped command<br />instances</div><div style='font-size: 70%'>[Avalonia tabbed MDI]</div>" .->12
    4-. "<div>Hosts the AvaloniaEdit<br />control in each source tab</div><div style='font-size: 70%'></div>" .->18
    4-. "<div>Opens the dockable workspace<br />project and folder tree</div><div style='font-size: 70%'></div>" .->14
    14-. "<div>Binds explorer state, file<br />status decorations, and tree<br />requests through its<br />registered IView</div><div style='font-size: 70%'></div>" .->11
    4-. "<div>Opens the dockable Git Source<br />Control pane</div><div style='font-size: 70%'></div>" .->15
    15-. "<div>Binds Git commands for the<br />selected repository and<br />worktree</div><div style='font-size: 70%'></div>" .->5
    18-. "<div>Binds the document buffer and<br />source location, and raises<br />scoped editor commands</div><div style='font-size: 70%'></div>" .->12
    11-. "<div>Register directly and raise<br />CommandRequested with the<br />request ID and captured<br />context, or request an<br />explicit query</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>Owns view registrations and<br />attaches or detaches the<br />command request handler</div><div style='font-size: 70%'></div>" .->11
    12-. "<div>Register directly and raise<br />document command requests<br />with the captured document ID</div><div style='font-size: 70%'>[IView events]</div>" .->9
    9-. "<div>Owns editor view<br />registrations and attaches or<br />detaches the command request<br />handler</div><div style='font-size: 70%'></div>" .->12
    9-. "<div>Executes the selected typed<br />document request through the<br />shared CQRS entry point</div><div style='font-size: 70%'></div>" .->8
    8-. "<div>Schedules delivery for the<br />request and originating<br />registration</div><div style='font-size: 70%'></div>" .->19
    9-. "<div>Schedules document results<br />for the originating editor<br />registration</div><div style='font-size: 70%'></div>" .->19
    19-. "<div>Invokes the result callback<br />on the original registered<br />view on the UI thread</div><div style='font-size: 70%'></div>" .->11
    19-. "<div>Invokes the document owner's<br />result callback on the<br />original editor view</div><div style='font-size: 70%'></div>" .->12
    11-. "<div>Observe model state and<br />expose it to the view</div><div style='font-size: 70%'></div>" .->20
    12-. "<div>Project document state into<br />editor tabs</div><div style='font-size: 70%'></div>" .->20
    5-. "<div>Reads handler-published<br />eligibility and invalidates<br />CanExecute when it changes</div><div style='font-size: 70%'></div>" .->20
    5-. "<div>Raises CommandRequested on<br />the originating view and<br />awaits asynchronous<br />completion</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    5-. "<div>Raises the scoped document<br />command on the originating<br />editor tab</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->12
    8-. "<div>Dispatches a typed command or<br />query in its captured<br />workspace context</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>Reads state for queries;<br />commands publish progress,<br />interaction blocks, and<br />outcomes</div><div style='font-size: 70%'></div>" .->20
    10-. "<div>Reads and writes workspace<br />settings and layouts through<br />handlers</div><div style='font-size: 70%'>[Local files]</div>" .->35
    10-. "<div>Resolves workspace roots,<br />enumerates directories, and<br />opens the selected files</div><div style='font-size: 70%'>[Local filesystem]</div>" .->36
    10-. "<div>Invokes build and<br />debug-launch handlers</div><div style='font-size: 70%'></div>" .->21
    10-. "<div>Invokes session, debugger,<br />media, and diagnostics<br />handlers</div><div style='font-size: 70%'></div>" .->22
    10-. "<div>Invokes configured agent<br />launch or attach</div><div style='font-size: 70%'></div>" .->27
    10-. "<div>Invokes repository refresh<br />and emulator bundle lifecycle<br />handlers</div><div style='font-size: 70%'></div>" .->30
    10-. "<div>Dispatches typed Git requests<br />for the captured repository<br />and worktree</div><div style='font-size: 70%'></div>" .->16
    10-. "<div>Dispatches language queries<br />and document synchronization<br />for the captured editor<br />context</div><div style='font-size: 70%'></div>" .->13
    13-. "<div>Resolves configured server<br />registration and workspace<br />language settings</div><div style='font-size: 70%'></div>" .->35
    13-. "<div>Starts and manages server<br />processes, synchronizes<br />documents, and sends<br />negotiated LSP requests</div><div style='font-size: 70%'>[JSON-RPC over stdio]</div>" .->47
    47-. "<div>Returns results and sends<br />diagnostics and workspace<br />requests</div><div style='font-size: 70%'>[JSON-RPC over stdio]</div>" .->13

  end
```

### Adapter components

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-AdapterComponents.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Component View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    39("<div style='font-weight: bold'>UAE Developer</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns the UAE40 profile,<br />control service, isolated<br />worker and UAE-specific<br />protocol and diagnostics. The<br />desktop-facing interface is<br />pending.</div>")
    click 39 https://github.com/sharpninja/uae-developer "https://github.com/sharpninja/uae-developer"
    style 39 fill:#57636b,stroke:#3c454a,color:#ffffff
    40("<div style='font-weight: bold'>VICE</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External x64sc process and<br />Commodore 64 runtime. Its<br />binary monitor is the<br />documented debugger<br />interface.</div>")
    click 40 https://vice-emu.sourceforge.io/vice_2.html "https://vice-emu.sourceforge.io/vice_2.html"
    style 40 fill:#57636b,stroke:#3c454a,color:#ffffff
    41("<div style='font-weight: bold'>ViceSharp</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External .NET Commodore<br />emulator host with published<br />gRPC contracts.</div>")
    click 41 https://github.com/sharpninja/vice-sharp "https://github.com/sharpninja/vice-sharp"
    style 41 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        21("<div style='font-weight: bold'>Project and Launch Workflow</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Selects the target preset,<br />runs the configured build,<br />opens source diagnostics, and<br />launches or attaches after a<br />successful build.</div>")
        style 21 fill:#275c60,stroke:#d9a669,color:#ffffff
        22("<div style='font-weight: bold'>Session Coordinator</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Opens a versioned adapter<br />session, owns its lifetime<br />and bundle lease, routes<br />typed capability requests,<br />and projects state, control<br />events, and bounded media<br />streams.</div>")
        style 22 fill:#275c60,stroke:#d9a669,color:#ffffff
        31("<div style='font-weight: bold'>Adapter Catalog and Host Contract</div><div style='font-size: 70%; margin-top: 0px'>[Component: Versioned .NET contracts]</div><div style='font-size: 80%; margin-top:10px'>Loads the selected installed<br />binding and its factory.<br />Defines .NET session<br />identity, version<br />negotiation, capability<br />ports, typed results,<br />resumable events, and<br />separate media streams.</div>")
        style 31 fill:#275c60,stroke:#d9a669,color:#ffffff
        32("<div style='font-weight: bold'>UAE Adapter</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET; desktop-facing transport pending]</div><div style='font-size: 80%; margin-top:10px'>Translates UAE40 profile and<br />session operations. Exposes<br />UAE-specific debugger data<br />through optional extensions.</div>")
        style 32 fill:#275c60,stroke:#d9a669,color:#ffffff
        33("<div style='font-weight: bold'>VICE Adapter</div><div style='font-size: 70%; margin-top: 0px'>[Component: Process and VICE binary monitor]</div><div style='font-size: 80%; margin-top:10px'>Launches the configured x64sc<br />executable and maps supported<br />C64 debugger operations from<br />the loopback binary monitor.<br />Video, audio, and input paths<br />need separate integration.</div>")
        style 33 fill:#275c60,stroke:#d9a669,color:#ffffff
        34("<div style='font-weight: bold'>ViceSharp Adapter</div><div style='font-size: 70%; margin-top: 0px'>[Component: ViceSharp gRPC contracts]</div><div style='font-size: 80%; margin-top:10px'>Attaches to a configured<br />ViceSharp host and maps<br />supported session, monitor,<br />media, video, input,<br />snapshot, and diagnostics<br />operations.</div>")
        style 34 fill:#275c60,stroke:#d9a669,color:#ffffff
      end

      35[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout, workspace<br />roots and explorer state,<br />preferences, language server<br />registrations, bucket<br />configuration, and project<br />settings with target preset,<br />pinned bundle, and artifact<br />references.</div>")]
      style 35 fill:#275c60,stroke:#d9a669,color:#ffffff
      37[("<div style='font-weight: bold'>Local Emulator Bundle Store</div><div style='font-size: 70%; margin-top: 0px'>[Container: Per-user filesystem]</div><div style='font-size: 80%; margin-top:10px'>Holds verified, versioned<br />emulator archives and<br />expanded binaries, bindings,<br />install receipts, and the<br />last valid bucket metadata<br />for offline use.</div>")]
      style 37 fill:#275c60,stroke:#d9a669,color:#ffffff
    end

    21-. "<div>Loads project configuration<br />and target presets</div><div style='font-size: 70%'>[Local files]</div>" .->35
    21-. "<div>Requests launch or attach<br />using resolved artifacts</div><div style='font-size: 70%'></div>" .->22
    22-. "<div>Resolves the selected adapter<br />and invokes normalized<br />operations</div><div style='font-size: 70%'></div>" .->31
    31-. "<div>Exposes the negotiated<br />session and optional<br />capability ports</div><div style='font-size: 70%'></div>" .->22
    31-. "<div>Reads the project's pinned<br />bundle version and manifest<br />revision</div><div style='font-size: 70%'></div>" .->35
    31-. "<div>Resolves verified local entry<br />points and holds the selected<br />version for the session</div><div style='font-size: 70%'></div>" .->37
    31-. "<div>Resolves UAE presets</div><div style='font-size: 70%'></div>" .->32
    31-. "<div>Resolves VICE presets</div><div style='font-size: 70%'></div>" .->33
    31-. "<div>Resolves ViceSharp presets</div><div style='font-size: 70%'></div>" .->34
    34-. "<div>Normalizes session state,<br />command outcomes, events, and<br />media streams</div><div style='font-size: 70%'></div>" .->31
    32-. "<div>Launches or attaches through<br />UAE control when a<br />desktop-facing bridge is<br />available</div><div style='font-size: 70%'>[Planned UAE control bridge]</div>" .->39
    33-. "<div>Starts x64sc and exchanges<br />supported debugger commands<br />and events</div><div style='font-size: 70%'>[Local process and loopback binary monitor]</div>" .->40
    34-. "<div>Attaches to a configured host<br />and uses its published<br />session services</div><div style='font-size: 70%'>[gRPC]</div>" .->41
    41-. "<div>Returns session data and<br />streams available events and<br />frames</div><div style='font-size: 70%'>[gRPC]</div>" .->34

  end
```

### Emulator bundle install

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-EmulatorBundleInstall.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    44("<div style='font-weight: bold'>Emulator Bucket Repositories</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Configured Git sources<br />publish per-emulator JSON<br />manifests pointing to<br />versioned release archives.</div>")
    style 44 fill:#57636b,stroke:#3c454a,color:#ffffff
    45("<div style='font-weight: bold'>Emulator Release Artifact Hosting</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts the versioned platform<br />archives referenced by the<br />bucket manifests.</div>")
    style 45 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        19("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 19 fill:#235c49,stroke:#184033,color:#ffffff
        20("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 20 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        22("<div style='font-weight: bold'>Session Coordinator</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Opens a versioned adapter<br />session, owns its lifetime<br />and bundle lease, routes<br />typed capability requests,<br />and projects state, control<br />events, and bounded media<br />streams.</div>")
        style 22 fill:#275c60,stroke:#d9a669,color:#ffffff
        29("<div style='font-weight: bold'>Emulators Management View</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Browses buckets, compatible<br />releases, and installed<br />versions. Presents refresh,<br />install, update, rollback,<br />and remove actions and their<br />outcomes.</div>")
        style 29 fill:#275c60,stroke:#d9a669,color:#ffffff
        30("<div style='font-weight: bold'>Emulator Bundle Manager</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET, Git, JSON, SHA-256]</div><div style='font-size: 80%; margin-top:10px'>Reads Git bucket manifests at<br />a recorded commit, selects a<br />compatible host target,<br />verifies release archives,<br />and installs immutable<br />bundles with receipts.</div>")
        style 30 fill:#275c60,stroke:#d9a669,color:#ffffff
        31("<div style='font-weight: bold'>Adapter Catalog and Host Contract</div><div style='font-size: 70%; margin-top: 0px'>[Component: Versioned .NET contracts]</div><div style='font-size: 80%; margin-top:10px'>Loads the selected installed<br />binding and its factory.<br />Defines .NET session<br />identity, version<br />negotiation, capability<br />ports, typed results,<br />resumable events, and<br />separate media streams.</div>")
        style 31 fill:#275c60,stroke:#d9a669,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm and typed .NET requests]</div><div style='font-size: 80%; margin-top:10px'>Registers typed IDE commands<br />and queries with stable IDs<br />and required capabilities.<br />Pairs UI commands with<br />Toolkit bindings and<br />localized metadata. Supplies<br />the MCP tool registry.</div>")
        style 5 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#4eb9aa,color:#ffffff
      end

      35[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout, workspace<br />roots and explorer state,<br />preferences, language server<br />registrations, bucket<br />configuration, and project<br />settings with target preset,<br />pinned bundle, and artifact<br />references.</div>")]
      style 35 fill:#275c60,stroke:#d9a669,color:#ffffff
      37[("<div style='font-weight: bold'>Local Emulator Bundle Store</div><div style='font-size: 70%; margin-top: 0px'>[Container: Per-user filesystem]</div><div style='font-size: 80%; margin-top:10px'>Holds verified, versioned<br />emulator archives and<br />expanded binaries, bindings,<br />install receipts, and the<br />last valid bucket metadata<br />for offline use.</div>")]
      style 37 fill:#275c60,stroke:#d9a669,color:#ffffff
    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    35[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout, workspace<br />roots and explorer state,<br />preferences, language server<br />registrations, bucket<br />configuration, and project<br />settings with target preset,<br />pinned bundle, and artifact<br />references.</div>")]
    style 35 fill:#275c60,stroke:#d9a669,color:#ffffff
    37[("<div style='font-weight: bold'>Local Emulator Bundle Store</div><div style='font-size: 70%; margin-top: 0px'>[Container: Per-user filesystem]</div><div style='font-size: 80%; margin-top:10px'>Holds verified, versioned<br />emulator archives and<br />expanded binaries, bindings,<br />install receipts, and the<br />last valid bucket metadata<br />for offline use.</div>")]
    style 37 fill:#275c60,stroke:#d9a669,color:#ffffff
    44("<div style='font-weight: bold'>Emulator Bucket Repositories</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Configured Git sources<br />publish per-emulator JSON<br />manifests pointing to<br />versioned release archives.</div>")
    style 44 fill:#57636b,stroke:#3c454a,color:#ffffff
    45("<div style='font-weight: bold'>Emulator Release Artifact Hosting</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts the versioned platform<br />archives referenced by the<br />bucket manifests.</div>")
    style 45 fill:#57636b,stroke:#3c454a,color:#ffffff

    1-. "<div>1. Open Emulators to install<br />a compatible version</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>2. Show available and<br />installed emulator versions</div><div style='font-size: 70%'></div>" .->29
    29-. "<div>3. Invoke Install for the<br />selected emulator bundle</div><div style='font-size: 70%'></div>" .->5
    5-. "<div>4. Raise the registered<br />installation request</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    11-. "<div>5. Submit the bundle and<br />version selection</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>6. Dispatch the typed bundle<br />installation command</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>7. Install the selected<br />bundle for this host</div><div style='font-size: 70%'></div>" .->30
    30-. "<div>8. Read the JSON manifest at<br />its recorded Git commit</div><div style='font-size: 70%'>[Git and JSON]</div>" .->44
    30-. "<div>9. Download the archive for<br />the compatible runtime<br />identifier</div><div style='font-size: 70%'>[HTTPS]</div>" .->45
    30-. "<div>10. Verify SHA-256 and<br />publish the staged bundle<br />with its receipt</div><div style='font-size: 70%'></div>" .->37
    10-. "<div>11. Publish the installation<br />outcome for Emulators</div><div style='font-size: 70%'></div>" .->20
    8-. "<div>12. Schedule the outcome for<br />the originating management<br />view</div><div style='font-size: 70%'></div>" .->19
    19-. "<div>13. Deliver the outcome on<br />the UI thread</div><div style='font-size: 70%'></div>" .->11
    22-. "<div>14. Resolve the selected<br />bundle when launching a<br />project</div><div style='font-size: 70%'></div>" .->31
    31-. "<div>15. Read the project version<br />and manifest revision</div><div style='font-size: 70%'></div>" .->35
    31-. "<div>16. Resolve and retain the<br />pinned installed entry points</div><div style='font-size: 70%'></div>" .->37

  end
```

### Emulator session contract

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-EmulatorSessionContract.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    41("<div style='font-weight: bold'>ViceSharp</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External .NET Commodore<br />emulator host with published<br />gRPC contracts.</div>")
    click 41 https://github.com/sharpninja/vice-sharp "https://github.com/sharpninja/vice-sharp"
    style 41 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        20("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 20 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        22("<div style='font-weight: bold'>Session Coordinator</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Opens a versioned adapter<br />session, owns its lifetime<br />and bundle lease, routes<br />typed capability requests,<br />and projects state, control<br />events, and bounded media<br />streams.</div>")
        style 22 fill:#275c60,stroke:#d9a669,color:#ffffff
        23("<div style='font-weight: bold'>Emulation and Replay View</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Presents video, input<br />capture, host volume, and<br />available frame capture. A<br />seekable recording drives the<br />replay playhead; live<br />emulation shows elapsed time.</div>")
        style 23 fill:#275c60,stroke:#d9a669,color:#ffffff
        31("<div style='font-weight: bold'>Adapter Catalog and Host Contract</div><div style='font-size: 70%; margin-top: 0px'>[Component: Versioned .NET contracts]</div><div style='font-size: 80%; margin-top:10px'>Loads the selected installed<br />binding and its factory.<br />Defines .NET session<br />identity, version<br />negotiation, capability<br />ports, typed results,<br />resumable events, and<br />separate media streams.</div>")
        style 31 fill:#275c60,stroke:#d9a669,color:#ffffff
        34("<div style='font-weight: bold'>ViceSharp Adapter</div><div style='font-size: 70%; margin-top: 0px'>[Component: ViceSharp gRPC contracts]</div><div style='font-size: 80%; margin-top:10px'>Attaches to a configured<br />ViceSharp host and maps<br />supported session, monitor,<br />media, video, input,<br />snapshot, and diagnostics<br />operations.</div>")
        style 34 fill:#275c60,stroke:#d9a669,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#4eb9aa,color:#ffffff
      end

    end

    41("<div style='font-weight: bold'>ViceSharp</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External .NET Commodore<br />emulator host with published<br />gRPC contracts.</div>")
    click 41 https://github.com/sharpninja/vice-sharp "https://github.com/sharpninja/vice-sharp"
    style 41 fill:#57636b,stroke:#3c454a,color:#ffffff

    8-. "<div>1. Dispatch the typed attach<br />request</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>2. Open the requested session<br />under its project context</div><div style='font-size: 70%'></div>" .->22
    22-. "<div>3. Load the pinned adapter<br />and negotiate the contract<br />version</div><div style='font-size: 70%'></div>" .->31
    31-. "<div>4. Open an attach session<br />using its configured endpoint</div><div style='font-size: 70%'></div>" .->34
    34-. "<div>5. Read host state and check<br />supported operations</div><div style='font-size: 70%'>[gRPC]</div>" .->41
    41-. "<div>6. Return the session state<br />and available features</div><div style='font-size: 70%'>[gRPC]</div>" .->34
    34-. "<div>7. Normalize backend state<br />and expose negotiated<br />capability ports</div><div style='font-size: 70%'></div>" .->31
    31-. "<div>8. Return session identity,<br />capabilities, and event<br />cursor</div><div style='font-size: 70%'></div>" .->22
    22-. "<div>9. Publish state and enable<br />supported actions</div><div style='font-size: 70%'></div>" .->20
    10-. "<div>10. Submit a scoped execution<br />command and observe its<br />correlated outcome</div><div style='font-size: 70%'></div>" .->22
    22-. "<div>11. Invoke the advertised<br />execution port</div><div style='font-size: 70%'></div>" .->31
    31-. "<div>12. Translate the typed<br />execution request</div><div style='font-size: 70%'></div>" .->34
    34-. "<div>13. Send the authorized gRPC<br />request</div><div style='font-size: 70%'>[gRPC]</div>" .->41
    41-. "<div>14. Return command status and<br />stream supported<br />notifications</div><div style='font-size: 70%'>[gRPC]</div>" .->34
    34-. "<div>15. Expose normalized results<br />and sequenced control events</div><div style='font-size: 70%'></div>" .->31
    31-. "<div>16. Return the operation<br />result and event updates</div><div style='font-size: 70%'></div>" .->22
    22-. "<div>17. Reconcile operation and<br />state revisions</div><div style='font-size: 70%'></div>" .->20
    22-. "<div>18. Deliver the selected<br />bounded video stream<br />separately from control<br />events</div><div style='font-size: 70%'></div>" .->23

  end
```

### Command dispatch

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-CommandDispatch.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    42("<div style='font-weight: bold'>Project Build Toolchain</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Operator-configured compiler,<br />assembler, or build task that<br />produces artifacts and<br />diagnostics for the current<br />project.</div>")
    style 42 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        19("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 19 fill:#235c49,stroke:#184033,color:#ffffff
        20("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 20 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        21("<div style='font-weight: bold'>Project and Launch Workflow</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Selects the target preset,<br />runs the configured build,<br />opens source diagnostics, and<br />launches or attaches after a<br />successful build.</div>")
        style 21 fill:#275c60,stroke:#d9a669,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm and typed .NET requests]</div><div style='font-size: 80%; margin-top:10px'>Registers typed IDE commands<br />and queries with stable IDs<br />and required capabilities.<br />Pairs UI commands with<br />Toolkit bindings and<br />localized metadata. Supplies<br />the MCP tool registry.</div>")
        style 5 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#4eb9aa,color:#ffffff
      end

    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    42("<div style='font-weight: bold'>Project Build Toolchain</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Operator-configured compiler,<br />assembler, or build task that<br />produces artifacts and<br />diagnostics for the current<br />project.</div>")
    style 42 fill:#57636b,stroke:#3c454a,color:#ffffff

    1-. "<div>1. Choose Build Project from<br />the menu, from the command<br />bar, or with its shortcut</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>2. Execute the shared Build<br />Project AsyncRelayCommand</div><div style='font-size: 70%'>[ICommand]</div>" .->5
    5-. "<div>3. Raise CommandRequested on<br />the originating registered<br />view</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    11-. "<div>4. Deliver request ID,<br />ViewKey, and captured context<br />to the registered subscriber</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>5. Dispatch the typed Build<br />Project request</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>6. Recheck context and<br />publish the pending operation</div><div style='font-size: 70%'></div>" .->20
    10-. "<div>7. Run the registered<br />build-only handler</div><div style='font-size: 70%'></div>" .->21
    21-. "<div>8. Run the configured build<br />and collect diagnostics</div><div style='font-size: 70%'>[Configured process]</div>" .->42
    10-. "<div>9. Publish completion or<br />source diagnostics</div><div style='font-size: 70%'></div>" .->20
    8-. "<div>10. Schedule the correlated<br />result for the originating<br />registration</div><div style='font-size: 70%'></div>" .->19
    19-. "<div>11. Apply the result on the<br />UI thread if the originating<br />view is still registered</div><div style='font-size: 70%'></div>" .->11
    11-. "<div>12. Observe the updated build<br />output and diagnostics</div><div style='font-size: 70%'></div>" .->20
    4-. "<div>13. Render updated observable<br />properties</div><div style='font-size: 70%'>[Avalonia bindings]</div>" .->11

  end
```

### Workbench focus through UI and MCP

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-WorkbenchFocusParity.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    43("<div style='font-weight: bold'>Configured CLI or Desktop Agent</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Uses available scoped MCP<br />resources and commands; its<br />lifetime is independent of<br />the emulator session.</div>")
    style 43 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        19("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 19 fill:#235c49,stroke:#184033,color:#ffffff
        20("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 20 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        28("<div style='font-weight: bold'>Retro IDE MCP Host</div><div style='font-size: 70%; margin-top: 0px'>[Component: Official MCP C# SDK, Microsoft.Extensions.Hosting, ASP.NET Core]</div><div style='font-size: 80%; margin-top:10px'>Exposes tools for every<br />supported IDE feature.<br />Generates context schemas<br />from the declared public<br />ViewModel members, validates<br />scope and live context, and<br />uses shared CQRS dispatch.</div>")
        style 28 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm and typed .NET requests]</div><div style='font-size: 80%; margin-top:10px'>Registers typed IDE commands<br />and queries with stable IDs<br />and required capabilities.<br />Pairs UI commands with<br />Toolkit bindings and<br />localized metadata. Supplies<br />the MCP tool registry.</div>")
        style 5 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#4eb9aa,color:#ffffff
      end

      38("<div style='font-weight: bold'>MCP Stdio Bridge</div><div style='font-size: 70%; margin-top: 0px'>[Container: .NET, ModelContextProtocol]</div><div style='font-size: 80%; margin-top:10px'>Launched by CLI clients to<br />attach MCP tools to the<br />selected running Retro IDE<br />instance.</div>")
      style 38 fill:#235c49,stroke:#184033,color:#ffffff
    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    38("<div style='font-weight: bold'>MCP Stdio Bridge</div><div style='font-size: 70%; margin-top: 0px'>[Container: .NET, ModelContextProtocol]</div><div style='font-size: 80%; margin-top:10px'>Launched by CLI clients to<br />attach MCP tools to the<br />selected running Retro IDE<br />instance.</div>")
    style 38 fill:#235c49,stroke:#184033,color:#ffffff
    43("<div style='font-weight: bold'>Configured CLI or Desktop Agent</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Uses available scoped MCP<br />resources and commands; its<br />lifetime is independent of<br />the emulator session.</div>")
    style 43 fill:#57636b,stroke:#3c454a,color:#ffffff

    1-. "<div>1. Invoke Focus tool pane<br />using the menu, command bar,<br />or shortcut</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>2. Execute the shared<br />workbench.view.focus Toolkit<br />command</div><div style='font-size: 70%'>[ICommand]</div>" .->5
    5-. "<div>3. Capture tool ID and live<br />public workbench context</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    11-. "<div>4. Raise CommandRequested on<br />the registered view</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>5. Dispatch the typed focus<br />command</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>6. Focus the eligible<br />dockable and publish the new<br />revision</div><div style='font-size: 70%'></div>" .->20
    8-. "<div>7. Schedule the correlated<br />result</div><div style='font-size: 70%'></div>" .->19
    19-. "<div>8. Deliver to the originating<br />live registration</div><div style='font-size: 70%'></div>" .->11
    43-. "<div>9. Attach a CLI client with<br />the selected workbench<br />descriptor</div><div style='font-size: 70%'>[MCP stdio]</div>" .->38
    38-. "<div>10. Forward discovery and<br />calls over authenticated<br />loopback Streamable HTTP</div><div style='font-size: 70%'></div>" .->28
    43-. "<div>11. A desktop client may<br />invoke the same tools<br />directly over Streamable HTTP</div><div style='font-size: 70%'>[MCP Streamable HTTP on loopback]</div>" .->28
    28-. "<div>12. Discover the same focus<br />command and its public<br />context schema</div><div style='font-size: 70%'></div>" .->5
    28-. "<div>13. Submit<br />workbench_focus_tool with the<br />captured ViewModel context</div><div style='font-size: 70%'></div>" .->8
    8-. "<div>14. Validate scope, live<br />registration and revision on<br />the UI thread</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>15. Apply the same Dock focus<br />operation and publish the new<br />revision</div><div style='font-size: 70%'></div>" .->20
    8-. "<div>16. Return the correlated<br />outcome and new public<br />context snapshot</div><div style='font-size: 70%'></div>" .->28
    28-. "<div>17. Return the structured<br />tool result to the requesting<br />client</div><div style='font-size: 70%'>[MCP]</div>" .->43

  end
```

### MCP tool dispatch

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-McpToolDispatch.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    43("<div style='font-weight: bold'>Configured CLI or Desktop Agent</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Uses available scoped MCP<br />resources and commands; its<br />lifetime is independent of<br />the emulator session.</div>")
    style 43 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        12("<div style='font-weight: bold'>Editor Tab ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>One observable IView per<br />editor tab. The ViewModel<br />defines the public MCP<br />context for its workspace,<br />document, view key, and<br />revision.</div>")
        style 12 fill:#275c60,stroke:#d9a669,color:#ffffff
        20("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 20 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        28("<div style='font-weight: bold'>Retro IDE MCP Host</div><div style='font-size: 70%; margin-top: 0px'>[Component: Official MCP C# SDK, Microsoft.Extensions.Hosting, ASP.NET Core]</div><div style='font-size: 80%; margin-top:10px'>Exposes tools for every<br />supported IDE feature.<br />Generates context schemas<br />from the declared public<br />ViewModel members, validates<br />scope and live context, and<br />uses shared CQRS dispatch.</div>")
        style 28 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm and typed .NET requests]</div><div style='font-size: 80%; margin-top:10px'>Registers typed IDE commands<br />and queries with stable IDs<br />and required capabilities.<br />Pairs UI commands with<br />Toolkit bindings and<br />localized metadata. Supplies<br />the MCP tool registry.</div>")
        style 5 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#4eb9aa,color:#ffffff
      end

    end

    43("<div style='font-weight: bold'>Configured CLI or Desktop Agent</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Uses available scoped MCP<br />resources and commands; its<br />lifetime is independent of<br />the emulator session.</div>")
    style 43 fill:#57636b,stroke:#3c454a,color:#ffffff

    43-. "<div>1. Discover supported IDE<br />tools in the selected client<br />scope</div><div style='font-size: 70%'>[MCP Streamable HTTP on loopback]</div>" .->28
    28-. "<div>2. Read the registered editor<br />operation and its tool schema</div><div style='font-size: 70%'></div>" .->5
    28-. "<div>3. Read the public editor<br />ViewModel context for the<br />authorized client</div><div style='font-size: 70%'></div>" .->12
    28-. "<div>4. Return the workspace, view<br />key, document ID, and current<br />revision</div><div style='font-size: 70%'>[MCP]</div>" .->43
    43-. "<div>5. Call editor_apply_edits<br />with the returned ViewModel<br />context</div><div style='font-size: 70%'>[MCP Streamable HTTP on loopback]</div>" .->28
    28-. "<div>6. Resolve the live<br />registration and recheck the<br />expected revision</div><div style='font-size: 70%'></div>" .->12
    28-. "<div>7. Validate client scope and<br />submit the typed edit request</div><div style='font-size: 70%'></div>" .->8
    8-. "<div>8. Dispatch to the shared<br />document edit handler</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>9. Apply the validated edits<br />and publish the resulting<br />document state</div><div style='font-size: 70%'></div>" .->20
    12-. "<div>10. Observe the updated<br />document in the attached<br />editor</div><div style='font-size: 70%'></div>" .->20
    8-. "<div>11. Return the outcome and<br />new revision to the calling<br />client</div><div style='font-size: 70%'></div>" .->28
    28-. "<div>12. Deliver the structured<br />MCP tool result</div><div style='font-size: 70%'>[MCP]</div>" .->43

  end
```

### Tabbed document save

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-DocumentMdiSave.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        12("<div style='font-weight: bold'>Editor Tab ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>One observable IView per<br />editor tab. The ViewModel<br />defines the public MCP<br />context for its workspace,<br />document, view key, and<br />revision.</div>")
        style 12 fill:#275c60,stroke:#d9a669,color:#ffffff
        19("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 19 fill:#235c49,stroke:#184033,color:#ffffff
        20("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 20 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm and typed .NET requests]</div><div style='font-size: 80%; margin-top:10px'>Registers typed IDE commands<br />and queries with stable IDs<br />and required capabilities.<br />Pairs UI commands with<br />Toolkit bindings and<br />localized metadata. Supplies<br />the MCP tool registry.</div>")
        style 5 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        9("<div style='font-weight: bold'>Document Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch for editor<br />views that register directly<br />with it. Receives their<br />events, dispatches typed<br />document requests through the<br />shared CQRS entry point, and<br />delivers results to the<br />originating tab.</div>")
        style 9 fill:#275c60,stroke:#d9a669,color:#ffffff
      end

    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    12-. "<div>1. Register the editor tab<br />directly by ViewKey</div><div style='font-size: 70%'>[IView events]</div>" .->9
    9-. "<div>2. Subscribe as this view's<br />dispatch owner</div><div style='font-size: 70%'></div>" .->12
    1-. "<div>3. Invoke Save for the active<br />editor tab</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>4. Execute the shared Save<br />command for that tab</div><div style='font-size: 70%'>[ICommand]</div>" .->5
    5-. "<div>5. Raise CommandRequested on<br />the editor tab with its<br />captured document ID</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->12
    12-. "<div>6. Deliver the request to the<br />controller the tab registered<br />with</div><div style='font-size: 70%'>[IView events]</div>" .->9
    9-. "<div>7. Execute the typed Save<br />Document request through the<br />shared CQRS entry point</div><div style='font-size: 70%'></div>" .->8
    8-. "<div>8. Invoke the registered Save<br />Document handler</div><div style='font-size: 70%'></div>" .->10
    1-. "<div>9. Switch to another editor<br />tab while the save is pending</div><div style='font-size: 70%'></div>" .->4
    10-. "<div>10. Save the captured<br />document and publish the<br />outcome</div><div style='font-size: 70%'></div>" .->20
    9-. "<div>11. Schedule the correlated<br />outcome for the original<br />registration</div><div style='font-size: 70%'></div>" .->19
    19-. "<div>12. Deliver the result to the<br />same editor tab if its<br />registration is live</div><div style='font-size: 70%'></div>" .->12

  end
```

### Source editor workflow

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-SourceEditorWorkflow.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        12("<div style='font-weight: bold'>Editor Tab ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>One observable IView per<br />editor tab. The ViewModel<br />defines the public MCP<br />context for its workspace,<br />document, view key, and<br />revision.</div>")
        style 12 fill:#275c60,stroke:#d9a669,color:#ffffff
        18("<div style='font-weight: bold'>Source Editor</div><div style='font-size: 70%; margin-top: 0px'>[Component: AvaloniaEdit.TextEditor]</div><div style='font-size: 80%; margin-top:10px'>Renders the per-tab buffer,<br />caret, selection, undo<br />history, highlighting,<br />diagnostics links, and<br />breakpoint markers. Keeps<br />document and debugger<br />commands on the registered<br />view's dispatch path.</div>")
        style 18 fill:#275c60,stroke:#d9a669,color:#ffffff
        20("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 20 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        25("<div style='font-weight: bold'>Media, Tests, and Diagnostics</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Presents media and snapshot<br />workflows, test results,<br />operation progress, and<br />failure evidence with<br />adapter-provided identity and<br />compatibility.</div>")
        style 25 fill:#275c60,stroke:#d9a669,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#4eb9aa,color:#ffffff
      end

    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    4-. "<div>1. Show the build diagnostics</div><div style='font-size: 70%'></div>" .->25
    25-. "<div>2. Request navigation to the<br />diagnostic's project file and<br />line</div><div style='font-size: 70%'></div>" .->11
    11-. "<div>3. Raise the source<br />navigation command on the<br />registered diagnostics view</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>4. Resolve the source<br />location and dispatch the<br />open or select request</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>5. Publish the selected<br />document and source location</div><div style='font-size: 70%'></div>" .->20
    12-. "<div>6. Observe the selected<br />document and location</div><div style='font-size: 70%'></div>" .->20
    4-. "<div>7. Open or select the editor<br />tab</div><div style='font-size: 70%'></div>" .->18
    18-. "<div>8. Reveal the file and source<br />range in AvaloniaEdit</div><div style='font-size: 70%'></div>" .->12
    1-. "<div>9. Edit the source in its<br />independent tab buffer</div><div style='font-size: 70%'></div>" .->18

  end
```

### Language server completion

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-LanguageServerCompletion.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    47("<div style='font-weight: bold'>Configured Language Servers</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Installed processes such as<br />clangd and rust-analyzer that<br />supply language analysis<br />through negotiated LSP<br />features.</div>")
    style 47 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        12("<div style='font-weight: bold'>Editor Tab ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>One observable IView per<br />editor tab. The ViewModel<br />defines the public MCP<br />context for its workspace,<br />document, view key, and<br />revision.</div>")
        style 12 fill:#275c60,stroke:#d9a669,color:#ffffff
        13("<div style='font-weight: bold'>Language Services</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET, LSP JSON-RPC client]</div><div style='font-size: 80%; margin-top:10px'>Manages configured language<br />server sessions by workspace<br />and language. Synchronizes<br />versioned editor buffers,<br />negotiates capabilities, and<br />correlates completion,<br />navigation, diagnostics, and<br />edits.</div>")
        style 13 fill:#275c60,stroke:#d9a669,color:#ffffff
        18("<div style='font-weight: bold'>Source Editor</div><div style='font-size: 70%; margin-top: 0px'>[Component: AvaloniaEdit.TextEditor]</div><div style='font-size: 80%; margin-top:10px'>Renders the per-tab buffer,<br />caret, selection, undo<br />history, highlighting,<br />diagnostics links, and<br />breakpoint markers. Keeps<br />document and debugger<br />commands on the registered<br />view's dispatch path.</div>")
        style 18 fill:#275c60,stroke:#d9a669,color:#ffffff
        19("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 19 fill:#235c49,stroke:#184033,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        9("<div style='font-weight: bold'>Document Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch for editor<br />views that register directly<br />with it. Receives their<br />events, dispatches typed<br />document requests through the<br />shared CQRS entry point, and<br />delivers results to the<br />originating tab.</div>")
        style 9 fill:#275c60,stroke:#d9a669,color:#ffffff
      end

    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    47("<div style='font-weight: bold'>Configured Language Servers</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Installed processes such as<br />clangd and rust-analyzer that<br />supply language analysis<br />through negotiated LSP<br />features.</div>")
    style 47 fill:#57636b,stroke:#3c454a,color:#ffffff

    1-. "<div>1. Request completion while<br />editing an unsaved document</div><div style='font-size: 70%'></div>" .->18
    18-. "<div>2. Capture the document<br />version and caret</div><div style='font-size: 70%'></div>" .->12
    12-. "<div>3. Dispatch the completion<br />request from the registered<br />editor</div><div style='font-size: 70%'>[IView events]</div>" .->9
    9-. "<div>4. Submit the typed request<br />through the shared CQRS entry<br />point</div><div style='font-size: 70%'></div>" .->8
    8-. "<div>5. Invoke the language<br />completion query</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>6. Use the negotiated<br />completion capability for<br />this document</div><div style='font-size: 70%'></div>" .->13
    13-. "<div>7. Synchronize unsaved<br />changes and request<br />completion</div><div style='font-size: 70%'>[JSON-RPC over stdio]</div>" .->47
    47-. "<div>8. Return completion items<br />for the correlated request</div><div style='font-size: 70%'>[JSON-RPC over stdio]</div>" .->13
    9-. "<div>9. Schedule completion for<br />the captured editor and<br />document version</div><div style='font-size: 70%'></div>" .->19
    19-. "<div>10. Present completions in<br />the originating editor if the<br />version still matches</div><div style='font-size: 70%'></div>" .->12

  end
```

### Workspace explorer workflow

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-WorkspaceExplorerOpen.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        14("<div style='font-weight: bold'>Project Explorer</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Dockable tree of project and<br />folder roots. Loads children<br />on demand, shows changes, and<br />offers Open and Reveal<br />commands for the active<br />workspace.</div>")
        style 14 fill:#275c60,stroke:#d9a669,color:#ffffff
        18("<div style='font-weight: bold'>Source Editor</div><div style='font-size: 70%; margin-top: 0px'>[Component: AvaloniaEdit.TextEditor]</div><div style='font-size: 80%; margin-top:10px'>Renders the per-tab buffer,<br />caret, selection, undo<br />history, highlighting,<br />diagnostics links, and<br />breakpoint markers. Keeps<br />document and debugger<br />commands on the registered<br />view's dispatch path.</div>")
        style 18 fill:#275c60,stroke:#d9a669,color:#ffffff
        20("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 20 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#4eb9aa,color:#ffffff
      end

      36[("<div style='font-weight: bold'>Workspace Project and Folder Files</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local filesystem]</div><div style='font-size: 80%; margin-top:10px'>Contains selected projects,<br />source files, artifacts, and<br />Git worktrees and metadata<br />where present.</div>")]
      style 36 fill:#275c60,stroke:#1b4043,color:#ffffff
    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    36[("<div style='font-weight: bold'>Workspace Project and Folder Files</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local filesystem]</div><div style='font-size: 80%; margin-top:10px'>Contains selected projects,<br />source files, artifacts, and<br />Git worktrees and metadata<br />where present.</div>")]
    style 36 fill:#275c60,stroke:#1b4043,color:#ffffff

    1-. "<div>1. Open a project or folder<br />and use Project Explorer</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>2. Show project and folder<br />roots for the workspace</div><div style='font-size: 70%'></div>" .->14
    14-. "<div>3. Request the children for<br />the expanded root</div><div style='font-size: 70%'></div>" .->11
    11-. "<div>4. Route the explorer query<br />through its registered<br />controller</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>5. Read children for the<br />captured workspace root</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>6. Enumerate the selected<br />directory</div><div style='font-size: 70%'>[Local filesystem]</div>" .->36
    10-. "<div>7. Publish the updated<br />explorer branch</div><div style='font-size: 70%'></div>" .->20
    14-. "<div>8. Open the selected file<br />under its workspace root</div><div style='font-size: 70%'></div>" .->11
    11-. "<div>9. Raise the Open Document<br />command</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>10. Resolve the selected<br />document and its editor tab</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>11. Open the captured project<br />or folder file</div><div style='font-size: 70%'>[Local filesystem]</div>" .->36
    10-. "<div>12. Publish the new or active<br />document tab</div><div style='font-size: 70%'></div>" .->20
    4-. "<div>13. Show the source file in<br />the AvaloniaEdit tab</div><div style='font-size: 70%'></div>" .->18

  end
```

### Git stage, commit, and push

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-GitStageCommitPush.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    46("<div style='font-weight: bold'>Git Remotes</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts workspace repositories<br />for clone, fetch, pull, and<br />push using the user's<br />configured Git<br />authentication.</div>")
    style 46 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        15("<div style='font-weight: bold'>Source Control</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Dockable repository and<br />worktree view for status,<br />diffs, staging, history,<br />branches, remotes, and<br />conflict workflows. Binds<br />registered Git commands.</div>")
        style 15 fill:#275c60,stroke:#d9a669,color:#ffffff
        16("<div style='font-weight: bold'>Git Service</div><div style='font-size: 70%; margin-top: 0px'>[Component: Native Git CLI]</div><div style='font-size: 80%; margin-top:10px'>Runs native Git for a<br />captured repository and<br />worktree. Projects status and<br />diffs, dispatches mutations<br />in context, and reports Git<br />outcomes and operation state.</div>")
        style 16 fill:#275c60,stroke:#d9a669,color:#ffffff
        19("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 19 fill:#235c49,stroke:#184033,color:#ffffff
        20("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 20 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm and typed .NET requests]</div><div style='font-size: 80%; margin-top:10px'>Registers typed IDE commands<br />and queries with stable IDs<br />and required capabilities.<br />Pairs UI commands with<br />Toolkit bindings and<br />localized metadata. Supplies<br />the MCP tool registry.</div>")
        style 5 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#4eb9aa,color:#ffffff
      end

      36[("<div style='font-weight: bold'>Workspace Project and Folder Files</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local filesystem]</div><div style='font-size: 80%; margin-top:10px'>Contains selected projects,<br />source files, artifacts, and<br />Git worktrees and metadata<br />where present.</div>")]
      style 36 fill:#275c60,stroke:#1b4043,color:#ffffff
    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    36[("<div style='font-weight: bold'>Workspace Project and Folder Files</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local filesystem]</div><div style='font-size: 80%; margin-top:10px'>Contains selected projects,<br />source files, artifacts, and<br />Git worktrees and metadata<br />where present.</div>")]
    style 36 fill:#275c60,stroke:#1b4043,color:#ffffff
    46("<div style='font-weight: bold'>Git Remotes</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts workspace repositories<br />for clone, fetch, pull, and<br />push using the user's<br />configured Git<br />authentication.</div>")
    style 46 fill:#57636b,stroke:#3c454a,color:#ffffff

    1-. "<div>1. Review changes and choose<br />Stage for the selected hunk</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>2. Show the selected worktree<br />and its changes</div><div style='font-size: 70%'></div>" .->15
    15-. "<div>3. Execute the shared Stage<br />command for the captured hunk</div><div style='font-size: 70%'></div>" .->5
    5-. "<div>4. Raise the request on the<br />registered Source Control<br />view</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    11-. "<div>5. Send the staging event<br />with repository and worktree<br />context</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>6. Dispatch the typed Stage<br />Hunk request</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>7. Recheck the patch preimage<br />and stage the hunk</div><div style='font-size: 70%'></div>" .->16
    16-. "<div>8. Update the selected<br />worktree index using Git</div><div style='font-size: 70%'></div>" .->36
    10-. "<div>9. Refresh the staged and<br />unstaged changes</div><div style='font-size: 70%'></div>" .->20
    1-. "<div>10. Review staged changes and<br />choose Commit</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>11. Show the current staging<br />and commit message</div><div style='font-size: 70%'></div>" .->15
    15-. "<div>12. Execute the registered<br />Commit command</div><div style='font-size: 70%'></div>" .->5
    5-. "<div>13. Raise the captured commit<br />request</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    11-. "<div>14. Submit the commit event<br />through the registered<br />controller</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>15. Dispatch the typed Commit<br />request</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>16. Commit the selected index<br />using native Git</div><div style='font-size: 70%'></div>" .->16
    16-. "<div>17. Create the commit and<br />update the checked-out ref</div><div style='font-size: 70%'></div>" .->36
    1-. "<div>18. Choose Push for the<br />selected branch and remote</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>19. Show the branch,<br />upstream, and remote</div><div style='font-size: 70%'></div>" .->15
    15-. "<div>20. Execute the registered<br />Push command</div><div style='font-size: 70%'></div>" .->5
    5-. "<div>21. Raise the push request on<br />the same registered view</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    11-. "<div>22. Submit the push event<br />with the captured branch and<br />remote</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>23. Dispatch the typed Push<br />request</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>24. Invoke native Git with<br />the captured remote and ref</div><div style='font-size: 70%'></div>" .->16
    16-. "<div>25. Push the selected ref<br />using configured<br />authentication</div><div style='font-size: 70%'>[HTTPS or SSH]</div>" .->46
    10-. "<div>26. Refresh upstream status<br />and publish the outcome</div><div style='font-size: 70%'></div>" .->20
    8-. "<div>27. Schedule the outcome for<br />the originating Source<br />Control view</div><div style='font-size: 70%'></div>" .->19
    19-. "<div>28. Deliver the push result<br />on the UI thread</div><div style='font-size: 70%'></div>" .->11

  end
```

### System wait cursor

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-SystemWaitCursor.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        20("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 20 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm and typed .NET requests]</div><div style='font-size: 80%; margin-top:10px'>Registers typed IDE commands<br />and queries with stable IDs<br />and required capabilities.<br />Pairs UI commands with<br />Toolkit bindings and<br />localized metadata. Supplies<br />the MCP tool registry.</div>")
        style 5 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#4eb9aa,color:#ffffff
      end

    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    1-. "<div>1. Invoke a command that<br />temporarily blocks<br />interaction in one UI region</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>2. Execute the registered<br />asynchronous command</div><div style='font-size: 70%'>[ICommand]</div>" .->5
    5-. "<div>3. Raise the command request<br />on the originating view</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    11-. "<div>4. Submit the request to its<br />registered workbench<br />controller</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>5. Start the typed background<br />operation</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>6. Publish the interaction<br />block for the affected scope</div><div style='font-size: 70%'></div>" .->20
    4-. "<div>7. Apply the native wait<br />cursor to the blocked region<br />on the UI thread</div><div style='font-size: 70%'></div>" .->20
    1-. "<div>8. Continue using available<br />controls while the operation<br />runs</div><div style='font-size: 70%'></div>" .->4
    10-. "<div>9. Release this operation's<br />block on completion, failure,<br />or cancellation</div><div style='font-size: 70%'></div>" .->20
    4-. "<div>10. Restore the normal cursor<br />when the last block on the<br />region clears</div><div style='font-size: 70%'></div>" .->20

  end
```

### Command localization

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-CommandLocalization.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        19("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 19 fill:#235c49,stroke:#184033,color:#ffffff
        20("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 20 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm and typed .NET requests]</div><div style='font-size: 80%; margin-top:10px'>Registers typed IDE commands<br />and queries with stable IDs<br />and required capabilities.<br />Pairs UI commands with<br />Toolkit bindings and<br />localized metadata. Supplies<br />the MCP tool registry.</div>")
        style 5 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        6("<div style='font-weight: bold'>Localization Service</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET localization]</div><div style='font-size: 80%; margin-top:10px'>Resolves typed text and image<br />slugs through exact locale,<br />parent locales, and bundled<br />English. Formats messages and<br />refreshes workbench<br />presentation when the UI<br />culture changes.</div>")
        style 6 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        7[("<div style='font-weight: bold'>Locale Catalogs</div><div style='font-size: 70%; margin-top: 0px'>[Component: BCP 47 locale tags]</div><div style='font-size: 80%; margin-top:10px'>Supplies versioned catalogs<br />of strings, message patterns,<br />and local SVG or PNG<br />resources. Includes the<br />bundled default catalog and<br />validated language packs.</div>")]
        style 7 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#4eb9aa,color:#ffffff
      end

      35[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout, workspace<br />roots and explorer state,<br />preferences, language server<br />registrations, bucket<br />configuration, and project<br />settings with target preset,<br />pinned bundle, and artifact<br />references.</div>")]
      style 35 fill:#275c60,stroke:#d9a669,color:#ffffff
    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    35[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout, workspace<br />roots and explorer state,<br />preferences, language server<br />registrations, bucket<br />configuration, and project<br />settings with target preset,<br />pinned bundle, and artifact<br />references.</div>")]
    style 35 fill:#275c60,stroke:#d9a669,color:#ffffff

    1-. "<div>1. Choose French (Canada) as<br />the IDE display language</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>2. Invoke the registered<br />display-language command</div><div style='font-size: 70%'>[ICommand]</div>" .->5
    5-. "<div>3. Raise the language-change<br />request on the registered<br />preferences view</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    11-. "<div>4. Submit the requested<br />locale and originating<br />registration</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>5. Dispatch the typed<br />display-language change</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>6. Persist the selected<br />language</div><div style='font-size: 70%'>[Local files]</div>" .->35
    10-. "<div>7. Publish the selected<br />presentation culture</div><div style='font-size: 70%'></div>" .->20
    8-. "<div>8. Schedule the<br />language-change outcome for<br />the preferences view</div><div style='font-size: 70%'></div>" .->19
    19-. "<div>9. Deliver the outcome to the<br />originating preferences view</div><div style='font-size: 70%'></div>" .->11
    6-. "<div>10. Observe the change to<br />fr-CA</div><div style='font-size: 70%'></div>" .->20
    6-. "<div>11. Notify open views to<br />refresh localized resources</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>12. Read the same label slug,<br />icon slug, and default<br />gesture</div><div style='font-size: 70%'>[ICommand]</div>" .->5
    4-. "<div>13. Resolve the label and<br />icon by their typed slugs</div><div style='font-size: 70%'></div>" .->6
    6-. "<div>14. Look up each resource in<br />fr-CA, fr, then en</div><div style='font-size: 70%'></div>" .->7

  end
```

### Build, launch, and debug

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-BuildLaunchDebug.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    39("<div style='font-weight: bold'>UAE Developer</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns the UAE40 profile,<br />control service, isolated<br />worker and UAE-specific<br />protocol and diagnostics. The<br />desktop-facing interface is<br />pending.</div>")
    click 39 https://github.com/sharpninja/uae-developer "https://github.com/sharpninja/uae-developer"
    style 39 fill:#57636b,stroke:#3c454a,color:#ffffff
    42("<div style='font-weight: bold'>Project Build Toolchain</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Operator-configured compiler,<br />assembler, or build task that<br />produces artifacts and<br />diagnostics for the current<br />project.</div>")
    style 42 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#4eb9aa,color:#4eb9aa

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        19("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 19 fill:#235c49,stroke:#184033,color:#ffffff
        21("<div style='font-weight: bold'>Project and Launch Workflow</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Selects the target preset,<br />runs the configured build,<br />opens source diagnostics, and<br />launches or attaches after a<br />successful build.</div>")
        style 21 fill:#275c60,stroke:#d9a669,color:#ffffff
        22("<div style='font-weight: bold'>Session Coordinator</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Opens a versioned adapter<br />session, owns its lifetime<br />and bundle lease, routes<br />typed capability requests,<br />and projects state, control<br />events, and bounded media<br />streams.</div>")
        style 22 fill:#275c60,stroke:#d9a669,color:#ffffff
        23("<div style='font-weight: bold'>Emulation and Replay View</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Presents video, input<br />capture, host volume, and<br />available frame capture. A<br />seekable recording drives the<br />replay playhead; live<br />emulation shows elapsed time.</div>")
        style 23 fill:#275c60,stroke:#d9a669,color:#ffffff
        24("<div style='font-weight: bold'>Debugger and Guest Inspectors</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Displays target-aware<br />registers, address spaces,<br />disassembly, source,<br />breakpoints, console, logs,<br />and optional guest tools.<br />Keeps raw views available<br />when symbols or guest<br />features are unavailable.</div>")
        style 24 fill:#275c60,stroke:#d9a669,color:#ffffff
        31("<div style='font-weight: bold'>Adapter Catalog and Host Contract</div><div style='font-size: 70%; margin-top: 0px'>[Component: Versioned .NET contracts]</div><div style='font-size: 80%; margin-top:10px'>Loads the selected installed<br />binding and its factory.<br />Defines .NET session<br />identity, version<br />negotiation, capability<br />ports, typed results,<br />resumable events, and<br />separate media streams.</div>")
        style 31 fill:#275c60,stroke:#d9a669,color:#ffffff
        32("<div style='font-weight: bold'>UAE Adapter</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET; desktop-facing transport pending]</div><div style='font-size: 80%; margin-top:10px'>Translates UAE40 profile and<br />session operations. Exposes<br />UAE-specific debugger data<br />through optional extensions.</div>")
        style 32 fill:#275c60,stroke:#d9a669,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm and typed .NET requests]</div><div style='font-size: 80%; margin-top:10px'>Registers typed IDE commands<br />and queries with stable IDs<br />and required capabilities.<br />Pairs UI commands with<br />Toolkit bindings and<br />localized metadata. Supplies<br />the MCP tool registry.</div>")
        style 5 fill:#275c60,stroke:#4eb9aa,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#4eb9aa,color:#ffffff
      end

    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    39("<div style='font-weight: bold'>UAE Developer</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns the UAE40 profile,<br />control service, isolated<br />worker and UAE-specific<br />protocol and diagnostics. The<br />desktop-facing interface is<br />pending.</div>")
    click 39 https://github.com/sharpninja/uae-developer "https://github.com/sharpninja/uae-developer"
    style 39 fill:#57636b,stroke:#3c454a,color:#ffffff
    42("<div style='font-weight: bold'>Project Build Toolchain</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Operator-configured compiler,<br />assembler, or build task that<br />produces artifacts and<br />diagnostics for the current<br />project.</div>")
    style 42 fill:#57636b,stroke:#3c454a,color:#ffffff

    1-. "<div>1. Choose Start Debugging for<br />the selected project and<br />target</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>2. Execute the shared Start<br />Debugging AsyncRelayCommand</div><div style='font-size: 70%'>[ICommand]</div>" .->5
    5-. "<div>3. Raise Start Debugging<br />through the registered view's<br />CommandRequested event</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    11-. "<div>4. Submit the Start Debugging<br />request with its origin and<br />context</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>5. Dispatch the typed Start<br />Debugging request</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>6. Run the registered<br />build-and-launch handler</div><div style='font-size: 70%'></div>" .->21
    21-. "<div>7. Build and read<br />diagnostics. Stop here on<br />failure.</div><div style='font-size: 70%'>[Configured process]</div>" .->42
    21-. "<div>8. On success, launch or<br />attach using resolved<br />artifacts</div><div style='font-size: 70%'></div>" .->22
    22-. "<div>9. Get the selected adapter<br />and start the session</div><div style='font-size: 70%'></div>" .->31
    31-. "<div>10. Dispatch the UAE40<br />operation</div><div style='font-size: 70%'></div>" .->32
    32-. "<div>11. Request start through the<br />planned UAE bridge</div><div style='font-size: 70%'>[Planned UAE control bridge]</div>" .->39
    8-. "<div>12. Schedule the launch<br />result for the originating<br />view</div><div style='font-size: 70%'></div>" .->19
    19-. "<div>13. Deliver the launch result<br />to the originating view</div><div style='font-size: 70%'></div>" .->11
    1-. "<div>14. Open and view the<br />Emulation tab</div><div style='font-size: 70%'></div>" .->23
    23-. "<div>15. Request active-session<br />media through the registered<br />view</div><div style='font-size: 70%'></div>" .->11
    11-. "<div>16. Submit the active-session<br />media query</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>17. Dispatch the media query</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>18. Read available media for<br />the selected session</div><div style='font-size: 70%'></div>" .->22
    24-. "<div>19. On a breakpoint, request<br />stopped state and bind<br />supported step actions</div><div style='font-size: 70%'></div>" .->11
    11-. "<div>20. Submit debugger queries<br />or raise command requests<br />from the registered debugger<br />view</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>21. Dispatch the debugger<br />query or command</div><div style='font-size: 70%'></div>" .->10

  end
```

### Windows deployment

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-WindowsDeployment.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Deployment View: Windows Development"]
    style diagram fill:#ffffff,stroke:#ffffff

    subgraph 170 ["Developer Workstation"]
      style 170 fill:#ffffff,stroke:#1b4043,color:#ffffff

      171("<div style='font-weight: bold'>Retro IDE Desktop</div><div style='font-size: 70%; margin-top: 0px'>[Container: .NET, Avalonia, Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Owns the workbench, user<br />workflows, selected-session<br />state, and emulator adapter<br />components.</div>")
      style 171 fill:#275c60,stroke:#4eb9aa,color:#ffffff
      172("<div style='font-weight: bold'>MCP Stdio Bridge</div><div style='font-size: 70%; margin-top: 0px'>[Container: .NET, ModelContextProtocol]</div><div style='font-size: 80%; margin-top:10px'>Launched by CLI clients to<br />attach MCP tools to the<br />selected running Retro IDE<br />instance.</div>")
      style 172 fill:#235c49,stroke:#184033,color:#ffffff
      174[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout, workspace<br />roots and explorer state,<br />preferences, language server<br />registrations, bucket<br />configuration, and project<br />settings with target preset,<br />pinned bundle, and artifact<br />references.</div>")]
      style 174 fill:#275c60,stroke:#d9a669,color:#ffffff
      176[("<div style='font-weight: bold'>Workspace Project and Folder Files</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local filesystem]</div><div style='font-size: 80%; margin-top:10px'>Contains selected projects,<br />source files, artifacts, and<br />Git worktrees and metadata<br />where present.</div>")]
      style 176 fill:#275c60,stroke:#1b4043,color:#ffffff
      178[("<div style='font-weight: bold'>Local Emulator Bundle Store</div><div style='font-size: 70%; margin-top: 0px'>[Container: Per-user filesystem]</div><div style='font-size: 80%; margin-top:10px'>Holds verified, versioned<br />emulator archives and<br />expanded binaries, bindings,<br />install receipts, and the<br />last valid bucket metadata<br />for offline use.</div>")]
      style 178 fill:#275c60,stroke:#d9a669,color:#ffffff
      180("<div style='font-weight: bold'>UAE Developer</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns the UAE40 profile,<br />control service, isolated<br />worker and UAE-specific<br />protocol and diagnostics. The<br />desktop-facing interface is<br />pending.</div>")
      style 180 fill:#57636b,stroke:#3c454a,color:#ffffff
      182("<div style='font-weight: bold'>VICE</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External x64sc process and<br />Commodore 64 runtime. Its<br />binary monitor is the<br />documented debugger<br />interface.</div>")
      style 182 fill:#57636b,stroke:#3c454a,color:#ffffff
      184("<div style='font-weight: bold'>ViceSharp</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External .NET Commodore<br />emulator host with published<br />gRPC contracts.</div>")
      style 184 fill:#57636b,stroke:#3c454a,color:#ffffff
      187("<div style='font-weight: bold'>Configured Language Servers</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Installed processes such as<br />clangd and rust-analyzer that<br />supply language analysis<br />through negotiated LSP<br />features.</div>")
      style 187 fill:#57636b,stroke:#3c454a,color:#ffffff
    end

    172-. "<div>Attaches to the same<br />registered IDE instance with<br />the client's granted context</div><div style='font-size: 70%'></div>" .->171
    171-. "<div>Reads and writes workspace<br />settings and layouts through<br />handlers</div><div style='font-size: 70%'>[Local files]</div>" .->174
    171-. "<div>Resolves workspace roots,<br />enumerates directories, and<br />opens the selected files</div><div style='font-size: 70%'>[Local filesystem]</div>" .->176
    171-. "<div>Installs verified files and<br />receipts atomically and<br />caches valid catalog metadata</div><div style='font-size: 70%'></div>" .->178
    171-. "<div>Launches or attaches through<br />UAE control when a<br />desktop-facing bridge is<br />available</div><div style='font-size: 70%'>[Planned UAE control bridge]</div>" .->180
    171-. "<div>Starts x64sc and exchanges<br />supported debugger commands<br />and events</div><div style='font-size: 70%'>[Local process and loopback binary monitor]</div>" .->182
    184-. "<div>Returns session data and<br />streams available events and<br />frames</div><div style='font-size: 70%'>[gRPC]</div>" .->171
    171-. "<div>Attaches to a configured host<br />and uses its published<br />session services</div><div style='font-size: 70%'>[gRPC]</div>" .->184
    187-. "<div>Returns results and sends<br />diagnostics and workspace<br />requests</div><div style='font-size: 70%'>[JSON-RPC over stdio]</div>" .->171
    171-. "<div>Starts and manages server<br />processes, synchronizes<br />documents, and sends<br />negotiated LSP requests</div><div style='font-size: 70%'>[JSON-RPC over stdio]</div>" .->187

  end
```

### Linux deployment

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/bbac29422f5a50405303b5edbc627f4604768cd9/docs/architecture/structurizr/versions/implementation-01-workbench-mcp-candidate/exports/mermaid/structurizr-LinuxDeployment.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Deployment View: Linux Development"]
    style diagram fill:#ffffff,stroke:#ffffff

    subgraph 190 ["Developer Workstation"]
      style 190 fill:#ffffff,stroke:#1b4043,color:#ffffff

      191("<div style='font-weight: bold'>Retro IDE Desktop</div><div style='font-size: 70%; margin-top: 0px'>[Container: .NET, Avalonia, Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Owns the workbench, user<br />workflows, selected-session<br />state, and emulator adapter<br />components.</div>")
      style 191 fill:#275c60,stroke:#4eb9aa,color:#ffffff
      192("<div style='font-weight: bold'>MCP Stdio Bridge</div><div style='font-size: 70%; margin-top: 0px'>[Container: .NET, ModelContextProtocol]</div><div style='font-size: 80%; margin-top:10px'>Launched by CLI clients to<br />attach MCP tools to the<br />selected running Retro IDE<br />instance.</div>")
      style 192 fill:#235c49,stroke:#184033,color:#ffffff
      194[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout, workspace<br />roots and explorer state,<br />preferences, language server<br />registrations, bucket<br />configuration, and project<br />settings with target preset,<br />pinned bundle, and artifact<br />references.</div>")]
      style 194 fill:#275c60,stroke:#d9a669,color:#ffffff
      196[("<div style='font-weight: bold'>Workspace Project and Folder Files</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local filesystem]</div><div style='font-size: 80%; margin-top:10px'>Contains selected projects,<br />source files, artifacts, and<br />Git worktrees and metadata<br />where present.</div>")]
      style 196 fill:#275c60,stroke:#1b4043,color:#ffffff
      198[("<div style='font-weight: bold'>Local Emulator Bundle Store</div><div style='font-size: 70%; margin-top: 0px'>[Container: Per-user filesystem]</div><div style='font-size: 80%; margin-top:10px'>Holds verified, versioned<br />emulator archives and<br />expanded binaries, bindings,<br />install receipts, and the<br />last valid bucket metadata<br />for offline use.</div>")]
      style 198 fill:#275c60,stroke:#d9a669,color:#ffffff
      200("<div style='font-weight: bold'>UAE Developer</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns the UAE40 profile,<br />control service, isolated<br />worker and UAE-specific<br />protocol and diagnostics. The<br />desktop-facing interface is<br />pending.</div>")
      style 200 fill:#57636b,stroke:#3c454a,color:#ffffff
      202("<div style='font-weight: bold'>VICE</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External x64sc process and<br />Commodore 64 runtime. Its<br />binary monitor is the<br />documented debugger<br />interface.</div>")
      style 202 fill:#57636b,stroke:#3c454a,color:#ffffff
      204("<div style='font-weight: bold'>ViceSharp</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External .NET Commodore<br />emulator host with published<br />gRPC contracts.</div>")
      style 204 fill:#57636b,stroke:#3c454a,color:#ffffff
      207("<div style='font-weight: bold'>Configured Language Servers</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Installed processes such as<br />clangd and rust-analyzer that<br />supply language analysis<br />through negotiated LSP<br />features.</div>")
      style 207 fill:#57636b,stroke:#3c454a,color:#ffffff
    end

    192-. "<div>Attaches to the same<br />registered IDE instance with<br />the client's granted context</div><div style='font-size: 70%'></div>" .->191
    191-. "<div>Reads and writes workspace<br />settings and layouts through<br />handlers</div><div style='font-size: 70%'>[Local files]</div>" .->194
    191-. "<div>Resolves workspace roots,<br />enumerates directories, and<br />opens the selected files</div><div style='font-size: 70%'>[Local filesystem]</div>" .->196
    191-. "<div>Installs verified files and<br />receipts atomically and<br />caches valid catalog metadata</div><div style='font-size: 70%'></div>" .->198
    191-. "<div>Launches or attaches through<br />UAE control when a<br />desktop-facing bridge is<br />available</div><div style='font-size: 70%'>[Planned UAE control bridge]</div>" .->200
    191-. "<div>Starts x64sc and exchanges<br />supported debugger commands<br />and events</div><div style='font-size: 70%'>[Local process and loopback binary monitor]</div>" .->202
    204-. "<div>Returns session data and<br />streams available events and<br />frames</div><div style='font-size: 70%'>[gRPC]</div>" .->191
    191-. "<div>Attaches to a configured host<br />and uses its published<br />session services</div><div style='font-size: 70%'>[gRPC]</div>" .->204
    207-. "<div>Returns results and sends<br />diagnostics and workspace<br />requests</div><div style='font-size: 70%'>[JSON-RPC over stdio]</div>" .->191
    191-. "<div>Starts and manages server<br />processes, synchronizes<br />documents, and sends<br />negotiated LSP requests</div><div style='font-size: 70%'>[JSON-RPC over stdio]</div>" .->207

  end
```
