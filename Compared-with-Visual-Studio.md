# Compared with Visual Studio

F&O Studio covers what the Visual Studio Dynamics 365 tools do for X++ development, in VS Code. Where it can, it uses the same compiler, scripts, file formats and metadata API as Visual Studio, so results are the same and the two can be used on the same machine. This page maps Visual Studio features to F&O Studio and says where they are the same, different or more.

If you come from Visual Studio, read this page with [Getting-Started](Getting-Started) and [Visual-Studio-Side-by-Side](Visual-Studio-Side-by-Side).

## How to read the table

- **Same** means the same compiler, script, file format or metadata API.
- **Different** means another way to get the same result.
- **More** means F&O Studio adds to what Visual Studio does.

## Feature map

| Visual Studio | F&O Studio | |
| --- | --- | --- |
| Application Explorer (classic and model view) | [Application-Explorer](Application-Explorer) | Same |
| Solution Explorer: X++ and C# projects, references | Project view with References, the solution's C# projects and their files; **Add Reference**, **New C# Project** ([Solution-View-and-CSharp-References](Solution-View-and-CSharp-References)) | Same `.rnrproj` items and `AxReference` elements; C# editing through the C# extension |
| Solution Explorer: Add > New Item | **New Element…** and the wizards ([New-Element](New-Element)) | Same element types, plus batch job, report, workflow, service, business event, number sequence and feature wizards |
| Element designers and the Properties window | [Element-Designer](Element-Designer) with a filterable, categorized Properties grid and pickers | Same metadata classes |
| Form designer | Form layout preview, form extensions, element designer for the nodes ([Form-Designer-and-Preview](Form-Designer-and-Preview)) | Same: a preview where clicking a section selects its control |
| Form patterns (Pattern property, pattern check) | New Form from Pattern…, Apply Form Pattern… ([Wizard-Form-from-Pattern](Wizard-Form-from-Pattern)) | Same pattern definitions and check; the controls a pattern requires are created for you and fields mapped into it |
| Code editor | [XPP-Code-View](XPP-Code-View) with completion, definitions, references, Chain of Command implementations, code lens, folding and formatting | Same code layout |
| Build models, build project | **Build Model**, **Build Project**; errors in Problems ([Build-Project-and-Model](Build-Project-and-Model)) | Same (xppc, LabelC) |
| Best practice checks | **Run Best Practice Checks on Project** ([Best-Practice-Checks](Best-Practice-Checks)) | Same (xppbp) |
| Synchronize database | **Synchronize Database** (Dataverse on UDE, SyncEngine on cloud-hosted and VHD), **Synchronize Table(s) with the Database** ([Synchronize-Database](Synchronize-Database)) | Same |
| Create deployment package, deploy | **Create Deployment Package…**, **Deploy Models to Environment** ([Deploy-to-Environment](Deploy-to-Environment)) | Same: the locally built packages go up through Dataverse |
| Model management | **Create Model…**, **Update Model Parameters…**, **View Model Dependencies…** ([Models-and-Model-Dependencies](Models-and-Model-Dependencies)) | Same |
| Import/Export project (`.axpp`) | **Import Project…**, **Export Project…** ([Export-and-Import-Projects](Export-and-Import-Projects)) | Same file format |
| Find references, metadata search, find labels, tag references | **Find References**, **Open Element…**, **Find Labels…**, **Find Tag References…** | Same cross-reference database |
| Compare | **Compare Code…**, **Compare Metadata…** in VS Code's diff editor ([Compare-Code-and-Metadata](Compare-Code-and-Metadata)) | Different view, same content |
| Launch debugger | **Launch Debugger** (DebuggerProxy with vsdbg on UDE; the C# extension's debugger on the local AOS) ([Debugger](Debugger)) | Same debugger proxy on UDE |
| Infolog | [Infolog](Infolog) in the F&O Studio panel | Same messages |
| Test Explorer (SysTest) | Test Explorer and **Run Tests** ([Test-Explorer](Test-Explorer), [Run-Tests](Run-Tests)) | Same runner on the environment |
| DGML diagrams | Hierarchy, references, dependencies and entity relationship diagrams, exportable as Mermaid ([Hierarchy-and-Reference-Diagrams](Hierarchy-and-Reference-Diagrams), [Entity-Relationship-Diagram](Entity-Relationship-Diagram)) | Different |
| Trace Parser | **Analyze Trace…** (own `.etl` reader, no import database) ([Analyze-Trace](Analyze-Trace)) | Different |
| Open in browser, table browser | **Open in Browser**, **Open Table Browser**, **Browse Table Data**, SQL queries ([Browse-Table-Data](Browse-Table-Data), [SQL-Query-Panel](SQL-Query-Panel)) | More |
| Report designer (`.rdl`) | [Report-Designer](Report-Designer) for precision designs, with a preview by Microsoft's report engine and a scan overlay; **New Report…** wizard | Same RDL; Visual Studio has no local preview. Charts, gauges, maps and subreports are kept but edited in the RDL |
| Data entity wizard | **New Data Entity…** (entity, staging table, privileges) and **New Table with Form…** ([Wizard-Data-Entity](Wizard-Data-Entity), [Wizard-Table-with-Form](Wizard-Table-with-Form)) | Same result, more elements |

## What is the same underneath

### Configuration

F&O Studio reads and writes the same development configuration Visual Studio uses: the registry value `CurrentMetadataConfig` under `HKCU\Software\Microsoft\Dynamics\AX7\Development\Configurations`, and the JSON files in `%LOCALAPPDATA%\Microsoft\Dynamics365\XPPConfig`. **Connect to Environment…** performs the same client setup as Visual Studio's Power Platform Tools for a UDE: download the metadata, restore the cross-reference database, link the runtime packages, write the configuration and make it active.

Visual Studio reads configurations with a strict parser and silently leaves out a file that lacks a required member. F&O Studio writes every member of Power Platform Tools' template and repairs files written by older versions, so Visual Studio can list and load them. See [Visual-Studio-Side-by-Side](Visual-Studio-Side-by-Side).

### Metadata

The metadata server uses Microsoft's metadata API (`MetadataProviderFactory().CreateDiskProvider`, `MetaModelServiceFactory().Create`) from your `PackagesLocalDirectory\bin`. The element designer is generated from the same metadata classes Visual Studio's designer uses, so node order and properties match. Labels are stored in the same label text files, sorted by ID as Visual Studio's label editor does. Projects are `.rnrproj` files saved the way Visual Studio saves them. See [Metadata-Server](Metadata-Server).

### Build

**Build Project** and **Build Model** run LabelC and then xppc with the same arguments Visual Studio passes, and reportsc for reports. Before compiling, referenced C# projects are built and their files copied into the package's `bin` folder, as Visual Studio's build tasks do. Best practice uses xppbp. **Create Deployment Package…** runs `RunPackageCreationAll.ps1`, the script Visual Studio runs.

### Deploy and tests on a UDE

Deploy zips the locally built package folders, as Visual Studio does, and sends them through the environment's Dataverse (`msprov_fnopackages`, `msprov_deploypackagetofinopsasync`). Nothing is recompiled in the cloud, so your build and its debug symbols reach the environment. Tests run through the same Dataverse test runner Visual Studio's Test Explorer uses, against the deployed code. See [Core-Library](Core-Library).

### Debugging

On a UDE, Visual Studio's default debugging uses the FinOps tools' `DebuggerProxy.exe` in vsdbg mode. F&O Studio runs the same proxy as its debug adapter and attaches to `AXHost.exe`. Just My Code, symbols on demand and exception logging stay at Visual Studio's defaults unless you change them in `launch.json` ([Debugger-Options](Debugger-Options)).

## What is different

| Area | Visual Studio | F&O Studio |
| --- | --- | --- |
| Editor | Visual Studio editor | VS Code; X++ language features come from F&O Studio's own server and the cross-reference database, with a TextMate grammar |
| Code layout | Code editor per element | The same layout (declaration, then methods inside the class body) as a virtual `xpp:` document; methods of data sources, fields and controls open in their own editor |
| Diagrams | DGML | Webview diagrams, exportable as Mermaid or SVG |
| Traces | Trace Parser with an import database | F&O Studio's own `.etl` reader |
| Workspaces | One solution per Visual Studio instance | Each project opens in its own VS Code workspace; each workspace remembers its own environment |
| Projects | Required | Optional: you can browse, open and build models without one |

## What F&O Studio adds

- **Copilot agents and agent tools** on the real metadata API, with checkpoints, scope and an activity view ([Copilot-Agents](Copilot-Agents), [MCP-Agent-Tools](MCP-Agent-Tools)).
- **Data:** **Browse Table Data**, the SQL panel with **Explain Plan**, and [Database-Performance-Insights](Database-Performance-Insights).
- **Analysis:** [Analyze-Performance](Analyze-Performance), [Upgrade-Readiness](Upgrade-Readiness), [Standard-Code-Drift](Standard-Code-Drift), security and license analysis ([Security-View](Security-View)).
- **Review and release:** [Review-My-Changes](Review-My-Changes), [Pre-Deploy-Checklist](Pre-Deploy-Checklist).
- **Productivity:** [Search-Code](Search-Code), [Find-Similar-Implementations](Find-Similar-Implementations), [Find-Message-Source](Find-Message-Source), [Quick-Fixes](Quick-Fixes), [Run-Snippet](Run-Snippet), [Generate-SysTest-Class](Generate-SysTest-Class).
- **Report preview** with Microsoft's report engine and a scan overlay for preprinted stationery ([Report-Preview](Report-Preview), [Scan-Overlay-and-Measure](Scan-Overlay-and-Measure)).
- **Environment tools:** [Version-Drift-Guard](Version-Drift-Guard) (preview), [Open-Team-Repository](Open-Team-Repository) (preview).

## Environment differences

| Environment | Visual Studio | F&O Studio |
| --- | --- | --- |
| Unified developer environment | Power Platform Tools connect, build, deploy, test and debug | **Connect to Environment…**; build, deploy, sync, tests and debugging |
| Cloud-hosted or VHD | Runs on the VM against the local AOS | Works without a connection step; uses the local PackagesLocalDirectory, AOS and AxDB. Deploy and Run Tests are UDE-only and hidden. Run VS Code as administrator to build into PackagesLocalDirectory, as with Visual Studio. The debugger attaches to the local AOS (preview, needs the C# extension) |

## Using both

You can keep Visual Studio on the same machine. Both read the same active configuration, so switching environments in one shows in the other's configuration list. Visual Studio's FinOps tools must match the environment's metadata version, or its Application Explorer does not open; **Check Visual Studio's FinOps Tools Version** installs the matching tools when they differ. F&O Studio never depends on Visual Studio. See [Visual-Studio-Side-by-Side](Visual-Studio-Side-by-Side).

## Limitations

- F&O Studio is a preview. Some features have not been verified end to end on a live environment: the version drift guard, Open Team Repository on a real team repository, Try Data Entity and Try Service Operation, and Verify Changes in the Running App.
- In the Report Designer, charts, gauges, maps and subreports are kept but edited in the RDL.
- Windows only, as Visual Studio's Dynamics 365 tools.

## Related

- [Getting-Started](Getting-Started)
- [Visual-Studio-Side-by-Side](Visual-Studio-Side-by-Side)
- [Architecture](Architecture)
- [Command-Reference](Command-Reference)
- [FAQ](FAQ)
