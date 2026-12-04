# Metadata Server

`XppVsCode.Server.exe` is F&O Studio's .NET Framework 4.8 (x64) server. It replaces what Visual Studio hosts for Dynamics 365 Finance and Operations development: the metadata services, the label store, the project system, cross-reference queries and the X++ parser. It is also the MCP server that gives Copilot its agent tools.

It loads Microsoft's D365FO assemblies from your own `PackagesLocalDirectory\bin` at run time; none of them ship with F&O Studio.

## When this page helps

- You want to know what runs when you open a designer, save code or let Copilot change an element.
- You change the server and need to know where things are and what to test.
- You run the server outside VS Code (see [MCP-Server-Outside-VS-Code](MCP-Server-Outside-VS-Code)).

## Command line

```
XppVsCode.Server.exe --config <XPPConfig json> [--project <file.rnrproj>] [--allow-data] [--activity-log] [--rules <agent-rules.md>]
XppVsCode.Server.exe --sql-check ...
XppVsCode.Server.exe --restore-xref ...
```

| Argument | Effect |
| --- | --- |
| `--config` | The D365FO configuration to use instead of the registry's active one |
| `--project` | The active D365FO project (`.rnrproj`); project tools and "project only" builds use it |
| `--allow-data` | Serves business data (`xpp/data`) and Copilot checkpoint listing and revert. The extension passes it to its own processes only |
| `--activity-log` | Writes every tool call to `activity.jsonl` and enforces the Copilot scope and checkpoints. The extension passes it to the MCP server only |
| `--rules` | Appends the team's `.xpp/agent-rules.md` (up to 20,000 characters) to the MCP instructions |
| `--sql-check`, `--restore-xref` | Setup helpers for **Connect to Environment** (SQL Server LocalDB check, cross-reference database restore); no metadata is loaded |

The server exits with code 1 and logs "No usable D365FO configuration" when the configuration has no `FrameworkDirectory` or no reference packages.

## Startup

[server/Program.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Program.cs):

1. Reads the configuration (`DynamicsConfigurationReader`): `--config` if given, else the registry's `CurrentMetadataConfig`. It takes `ModelStoreFolder` as the custom metadata folder, `ReferencePackagesPaths` as reference folders, and `FrameworkDirectory`.
2. Registers `AppDomain.AssemblyResolve` to load assemblies from `<FrameworkDirectory>\bin`.
3. Calls `Run`, marked `NoInlining`, so that D365FO types are resolved only after the handler exists.
4. `Run` composes the services (see below), creates the bridge dispatcher, the in-process `BridgeClient`, the `ToolRouter` with its cross-reference actions, and the stdio server, and starts reading requests.

## Components

```mermaid
flowchart TB
    STDIO["McpStdioServer<br/>(stdin/stdout, one JSON message per line)"]
    ROUTER["ToolRouter<br/>agent tools (Tools.json)"]
    CI["CodeIntel<br/>xpp/lang"]
    DATA["DataQueryService<br/>xpp/data"]
    TRACE["TraceService<br/>xpp/trace"]
    BC["BridgeClient (in-process)"]
    DISP["MetaModelBridgeServer<br/>action registry, lock, write policy"]
    SVC["BridgeServices<br/>MetaModelBridge, BuildService, ModelService,<br/>LabelService, ProjectPackageService, ..."]
    HOST["MetadataHost<br/>disk provider + IMetaModelService"]
    LBL["LabelStore"]
    PRJ["XppProject (.rnrproj)"]
    XREF["XRefQuery (cross-reference DB)"]

    STDIO -->|tools/list, tools/call| ROUTER
    STDIO -->|xpp/bridge| BC
    STDIO --> CI
    STDIO --> DATA
    STDIO --> TRACE
    ROUTER --> BC
    ROUTER --> XREF
    CI --> BC
    CI --> XREF
    BC --> DISP
    DISP --> SVC
    SVC --> HOST
    SVC --> LBL
    SVC --> PRJ
```

### Transport: `McpStdioServer`

[server/McpStdioServer.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/McpStdioServer.cs) reads one JSON-RPC message per line from stdin and writes one single-line response per request to stdout. Stdout is protocol only; logs go to stderr with a timestamp.

| Method | Answer |
| --- | --- |
| `initialize` | Protocol version (as requested, default `2025-06-18`), `capabilities.tools`, `serverInfo` name `xpp-vscode`, and `instructions`: the embedded system prompt plus the team rules |
| `ping` | `{}` |
| `tools/list` | The listed agent tools with their definitions |
| `tools/call` | The tool's result |
| `xpp/bridge` | Raw JSON of a bridge action (for the extension) |
| `xpp/lang` | Language features (`CodeIntel`) |
| `xpp/data` | Business data; "Method not found" unless started with `--allow-data` |
| `xpp/trace` | Trace analysis (`analyze`, `children`, `close`) |

