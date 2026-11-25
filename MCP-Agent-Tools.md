# MCP Agent Tools

F&O Studio registers an MCP server (`xpp.mcp`, through VS Code's `registerMcpServerDefinitionProvider`), so Copilot agent mode gets the tools below without any configuration. A few more tools are contributed by the extension itself (marked *extension*).

## Guarantees

- **Writes go through Microsoft's metadata API**, never by editing AOT XML.
- **Only your own models** can be changed; standard elements are read-only. An existing name is never overwritten. Each write is all or nothing.
- **Best-practice warnings come back after every write**, so the agent fixes its own mistakes.
- **Checkpoint and scope** (see [[Copilot Agents]]) are enforced by the server, not by the prompt.
- **Bounded output:** large objects are read as a summary first; lists are capped.
- **No credentials** reach the agent. Data queries need your confirmation.

## Tools

### Find and read

| Tool | What it does |
| --- | --- |
| `xpp_find_object` | Find metadata objects by name across all models and packages |
| `xpp_list_objects` | List a handful of objects whose names contain a substring |
| `xpp_list_model_objects` | List the objects of one model (fast, from the model's index on disk) |
| `xpp_read_object` | Read an object by type and name (summary first for large objects) |
| `xpp_get_object_type_schema` | Generated JSON schema for an object type |
| `xpp_get_form_layout` | A form's effective layout with all extensions applied (D365FO's own extension applier) |
| `xpp_find_references` | Where-used, for an object or one method/field, with the calling code |
| `xpp_find_examples` | Standard implementations to learn from — the first step of every design |
| `xpp_search_code` | Search the X++ source of every package |
| `xpp_find_message_source` | The code that raises an error/warning/info text |
| `xpp_read_label` | Read labels |
| `xpp_list_models`, `xpp_get_model_info` | Models, editability, dependencies |
| `xpp_get_environment` | Metadata folders, active project and model |
| `xpp_open_element` (*extension*) | Show an element to the user in the code editor or designer |

### Change

| Tool | What it does |
| --- | --- |
| `xpp_create_object` | Create an object, including table/form/enum/EDT/menu/security/data entity extensions (entity extensions include staging) |
| `xpp_update_object` | Update an object; form controls are placed and checked against the form's pattern |
| `xpp_delete_object` | Delete an object from its model and the project |
| `xpp_validate_object` | Check an object exists, is in the project and has the expected metadata |
| `xpp_create_label` | Create one or many labels, with translations |
| `xpp_add_to_project`, `xpp_remove_from_project`, `xpp_list_project_items`, `xpp_select_project` | Manage the active `.rnrproj` |

### Build, check and release

| Tool | What it does |
| --- | --- |
| `xpp_build` | Build a model like Dynamics 365 > Build: LabelC then xppc with cross references; every error and warning with object, method and line |
| `xpp_check_best_practice` | xppbp on a model |
| `xpp_analyze_performance` | Static performance review of a class, table or form |
| `xpp_find_deprecations` | Upgrade readiness: obsolete APIs, broken CoC wrappers, handlers and extensions |
| `xpp_analyze_security` | License, access, placement, gaps, segregation of duties, report |
| `xpp_analyze_trace` | Analyze an `.etl` trace, filtered by AOS, session, user, method, time |
| `xpp_diff_changes` | Elements changed in Git (uncommitted and since the base branch) |
| `xpp_package` | Deployable package from the last build |
| `xpp_run_tests` (*extension*) | Run SysTest classes on the UDE |
| `xpp_query_data` (*extension*) | One read-only, row-limited SELECT, after your confirmation |

### Reports

| Tool | What it does |
| --- | --- |
| `xpp_get_report_design` | Designs, datasets, parameters; item positions in mm; layout warnings; RDL |
| `xpp_set_report_design` | Save a precision design, generate one from an auto design, or copy a standard report into your model |
| `xpp_render_report` | Render with Microsoft's report engine and return the pages as images |
| `xpp_measure_image` | Calibrate, deskew and OCR a scanned form (Windows' local OCR; nothing is uploaded) |
| `xpp_compare_layout` | Overlay a rendered page on the scan and give each textbox's offset in mm |

### Documentation

| Tool | What it does |
| --- | --- |
| `xpp_search_docs` | Search Microsoft Learn for D365FO and X++ |
| `xpp_get_guide` | The full development guide: rules, templates, CoC per object type, event handlers, X++ reference, naming, best practices, Acceptance Test Library |

## Using the server outside VS Code

Each GitHub release includes `fno-studio-server-X.Y.Z.zip` (with a `.sha256`), the server on its own, for MCP hosts outside VS Code such as the Claude Code plugin. It speaks MCP over stdio:

```
XppVsCode.Server.exe --config <path to XPPConfig json> [--project <path to .rnrproj>]
```

The config is a file from `%LOCALAPPDATA%\Microsoft\Dynamics365\XPPConfig`. Never pass `--allow-data` to a server used as an MCP server.

## For maintainers

Tools are registered in `ToolRouter.RegisterTools` (`server/Ported/Tools`), and their descriptions and input schemas are in `server/Resources/Tools.json`. The server refuses to start when the two differ.
