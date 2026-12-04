# MCP Agent Tools

F&O Studio gives GitHub Copilot (and any other agent that speaks the Model Context Protocol) a set of `xpp_*` tools
that work on the real D365FO metadata through Microsoft's metadata API, the same API Visual Studio uses. The agent
reads, creates, extends, validates and builds elements with these tools instead of reading or writing AOT XML files.
There is no Visual Studio equivalent: in Visual Studio, Copilot has no access to the metadata API.

This page explains what the tools are, how they reach Copilot, the guarantees they give and how they are registered.
The tools themselves are described one by one on four pages:

| Page | Tools |
| --- | --- |
| [Agent-Tools-Metadata](Agent-Tools-Metadata) | Read, create, update, validate and delete elements; find and list elements; models and environment; labels; the project |
| [Agent-Tools-Analysis](Agent-Tools-Analysis) | References, examples, code search, message source, security and license, performance, traces, deprecations and upgrade, documentation, the development guide |
| [Agent-Tools-Reports](Agent-Tools-Reports) | SSRS precision designs: read, save, render, measure a scan, compare with a scan |
| [Agent-Tools-Build-and-Data](Agent-Tools-Build-and-Data) | Build, best practice, deployment package, Git changes, tests, business data, opening an element in the editor |

![Copilot Activity view with tool calls](images/copilot-activity.png)

## When to use it

You don't call the tools yourself. Copilot picks them when you ask it to work on X++ in agent mode, for example:

- "Add a field `ContosoPriority` to CustGroup through a table extension in my model and put it on the CustGroup form."
- "Who calls `SalesFormLetter.construct`? Show me how the callers use it."
- "Which license does the role TradeSalesClerk need, and why?"
- "Build my model and fix every error."

The F&O Studio agents ([Copilot-Agents](Copilot-Agents)) are written around these tools, but the tools also work in
plain Copilot agent mode and in other MCP hosts ([MCP-Server-Outside-VS-Code](MCP-Server-Outside-VS-Code)).

## Before you start

- F&O Studio installed and an active D365FO configuration (see [Connect-to-Environment](Connect-to-Environment) or
  [Cloud-Hosted-and-VHD-Environments](Cloud-Hosted-and-VHD-Environments)). The server loads Microsoft's assemblies
  from `PackagesLocalDirectory\bin` of that configuration.
- GitHub Copilot in VS Code, with agent mode. The tools appear under the MCP server **F&O Studio** in Copilot's tool
  picker.
- A D365FO project (`.rnrproj`) for tools that add to a project or build with `scope=project`
  ([D365FO-Projects](D365FO-Projects)).
- The cross-reference database of the configuration for `xpp_find_references`, `xpp_find_message_source` and the
  `[SysObsolete]` part of `xpp_find_deprecations`.
- Database credentials only for `xpp_query_data` ([Database-Access](Database-Access)).

## The two kinds of tools

| Kind | Tools | Served by | Available outside VS Code |
| --- | --- | --- | --- |
| MCP tools | 45 listed tools, from `xpp_create_object` to `xpp_compare_layout` | `XppVsCode.Server.exe` over stdio | Yes |
| VS Code language model tools | `xpp_open_element`, `xpp_run_tests`, `xpp_query_data`, `xpp_reconcile_data`, `xpp_deploy` | The extension (`vscode.lm.registerTool`) | No |

The five VS Code tools need the extension itself: `xpp_open_element` opens an editor, `xpp_run_tests` uses the
extension's Dataverse sign-in, and `xpp_query_data` and `xpp_reconcile_data` use its database credentials.
`xpp_query_data` asks you to confirm its single query; `xpp_reconcile_data` shows one confirmation listing all queries
in the suite. `xpp_deploy` resolves the local or UDE action first, then asks you to confirm that action (package(s),
target and sync mode, or the local full sync). In Copilot chat you can reference them by name: `#xppOpenElement`,
`#xppRunTests`, `#xppQueryData`, `#xppReconcileData`, `#xppDeploy`.

The server also serves one unlisted alias, `xpp_update_current_object`. It runs the same action as
`xpp_update_object` and is not shown in `tools/list`.