Messages without an id (notifications) get no response. Unknown methods get error `-32601`; exceptions become `-32603` with the message.

**Concurrency:** read-only tool calls (trait `ParallelRead`), `xpp/data` and `xpp/trace` run on the thread pool. Everything else runs in order on the reading thread. Calls that need the metadata API still take turns on the dispatcher's lock. Writes to stdout are locked so lines never interleave.

### The bridge dispatcher

`MetaModelBridgeServer` registers every metadata action once, with its `WriteKind`. `Dispatch` takes the lock (the metadata provider is not thread-safe), applies the write policy and the agent scope, runs the handler and turns exceptions into `{"success":false,"message":...}`. Cross-reference actions are registered by `ToolRouter.AddXRefActions` with `usesMetadata: false` and run without the lock. Details: [Bridge-Protocol](Bridge-Protocol).

### Services by role

[server/Ported/MetaModel/MetadataServices.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetadataServices.cs) splits the metadata operations into role interfaces. `Program.Run` composes them into `BridgeServices`:

| Role | Interface | Implementation |
| --- | --- | --- |
| Create, read, change, validate, delete elements | `IObjectStore` | `MetaModelBridge` |
| Find elements, type schemas, form layout, environment | `IMetadataDiscovery` | `MetaModelBridge` |
| Designer node tree, properties, node edits, drops, methods | `IElementDesigner` | `MetaModelBridge` |
| Active project and items, C# references | `IProjectService` | `MetaModelBridge` |
| Build, best practice, deployable package, table sync | `IBuildService` | `BuildService` |
| Models and packages | `IModelService` | `ModelService` |
| Label files | `ILabelService` | `LabelService` |
| `.axpp` export and import | `IProjectPackageService` | `ProjectPackageService` |
| Table relations (ERD, incoming relations) | `ITableRelations` | `TableRelationsService` |
| Table data shape (labels, enums, per-company, date-effective) | `ITableDataShape` | `TableDataShapeService` |
| Static performance findings | `IPerformanceAnalysis` | `PerformanceAnalysisService` |
| Extension compatibility, wrapper drift, collisions | `IExtensionCompatibility` | `ExtensionCompatibilityService` |
| SSRS report designs and preview | `IReportDesigns` | `MetaModelBridge` |
| Write policy (custom models only) | `IWritePolicy` | `MetaModelBridge` |
| Copilot scope and checkpoints | `IAgentSession` | `MetaModelBridge`; `AgentWrites` only with `--activity-log`, `Checkpoints` only with `--allow-data` |

`MetaModelBridge` is split into partial files by section (`Validation`, `Discovery`, `TypeOperations`, `Apply`, `Extract`, `ElementDesigner`, `FormRender`, `Reports`, `Security` and more). [MetaModelBridge.ElementTypes.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.ElementTypes.cs) is the table of element types with type-specific create, update and read code; types without an entry use the generic metadata-provider paths. Create saves a blank element and then applies the request through Update, so both share one code path.

### `Host/`: headless replacements for Visual Studio

| Class | Replaces | How |
| --- | --- | --- |
| `MetadataHost` | Visual Studio's metadata services | `new MetadataProviderFactory().CreateDiskProvider(...)` over the reference folders and the custom folder, then `new MetaModelServiceFactory().Create(provider)`. New packages go to the custom folder (`MetadataPath`) |
| `LabelStore` | Label editor storage | Reads and writes `<root>\<Package>\<Model>\AxLabelFile\LabelResources\<lang>\<Id>.<lang>.label.txt` (`Id=Text`, comment lines start with ` ;`, sorted by ID). Writes only under the custom metadata folder; validates label file IDs and languages before building paths |
| `XppProject` | Project system | Edits `.rnrproj` (MSBuild XML) the way Visual Studio saves it: `<Content Include="AxClass\Name">` items, `<Folder>` entries, references to C# projects and assemblies |
| `ProjectReferences` | Visual Studio's build tasks | Builds referenced C# projects with MSBuild and copies their run-time files into the package `bin`; same rules as the extension's [src/dotnetReferences.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/dotnetReferences.ts) |
| `ThreadHelper` | Visual Studio's UI thread checks | No-op; the dispatcher serializes calls instead |
| `BridgeClient` | The HTTP bridge of the Visual Studio version | In-process call to `MetaModelBridgeServer.Dispatch` |
| `DataQueryService`, `ReadOnlySql`, `QueryPlan` | none | Business data (`xpp/data`: `test`, `browse`, `query`, `plan`, `cancel`) |
| `TraceService` | Trace Parser | `.etl` analysis with the platform's event manifests |
| `ActivityLog` | none | `activity.jsonl` and element snapshots for Copilot Activity |
| `SqlSetup` | Power Platform Tools setup | LocalDB check and cross-reference restore |
| `Reports/*` | Report designer runtime | Report preview, rendering and image measuring |

### Metadata loading

