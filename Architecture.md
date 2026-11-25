# Architecture

F&O Studio has three parts: a TypeScript VS Code extension, a Node library for the cloud operations (`@fno-studio/core`), and a .NET Framework metadata server (`XppVsCode.Server.exe`). The extension owns the UI. The server works on Dynamics 365 Finance and Operations metadata with Microsoft's own metadata API, loaded from your installation. The core library talks to Dataverse and the unified developer environment (UDE).

This page shows how the parts fit together. The pages under Related go deeper into each part.

## The three parts

| Part | Folder | Language and runtime | What it does |
| --- | --- | --- | --- |
| Extension | `src/` | TypeScript, VS Code extension host | Views, designers (webviews), code view, language features, commands, build with xppc and LabelC, debugger, database UI, sign-in, settings and state |
| Core library | `core/` | TypeScript, Node 20+, no VS Code | Dataverse client, deploy and database sync, SysTest runs, just-in-time SQL credentials, the data client, environment discovery, UDE connection check and setup, deployed-versus-built staleness |
| Metadata server | `server/` | C#, .NET Framework 4.8, x64 | Reads and writes metadata through Microsoft's metadata API, labels, `.rnrproj` projects, cross-reference queries, code intelligence, analysis, report designs and preview, trace parsing, business data queries, and the MCP agent tools |

There is no other runtime dependency: `package.json` has no `dependencies`, only development tools.

## How they connect

```mermaid
flowchart LR
    subgraph VSCode["VS Code"]
        EXT["Extension (src/)"]
        CORE["@fno-studio/core (core/dist)"]
        COP["GitHub Copilot (agent mode)"]
    end
    subgraph Servers["XppVsCode.Server.exe processes"]
        S1["Extension server<br/>--allow-data"]
        S2["Language server<br/>--allow-data"]
        S3["MCP server<br/>--activity-log [--rules]"]
    end
    D365["PackagesLocalDirectory\\bin<br/>(Microsoft assemblies, xppc, LabelC)"]
    META["Metadata folders<br/>(reference + custom)"]
    XREF["Cross-reference DB<br/>(SQL LocalDB)"]
    DV["Dataverse / UDE"]
    SQL["Business database<br/>(AxDB or UDE Azure SQL)"]

    EXT -- "JSON-RPC over stdio<br/>xpp/bridge, xpp/lang, xpp/data, xpp/trace" --> S1
    EXT -- "xpp/lang" --> S2
    COP -- "MCP over stdio<br/>tools/list, tools/call" --> S3
    EXT --> CORE
    CORE -- "HTTPS" --> DV
    S1 --> D365
    S2 --> D365
    S3 --> D365
    S1 --> META
    S3 --> META
    S1 --> XREF
    S2 --> XREF
    S3 --> XREF
    S1 --> SQL
    EXT -- "spawns" --> D365
```

- The extension starts two server processes of its own (see [Extension-Internals](Extension-Internals)): one for designers, the code view and explorers, and one for language features, "so index builds never block the designers". Both get `--allow-data`.
- VS Code starts a third process for Copilot, from the MCP server definition the extension registers. It gets `--activity-log` and, when the workspace has `.xpp/agent-rules.md`, `--rules`. It never gets `--allow-data`, so Copilot's process cannot reach business data through the server.
- The core library runs inside the extension host. It never shows UI and never reads settings: the extension passes sign-in, logging, progress, cancellation and options in. See [Core-Library](Core-Library).

## What each process is started with

| Process | Started by | Arguments | Source |
| --- | --- | --- | --- |
| Extension server | `XppServerClient` | `--config <json> --allow-data [--project <rnrproj>]` | [src/serverClient.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/serverClient.ts) |
| Language server | a second `XppServerClient` | same | [src/extension.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/extension.ts) |
| MCP server | VS Code, from `registerMcpServerDefinitionProvider('xpp.mcp', ...)` | `--config <json> --activity-log [--project <rnrproj>] [--rules <file>]` | [src/mcpProvider.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/mcpProvider.ts) |

`--config` is the active environment's XPPConfig JSON file. `--project` is the active D365FO project. When the environment, the project or the team rules file changes, the MCP definition gets a new version string (a hash of config, project and rules timestamp), and VS Code restarts the MCP server with the new arguments. The extension restarts its own two servers when the environment or the `xpp.project` setting changes.

The server also has two command-line modes the extension uses during environment setup: `--sql-check` and `--restore-xref` (`server/Host/SqlSetup.cs`). In those modes it does not load metadata.

## Where the environment comes from

All parts read the same D365FO development configuration Visual Studio uses:

1. The registry key `HKCU\Software\Microsoft\Dynamics\AX7\Development\Configurations`, value `CurrentMetadataConfig`, points at the active JSON configuration under `%LOCALAPPDATA%\Microsoft\Dynamics365\XPPConfig`.
2. The JSON gives `ModelStoreFolder` (your custom metadata), `ReferencePackagesPaths` (standard packages), `FrameworkDirectory` (PackagesLocalDirectory, whose `bin` folder holds xppc, LabelC and Microsoft's assemblies), the cross-reference database and more.

Each VS Code window can select its own environment ([Select-Environment](Select-Environment)); the extension then passes that configuration file to the servers with `--config`. Reading the configuration is in core (`core/src/environment/discovery.ts`) for the extension, and in `server/Ported/DynamicsConfigurationReader.cs` for the server.

## Microsoft components, loaded not shipped

F&O Studio never redistributes Microsoft's D365FO assemblies or tools.

- The server compiles against `PackagesLocalDirectory\bin` with `<Private>false</Private>` references, so the assemblies are not copied to its output.
- At run time, `Program.Main` registers an `AssemblyResolve` handler that loads them from `<FrameworkDirectory>\bin` of your configuration. This happens before any D365FO type is touched: `Program.Run` is marked `NoInlining` so the runtime does not resolve those types early.
- The extension runs `xppc.exe`, `LabelC.exe`, `xppbp`, `reportsc` and the deployment package script from the same `bin` folder.
- The release build fails when `server/bin` or the VSIX contains a Microsoft assembly (see [Release-Process](Release-Process)).
- The report preview uses Microsoft's Report Viewer runtime, which the extension downloads from nuget.org only after you accept Microsoft's licence.

## Request flow examples

### Opening a table in the designer

```mermaid
sequenceDiagram
    participant U as You
    participant E as Extension (elementDesigner.ts)
    participant S as Extension server
    participant M as Metadata API
    U->>E: Open Designer on CustGroup
    E->>S: xpp/bridge get_element_tree {objectType: AxTable, objectName: CustGroup}
    S->>M: read AxTable CustGroup (disk provider)
    M-->>S: typed metadata object
    S-->>E: node tree JSON
    E-->>U: webview with nodes and Properties grid
```

### Copilot changing a class

```mermaid
sequenceDiagram
    participant C as Copilot
    participant S as MCP server
    participant P as Write policy and agent scope
    participant M as Metadata API
    C->>S: tools/call xpp_update_object
    S->>S: ActivityLog snapshot of the element
    S->>P: is the element in a custom model and in scope?
    P-->>S: allowed (checkpoint copy taken)
    S->>M: update through the metadata API
    S-->>C: result text (with best-practice warnings)
    S->>S: activity.jsonl entry for Copilot Activity
```

### Deploying to a UDE

The extension builds locally (xppc, LabelC, reportsc, PDB conversion), then calls core's `deployPackages`. Core zips each package, creates an `msprov_fnopackages` row in Dataverse, uploads the zip and starts `msprov_deploypackagetofinopsasync`, then polls the async operation. The server is not involved. See [Deploy-to-Environment](Deploy-to-Environment).

## State and files on disk

| What | Where | Written by |
| --- | --- | --- |
| Copilot tool calls and element snapshots | `%LOCALAPPDATA%\XppVsCode\activity.jsonl`, `snapshots\` | MCP server (`ActivityLog`) |
| Copilot scope and open checkpoint | `%LOCALAPPDATA%\XppVsCode\agentSession.json` | extension; read by the MCP server before each write |
| Checkpoint copies of elements | `%LOCALAPPDATA%\XppVsCode\checkpoints\<id>\` | MCP server |
| Project an agent selected | `%LOCALAPPDATA%\XppVsCode\activeProject.txt` | MCP server; the extension asks you before opening it |
| Bridge errors | `%TEMP%\XppVsCodeBridge.log` | any server process |
| Database credentials | VS Code secret storage (Windows Credential Manager) | extension |
| Built-versus-deployed state, usage counts | VS Code global state | extension |

Server logs go to stderr; the extension shows them in the **X++** output channel. Stdout is reserved for protocol messages.

## Design rules

These rules come from the project's contributor instructions and are enforced by tests where possible:

- **Metadata changes go through the metadata API.** The server never writes AOT XML by hand. `.rnrproj` files and label text files are not AOT metadata and are edited directly, the way Visual Studio saves them.
- **Only your own models are writable.** The bridge dispatcher checks every write action centrally (see [Bridge-Protocol](Bridge-Protocol) and [Security-Model](Security-Model)).
- **No Visual Studio dependency.** The server references only DLLs from the packages `bin` folder; no EnvDTE or `Microsoft.VisualStudio.*`.
- **Bounded output.** Agent tool results are kept short, because the agent's context is the budget.
- **The core has no VS Code.** `node scripts/check-core.js` fails when anything in `core/` imports `vscode`.
- **Metadata loads once, under a lock.** Microsoft's descriptor reader is not safe for two loads at once.

## Related

- [Extension-Internals](Extension-Internals)
- [Core-Library](Core-Library)
- [Metadata-Server](Metadata-Server)
- [Bridge-Protocol](Bridge-Protocol)
- [Security-Model](Security-Model)
- [MCP-Agent-Tools](MCP-Agent-Tools)
- [MCP-Server-Outside-VS-Code](MCP-Server-Outside-VS-Code)
- [Building-from-Source](Building-from-Source)