### All tools at a glance

| Tool | What it does | Page |
| --- | --- | --- |
| `xpp_read_object` | Read an element: declaration, methods, metadata | [Metadata](Agent-Tools-Metadata) |
| `xpp_create_object` | Create an element or extension | [Metadata](Agent-Tools-Metadata) |
| `xpp_update_object` | Change an element of your model | [Metadata](Agent-Tools-Metadata) |
| `xpp_delete_object` | Delete an element of your model | [Metadata](Agent-Tools-Metadata) |
| `xpp_validate_object` | Check an element against expected metadata | [Metadata](Agent-Tools-Metadata) |
| `xpp_get_object_type_schema` | JSON schema of an element type | [Metadata](Agent-Tools-Metadata) |
| `xpp_get_form_layout` | Effective form layout with all extensions | [Metadata](Agent-Tools-Metadata) |
| `xpp_apply_form_pattern` | Lists form patterns; applies one: required controls, property values, field bindings | [Metadata](Agent-Tools-Metadata) |
| `xpp_find_object` | Find an element by name | [Metadata](Agent-Tools-Metadata) |
| `xpp_list_objects` | A few elements whose name contains a text | [Metadata](Agent-Tools-Metadata) |
| `xpp_list_model_objects` | What one model contains | [Metadata](Agent-Tools-Metadata) |
| `xpp_list_models` | All models with editability | [Metadata](Agent-Tools-Metadata) |
| `xpp_get_model_info` | One model: publisher, version, layer, dependencies | [Metadata](Agent-Tools-Metadata) |
| `xpp_get_environment` | Metadata folders, active project and model | [Metadata](Agent-Tools-Metadata) |
| `xpp_read_label` | Read or search labels | [Metadata](Agent-Tools-Metadata) |
| `xpp_create_label` | Create labels in your label file | [Metadata](Agent-Tools-Metadata) |
| `xpp_select_project` | List projects or switch the active one | [Metadata](Agent-Tools-Metadata) |
| `xpp_add_to_project` | Add an element to the active project | [Metadata](Agent-Tools-Metadata) |
| `xpp_list_project_items` | Items of the active project | [Metadata](Agent-Tools-Metadata) |
| `xpp_remove_from_project` | Exclude an element from the project | [Metadata](Agent-Tools-Metadata) |
| `xpp_find_references` | Where-used from the cross-reference database | [Analysis](Agent-Tools-Analysis) |
| `xpp_find_examples` | Standard implementations to follow | [Analysis](Agent-Tools-Analysis) |
| `xpp_search_code` | Text or regex search over all X++ source | [Analysis](Agent-Tools-Analysis) |
| `xpp_find_message_source` | The code that raises a message | [Analysis](Agent-Tools-Analysis) |
| `xpp_analyze_security` | License, access, role placement, gaps, SoD, report | [Analysis](Agent-Tools-Analysis) |
| `xpp_analyze_performance` | Static performance review | [Analysis](Agent-Tools-Analysis) |
| `xpp_analyze_trace` | Analyze a `.etl` trace | [Analysis](Agent-Tools-Analysis) |
| `xpp_find_deprecations` | Upgrade readiness of a model | [Analysis](Agent-Tools-Analysis) |
| `xpp_search_docs` | Search or fetch Microsoft Learn | [Analysis](Agent-Tools-Analysis) |
| `xpp_get_guide` | The full F&O Studio development guide by topic | [Analysis](Agent-Tools-Analysis) |
| `xpp_describe_data_model` | Effective fields, labels, relations, inheritance, writers and Fabric Link eligibility | [Analysis](Agent-Tools-Analysis) |
| `xpp_generate_data_dictionary` | Reporting data dictionary in Markdown or CSV | [Analysis](Agent-Tools-Analysis) |
| `xpp_plan_fabric_link` | Plan physical tables, inheritance dependencies and starter SQL views for Fabric or Synapse Link | [Analysis](Agent-Tools-Analysis) |
| `xpp_assess_bi_migration` | Assess BYOD and Entity Store migration as separate pathways | [Analysis](Agent-Tools-Analysis) |
| `xpp_generate_semantic_model` | Generate a Power BI / Fabric semantic model in PBIP/TMDL | [Analysis](Agent-Tools-Analysis) |
| `xpp_draft_bi_security` | Draft Power BI TMDL roles and Fabric SQL row-level security | [Analysis](Agent-Tools-Analysis) |
| `xpp_get_report_design` | Read an SSRS report and its layout in mm | [Reports](Agent-Tools-Reports) |
| `xpp_set_report_design` | Save, generate or copy a precision design | [Reports](Agent-Tools-Reports) |
| `xpp_render_report` | Render pages with Microsoft's report engine | [Reports](Agent-Tools-Reports) |
| `xpp_measure_image` | Measure a scanned form in mm | [Reports](Agent-Tools-Reports) |
| `xpp_compare_layout` | Overlay a rendered page on a scan | [Reports](Agent-Tools-Reports) |
| `xpp_build` | Build a model (LabelC + xppc) | [Build and Data](Agent-Tools-Build-and-Data) |
| `xpp_check_best_practice` | Run xppbp on a model | [Build and Data](Agent-Tools-Build-and-Data) |
| `xpp_package` | Create a deployable package | [Build and Data](Agent-Tools-Build-and-Data) |
| `xpp_deploy` | Deploy locally built packages to a connected UDE and/or synchronize its database (VS Code) | [Build and Data](Agent-Tools-Build-and-Data) |
| `xpp_diff_changes` | Elements changed in Git | [Build and Data](Agent-Tools-Build-and-Data) |
| `xpp_run_tests` | Run SysTest classes on the environment (VS Code) | [Build and Data](Agent-Tools-Build-and-Data) |
| `xpp_query_data` | One read-only SELECT on the business database (VS Code) | [Build and Data](Agent-Tools-Build-and-Data) |
| `xpp_reconcile_data` | Compare BI measures; one confirmation lists the read-only AxDB queries for the suite (VS Code) | [Build and Data](Agent-Tools-Build-and-Data) |
| `xpp_open_element` | Show an element in the editor or designer (VS Code) | [Build and Data](Agent-Tools-Build-and-Data) |