`MetadataHost.EnsureLoaded` loads the provider and the meta-model service once, under a lock, and publishes the pair only when both are complete. Microsoft's descriptor reader uses a process-wide dictionary without a lock; two loads at once fail with "An item with the same key has already been added". Background work, such as the form extension validator warm-up, must never trigger the first load. `Reset()` drops the cache so the next access sees files changed outside the process.

### Agent tools

`ToolRouter` ([server/Ported/Tools/ToolRouter.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/ToolRouter.cs)) registers each tool with a handler and traits ([McpTools.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/McpTools.cs)):

| Trait | Meaning |
| --- | --- |
| `ParallelRead` | Read-only; runs in parallel with other requests |
| `WritesElement` | Changes one element; the activity log keeps it before and after |
| `Unlisted` | Served but not in `tools/list` (an alias, such as `xpp_update_current_object`) |

Tool definitions (name, description, input schema) are in `server/Resources/Tools.json`, embedded in the exe. `AttachDefinitions` checks that every definition has a registered tool and every listed tool has a definition; otherwise the server refuses to start. `tools/list` is generated from the registry. The released v0.19.1 server lists 45 tools. See [MCP-Agent-Tools](MCP-Agent-Tools).

Other tool classes: `XRefQuery` (where-used through SQL against the cross-reference database), `ModelObjectLister` (model contents from disk), `CodeSearch`, `CodeExamples`, `MessageTrace`, `SecurityAnalysis`, `DeprecationReport`, `DocSearchHandler` (Microsoft Learn only), `ReportTools`, `ChangedElementsReport` and `AgentGuide`.

### Builds run by the server

The extension builds with xppc and LabelC itself ([Build-Project-and-Model](Build-Project-and-Model)). The server has its own `BuildService` for the agent tools `xpp_build`, `xpp_check_best_practice` and `xpp_package`: it runs `LabelC.exe`, `xppc.exe`, `xppbp.exe` and `RunPackageCreationAll.ps1` from the same `bin` folder. The bridge action `sync_tables` runs `SyncEngine.exe` for given tables on cloud-hosted and VHD environments.

### Analysis and tracing

- `server/Analysis/PerformanceRules.cs` holds the static performance rules ([Performance-Rules-Reference](Performance-Rules-Reference)).
- `server/Analysis/TraceAnalyzer.cs` and `server/Tracing/` (`EtwFileReader`, `EventManifest`) read `.etl` files without Trace Parser. The server keeps the most recent traces in memory so the panel can load calls the first report left out. See [Analyze-Trace](Analyze-Trace).

## Files the server writes

| File | When |
| --- | --- |
| Element XML in the custom metadata folder | metadata writes, through the metadata API |
| Label text files in the custom metadata folder | label writes |
| `.rnrproj` | add, remove, references |
| `%LOCALAPPDATA%\XppVsCode\activity.jsonl`, `snapshots\` | MCP server only (`--activity-log`); the log is halved when it grows too large |
| `%LOCALAPPDATA%\XppVsCode\checkpoints\<id>\` | MCP server, while a checkpoint is open |
| `%LOCALAPPDATA%\XppVsCode\activeProject.txt` | `xpp_select_project` |
| `%TEMP%\XppVsCodeBridge.log` | bridge errors and some request traces |

## Limitations

- Windows, x64, .NET Framework 4.8. It needs a D365FO installation (UDE metadata, cloud-hosted or VHD) whose `bin` folder has `Microsoft.Dynamics.AX.Metadata.dll`.
- One metadata request at a time; long writes block other metadata reads in the same process. Cross-reference queries, data queries and trace analysis do not wait for the lock.
- Microsoft's X++ language server is not used; language features come from `CodeIntel` and the cross-reference database.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| "No usable D365FO configuration" in the **X++** output, server exits with code 1 | The configuration has no `FrameworkDirectory` or no reference packages | Run [Connect-to-Environment](Connect-to-Environment) or [Select-Environment](Select-Environment) |
| "The X++ server stopped" | The process exited (see the exit code in **X++** output) | **F&O Studio: Restart X++ Server**; check the **X++** output for the cause |
| "X++ server did not answer ... within 180s" | A long metadata operation, or the server is stuck | Wait, then restart the server |
| "Tool definitions don't match the registered tools" at start | A tool was added to `ToolRouter` without a `Tools.json` definition, or the reverse | Add both (contributors) |
| "An item with the same key has already been added" | Two metadata loads at once | Should not happen since `EnsureLoaded`; report it with **Report a Problem…** |

## Related

- [Architecture](Architecture)
- [Bridge-Protocol](Bridge-Protocol)
- [Security-Model](Security-Model)
- [MCP-Agent-Tools](MCP-Agent-Tools)
- [MCP-Server-Outside-VS-Code](MCP-Server-Outside-VS-Code)
- [Building-from-Source](Building-from-Source)
- [Testing-the-Extension](Testing-the-Extension)
