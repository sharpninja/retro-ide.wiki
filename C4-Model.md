# Retro IDE C4 model

[workspace.dsl](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/workspace.dsl) is the current Structurizr model. [Design snapshot `design-07-source-editor`](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/manifest.json) adds the AvaloniaEdit source control and its diagnostic navigation workflow. Earlier snapshots record [emulator integration](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-06-emulator-integration/manifest.json), the [system wait cursor](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-05-system-wait-cursor/manifest.json), [controller ownership and tabbed editing](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-04-controller-ownership/manifest.json), [MVVM Toolkit and view events](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-03-mvvm-view-events/manifest.json), [command localization](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-02-command-localization/manifest.json), [SimpleMVC and CQRS](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-01-mvc-commanding/manifest.json), and [the IDE migration](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-00-ide-split/manifest.json). The project currently has wireframes, storyboards, and target presets. Components tagged `Planned` describe implementation work.

| View | What it shows |
| --- | --- |
| [System context](#system-context) | Developers, build tools, agents, QBrain, emulator backends, and bucket and artifact sources |
| [Containers](#containers) | Desktop responsibilities, workspace settings, and local emulator bundle storage |
| [Desktop components](#desktop-components) | Workbench, source editor, controllers, emulator management, and session coordination |
| [Adapter components](#adapter-components) | Resolution of pinned bundle versions and the three backend boundaries |
| [Emulator bundle install](#emulator-bundle-install) | Select, verify, and install a bucket release, then resolve a project's pinned entry points |
| [Emulator session contract](#emulator-session-contract) | Negotiate a session, use typed capability ports, and receive separate control and media streams |
| [Command dispatch](#command-dispatch) | Workbench command through its registered owner, CQRS, and result delivery on the Avalonia UI thread |
| [Tabbed document save](#tabbed-document-save) | An editor tab registers with the document controller, which owns save dispatch and result delivery |
| [Source editor workflow](#source-editor-workflow) | Open a diagnostic's source location in the AvaloniaEdit tab without losing its document state |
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

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/exports/mermaid/structurizr-SystemContext.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["System Context View: Retro IDE"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    2("<div style='font-weight: bold'>Retro IDE</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Shared cross-platform<br />development environment and<br />capability-driven emulator<br />integrations.</div>")
    style 2 fill:#275c60,stroke:#1b4043,color:#ffffff
    31("<div style='font-weight: bold'>UAE Developer</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns the UAE40 profile,<br />control service, isolated<br />worker and UAE-specific<br />protocol and diagnostics. The<br />desktop-facing interface is<br />pending.</div>")
    click 31 https://github.com/sharpninja/uae-developer "https://github.com/sharpninja/uae-developer"
    style 31 fill:#57636b,stroke:#3c454a,color:#ffffff
    32("<div style='font-weight: bold'>VICE</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External x64sc process and<br />Commodore 64 runtime. Its<br />binary monitor is the<br />documented debugger<br />interface.</div>")
    click 32 https://vice-emu.sourceforge.io/vice_2.html "https://vice-emu.sourceforge.io/vice_2.html"
    style 32 fill:#57636b,stroke:#3c454a,color:#ffffff
    33("<div style='font-weight: bold'>ViceSharp</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External .NET Commodore<br />emulator host with published<br />gRPC contracts.</div>")
    click 33 https://github.com/sharpninja/vice-sharp "https://github.com/sharpninja/vice-sharp"
    style 33 fill:#57636b,stroke:#3c454a,color:#ffffff
    34("<div style='font-weight: bold'>Project Build Toolchain</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Operator-configured compiler,<br />assembler, or build task that<br />produces artifacts and<br />diagnostics for the current<br />project.</div>")
    style 34 fill:#57636b,stroke:#3c454a,color:#ffffff
    35("<div style='font-weight: bold'>Configured CLI or Desktop Agent</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Uses available scoped MCP<br />resources and commands; its<br />lifetime is independent of<br />the emulator session.</div>")
    style 35 fill:#57636b,stroke:#3c454a,color:#ffffff
    36("<div style='font-weight: bold'>Emulator Bucket Repositories</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Configured Git sources<br />publish per-emulator JSON<br />manifests pointing to<br />versioned release archives.</div>")
    style 36 fill:#57636b,stroke:#3c454a,color:#ffffff
    37("<div style='font-weight: bold'>Emulator Release Artifact Hosting</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts the versioned platform<br />archives referenced by the<br />bucket manifests.</div>")
    style 37 fill:#57636b,stroke:#3c454a,color:#ffffff
    38("<div style='font-weight: bold'>QBrain Retro IDE Workspace</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns FR-RETRO-001 through<br />FR-RETRO-011 and their linked<br />technical requirements and<br />verification records.</div>")
    style 38 fill:#57636b,stroke:#3c454a,color:#ffffff

    2-. "<div>Fetches configured Git<br />sources and reads versioned<br />manifests</div><div style='font-size: 70%'>[Git and JSON]</div>" .->36
    2-. "<div>Downloads the archive named<br />for the compatible host<br />target</div><div style='font-size: 70%'>[HTTPS]</div>" .->37
    2-. "<div>Launches or attaches through<br />UAE control when a<br />desktop-facing bridge is<br />available</div><div style='font-size: 70%'>[Planned UAE control bridge]</div>" .->31
    2-. "<div>Starts x64sc and exchanges<br />supported debugger commands<br />and events</div><div style='font-size: 70%'>[Local process and loopback binary monitor]</div>" .->32
    2-. "<div>Attaches to a configured host<br />and uses its published<br />session services</div><div style='font-size: 70%'>[gRPC]</div>" .->33
    33-. "<div>Returns session data and<br />streams available events and<br />frames</div><div style='font-size: 70%'>[gRPC]</div>" .->2
    1-. "<div>Works with projects,<br />documents, and docked tools</div><div style='font-size: 70%'></div>" .->2
    1-. "<div>Reviews IDE requirements and<br />traceability</div><div style='font-size: 70%'>[Project workflow]</div>" .->38
    2-. "<div>Runs the configured build and<br />collects diagnostics and<br />outputs</div><div style='font-size: 70%'>[Configured process]</div>" .->34
    2-. "<div>Starts or attaches a<br />configured scoped agent</div><div style='font-size: 70%'>[Configured process and MCP stdio where supported]</div>" .->35
    35-. "<div>Uses the scoped UAE MCP<br />boundary when available</div><div style='font-size: 70%'>[Planned MCP]</div>" .->31

  end
```

### Containers

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/exports/mermaid/structurizr-Containers.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Container View: Retro IDE"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    31("<div style='font-weight: bold'>UAE Developer</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns the UAE40 profile,<br />control service, isolated<br />worker and UAE-specific<br />protocol and diagnostics. The<br />desktop-facing interface is<br />pending.</div>")
    click 31 https://github.com/sharpninja/uae-developer "https://github.com/sharpninja/uae-developer"
    style 31 fill:#57636b,stroke:#3c454a,color:#ffffff
    32("<div style='font-weight: bold'>VICE</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External x64sc process and<br />Commodore 64 runtime. Its<br />binary monitor is the<br />documented debugger<br />interface.</div>")
    click 32 https://vice-emu.sourceforge.io/vice_2.html "https://vice-emu.sourceforge.io/vice_2.html"
    style 32 fill:#57636b,stroke:#3c454a,color:#ffffff
    33("<div style='font-weight: bold'>ViceSharp</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External .NET Commodore<br />emulator host with published<br />gRPC contracts.</div>")
    click 33 https://github.com/sharpninja/vice-sharp "https://github.com/sharpninja/vice-sharp"
    style 33 fill:#57636b,stroke:#3c454a,color:#ffffff
    34("<div style='font-weight: bold'>Project Build Toolchain</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Operator-configured compiler,<br />assembler, or build task that<br />produces artifacts and<br />diagnostics for the current<br />project.</div>")
    style 34 fill:#57636b,stroke:#3c454a,color:#ffffff
    35("<div style='font-weight: bold'>Configured CLI or Desktop Agent</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Uses available scoped MCP<br />resources and commands; its<br />lifetime is independent of<br />the emulator session.</div>")
    style 35 fill:#57636b,stroke:#3c454a,color:#ffffff
    36("<div style='font-weight: bold'>Emulator Bucket Repositories</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Configured Git sources<br />publish per-emulator JSON<br />manifests pointing to<br />versioned release archives.</div>")
    style 36 fill:#57636b,stroke:#3c454a,color:#ffffff
    37("<div style='font-weight: bold'>Emulator Release Artifact Hosting</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts the versioned platform<br />archives referenced by the<br />bucket manifests.</div>")
    style 37 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      29[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout,<br />preferences, configured<br />bucket sources, and project<br />settings with target preset,<br />pinned bundle, and user<br />artifact references.</div>")]
      style 29 fill:#275c60,stroke:#d9a669,color:#ffffff
      3("<div style='font-weight: bold'>Retro IDE Desktop</div><div style='font-size: 70%; margin-top: 0px'>[Container: .NET, Avalonia, Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Owns the workbench, user<br />workflows, selected-session<br />state, and emulator adapter<br />components.</div>")
      style 3 fill:#275c60,stroke:#d9a669,color:#ffffff
      30[("<div style='font-weight: bold'>Local Emulator Bundle Store</div><div style='font-size: 70%; margin-top: 0px'>[Container: Per-user filesystem]</div><div style='font-size: 80%; margin-top:10px'>Holds verified, versioned<br />emulator archives and<br />expanded binaries, bindings,<br />install receipts, and the<br />last valid bucket metadata<br />for offline use.</div>")]
      style 30 fill:#275c60,stroke:#d9a669,color:#ffffff
    end

    3-. "<div>Fetches configured Git<br />sources and reads versioned<br />manifests</div><div style='font-size: 70%'>[Git and JSON]</div>" .->36
    3-. "<div>Downloads the archive named<br />for the compatible host<br />target</div><div style='font-size: 70%'>[HTTPS]</div>" .->37
    3-. "<div>Installs verified files and<br />receipts atomically and<br />caches valid catalog metadata</div><div style='font-size: 70%'></div>" .->30
    3-. "<div>Launches or attaches through<br />UAE control when a<br />desktop-facing bridge is<br />available</div><div style='font-size: 70%'>[Planned UAE control bridge]</div>" .->31
    3-. "<div>Starts x64sc and exchanges<br />supported debugger commands<br />and events</div><div style='font-size: 70%'>[Local process and loopback binary monitor]</div>" .->32
    3-. "<div>Attaches to a configured host<br />and uses its published<br />session services</div><div style='font-size: 70%'>[gRPC]</div>" .->33
    33-. "<div>Returns session data and<br />streams available events and<br />frames</div><div style='font-size: 70%'>[gRPC]</div>" .->3
    1-. "<div>Works with projects,<br />documents, and docked tools</div><div style='font-size: 70%'></div>" .->3
    3-. "<div>Reads and writes workspace<br />settings and layouts through<br />handlers</div><div style='font-size: 70%'>[Local files]</div>" .->29
    3-. "<div>Runs the configured build and<br />collects diagnostics and<br />outputs</div><div style='font-size: 70%'>[Configured process]</div>" .->34
    3-. "<div>Starts or attaches a<br />configured scoped agent</div><div style='font-size: 70%'>[Configured process and MCP stdio where supported]</div>" .->35
    35-. "<div>Uses the scoped UAE MCP<br />boundary when available</div><div style='font-size: 70%'>[Planned MCP]</div>" .->31

  end
```

### Desktop components

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/exports/mermaid/structurizr-DesktopComponents.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Component View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    34("<div style='font-weight: bold'>Project Build Toolchain</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Operator-configured compiler,<br />assembler, or build task that<br />produces artifacts and<br />diagnostics for the current<br />project.</div>")
    style 34 fill:#57636b,stroke:#3c454a,color:#ffffff
    35("<div style='font-weight: bold'>Configured CLI or Desktop Agent</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Uses available scoped MCP<br />resources and commands; its<br />lifetime is independent of<br />the emulator session.</div>")
    style 35 fill:#57636b,stroke:#3c454a,color:#ffffff
    36("<div style='font-weight: bold'>Emulator Bucket Repositories</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Configured Git sources<br />publish per-emulator JSON<br />manifests pointing to<br />versioned release archives.</div>")
    style 36 fill:#57636b,stroke:#3c454a,color:#ffffff
    37("<div style='font-weight: bold'>Emulator Release Artifact Hosting</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts the versioned platform<br />archives referenced by the<br />bucket manifests.</div>")
    style 37 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#d9a669,color:#d9a669

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#d9a669,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#d9a669,color:#ffffff
        12("<div style='font-weight: bold'>Editor Tab ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>One observable IView per<br />editor tab. Each registers<br />directly with the document<br />controller and raises events<br />for the document captured at<br />invocation.</div>")
        style 12 fill:#275c60,stroke:#d9a669,color:#ffffff
        13("<div style='font-weight: bold'>Source Editor</div><div style='font-size: 70%; margin-top: 0px'>[Component: AvaloniaEdit.TextEditor]</div><div style='font-size: 80%; margin-top:10px'>Renders the per-tab buffer,<br />caret, selection, undo<br />history, highlighting,<br />diagnostics links, and<br />breakpoint markers. Keeps<br />document and debugger<br />commands on the registered<br />view's dispatch path.</div>")
        style 13 fill:#275c60,stroke:#d9a669,color:#ffffff
        14("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 14 fill:#275c60,stroke:#d9a669,color:#ffffff
        15("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 15 fill:#275c60,stroke:#d9a669,color:#ffffff
        16("<div style='font-weight: bold'>Project and Launch Workflow</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Selects the target preset,<br />runs the configured build,<br />opens source diagnostics, and<br />launches or attaches after a<br />successful build.</div>")
        style 16 fill:#275c60,stroke:#d9a669,color:#ffffff
        17("<div style='font-weight: bold'>Session Coordinator</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Opens a versioned adapter<br />session, owns its lifetime<br />and bundle lease, routes<br />typed capability requests,<br />and projects state, control<br />events, and bounded media<br />streams.</div>")
        style 17 fill:#275c60,stroke:#d9a669,color:#ffffff
        18("<div style='font-weight: bold'>Emulation and Replay View</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Presents video, input<br />capture, host volume, and<br />available frame capture. A<br />seekable recording drives the<br />replay playhead; live<br />emulation shows elapsed time.</div>")
        style 18 fill:#275c60,stroke:#d9a669,color:#ffffff
        19("<div style='font-weight: bold'>Debugger and Guest Inspectors</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Displays target-aware<br />registers, address spaces,<br />disassembly, source,<br />breakpoints, console, logs,<br />and optional guest tools.<br />Keeps raw views available<br />when symbols or guest<br />features are unavailable.</div>")
        style 19 fill:#275c60,stroke:#d9a669,color:#ffffff
        20("<div style='font-weight: bold'>Media, Tests, and Diagnostics</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Presents media and snapshot<br />workflows, test results,<br />operation progress, and<br />failure evidence with<br />adapter-provided identity and<br />compatibility.</div>")
        style 20 fill:#275c60,stroke:#d9a669,color:#ffffff
        21("<div style='font-weight: bold'>Agent Session and Activity</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Presents agent launch and<br />attach commands, scoped<br />operations, denials,<br />transport failures, and<br />reattachment state.</div>")
        style 21 fill:#275c60,stroke:#d9a669,color:#ffffff
        22("<div style='font-weight: bold'>Agent Gateway</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET and MCP]</div><div style='font-size: 80%; margin-top:10px'>Handles configured process<br />launch and attach for<br />authorized agent workflows.</div>")
        style 22 fill:#275c60,stroke:#d9a669,color:#ffffff
        23("<div style='font-weight: bold'>Emulators Management View</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Browses buckets, compatible<br />releases, and installed<br />versions. Presents refresh,<br />install, update, rollback,<br />and remove actions and their<br />outcomes.</div>")
        style 23 fill:#275c60,stroke:#d9a669,color:#ffffff
        24("<div style='font-weight: bold'>Emulator Bundle Manager</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET, Git, JSON, SHA-256]</div><div style='font-size: 80%; margin-top:10px'>Reads Git bucket manifests at<br />a recorded commit, selects a<br />compatible host target,<br />verifies release archives,<br />and installs immutable<br />bundles with receipts.</div>")
        style 24 fill:#275c60,stroke:#d9a669,color:#ffffff
        25("<div style='font-weight: bold'>Adapter Catalog and Host Contract</div><div style='font-size: 70%; margin-top: 0px'>[Component: Versioned .NET contracts]</div><div style='font-size: 80%; margin-top:10px'>Loads the selected installed<br />binding and its factory.<br />Defines .NET session<br />identity, version<br />negotiation, capability<br />ports, typed results,<br />resumable events, and<br />separate media streams.</div>")
        style 25 fill:#275c60,stroke:#d9a669,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#d9a669,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.Input (ICommand)]</div><div style='font-size: 80%; margin-top:10px'>Pairs a shared RelayCommand<br />or AsyncRelayCommand with a<br />stable ID, label slug, icon<br />slug, and default keyboard<br />gesture. Exposes availability<br />and execution state and<br />raises requests on registered<br />views.</div>")
        style 5 fill:#275c60,stroke:#d9a669,color:#ffffff
        6("<div style='font-weight: bold'>Localization Service</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET localization]</div><div style='font-size: 80%; margin-top:10px'>Resolves typed text and image<br />slugs through exact locale,<br />parent locales, and bundled<br />English. Formats messages and<br />refreshes workbench<br />presentation when the UI<br />culture changes.</div>")
        style 6 fill:#275c60,stroke:#d9a669,color:#ffffff
        7[("<div style='font-weight: bold'>Locale Catalogs</div><div style='font-size: 70%; margin-top: 0px'>[Component: BCP 47 locale tags]</div><div style='font-size: 80%; margin-top:10px'>Supplies versioned catalogs<br />of strings, message patterns,<br />and local SVG or PNG<br />resources. Includes the<br />bundled default catalog and<br />validated language packs.</div>")]
        style 7 fill:#275c60,stroke:#d9a669,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#d9a669,color:#ffffff
        9("<div style='font-weight: bold'>Document Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch for editor<br />views that register directly<br />with it. Receives their<br />events, dispatches typed<br />document requests through the<br />shared CQRS entry point, and<br />delivers results to the<br />originating tab.</div>")
        style 9 fill:#275c60,stroke:#d9a669,color:#ffffff
      end

      29[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout,<br />preferences, configured<br />bucket sources, and project<br />settings with target preset,<br />pinned bundle, and user<br />artifact references.</div>")]
      style 29 fill:#275c60,stroke:#d9a669,color:#ffffff
      30[("<div style='font-weight: bold'>Local Emulator Bundle Store</div><div style='font-size: 70%; margin-top: 0px'>[Container: Per-user filesystem]</div><div style='font-size: 80%; margin-top:10px'>Holds verified, versioned<br />emulator archives and<br />expanded binaries, bindings,<br />install receipts, and the<br />last valid bucket metadata<br />for offline use.</div>")]
      style 30 fill:#275c60,stroke:#d9a669,color:#ffffff
    end

    24-. "<div>Fetches configured Git<br />sources and reads versioned<br />manifests</div><div style='font-size: 70%'>[Git and JSON]</div>" .->36
    24-. "<div>Downloads the archive named<br />for the compatible host<br />target</div><div style='font-size: 70%'>[HTTPS]</div>" .->37
    24-. "<div>Installs verified files and<br />receipts atomically and<br />caches valid catalog metadata</div><div style='font-size: 70%'></div>" .->30
    25-. "<div>Reads the project's pinned<br />bundle version and manifest<br />revision</div><div style='font-size: 70%'></div>" .->29
    25-. "<div>Resolves verified local entry<br />points and holds the selected<br />version for the session</div><div style='font-size: 70%'></div>" .->30
    1-. "<div>Works with projects,<br />documents, and docked tools</div><div style='font-size: 70%'></div>" .->4
    1-. "<div>Views and operates the<br />selected Emulation tab</div><div style='font-size: 70%'></div>" .->18
    1-. "<div>Edits source in the selected<br />document tab</div><div style='font-size: 70%'></div>" .->13
    4-. "<div>Reads descriptors and binds<br />menus, command bars, and<br />shortcuts to the same<br />predefined command</div><div style='font-size: 70%'>[ICommand]</div>" .->5
    4-. "<div>Observes logical interaction<br />blocks and presents the<br />native wait cursor over<br />affected UI</div><div style='font-size: 70%'></div>" .->15
    4-. "<div>Resolves labels, accessible<br />names, and icon slugs for<br />rendering</div><div style='font-size: 70%'></div>" .->6
    6-. "<div>Observes the current<br />presentation culture</div><div style='font-size: 70%'></div>" .->15
    6-. "<div>Finds typed resources using<br />the locale fallback chain</div><div style='font-size: 70%'></div>" .->7
    6-. "<div>Notifies open windows to<br />refresh localized<br />presentation</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>Binds to the registered<br />workspace, document, and tool<br />ViewModels</div><div style='font-size: 70%'>[Avalonia bindings]</div>" .->11
    4-. "<div>Binds the active editor tab<br />and its scoped command<br />instances</div><div style='font-size: 70%'>[Avalonia tabbed MDI]</div>" .->12
    4-. "<div>Hosts the AvaloniaEdit<br />control in each source tab</div><div style='font-size: 70%'></div>" .->13
    13-. "<div>Binds the document buffer and<br />source location, and raises<br />scoped editor commands</div><div style='font-size: 70%'></div>" .->12
    11-. "<div>Register directly and raise<br />CommandRequested with the<br />request ID and captured<br />context, or request an<br />explicit query</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>Owns view registrations and<br />attaches or detaches the<br />command request handler</div><div style='font-size: 70%'></div>" .->11
    12-. "<div>Register directly and raise<br />document command requests<br />with the captured document ID</div><div style='font-size: 70%'>[IView events]</div>" .->9
    9-. "<div>Owns editor view<br />registrations and attaches or<br />detaches the command request<br />handler</div><div style='font-size: 70%'></div>" .->12
    9-. "<div>Executes the selected typed<br />document request through the<br />shared CQRS entry point</div><div style='font-size: 70%'></div>" .->8
    8-. "<div>Schedules delivery for the<br />request and originating<br />registration</div><div style='font-size: 70%'></div>" .->14
    9-. "<div>Schedules document results<br />for the originating editor<br />registration</div><div style='font-size: 70%'></div>" .->14
    14-. "<div>Invokes the result callback<br />on the original registered<br />view on the UI thread</div><div style='font-size: 70%'></div>" .->11
    14-. "<div>Invokes the document owner's<br />result callback on the<br />original editor view</div><div style='font-size: 70%'></div>" .->12
    11-. "<div>Observe model state and<br />expose it to the view</div><div style='font-size: 70%'></div>" .->15
    12-. "<div>Project document state into<br />editor tabs</div><div style='font-size: 70%'></div>" .->15
    5-. "<div>Reads handler-published<br />eligibility and invalidates<br />CanExecute when it changes</div><div style='font-size: 70%'></div>" .->15
    5-. "<div>Raises CommandRequested on<br />the originating view and<br />awaits asynchronous<br />completion</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    5-. "<div>Raises the scoped document<br />command on the originating<br />editor tab</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->12
    8-. "<div>Dispatches a typed command or<br />query in its captured<br />workspace context</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>Reads state for queries;<br />commands publish progress,<br />interaction blocks, and<br />outcomes</div><div style='font-size: 70%'></div>" .->15
    10-. "<div>Reads and writes workspace<br />settings and layouts through<br />handlers</div><div style='font-size: 70%'>[Local files]</div>" .->29
    10-. "<div>Invokes build and<br />debug-launch handlers</div><div style='font-size: 70%'></div>" .->16
    10-. "<div>Invokes session, debugger,<br />media, and diagnostics<br />handlers</div><div style='font-size: 70%'></div>" .->17
    10-. "<div>Invokes configured agent<br />launch or attach</div><div style='font-size: 70%'></div>" .->22
    10-. "<div>Invokes repository refresh<br />and emulator bundle lifecycle<br />handlers</div><div style='font-size: 70%'></div>" .->24
    17-. "<div>Publishes normalized session<br />state and capability changes</div><div style='font-size: 70%'></div>" .->15
    17-. "<div>Supplies negotiated media<br />streams independently of<br />control traffic</div><div style='font-size: 70%'></div>" .->18
    4-. "<div>Opens the Emulation document</div><div style='font-size: 70%'></div>" .->18
    4-. "<div>Opens debugging and console<br />tools</div><div style='font-size: 70%'></div>" .->19
    4-. "<div>Opens media, snapshot, test,<br />and diagnostic panels</div><div style='font-size: 70%'></div>" .->20
    4-. "<div>Opens the scoped agent<br />activity view</div><div style='font-size: 70%'></div>" .->21
    4-. "<div>Opens the Emulators manager</div><div style='font-size: 70%'></div>" .->23
    23-. "<div>Binds bundle management<br />actions to registered<br />commands</div><div style='font-size: 70%'></div>" .->5
    16-. "<div>Loads project configuration<br />and target presets</div><div style='font-size: 70%'>[Local files]</div>" .->29
    16-. "<div>Runs the configured build and<br />collects diagnostics and<br />outputs</div><div style='font-size: 70%'>[Configured process]</div>" .->34
    16-. "<div>Requests launch or attach<br />using resolved artifacts</div><div style='font-size: 70%'></div>" .->17
    18-. "<div>Binds registered views for<br />selected-session media and<br />input requests</div><div style='font-size: 70%'></div>" .->11
    19-. "<div>Binds registered views for<br />debugger queries and commands</div><div style='font-size: 70%'></div>" .->11
    20-. "<div>Binds registered views for<br />media, snapshot, test, and<br />diagnostic requests</div><div style='font-size: 70%'></div>" .->11
    21-. "<div>Binds registered views for<br />scoped agent requests</div><div style='font-size: 70%'></div>" .->11
    22-. "<div>Starts or attaches a<br />configured scoped agent</div><div style='font-size: 70%'>[Configured process and MCP stdio where supported]</div>" .->35
    17-. "<div>Resolves the selected adapter<br />and invokes normalized<br />operations</div><div style='font-size: 70%'></div>" .->25
    25-. "<div>Exposes the negotiated<br />session and optional<br />capability ports</div><div style='font-size: 70%'></div>" .->17

  end
```

### Adapter components

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/exports/mermaid/structurizr-AdapterComponents.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Component View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    31("<div style='font-weight: bold'>UAE Developer</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns the UAE40 profile,<br />control service, isolated<br />worker and UAE-specific<br />protocol and diagnostics. The<br />desktop-facing interface is<br />pending.</div>")
    click 31 https://github.com/sharpninja/uae-developer "https://github.com/sharpninja/uae-developer"
    style 31 fill:#57636b,stroke:#3c454a,color:#ffffff
    32("<div style='font-weight: bold'>VICE</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External x64sc process and<br />Commodore 64 runtime. Its<br />binary monitor is the<br />documented debugger<br />interface.</div>")
    click 32 https://vice-emu.sourceforge.io/vice_2.html "https://vice-emu.sourceforge.io/vice_2.html"
    style 32 fill:#57636b,stroke:#3c454a,color:#ffffff
    33("<div style='font-weight: bold'>ViceSharp</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External .NET Commodore<br />emulator host with published<br />gRPC contracts.</div>")
    click 33 https://github.com/sharpninja/vice-sharp "https://github.com/sharpninja/vice-sharp"
    style 33 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#d9a669,color:#d9a669

        16("<div style='font-weight: bold'>Project and Launch Workflow</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Selects the target preset,<br />runs the configured build,<br />opens source diagnostics, and<br />launches or attaches after a<br />successful build.</div>")
        style 16 fill:#275c60,stroke:#d9a669,color:#ffffff
        17("<div style='font-weight: bold'>Session Coordinator</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Opens a versioned adapter<br />session, owns its lifetime<br />and bundle lease, routes<br />typed capability requests,<br />and projects state, control<br />events, and bounded media<br />streams.</div>")
        style 17 fill:#275c60,stroke:#d9a669,color:#ffffff
        25("<div style='font-weight: bold'>Adapter Catalog and Host Contract</div><div style='font-size: 70%; margin-top: 0px'>[Component: Versioned .NET contracts]</div><div style='font-size: 80%; margin-top:10px'>Loads the selected installed<br />binding and its factory.<br />Defines .NET session<br />identity, version<br />negotiation, capability<br />ports, typed results,<br />resumable events, and<br />separate media streams.</div>")
        style 25 fill:#275c60,stroke:#d9a669,color:#ffffff
        26("<div style='font-weight: bold'>UAE Adapter</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET; desktop-facing transport pending]</div><div style='font-size: 80%; margin-top:10px'>Translates UAE40 profile and<br />session operations. Exposes<br />UAE-specific debugger data<br />through optional extensions.</div>")
        style 26 fill:#275c60,stroke:#d9a669,color:#ffffff
        27("<div style='font-weight: bold'>VICE Adapter</div><div style='font-size: 70%; margin-top: 0px'>[Component: Process and VICE binary monitor]</div><div style='font-size: 80%; margin-top:10px'>Launches the configured x64sc<br />executable and maps supported<br />C64 debugger operations from<br />the loopback binary monitor.<br />Video, audio, and input paths<br />need separate integration.</div>")
        style 27 fill:#275c60,stroke:#d9a669,color:#ffffff
        28("<div style='font-weight: bold'>ViceSharp Adapter</div><div style='font-size: 70%; margin-top: 0px'>[Component: ViceSharp gRPC contracts]</div><div style='font-size: 80%; margin-top:10px'>Attaches to a configured<br />ViceSharp host and maps<br />supported session, monitor,<br />media, video, input,<br />snapshot, and diagnostics<br />operations.</div>")
        style 28 fill:#275c60,stroke:#d9a669,color:#ffffff
      end

      29[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout,<br />preferences, configured<br />bucket sources, and project<br />settings with target preset,<br />pinned bundle, and user<br />artifact references.</div>")]
      style 29 fill:#275c60,stroke:#d9a669,color:#ffffff
      30[("<div style='font-weight: bold'>Local Emulator Bundle Store</div><div style='font-size: 70%; margin-top: 0px'>[Container: Per-user filesystem]</div><div style='font-size: 80%; margin-top:10px'>Holds verified, versioned<br />emulator archives and<br />expanded binaries, bindings,<br />install receipts, and the<br />last valid bucket metadata<br />for offline use.</div>")]
      style 30 fill:#275c60,stroke:#d9a669,color:#ffffff
    end

    25-. "<div>Reads the project's pinned<br />bundle version and manifest<br />revision</div><div style='font-size: 70%'></div>" .->29
    25-. "<div>Resolves verified local entry<br />points and holds the selected<br />version for the session</div><div style='font-size: 70%'></div>" .->30
    25-. "<div>Resolves UAE presets</div><div style='font-size: 70%'></div>" .->26
    25-. "<div>Resolves VICE presets</div><div style='font-size: 70%'></div>" .->27
    25-. "<div>Resolves ViceSharp presets</div><div style='font-size: 70%'></div>" .->28
    28-. "<div>Normalizes session state,<br />command outcomes, events, and<br />media streams</div><div style='font-size: 70%'></div>" .->25
    26-. "<div>Launches or attaches through<br />UAE control when a<br />desktop-facing bridge is<br />available</div><div style='font-size: 70%'>[Planned UAE control bridge]</div>" .->31
    27-. "<div>Starts x64sc and exchanges<br />supported debugger commands<br />and events</div><div style='font-size: 70%'>[Local process and loopback binary monitor]</div>" .->32
    28-. "<div>Attaches to a configured host<br />and uses its published<br />session services</div><div style='font-size: 70%'>[gRPC]</div>" .->33
    33-. "<div>Returns session data and<br />streams available events and<br />frames</div><div style='font-size: 70%'>[gRPC]</div>" .->28
    16-. "<div>Loads project configuration<br />and target presets</div><div style='font-size: 70%'>[Local files]</div>" .->29
    16-. "<div>Requests launch or attach<br />using resolved artifacts</div><div style='font-size: 70%'></div>" .->17
    17-. "<div>Resolves the selected adapter<br />and invokes normalized<br />operations</div><div style='font-size: 70%'></div>" .->25
    25-. "<div>Exposes the negotiated<br />session and optional<br />capability ports</div><div style='font-size: 70%'></div>" .->17

  end
```

### Emulator bundle install

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/exports/mermaid/structurizr-EmulatorBundleInstall.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    36("<div style='font-weight: bold'>Emulator Bucket Repositories</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Configured Git sources<br />publish per-emulator JSON<br />manifests pointing to<br />versioned release archives.</div>")
    style 36 fill:#57636b,stroke:#3c454a,color:#ffffff
    37("<div style='font-weight: bold'>Emulator Release Artifact Hosting</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts the versioned platform<br />archives referenced by the<br />bucket manifests.</div>")
    style 37 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#d9a669,color:#d9a669

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#d9a669,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#d9a669,color:#ffffff
        14("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 14 fill:#275c60,stroke:#d9a669,color:#ffffff
        15("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 15 fill:#275c60,stroke:#d9a669,color:#ffffff
        17("<div style='font-weight: bold'>Session Coordinator</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Opens a versioned adapter<br />session, owns its lifetime<br />and bundle lease, routes<br />typed capability requests,<br />and projects state, control<br />events, and bounded media<br />streams.</div>")
        style 17 fill:#275c60,stroke:#d9a669,color:#ffffff
        23("<div style='font-weight: bold'>Emulators Management View</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Browses buckets, compatible<br />releases, and installed<br />versions. Presents refresh,<br />install, update, rollback,<br />and remove actions and their<br />outcomes.</div>")
        style 23 fill:#275c60,stroke:#d9a669,color:#ffffff
        24("<div style='font-weight: bold'>Emulator Bundle Manager</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET, Git, JSON, SHA-256]</div><div style='font-size: 80%; margin-top:10px'>Reads Git bucket manifests at<br />a recorded commit, selects a<br />compatible host target,<br />verifies release archives,<br />and installs immutable<br />bundles with receipts.</div>")
        style 24 fill:#275c60,stroke:#d9a669,color:#ffffff
        25("<div style='font-weight: bold'>Adapter Catalog and Host Contract</div><div style='font-size: 70%; margin-top: 0px'>[Component: Versioned .NET contracts]</div><div style='font-size: 80%; margin-top:10px'>Loads the selected installed<br />binding and its factory.<br />Defines .NET session<br />identity, version<br />negotiation, capability<br />ports, typed results,<br />resumable events, and<br />separate media streams.</div>")
        style 25 fill:#275c60,stroke:#d9a669,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#d9a669,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.Input (ICommand)]</div><div style='font-size: 80%; margin-top:10px'>Pairs a shared RelayCommand<br />or AsyncRelayCommand with a<br />stable ID, label slug, icon<br />slug, and default keyboard<br />gesture. Exposes availability<br />and execution state and<br />raises requests on registered<br />views.</div>")
        style 5 fill:#275c60,stroke:#d9a669,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#d9a669,color:#ffffff
      end

      29[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout,<br />preferences, configured<br />bucket sources, and project<br />settings with target preset,<br />pinned bundle, and user<br />artifact references.</div>")]
      style 29 fill:#275c60,stroke:#d9a669,color:#ffffff
      30[("<div style='font-weight: bold'>Local Emulator Bundle Store</div><div style='font-size: 70%; margin-top: 0px'>[Container: Per-user filesystem]</div><div style='font-size: 80%; margin-top:10px'>Holds verified, versioned<br />emulator archives and<br />expanded binaries, bindings,<br />install receipts, and the<br />last valid bucket metadata<br />for offline use.</div>")]
      style 30 fill:#275c60,stroke:#d9a669,color:#ffffff
    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    29[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout,<br />preferences, configured<br />bucket sources, and project<br />settings with target preset,<br />pinned bundle, and user<br />artifact references.</div>")]
    style 29 fill:#275c60,stroke:#d9a669,color:#ffffff
    30[("<div style='font-weight: bold'>Local Emulator Bundle Store</div><div style='font-size: 70%; margin-top: 0px'>[Container: Per-user filesystem]</div><div style='font-size: 80%; margin-top:10px'>Holds verified, versioned<br />emulator archives and<br />expanded binaries, bindings,<br />install receipts, and the<br />last valid bucket metadata<br />for offline use.</div>")]
    style 30 fill:#275c60,stroke:#d9a669,color:#ffffff
    36("<div style='font-weight: bold'>Emulator Bucket Repositories</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Configured Git sources<br />publish per-emulator JSON<br />manifests pointing to<br />versioned release archives.</div>")
    style 36 fill:#57636b,stroke:#3c454a,color:#ffffff
    37("<div style='font-weight: bold'>Emulator Release Artifact Hosting</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Hosts the versioned platform<br />archives referenced by the<br />bucket manifests.</div>")
    style 37 fill:#57636b,stroke:#3c454a,color:#ffffff

    1-. "<div>1. Open Emulators to install<br />a compatible version</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>2. Show available and<br />installed emulator versions</div><div style='font-size: 70%'></div>" .->23
    23-. "<div>3. Invoke Install for the<br />selected emulator bundle</div><div style='font-size: 70%'></div>" .->5
    5-. "<div>4. Raise the registered<br />installation request</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    11-. "<div>5. Submit the bundle and<br />version selection</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>6. Dispatch the typed bundle<br />installation command</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>7. Install the selected<br />bundle for this host</div><div style='font-size: 70%'></div>" .->24
    24-. "<div>8. Read the JSON manifest at<br />its recorded Git commit</div><div style='font-size: 70%'>[Git and JSON]</div>" .->36
    24-. "<div>9. Download the archive for<br />the compatible runtime<br />identifier</div><div style='font-size: 70%'>[HTTPS]</div>" .->37
    24-. "<div>10. Verify SHA-256 and<br />publish the staged bundle<br />with its receipt</div><div style='font-size: 70%'></div>" .->30
    10-. "<div>11. Publish the installation<br />outcome for Emulators</div><div style='font-size: 70%'></div>" .->15
    8-. "<div>12. Schedule the outcome for<br />the originating management<br />view</div><div style='font-size: 70%'></div>" .->14
    14-. "<div>13. Deliver the outcome on<br />the UI thread</div><div style='font-size: 70%'></div>" .->11
    17-. "<div>14. Resolve the selected<br />bundle when launching a<br />project</div><div style='font-size: 70%'></div>" .->25
    25-. "<div>15. Read the project version<br />and manifest revision</div><div style='font-size: 70%'></div>" .->29
    25-. "<div>16. Resolve and retain the<br />pinned installed entry points</div><div style='font-size: 70%'></div>" .->30

  end
```

### Emulator session contract

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/exports/mermaid/structurizr-EmulatorSessionContract.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    33("<div style='font-weight: bold'>ViceSharp</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External .NET Commodore<br />emulator host with published<br />gRPC contracts.</div>")
    click 33 https://github.com/sharpninja/vice-sharp "https://github.com/sharpninja/vice-sharp"
    style 33 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#d9a669,color:#d9a669

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#d9a669,color:#ffffff
        15("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 15 fill:#275c60,stroke:#d9a669,color:#ffffff
        17("<div style='font-weight: bold'>Session Coordinator</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Opens a versioned adapter<br />session, owns its lifetime<br />and bundle lease, routes<br />typed capability requests,<br />and projects state, control<br />events, and bounded media<br />streams.</div>")
        style 17 fill:#275c60,stroke:#d9a669,color:#ffffff
        18("<div style='font-weight: bold'>Emulation and Replay View</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Presents video, input<br />capture, host volume, and<br />available frame capture. A<br />seekable recording drives the<br />replay playhead; live<br />emulation shows elapsed time.</div>")
        style 18 fill:#275c60,stroke:#d9a669,color:#ffffff
        25("<div style='font-weight: bold'>Adapter Catalog and Host Contract</div><div style='font-size: 70%; margin-top: 0px'>[Component: Versioned .NET contracts]</div><div style='font-size: 80%; margin-top:10px'>Loads the selected installed<br />binding and its factory.<br />Defines .NET session<br />identity, version<br />negotiation, capability<br />ports, typed results,<br />resumable events, and<br />separate media streams.</div>")
        style 25 fill:#275c60,stroke:#d9a669,color:#ffffff
        28("<div style='font-weight: bold'>ViceSharp Adapter</div><div style='font-size: 70%; margin-top: 0px'>[Component: ViceSharp gRPC contracts]</div><div style='font-size: 80%; margin-top:10px'>Attaches to a configured<br />ViceSharp host and maps<br />supported session, monitor,<br />media, video, input,<br />snapshot, and diagnostics<br />operations.</div>")
        style 28 fill:#275c60,stroke:#d9a669,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#d9a669,color:#ffffff
      end

    end

    33("<div style='font-weight: bold'>ViceSharp</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External .NET Commodore<br />emulator host with published<br />gRPC contracts.</div>")
    click 33 https://github.com/sharpninja/vice-sharp "https://github.com/sharpninja/vice-sharp"
    style 33 fill:#57636b,stroke:#3c454a,color:#ffffff

    8-. "<div>1. Dispatch the typed attach<br />request</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>2. Open the requested session<br />under its project context</div><div style='font-size: 70%'></div>" .->17
    17-. "<div>3. Load the pinned adapter<br />and negotiate the contract<br />version</div><div style='font-size: 70%'></div>" .->25
    25-. "<div>4. Open an attach session<br />using its configured endpoint</div><div style='font-size: 70%'></div>" .->28
    28-. "<div>5. Read host state and check<br />supported operations</div><div style='font-size: 70%'>[gRPC]</div>" .->33
    33-. "<div>6. Return the session state<br />and available features</div><div style='font-size: 70%'>[gRPC]</div>" .->28
    28-. "<div>7. Normalize backend state<br />and expose negotiated<br />capability ports</div><div style='font-size: 70%'></div>" .->25
    25-. "<div>8. Return session identity,<br />capabilities, and event<br />cursor</div><div style='font-size: 70%'></div>" .->17
    17-. "<div>9. Publish state and enable<br />supported actions</div><div style='font-size: 70%'></div>" .->15
    10-. "<div>10. Submit a scoped execution<br />command and observe its<br />correlated outcome</div><div style='font-size: 70%'></div>" .->17
    17-. "<div>11. Invoke the advertised<br />execution port</div><div style='font-size: 70%'></div>" .->25
    25-. "<div>12. Translate the typed<br />execution request</div><div style='font-size: 70%'></div>" .->28
    28-. "<div>13. Send the authorized gRPC<br />request</div><div style='font-size: 70%'>[gRPC]</div>" .->33
    33-. "<div>14. Return command status and<br />stream supported<br />notifications</div><div style='font-size: 70%'>[gRPC]</div>" .->28
    28-. "<div>15. Expose normalized results<br />and sequenced control events</div><div style='font-size: 70%'></div>" .->25
    25-. "<div>16. Return the operation<br />result and event updates</div><div style='font-size: 70%'></div>" .->17
    17-. "<div>17. Reconcile operation and<br />state revisions</div><div style='font-size: 70%'></div>" .->15
    17-. "<div>18. Deliver the selected<br />bounded video stream<br />separately from control<br />events</div><div style='font-size: 70%'></div>" .->18

  end
```

### Command dispatch

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/exports/mermaid/structurizr-CommandDispatch.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    34("<div style='font-weight: bold'>Project Build Toolchain</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Operator-configured compiler,<br />assembler, or build task that<br />produces artifacts and<br />diagnostics for the current<br />project.</div>")
    style 34 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#d9a669,color:#d9a669

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#d9a669,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#d9a669,color:#ffffff
        14("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 14 fill:#275c60,stroke:#d9a669,color:#ffffff
        15("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 15 fill:#275c60,stroke:#d9a669,color:#ffffff
        16("<div style='font-weight: bold'>Project and Launch Workflow</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Selects the target preset,<br />runs the configured build,<br />opens source diagnostics, and<br />launches or attaches after a<br />successful build.</div>")
        style 16 fill:#275c60,stroke:#d9a669,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#d9a669,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.Input (ICommand)]</div><div style='font-size: 80%; margin-top:10px'>Pairs a shared RelayCommand<br />or AsyncRelayCommand with a<br />stable ID, label slug, icon<br />slug, and default keyboard<br />gesture. Exposes availability<br />and execution state and<br />raises requests on registered<br />views.</div>")
        style 5 fill:#275c60,stroke:#d9a669,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#d9a669,color:#ffffff
      end

    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    34("<div style='font-weight: bold'>Project Build Toolchain</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Operator-configured compiler,<br />assembler, or build task that<br />produces artifacts and<br />diagnostics for the current<br />project.</div>")
    style 34 fill:#57636b,stroke:#3c454a,color:#ffffff

    1-. "<div>1. Choose Build Project from<br />the menu, from the command<br />bar, or with its shortcut</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>2. Execute the shared Build<br />Project AsyncRelayCommand</div><div style='font-size: 70%'>[ICommand]</div>" .->5
    5-. "<div>3. Raise CommandRequested on<br />the originating registered<br />view</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    11-. "<div>4. Deliver request ID,<br />ViewKey, and captured context<br />to the registered subscriber</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>5. Dispatch the typed Build<br />Project request</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>6. Recheck context and<br />publish the pending operation</div><div style='font-size: 70%'></div>" .->15
    10-. "<div>7. Run the registered<br />build-only handler</div><div style='font-size: 70%'></div>" .->16
    16-. "<div>8. Run the configured build<br />and collect diagnostics</div><div style='font-size: 70%'>[Configured process]</div>" .->34
    10-. "<div>9. Publish completion or<br />source diagnostics</div><div style='font-size: 70%'></div>" .->15
    8-. "<div>10. Schedule the correlated<br />result for the originating<br />registration</div><div style='font-size: 70%'></div>" .->14
    14-. "<div>11. Apply the result on the<br />UI thread if the originating<br />view is still registered</div><div style='font-size: 70%'></div>" .->11
    11-. "<div>12. Observe the updated build<br />output and diagnostics</div><div style='font-size: 70%'></div>" .->15
    4-. "<div>13. Render updated observable<br />properties</div><div style='font-size: 70%'>[Avalonia bindings]</div>" .->11

  end
```

### Tabbed document save

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/exports/mermaid/structurizr-DocumentMdiSave.mmd)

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
        style 3 fill:#ffffff,stroke:#d9a669,color:#d9a669

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#d9a669,color:#ffffff
        12("<div style='font-weight: bold'>Editor Tab ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>One observable IView per<br />editor tab. Each registers<br />directly with the document<br />controller and raises events<br />for the document captured at<br />invocation.</div>")
        style 12 fill:#275c60,stroke:#d9a669,color:#ffffff
        14("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 14 fill:#275c60,stroke:#d9a669,color:#ffffff
        15("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 15 fill:#275c60,stroke:#d9a669,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#d9a669,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.Input (ICommand)]</div><div style='font-size: 80%; margin-top:10px'>Pairs a shared RelayCommand<br />or AsyncRelayCommand with a<br />stable ID, label slug, icon<br />slug, and default keyboard<br />gesture. Exposes availability<br />and execution state and<br />raises requests on registered<br />views.</div>")
        style 5 fill:#275c60,stroke:#d9a669,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#d9a669,color:#ffffff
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
    10-. "<div>10. Save the captured<br />document and publish the<br />outcome</div><div style='font-size: 70%'></div>" .->15
    9-. "<div>11. Schedule the correlated<br />outcome for the original<br />registration</div><div style='font-size: 70%'></div>" .->14
    14-. "<div>12. Deliver the result to the<br />same editor tab if its<br />registration is live</div><div style='font-size: 70%'></div>" .->12

  end
```

### Source editor workflow

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/exports/mermaid/structurizr-SourceEditorWorkflow.mmd)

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
        style 3 fill:#ffffff,stroke:#d9a669,color:#d9a669

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#d9a669,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#d9a669,color:#ffffff
        12("<div style='font-weight: bold'>Editor Tab ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>One observable IView per<br />editor tab. Each registers<br />directly with the document<br />controller and raises events<br />for the document captured at<br />invocation.</div>")
        style 12 fill:#275c60,stroke:#d9a669,color:#ffffff
        13("<div style='font-weight: bold'>Source Editor</div><div style='font-size: 70%; margin-top: 0px'>[Component: AvaloniaEdit.TextEditor]</div><div style='font-size: 80%; margin-top:10px'>Renders the per-tab buffer,<br />caret, selection, undo<br />history, highlighting,<br />diagnostics links, and<br />breakpoint markers. Keeps<br />document and debugger<br />commands on the registered<br />view's dispatch path.</div>")
        style 13 fill:#275c60,stroke:#d9a669,color:#ffffff
        15("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 15 fill:#275c60,stroke:#d9a669,color:#ffffff
        20("<div style='font-weight: bold'>Media, Tests, and Diagnostics</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Presents media and snapshot<br />workflows, test results,<br />operation progress, and<br />failure evidence with<br />adapter-provided identity and<br />compatibility.</div>")
        style 20 fill:#275c60,stroke:#d9a669,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#d9a669,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#d9a669,color:#ffffff
      end

    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    4-. "<div>1. Show the build diagnostics</div><div style='font-size: 70%'></div>" .->20
    20-. "<div>2. Request navigation to the<br />diagnostic's project file and<br />line</div><div style='font-size: 70%'></div>" .->11
    11-. "<div>3. Raise the source<br />navigation command on the<br />registered diagnostics view</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>4. Resolve the source<br />location and dispatch the<br />open or select request</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>5. Publish the selected<br />document and source location</div><div style='font-size: 70%'></div>" .->15
    12-. "<div>6. Observe the selected<br />document and location</div><div style='font-size: 70%'></div>" .->15
    4-. "<div>7. Open or select the editor<br />tab</div><div style='font-size: 70%'></div>" .->13
    13-. "<div>8. Reveal the file and source<br />range in AvaloniaEdit</div><div style='font-size: 70%'></div>" .->12
    1-. "<div>9. Edit the source in its<br />independent tab buffer</div><div style='font-size: 70%'></div>" .->13

  end
```

### System wait cursor

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/exports/mermaid/structurizr-SystemWaitCursor.mmd)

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
        style 3 fill:#ffffff,stroke:#d9a669,color:#d9a669

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#d9a669,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#d9a669,color:#ffffff
        15("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 15 fill:#275c60,stroke:#d9a669,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#d9a669,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.Input (ICommand)]</div><div style='font-size: 80%; margin-top:10px'>Pairs a shared RelayCommand<br />or AsyncRelayCommand with a<br />stable ID, label slug, icon<br />slug, and default keyboard<br />gesture. Exposes availability<br />and execution state and<br />raises requests on registered<br />views.</div>")
        style 5 fill:#275c60,stroke:#d9a669,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#d9a669,color:#ffffff
      end

    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    1-. "<div>1. Invoke a command that<br />temporarily blocks<br />interaction in one UI region</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>2. Execute the registered<br />asynchronous command</div><div style='font-size: 70%'>[ICommand]</div>" .->5
    5-. "<div>3. Raise the command request<br />on the originating view</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    11-. "<div>4. Submit the request to its<br />registered workbench<br />controller</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>5. Start the typed background<br />operation</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>6. Publish the interaction<br />block for the affected scope</div><div style='font-size: 70%'></div>" .->15
    4-. "<div>7. Apply the native wait<br />cursor to the blocked region<br />on the UI thread</div><div style='font-size: 70%'></div>" .->15
    1-. "<div>8. Continue using available<br />controls while the operation<br />runs</div><div style='font-size: 70%'></div>" .->4
    10-. "<div>9. Release this operation's<br />block on completion, failure,<br />or cancellation</div><div style='font-size: 70%'></div>" .->15
    4-. "<div>10. Restore the normal cursor<br />when the last block on the<br />region clears</div><div style='font-size: 70%'></div>" .->15

  end
```

### Command localization

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/exports/mermaid/structurizr-CommandLocalization.mmd)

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
        style 3 fill:#ffffff,stroke:#d9a669,color:#d9a669

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#d9a669,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#d9a669,color:#ffffff
        14("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 14 fill:#275c60,stroke:#d9a669,color:#ffffff
        15("<div style='font-weight: bold'>IDE State (Model)</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Provides observable<br />workspace, presentation<br />culture, active document and<br />target, selected session,<br />availability, operation<br />state, interaction blocks by<br />scope, and diagnostics.</div>")
        style 15 fill:#275c60,stroke:#d9a669,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#d9a669,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.Input (ICommand)]</div><div style='font-size: 80%; margin-top:10px'>Pairs a shared RelayCommand<br />or AsyncRelayCommand with a<br />stable ID, label slug, icon<br />slug, and default keyboard<br />gesture. Exposes availability<br />and execution state and<br />raises requests on registered<br />views.</div>")
        style 5 fill:#275c60,stroke:#d9a669,color:#ffffff
        6("<div style='font-weight: bold'>Localization Service</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET localization]</div><div style='font-size: 80%; margin-top:10px'>Resolves typed text and image<br />slugs through exact locale,<br />parent locales, and bundled<br />English. Formats messages and<br />refreshes workbench<br />presentation when the UI<br />culture changes.</div>")
        style 6 fill:#275c60,stroke:#d9a669,color:#ffffff
        7[("<div style='font-weight: bold'>Locale Catalogs</div><div style='font-size: 70%; margin-top: 0px'>[Component: BCP 47 locale tags]</div><div style='font-size: 80%; margin-top:10px'>Supplies versioned catalogs<br />of strings, message patterns,<br />and local SVG or PNG<br />resources. Includes the<br />bundled default catalog and<br />validated language packs.</div>")]
        style 7 fill:#275c60,stroke:#d9a669,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#d9a669,color:#ffffff
      end

      29[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout,<br />preferences, configured<br />bucket sources, and project<br />settings with target preset,<br />pinned bundle, and user<br />artifact references.</div>")]
      style 29 fill:#275c60,stroke:#d9a669,color:#ffffff
    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    29[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout,<br />preferences, configured<br />bucket sources, and project<br />settings with target preset,<br />pinned bundle, and user<br />artifact references.</div>")]
    style 29 fill:#275c60,stroke:#d9a669,color:#ffffff

    1-. "<div>1. Choose French (Canada) as<br />the IDE display language</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>2. Invoke the registered<br />display-language command</div><div style='font-size: 70%'>[ICommand]</div>" .->5
    5-. "<div>3. Raise the language-change<br />request on the registered<br />preferences view</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    11-. "<div>4. Submit the requested<br />locale and originating<br />registration</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>5. Dispatch the typed<br />display-language change</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>6. Persist the selected<br />language</div><div style='font-size: 70%'>[Local files]</div>" .->29
    10-. "<div>7. Publish the selected<br />presentation culture</div><div style='font-size: 70%'></div>" .->15
    8-. "<div>8. Schedule the<br />language-change outcome for<br />the preferences view</div><div style='font-size: 70%'></div>" .->14
    14-. "<div>9. Deliver the outcome to the<br />originating preferences view</div><div style='font-size: 70%'></div>" .->11
    6-. "<div>10. Observe the change to<br />fr-CA</div><div style='font-size: 70%'></div>" .->15
    6-. "<div>11. Notify open views to<br />refresh localized resources</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>12. Read the same label slug,<br />icon slug, and default<br />gesture</div><div style='font-size: 70%'>[ICommand]</div>" .->5
    4-. "<div>13. Resolve the label and<br />icon by their typed slugs</div><div style='font-size: 70%'></div>" .->6
    6-. "<div>14. Look up each resource in<br />fr-CA, fr, then en</div><div style='font-size: 70%'></div>" .->7

  end
```

### Build, launch, and debug

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/exports/mermaid/structurizr-BuildLaunchDebug.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Dynamic View: Retro IDE - Retro IDE Desktop"]
    style diagram fill:#ffffff,stroke:#ffffff

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff

    31("<div style='font-weight: bold'>UAE Developer</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns the UAE40 profile,<br />control service, isolated<br />worker and UAE-specific<br />protocol and diagnostics. The<br />desktop-facing interface is<br />pending.</div>")
    click 31 https://github.com/sharpninja/uae-developer "https://github.com/sharpninja/uae-developer"
    style 31 fill:#57636b,stroke:#3c454a,color:#ffffff
    34("<div style='font-weight: bold'>Project Build Toolchain</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Operator-configured compiler,<br />assembler, or build task that<br />produces artifacts and<br />diagnostics for the current<br />project.</div>")
    style 34 fill:#57636b,stroke:#3c454a,color:#ffffff

    subgraph 2 ["Retro IDE"]
      style 2 fill:#ffffff,stroke:#1b4043,color:#1b4043

      subgraph 3 ["Retro IDE Desktop"]
        style 3 fill:#ffffff,stroke:#d9a669,color:#d9a669

        10("<div style='font-weight: bold'>CQRS Unit of Work</div><div style='font-size: 70%; margin-top: 0px'>[Component: Custom .NET command and query handlers]</div><div style='font-size: 80%; margin-top:10px'>Owns IDE application logic.<br />Dispatches typed commands and<br />read-only queries to<br />registered handlers with<br />scoped context, validates<br />eligibility, and returns or<br />publishes their outcomes.</div>")
        style 10 fill:#275c60,stroke:#d9a669,color:#ffffff
        11("<div style='font-weight: bold'>IDE ViewModels (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.ComponentModel and SimpleMVC]</div><div style='font-size: 80%; margin-top:10px'>Implement IView with a stable<br />ViewKey. Raise<br />CommandRequested, receive<br />correlated results on the UI<br />thread, and expose observable<br />properties through<br />ObservableObject.</div>")
        style 11 fill:#275c60,stroke:#d9a669,color:#ffffff
        14("<div style='font-weight: bold'>Avalonia UI Dispatcher</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia Dispatcher.UIThread]</div><div style='font-size: 80%; margin-top:10px'>Schedules callbacks on the UI<br />thread. The dispatch owner<br />checks its originating<br />registration inside the<br />callback before applying the<br />result.</div>")
        style 14 fill:#275c60,stroke:#d9a669,color:#ffffff
        16("<div style='font-weight: bold'>Project and Launch Workflow</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Selects the target preset,<br />runs the configured build,<br />opens source diagnostics, and<br />launches or attaches after a<br />successful build.</div>")
        style 16 fill:#275c60,stroke:#d9a669,color:#ffffff
        17("<div style='font-weight: bold'>Session Coordinator</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET]</div><div style='font-size: 80%; margin-top:10px'>Opens a versioned adapter<br />session, owns its lifetime<br />and bundle lease, routes<br />typed capability requests,<br />and projects state, control<br />events, and bounded media<br />streams.</div>")
        style 17 fill:#275c60,stroke:#d9a669,color:#ffffff
        18("<div style='font-weight: bold'>Emulation and Replay View</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Presents video, input<br />capture, host volume, and<br />available frame capture. A<br />seekable recording drives the<br />replay playhead; live<br />emulation shows elapsed time.</div>")
        style 18 fill:#275c60,stroke:#d9a669,color:#ffffff
        19("<div style='font-weight: bold'>Debugger and Guest Inspectors</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Displays target-aware<br />registers, address spaces,<br />disassembly, source,<br />breakpoints, console, logs,<br />and optional guest tools.<br />Keeps raw views available<br />when symbols or guest<br />features are unavailable.</div>")
        style 19 fill:#275c60,stroke:#d9a669,color:#ffffff
        25("<div style='font-weight: bold'>Adapter Catalog and Host Contract</div><div style='font-size: 70%; margin-top: 0px'>[Component: Versioned .NET contracts]</div><div style='font-size: 80%; margin-top:10px'>Loads the selected installed<br />binding and its factory.<br />Defines .NET session<br />identity, version<br />negotiation, capability<br />ports, typed results,<br />resumable events, and<br />separate media streams.</div>")
        style 25 fill:#275c60,stroke:#d9a669,color:#ffffff
        26("<div style='font-weight: bold'>UAE Adapter</div><div style='font-size: 70%; margin-top: 0px'>[Component: .NET; desktop-facing transport pending]</div><div style='font-size: 80%; margin-top:10px'>Translates UAE40 profile and<br />session operations. Exposes<br />UAE-specific debugger data<br />through optional extensions.</div>")
        style 26 fill:#275c60,stroke:#d9a669,color:#ffffff
        4("<div style='font-weight: bold'>Workbench and Docking (View)</div><div style='font-size: 70%; margin-top: 0px'>[Component: Avalonia and Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Hosts menus, command bars,<br />keyboard bindings, documents,<br />and docked tools. Presents<br />command metadata and<br />localization, and applies the<br />system wait cursor to<br />logically blocked UI.</div>")
        style 4 fill:#275c60,stroke:#d9a669,color:#ffffff
        5("<div style='font-weight: bold'>Predefined Command Catalog</div><div style='font-size: 70%; margin-top: 0px'>[Component: CommunityToolkit.Mvvm.Input (ICommand)]</div><div style='font-size: 80%; margin-top:10px'>Pairs a shared RelayCommand<br />or AsyncRelayCommand with a<br />stable ID, label slug, icon<br />slug, and default keyboard<br />gesture. Exposes availability<br />and execution state and<br />raises requests on registered<br />views.</div>")
        style 5 fill:#275c60,stroke:#d9a669,color:#ffffff
        8("<div style='font-weight: bold'>Main MVC Controller</div><div style='font-size: 70%; margin-top: 0px'>[Component: GPS.SimpleMVC 2.0.0]</div><div style='font-size: 80%; margin-top:10px'>Owns dispatch and result<br />delivery for views registered<br />directly with it. Provides<br />the shared execution entry<br />point for typed requests from<br />all controllers into the<br />custom Unit of Work.</div>")
        style 8 fill:#275c60,stroke:#d9a669,color:#ffffff
      end

    end

    1["<div style='font-weight: bold'>Retro Developer</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>Edits, builds, runs, tests,<br />and debugs software for a<br />selected retrocomputing<br />target.</div>"]
    style 1 fill:#265462,stroke:#1a3a44,color:#ffffff
    31("<div style='font-weight: bold'>UAE Developer</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns the UAE40 profile,<br />control service, isolated<br />worker and UAE-specific<br />protocol and diagnostics. The<br />desktop-facing interface is<br />pending.</div>")
    click 31 https://github.com/sharpninja/uae-developer "https://github.com/sharpninja/uae-developer"
    style 31 fill:#57636b,stroke:#3c454a,color:#ffffff
    34("<div style='font-weight: bold'>Project Build Toolchain</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Operator-configured compiler,<br />assembler, or build task that<br />produces artifacts and<br />diagnostics for the current<br />project.</div>")
    style 34 fill:#57636b,stroke:#3c454a,color:#ffffff

    1-. "<div>1. Choose Start Debugging for<br />the selected project and<br />target</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>2. Execute the shared Start<br />Debugging AsyncRelayCommand</div><div style='font-size: 70%'>[ICommand]</div>" .->5
    5-. "<div>3. Raise Start Debugging<br />through the registered view's<br />CommandRequested event</div><div style='font-size: 70%'>[RelayCommand or AsyncRelayCommand]</div>" .->11
    11-. "<div>4. Submit the Start Debugging<br />request with its origin and<br />context</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>5. Dispatch the typed Start<br />Debugging request</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>6. Run the registered<br />build-and-launch handler</div><div style='font-size: 70%'></div>" .->16
    16-. "<div>7. Build and read<br />diagnostics. Stop here on<br />failure.</div><div style='font-size: 70%'>[Configured process]</div>" .->34
    16-. "<div>8. On success, launch or<br />attach using resolved<br />artifacts</div><div style='font-size: 70%'></div>" .->17
    17-. "<div>9. Get the selected adapter<br />and start the session</div><div style='font-size: 70%'></div>" .->25
    25-. "<div>10. Dispatch the UAE40<br />operation</div><div style='font-size: 70%'></div>" .->26
    26-. "<div>11. Request start through the<br />planned UAE bridge</div><div style='font-size: 70%'>[Planned UAE control bridge]</div>" .->31
    8-. "<div>12. Schedule the launch<br />result for the originating<br />view</div><div style='font-size: 70%'></div>" .->14
    14-. "<div>13. Deliver the launch result<br />to the originating view</div><div style='font-size: 70%'></div>" .->11
    1-. "<div>14. Open and view the<br />Emulation tab</div><div style='font-size: 70%'></div>" .->18
    18-. "<div>15. Request active-session<br />media through the registered<br />view</div><div style='font-size: 70%'></div>" .->11
    11-. "<div>16. Submit the active-session<br />media query</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>17. Dispatch the media query</div><div style='font-size: 70%'></div>" .->10
    10-. "<div>18. Read available media for<br />the selected session</div><div style='font-size: 70%'></div>" .->17
    19-. "<div>19. On a breakpoint, request<br />stopped state and bind<br />supported step actions</div><div style='font-size: 70%'></div>" .->11
    11-. "<div>20. Submit debugger queries<br />or raise command requests<br />from the registered debugger<br />view</div><div style='font-size: 70%'>[IView events]</div>" .->8
    8-. "<div>21. Dispatch the debugger<br />query or command</div><div style='font-size: 70%'></div>" .->10

  end
```

### Windows deployment

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/exports/mermaid/structurizr-WindowsDeployment.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Deployment View: Windows Development"]
    style diagram fill:#ffffff,stroke:#ffffff

    subgraph 126 ["Developer Workstation"]
      style 126 fill:#ffffff,stroke:#1b4043,color:#ffffff

      127("<div style='font-weight: bold'>Retro IDE Desktop</div><div style='font-size: 70%; margin-top: 0px'>[Container: .NET, Avalonia, Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Owns the workbench, user<br />workflows, selected-session<br />state, and emulator adapter<br />components.</div>")
      style 127 fill:#275c60,stroke:#d9a669,color:#ffffff
      128[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout,<br />preferences, configured<br />bucket sources, and project<br />settings with target preset,<br />pinned bundle, and user<br />artifact references.</div>")]
      style 128 fill:#275c60,stroke:#d9a669,color:#ffffff
      130[("<div style='font-weight: bold'>Local Emulator Bundle Store</div><div style='font-size: 70%; margin-top: 0px'>[Container: Per-user filesystem]</div><div style='font-size: 80%; margin-top:10px'>Holds verified, versioned<br />emulator archives and<br />expanded binaries, bindings,<br />install receipts, and the<br />last valid bucket metadata<br />for offline use.</div>")]
      style 130 fill:#275c60,stroke:#d9a669,color:#ffffff
      132("<div style='font-weight: bold'>UAE Developer</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns the UAE40 profile,<br />control service, isolated<br />worker and UAE-specific<br />protocol and diagnostics. The<br />desktop-facing interface is<br />pending.</div>")
      style 132 fill:#57636b,stroke:#3c454a,color:#ffffff
      134("<div style='font-weight: bold'>VICE</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External x64sc process and<br />Commodore 64 runtime. Its<br />binary monitor is the<br />documented debugger<br />interface.</div>")
      style 134 fill:#57636b,stroke:#3c454a,color:#ffffff
      136("<div style='font-weight: bold'>ViceSharp</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External .NET Commodore<br />emulator host with published<br />gRPC contracts.</div>")
      style 136 fill:#57636b,stroke:#3c454a,color:#ffffff
    end

    127-. "<div>Reads and writes workspace<br />settings and layouts through<br />handlers</div><div style='font-size: 70%'>[Local files]</div>" .->128
    127-. "<div>Installs verified files and<br />receipts atomically and<br />caches valid catalog metadata</div><div style='font-size: 70%'></div>" .->130
    127-. "<div>Launches or attaches through<br />UAE control when a<br />desktop-facing bridge is<br />available</div><div style='font-size: 70%'>[Planned UAE control bridge]</div>" .->132
    127-. "<div>Starts x64sc and exchanges<br />supported debugger commands<br />and events</div><div style='font-size: 70%'>[Local process and loopback binary monitor]</div>" .->134
    136-. "<div>Returns session data and<br />streams available events and<br />frames</div><div style='font-size: 70%'>[gRPC]</div>" .->127
    127-. "<div>Attaches to a configured host<br />and uses its published<br />session services</div><div style='font-size: 70%'>[gRPC]</div>" .->136

  end
```

### Linux deployment

[Versioned Mermaid source](https://github.com/sharpninja/retro-ide/blob/4008d274891c2987acafb053625d2a4dded6cc15/docs/architecture/structurizr/versions/design-07-source-editor/exports/mermaid/structurizr-LinuxDeployment.mmd)

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Deployment View: Linux Development"]
    style diagram fill:#ffffff,stroke:#ffffff

    subgraph 139 ["Developer Workstation"]
      style 139 fill:#ffffff,stroke:#1b4043,color:#ffffff

      140("<div style='font-weight: bold'>Retro IDE Desktop</div><div style='font-size: 70%; margin-top: 0px'>[Container: .NET, Avalonia, Dock.Avalonia]</div><div style='font-size: 80%; margin-top:10px'>Owns the workbench, user<br />workflows, selected-session<br />state, and emulator adapter<br />components.</div>")
      style 140 fill:#275c60,stroke:#d9a669,color:#ffffff
      141[("<div style='font-weight: bold'>Local Workspace Settings</div><div style='font-size: 70%; margin-top: 0px'>[Container: Local files]</div><div style='font-size: 80%; margin-top:10px'>Stores IDE layout,<br />preferences, configured<br />bucket sources, and project<br />settings with target preset,<br />pinned bundle, and user<br />artifact references.</div>")]
      style 141 fill:#275c60,stroke:#d9a669,color:#ffffff
      143[("<div style='font-weight: bold'>Local Emulator Bundle Store</div><div style='font-size: 70%; margin-top: 0px'>[Container: Per-user filesystem]</div><div style='font-size: 80%; margin-top:10px'>Holds verified, versioned<br />emulator archives and<br />expanded binaries, bindings,<br />install receipts, and the<br />last valid bucket metadata<br />for offline use.</div>")]
      style 143 fill:#275c60,stroke:#d9a669,color:#ffffff
      145("<div style='font-weight: bold'>UAE Developer</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>Owns the UAE40 profile,<br />control service, isolated<br />worker and UAE-specific<br />protocol and diagnostics. The<br />desktop-facing interface is<br />pending.</div>")
      style 145 fill:#57636b,stroke:#3c454a,color:#ffffff
      147("<div style='font-weight: bold'>VICE</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External x64sc process and<br />Commodore 64 runtime. Its<br />binary monitor is the<br />documented debugger<br />interface.</div>")
      style 147 fill:#57636b,stroke:#3c454a,color:#ffffff
      149("<div style='font-weight: bold'>ViceSharp</div><div style='font-size: 70%; margin-top: 0px'>[Software System]</div><div style='font-size: 80%; margin-top:10px'>External .NET Commodore<br />emulator host with published<br />gRPC contracts.</div>")
      style 149 fill:#57636b,stroke:#3c454a,color:#ffffff
    end

    140-. "<div>Reads and writes workspace<br />settings and layouts through<br />handlers</div><div style='font-size: 70%'>[Local files]</div>" .->141
    140-. "<div>Installs verified files and<br />receipts atomically and<br />caches valid catalog metadata</div><div style='font-size: 70%'></div>" .->143
    140-. "<div>Launches or attaches through<br />UAE control when a<br />desktop-facing bridge is<br />available</div><div style='font-size: 70%'>[Planned UAE control bridge]</div>" .->145
    140-. "<div>Starts x64sc and exchanges<br />supported debugger commands<br />and events</div><div style='font-size: 70%'>[Local process and loopback binary monitor]</div>" .->147
    149-. "<div>Returns session data and<br />streams available events and<br />frames</div><div style='font-size: 70%'>[gRPC]</div>" .->140
    140-. "<div>Attaches to a configured host<br />and uses its published<br />session services</div><div style='font-size: 70%'>[gRPC]</div>" .->149

  end
```