## How Copilot gets the tools

You don't configure anything. When the extension starts it registers an MCP server definition provider
(`contributes.mcpServerDefinitionProviders`, id `xpp.mcp`, label "F&O Studio (Dynamics 365 F&O)"). VS Code asks the
provider for the server and starts it when Copilot needs it:

```
server\bin\XppVsCode.Server.exe --config <active XPPConfig json> --activity-log [--project <rnrproj>] [--rules <.xpp\agent-rules.md>]
```

- `--config` is the configuration of the environment selected in this window ([Select-Environment](Select-Environment)).
- `--project` is the active D365FO project of the workspace, when there is one.
- `--rules` is the first workspace folder's `.xpp/agent-rules.md` ([Team-Rules](Team-Rules)), when it exists.
- `--activity-log` makes the server record each tool call for the [Copilot-Activity](Copilot-Activity) view.

The provider gives the server a version made of the configuration, the project and the rules file's time stamp. When
you switch environment, change `xpp.project` or edit the team rules, the version changes and VS Code restarts the
server with the new arguments. If the provider can't read the active environment, it writes
`MCP server not started: ...` to the F&O Studio output channel and offers no server.

When the server starts, its `initialize` answer carries the agent instructions: the built-in instructions
(`server/Resources/XppCopilotSystemPrompt.txt`: tool-first rules, ownership, extensibility decision tree, workflow,
naming and best practices) followed by your team rules, cut at 20,000 characters, under the heading
`TEAM RULES`. The team rules refine the built-in rules where they are stricter.

## Guarantees

The tools are built so an agent can't damage standard code or leave half-saved elements. These rules are enforced by
the server, not left to the agent's instructions.

### Metadata goes through the metadata API

Every read and write of elements goes through `IMetaModelService` and the disk metadata provider. Tool descriptions
and the agent instructions forbid reading or writing metadata files with the terminal. Parameters are JSON only: XML
or CDATA in `methods` or `declaration` is rejected with an error.

### Only your models change

Write actions are registered with a write kind (`Edit`, `Create`, `Copy`) and checked centrally before they run:

| Write kind | Check | Message when refused |
| --- | --- | --- |
| Edit (update, delete, report design...) | The element must belong to one of your models | `<Type> '<Name>' belongs to <model>, which you can't change. Create an extension in your model instead.` |
| Create, Copy | The target model must be one of your models | `Model '<model>' is not one of your custom models. Create objects in your own model.` |

"Your models" means models whose package lives in the custom metadata folder of the configuration (the
`ModelStoreFolder`) with a descriptor there. A partner's sealed model in that folder is still yours; a model in the
reference packages is not. Label files are written only under the custom metadata folder.

### All or nothing

`xpp_create_object` checks everything first (for example every relation: the related table and both fields must
exist) and saves nothing when any part fails. After a create or update the server validates the result and adds a
`Validation: PASSED` or `Validation: FAILED` line. A failed validation is reported as an error, with the hint to fix the
element with `xpp_update_object` or delete it with `xpp_delete_object`.

### Copilot scope and checkpoints

The extension's commands **Set Copilot Scope…**, **Start Copilot Checkpoint**, **Revert Copilot Changes Since the
Checkpoint…** and **End Copilot Checkpoint (Keep Changes)** write `%LOCALAPPDATA%\XppVsCode\agentSession.json`. The
MCP server reads it before every agent write:

- Elements outside the scope are refused with a message that lists the allowed elements. New elements are allowed and
  join the scope.
- While a checkpoint is open, the state of each element before its first change is saved, so the extension can restore
  it through the metadata API or delete elements the agent created.

See [Copilot-Checkpoints-and-Scope](Copilot-Checkpoints-and-Scope).

### Bounded output

The agent's context is the budget, so outputs are capped: `xpp_read_object` returns a summary for objects over 25,000
characters and lets the agent ask for sections; searches have `maxResults` with small defaults and hard maximums;
name scans stop after a few seconds and return partial results with a message; `xpp_get_guide` returns one topic.

### No business data and no secrets

The MCP server Copilot starts never serves business data: the data service exists only in the extension's own server
processes, which start with `--allow-data`. `xpp_query_data` runs in the extension, asks you to confirm each query,
and the agent never sees the connection or credentials. `xpp_reconcile_data` also runs in the extension and shows one
confirmation listing all queries in its suite.

## How it works

### Process and transport

`XppVsCode.Server.exe` is a .NET Framework 4.8 x64 console program. It reads one JSON-RPC message per line on stdin
and writes one per line on stdout; logs go to stderr. Before it touches a D365FO type it registers an `AssemblyResolve`
handler that loads assemblies from `<FrameworkDirectory>\bin`; no Microsoft assembly ships with F&O Studio.

Methods it answers:

| Method | Used by |
| --- | --- |
| `initialize`, `ping`, `tools/list`, `tools/call` | Any MCP client |
| `xpp/bridge`, `xpp/lang`, `xpp/trace` | The extension (designers, code view, language features, trace panel) |
| `xpp/data` | The extension's own processes only (started with `--allow-data`) |

### Parallel reads, ordered writes

Tools registered as read-only (`ParallelRead`) run on worker threads, so a search doesn't wait behind another search.
Other tools run in order. Calls that need the metadata API still take turns on one lock, because Microsoft's metadata
provider is not thread-safe. Cross-reference queries don't use the metadata API and don't take the lock.

### Registration

Each tool is registered once in `ToolRouter.RegisterTools`
([server/Ported/Tools/ToolRouter.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/ToolRouter.cs))
with a name, traits and a handler:

| Trait | Meaning |
| --- | --- |
| `ParallelRead` | Read-only; runs in parallel with other requests |
| `WritesElement` | Changes one element (`objectType`/`objectName`); the activity log keeps the element before and after |
| `Unlisted` | Served but not listed in `tools/list` (an alias) |

The definitions agents see (description and input schema) are in
[server/Resources/Tools.json](https://github.com/nazmolla/xpp-vscode/blob/main/server/Resources/Tools.json), embedded
in the exe. At start `McpToolRegistry.AttachDefinitions`
([server/Ported/Tools/McpTools.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/McpTools.cs))
matches the two: a definition without a registered tool, a listed tool without a definition, or a duplicate stops the
server. `tools/list` is generated from the registry, so what agents discover and what the server serves can't drift
apart.

Most metadata tools pass their arguments to a bridge action
([server/Ported/MetaModel/MetaModelBridgeServer.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridgeServer.cs)):
`xpp_create_object` → `create_object`, `xpp_build` → `build`, `xpp_package` → `create_package`. The bridge dispatcher
applies the lock, the write policy, the agent scope and the error envelope from each action's registration. See
[Bridge-Protocol](Bridge-Protocol) and [Metadata-Server](Metadata-Server).

### Result format

Every tool returns MCP content: a text part and `isError`. `xpp_render_report`, `xpp_measure_image` and
`xpp_compare_layout` add PNG image parts. An unknown tool name gets JSON-RPC error `-32602`.

```json
{"jsonrpc":"2.0","id":7,"method":"tools/call","params":{"name":"xpp_find_object","arguments":{"objectName":"CustGroup","objectType":"AxTable","exactMatch":true}}}
```

### Activity log

With `--activity-log`, each call appends one line to `%LOCALAPPDATA%\XppVsCode\activity.jsonl`: time, tool,
arguments (first 400 characters), duration, success, element. For `WritesElement` tools, the element file is copied
to `%LOCALAPPDATA%\XppVsCode\snapshots` before the call (the last 200 are kept) so the change can be shown as a diff.
The log is halved when it passes 2 MB.

## Limitations

- Windows only, with a D365FO configuration whose packages are on disk.
- The metadata loads once per server process; the first call after a start waits for it.
- Where-used, message source and obsolete-API checks are only as complete as the cross-reference database.
- `xpp_run_tests`, `xpp_query_data`, `xpp_reconcile_data`, `xpp_open_element` and `xpp_deploy` exist only inside VS Code.
- The MCP server tools don't deploy or synchronize a UDE database. `xpp_deploy` is a separate VS Code language-model
  tool; it can upload locally built packages to a connected UDE or synchronize its database after confirmation. See
  [Agent Tools: Build and Data](Agent-Tools-Build-and-Data).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| No F&O Studio tools in Copilot's tool list | The provider could not read the active environment (`MCP server not started: ...` in the output) | Select or connect an environment; the provider offers the server again when the environment changes |
| `MetaModel bridge is not available. Check that the active D365FO configuration points to an extracted PackagesLocalDirectory.` | The configuration's packages are missing | Finish [Connect-to-Environment](Connect-to-Environment) or fix the configuration |
| `... belongs to <model>, which you can't change. Create an extension in your model instead.` | The agent tried to edit a standard or other-ISV element | Expected: the agent must create an extension |
| `... is outside the elements the user allows Copilot to change (F&O Studio: Set Copilot Scope)` | The element is not in the Copilot scope | Add it with **Set Copilot Scope…** or clear the scope |
| `No active project. Select one with xpp_select_project.` | The server started without a project | Open the project ([D365FO-Projects](D365FO-Projects)) or let the agent call `xpp_select_project` |
| A call timed out in the client but the element changed | The server finished after the client gave up | Read the element with `xpp_read_object` before retrying (the tool descriptions tell agents this) |
| `Unknown tool: ...` | The client calls a tool the server doesn't serve | Update F&O Studio; check the name |

## Related

- [Copilot-Agents](Copilot-Agents), [Agents-for-Developers](Agents-for-Developers),
  [Agents-for-Functional-Consultants](Agents-for-Functional-Consultants)
- [Copilot-Activity](Copilot-Activity), [Copilot-Checkpoints-and-Scope](Copilot-Checkpoints-and-Scope),
  [Team-Rules](Team-Rules)
- [MCP-Server-Outside-VS-Code](MCP-Server-Outside-VS-Code)
- [Metadata-Server](Metadata-Server), [Bridge-Protocol](Bridge-Protocol), [Security-Model](Security-Model)
- [Scenario-Work-Safely-with-Copilot](Scenario-Work-Safely-with-Copilot)
