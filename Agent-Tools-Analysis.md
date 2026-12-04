# Agent Tools: Analysis

These agent tools answer questions about existing code and metadata: who uses an element, which standard code to
follow, where a message comes from, what a role costs in licenses, where code is slow, what a trace shows, what an
upgrade breaks, and what Microsoft's documentation says. They don't change anything. For the overview and the
guarantees, see [MCP-Agent-Tools](MCP-Agent-Tools).

Most of them have a command in F&O Studio that shows the same analysis in VS Code; the "UI equivalent" line of each
section links to it.

## When the agent uses them

| Question | Tool |
| --- | --- |
| Who calls this method, uses this table, extends this class? | `xpp_find_references` |
| How does standard code do this? Which class should I copy or extend? | `xpp_find_examples`, `xpp_search_code` |
| Where does this error message come from? | `xpp_find_message_source` |
| Which license does this role need? Who can open this form? Which roles should get my new duty? Are there security gaps or SoD conflicts? | `xpp_analyze_security` |
| Is this code slow? Is this data entity ready for OData and data management? | `xpp_analyze_performance` |
| What happened in this trace? | `xpp_analyze_trace` |
| What breaks when we take the next version? | `xpp_find_deprecations` |
| How does this X++ feature or API work? | `xpp_search_docs`, `xpp_get_guide` |

## Before you start

- An active D365FO configuration with its packages on disk.
- The cross-reference database of the configuration (named in the configuration, usually on `(LocalDB)\MSSQLLocalDB`)
  for `xpp_find_references`, the usages in `xpp_find_message_source`, `xpp_find_examples` and the obsolete-API part of
  `xpp_find_deprecations`. Your own code is in it after a build with cross-references (`xpp.build.crossReference`,
  default true).
- Internet access to `learn.microsoft.com` for `xpp_search_docs`.
- A `.etl` file and the trace event manifests for `xpp_analyze_trace`.

## BI and analytics tools (v0.19.0)

Six read-only MCP tools connect F&O metadata to reporting and Fabric planning. They inspect local metadata; they do not
provision Fabric, configure a Link, deploy a semantic model, or grant access. Use the `F&O BI & Fabric Analyst` agent
for an evidence-led workflow, or call the tools directly.

| Tool | What it returns | Main inputs |
|---|---|---|
| `xpp_describe_data_model` | A bounded description of a table, view or data entity: localized labels and HelpText, effective fields (including extension origin), primary key, enums and labels, inheritance, relations, row-version-change-tracking eligibility and, for tables, top X++ writers. | `objectName` (required); `objectType` (`AxTable`, `AxView`, `AxDataEntityView`; defaults to table); `language` (defaults to `en-US`); `includeWriters` (defaults true); `maxRelations` (1–200, defaults to 40). |
| `xpp_generate_data_dictionary` | Reporting dictionary in Markdown or CSV, including business and technical names, HelpText, types/EDTs, keys, relations, enum values, company/date-effective behavior, Fabric Link eligibility, and standard/custom origin. Up to 50 objects. | `tables`, `entities`, or `modelName`; optional `language`, `format` (`markdown` or `csv`), `includeEnums`, and `includeRelations`. |
| `xpp_plan_fabric_link` | Table-first plan for Link to Microsoft Fabric or Azure Synapse Link: resolved physical tables, inheritance base tables, custom extension fields, eligibility findings and optional starter Lakehouse/Warehouse SQL views. | One or more of `tables`, `entities`, `forms`, `measurements`, `models`; `target` (`fabric` or `synapse`, default `fabric`); `includeViews` (default true). |
| `xpp_assess_bi_migration` | Separate inventories and effort heuristics for BYOD entities and Entity Store aggregate measurements, with a deduplicated Fabric table list and suggested AxDB verification queries. | `models`, `entities`, `measurements`; `format` (`markdown` or `csv`). |
| `xpp_generate_semantic_model` | PBIP/TMDL semantic-model files from physical tables (preferred), entities, or Entity Store measurements used as design blueprints. Includes Fact/Dimension classification, localized names, company dimension where applicable, relationships and optional enum lookups. | `modelName`, `tables`, `entities`, `measurements`, `language`, `includeEnumTables`, `mode` (`directLake` or `import`). |
| `xpp_draft_bi_security` | Draft Power BI TMDL roles (with a hidden `Security User Company` bridge table) and/or Fabric Warehouse SQL row-level security, plus an inventory of matching XDS policies and explicit role table grants for review. | `roles` (required); `tables`, `entities`; `target` (`both`, `tmdl`, `fabricSql`); `language` and `mode` for TMDL. |

### A practical sequence

1. Start with `xpp_describe_data_model` for the table or entity behind a measure. Follow its relations, extension
   fields, enum mapping and inheritance; use the X++ writer list to find candidate logic, then read the named methods
   before deciding which fields represent the business measure.
2. Plan synchronization with `xpp_plan_fabric_link`. Prefer physical tables for new external reporting. Include
   inherited base tables and check each table's eligibility rather than assuming an entity or its derived table is
   enough.
3. If replacing a legacy feed, use `xpp_assess_bi_migration` and keep BYOD (data entities) separate from Entity Store
   (aggregate measurements used by Power BI Embedded in F&O workspaces). Treat its complexity and effort as estimates;
   verify actual usage and dependencies with the team.
4. Generate a semantic-model starting point with `xpp_generate_semantic_model`, then review the TMDL and relationship
   summary. For additional modeling and DAX work, hand it off to Microsoft's Power BI Authoring MCP when that is
   available; F&O Studio does not publish or deploy the model.
5. Use `xpp_generate_data_dictionary` to hand reporting teams a localized Markdown or CSV inventory.
6. If security is in scope, treat `xpp_draft_bi_security` as a draft only. Review it with a security specialist and
   test the effective policy in a non-production environment before use.

**Important security limitations:** regenerate every Fabric SQL RLS script generated by v0.19.0; its role predicate
did not correctly restrict users to the requested roles. v0.19.1 requires an enabled, currently valid assignment of a
requested role (or a role containing it) and applies its company restriction. A draft is not effective F&O security:
it does not configure F&O role assignments or secure a live Power BI/Fabric model. XDS policies (`AxSecurityPolicy`)
are inventoried for review, not translated into BI predicates; object-level security is not generated. Review role
inheritance, company context, synced kernel tables, data model, and the generated SQL/TMDL with your security team.

### v0.19.1 output notes

- Semantic-model relationships use the columns' business names. Non-unique targets become many-to-many; composite
  and fixed-value relationships are emitted inactive on their first field, and a second filter path is inactive. The
  summary calls out these cases. No `relationships.tmdl` is created when there are no relationships; Direct Lake
  models omit enum import tables, `RecId` is the only key column, and relation columns are still included.
- Starter entity views derive joins from entity data-source relations, include `DATAAREAID` between per-company
  tables, use `EXISTS` for exists joins, and include mapped fields. An unresolved join is emitted as `ON 1 = 0` with
  a TODO rather than risking row multiplication.
- Reconciliation rejects more than 50 checks, stops on cancellation, and treats no rows or `NULL` as a failed check,
  not zero. For an accepted run, one query confirmation shows every check's SQL; runs above the limit are refused.

These are MCP tools available to agents. Measure reconciliation is a separate VS Code language-model tool,
`xpp_reconcile_data`, documented under [Agent Tools: Build and Data](Agent-Tools-Build-and-Data); one confirmation
shows all AxDB queries in the suite before it runs. See also [Database Access](Database-Access) and [Entity Relationship Diagram](Entity-Relationship-Diagram).

## xpp_find_references

Where-used: every element and member that uses or references an element, or one method or field of it. It queries
the cross-reference database (indexed, milliseconds). If the database is missing or incomplete, the result says exactly
why; agents are told to report that and never fall back to searching XML files.

| Parameter | Type | Meaning |
| --- | --- | --- |
| `objectType` (required) | string | Type of the target: `AxClass`, `AxTable`, `AxForm`, `AxEnum`, `AxEdt`, `AxView`, `AxQuery`, `AxDataEntityView`, `AxMap`, `AxMenuItemDisplay`, `AxMenuItemAction`, `AxMenuItemOutput`, `AxTableExtension`, `AxEnumExtension`, `AxReport`, `AxSecurityRole`, `AxSecurityPrivilege`, `AxSecurityDuty` |
| `objectName` (required) | string | Exact name of the target |
| `memberName` | string | A method or field of the target: only who uses that member |
| `referenceKind` | string | `Any` (default), `MethodCall`, `TypeReference`, `InterfaceImplementation`, `ClassExtended`, `TestCall`, `Property`, `Attribute`, `TestHelperCall`, `Tag`, `MethodOverride` |
| `maxResults` | integer | Default 25, max 100 |
| `includeCode` | boolean | Also show the code line of each reference (max 25 references) |

```json
{ "objectType": "AxClass", "objectName": "SalesFormLetter", "memberName": "construct", "includeCode": true }
```

A typical use: the API you need is `internal` or `private`. The agent finds the public entry points (controllers,
services, forms) that call it, and calls or wraps those instead.

UI equivalent: [Find-All-References](Find-All-References).

## xpp_find_examples

Finds standard (Microsoft) implementations to learn from, reuse or copy. Give a task in words, an element to resemble,
or both. Output: ranked examples with the reason; small, focused examples come first for framework patterns.

| Parameter | Type | Meaning |
| --- | --- | --- |
| `query` | string | The task in words, for example "batch job with a data contract", "number sequence for a new table", "custom lookup", "business event", "report data provider", "service operation", "workflow", "form with the SimpleList pattern" |
| `objectType` | string | With `objectName`: find elements similar to this one (`AxClass`, `AxTable`, `AxForm`...) |
| `objectName` | string | The element to resemble |
| `maxResults` | integer | Default 15, max 50 |

```json
{ "query": "batch job with a data contract" }
```

```json
{ "objectType": "AxClass", "objectName": "SalesFormLetter", "maxResults": 10 }
```

Similar elements are those that share the most distinctive references with the given one (base class, interfaces,
attributes, called APIs, tables; rare targets count most). A task in words maps to the framework classes such
implementations extend, call or carry as attributes. Your own models are left out of the examples.

UI equivalent: [Find-Similar-Implementations](Find-Similar-Implementations).

## xpp_search_code

Searches the X++ source of every package, standard and custom: method code and declarations of classes, tables, forms,
views, data entities, queries and maps. Literal text by default, case-insensitive; `regex=true` for a .NET regular
expression. Output: element, method, line and the matching line.

| Parameter | Type | Meaning |
| --- | --- | --- |
| `pattern` (required) | string | Text or regex, at least 3 characters, for example `NumberSeq::newGetNum(` |
| `regex` | boolean | Treat `pattern` as a .NET regular expression |
| `caseSensitive` | boolean | Case-sensitive match |
| `objectTypes` | string[] | Limit to these types, for example `["AxClass"]`. Default: all code types |
| `model` | string | One model or package (a package such as `ApplicationSuite` covers all its models) |
| `maxResults` | integer | Default 50, max 200 |

```json
{ "pattern": "SysOperationServiceController", "objectTypes": ["AxClass"], "maxResults": 20 }
```

The files are scanned in parallel from the metadata folders. Until they are in the operating system's file cache, a
search over everything reads them from disk (30 to 60 seconds); limiting to `AxClass` or one model is much faster.

UI equivalent: [Search-Code](Search-Code).

## xpp_find_message_source

Finds the X++ code that raises a message. Paste the message as the user saw it, values included. It is matched
against every label text (placeholders `%1`..`%9` match any value), and the label's usages come from the
cross-reference database with the code line: raising code first, tests last. Messages written as literal strings are
found by a code search.

For the platform's "Field '%1' must be filled in." it first lists the table fields with that label whose `Mandatory`
property is Yes (on the table or a table extension), and separates code that raises it for one of those fields from code
that reuses the text for other fields.

| Parameter | Type | Meaning |
| --- | --- | --- |
| `message` (required) | string | The message text as shown, for example "Customer 1001 is on hold. Cannot post the order." |
| `language` | string | Language of the message. Default `en-US` |
| `maxLabels` | integer | Labels to report. Default 5 |
| `maxResults` | integer | Usages per label. Default 15 |

```json
{ "message": "Field 'Customer group' must be filled in." }
```

UI equivalent: [Find-Message-Source](Find-Message-Source). Scenario:
[Scenario-From-Error-Message-to-Fix](Scenario-From-Error-Message-to-Fix).

## xpp_analyze_security

Security and license analysis of the metadata of all packages. No environment is needed. One tool, six operations
chosen with `op`.

| Parameter | Type | Used by | Meaning |
| --- | --- | --- | --- |
| `op` (required) | string | all | `license`, `access`, `placement`, `gaps`, `sod` or `report` |
| `objectType` | string | license, access | license: `AxSecurityRole`, `AxSecurityDuty` or `AxSecurityPrivilege`. access: `AxMenuItemDisplay`, `AxMenuItemOutput`, `AxMenuItemAction`, `AxForm`, `AxTable` or `AxDataEntityView` |
| `objectName` | string | license, access | The element |
| `duty` | string | placement | Your new duty |
| `objects` | string[] | placement | Standard elements of the same job as `Type:Name`, for example `["AxForm:CustTable", "AxMenuItemDisplay:SalesTableListPage"]` |
| `role` | string | sod, placement | sod: one role (default: the roles of your models and the roles they extend). placement: the requirement's role wording, for example "Accounts receivable clerk" |
| `models` | string[] | gaps | Models to check (default: your custom models) |
| `rulesJson` | string | sod | Optional rules: `[{"Name":...,"First":duty,"Second":duty,"Severity":"High","Reason":...}]` |
| `roles` | string[] | report | Roles to report |
| `model` | string | report | All roles of this model and the roles it extends |
| `format` | string | report | `markdown` or `csv` |

What each operation returns:

| `op` | Result |
| --- | --- |
| `license` | The user license the object needs (Team Members, Activity, Operations), the menu items and grants that drive it, and which grants Read would lower |
| `access` | Who reaches a menu item, form, table or data entity: privileges, duties and roles with their grants |
| `placement` | Standard roles to give a new duty, ranked by whether they already reach the same standard objects (the forms the duty's menu items open, plus `objects`) and by label similarity to the role wording |
| `gaps` | Menu items no privilege grants, privileges in no duty, duties in no role, over-granting, missing objects, data entities without permissions |
| `sod` | Segregation-of-duties conflicts in your roles (or one role) against standard rules or `rulesJson` |
| `report` | A Markdown or CSV security report for roles or a model, for sign-off |

```json
{ "op": "license", "objectType": "AxSecurityRole", "objectName": "TradeSalesClerk" }
```

```json
{ "op": "access", "objectType": "AxMenuItemDisplay", "objectName": "CustGroup" }
```

```json
{ "op": "sod", "role": "TradeSalesClerk" }
```

UI equivalents: [Analyze-License](Analyze-License), [Who-Can-Access](Who-Can-Access),
[Find-Security-Gaps](Find-Security-Gaps), [Segregation-of-Duties](Segregation-of-Duties),
[Security-Report](Security-Report), [Security-View](Security-View).

## xpp_analyze_performance

Static performance review of the X++ methods of a class, table, form or data entity. No environment is needed. Each
finding gives the method, line, why it is slow and the fix. Findings are heuristics: the agent should confirm before
changing code.

What it checks:

- Queries and row-by-row insert, update or delete inside loops.
- `select firstonly` inside `while select` (use a join or exists join).
- `while select` of every field.
- `select forupdate` without a write.
- Unbalanced `ttsbegin`/`ttscommit`.
- `crossCompany` queries.
- `insert_recordset`, `update_recordset` and `delete_from` that quietly run row by row because the table overrides
  insert, update or delete, has delete actions or is date-effective.
- Forms: display methods in grids without `cacheAddMethod`; data sources that fetch every field but show a few in a grid
  (`OnlyFetchActive`); data sources shown in a parent's grid with link type `Delayed` or `Active` instead of a join.
- Data entities: readiness for OData and data management (public entity and collection names, an entity key, staging
  table fields missing for entity fields, mandatory fields of the root table that are not mapped) and set-based
  processing over views, entities or temporary tables.

Database log and alerts, which also force row-by-row operations, are environment setup and are not checked.

| Parameter | Type | Meaning |
| --- | --- | --- |
| `objectType` (required) | string | `AxClass`, `AxTable`, `AxForm` or `AxDataEntityView` |
| `objectName` (required) | string | The element |

```json
{ "objectType": "AxClass", "objectName": "CustCollectionLetterCreate" }
```

Output: `<name>: N performance finding(s) in M method(s).` then up to 100 lines
`- [severity] rule in method line N: message Fix: fix`.

UI equivalent: [Analyze-Performance](Analyze-Performance); rules: [Performance-Rules-Reference](Performance-Rules-Reference).

## xpp_analyze_trace

Analyzes a trace (`.etl`) taken in the web client (Settings > Trace) or with the trace tools, with F&O Studio's own
trace parser. A trace covers every AOS and session that ran while it was recorded: other users, dual-write and OData
integrations, batch.

The report lists:

- the AOS instances and the sessions with their user, UTC time range and errors;
- errors and exceptions with the full X++ call stack (calls to `Global::error`, `checkFailed`, `warning`, and frames
  unwound by an exception with the method that caught it);
- platform messages;
- the slowest requests with their hot call path;
- methods by exclusive time; SQL by total time; pauses.

To look at one scenario, the agent calls it again with filters taken from the session list, then reads the methods it
names.

| Parameter | Type | Meaning |
| --- | --- | --- |
| `path` (required) | string | Full path of the `.etl` file |
| `minRequestMs` | number | Ignore requests shorter than this when nothing is filtered. Default 50 |
| `aos` | string | Only this AOS (machine name or part of it) |
| `session` | string | Only this X++ session ID |
| `user` | string | Only sessions of this user (user ID or GUID, or part of it) |
| `method` | string | Only requests whose call tree has a method containing this text; shows the path to it |
| `from` | string | Requests running at or after this time: UTC time (`20:05:50`), UTC date and time, or seconds from the start of the trace |
| `to` | string | Requests that started at or before this time (same formats) |
| `manifestFolder` | string | Folder with `DynamicsAXXppExecutionTraces.man`, only when the tool reports none were found |

```json
{ "path": "C:\\Traces\\SalesOrderPosting.etl", "method": "SalesFormLetter", "from": "20:05:50", "to": "20:06:30" }
```

The manifests are found in `PackagesLocalDirectory\bin\Monitoring`, `AosService\WebRoot\Monitoring` or the registered
trace providers' folder. The tool runs in parallel with other calls and never uses the metadata lock.

UI equivalent: [Analyze-Trace](Analyze-Trace). Scenario:
[Scenario-Performance-Tuning-a-Slow-Process](Scenario-Performance-Tuning-a-Slow-Process).

## xpp_find_deprecations

Upgrade readiness of one model, in three or four parts:

1. Every place its code uses a class, table or method marked `[SysObsolete]`, with the attribute's message (often the
   replacement) and whether it is marked as an error (it will stop compiling). Read from the cross-reference database.
2. Extension compatibility against the installed application: Chain of Command wrappers whose target method is gone,
   changed its signature (static, return type, parameters) or is no longer wrappable (private, final,
   `Wrappable(false)`/`Hookable(false)`, internal); event handlers whose class, method, delegate or table is gone;
   table, form and enum extensions whose base element, fields, field groups or controls are gone.
3. Collisions with other models: your extensions compared with the other installed models' extensions of the same
   elements.
4. With `previousPackagesFolder`: wrapped standard methods whose code changed since the earlier version (number of
   changed lines, no code), so behaviour around `next` may differ.

| Parameter | Type | Meaning |
| --- | --- | --- |
| `modelName` (required) | string | The model to check (its package's code is read) |
| `previousPackagesFolder` | string | `PackagesLocalDirectory` of the earlier application version (under `%LOCALAPPDATA%\Microsoft\Dynamics365\<version>`) |

```json
{ "modelName": "ContosoExtensions", "previousPackagesFolder": "%LOCALAPPDATA%\\Microsoft\\Dynamics365\\<previous version>\\PackagesLocalDirectory" }
```

Run it after installing a new version (or on the version you upgrade to) and before building. Environment variables
in `previousPackagesFolder` are expanded.

UI equivalents: [Upgrade-Readiness](Upgrade-Readiness), [Standard-Code-Drift](Standard-Code-Drift). Scenario:
[Scenario-Upgrade-to-a-New-Version](Scenario-Upgrade-to-a-New-Version).

## xpp_search_docs

Searches Microsoft Learn for D365FO, X++, extensibility and technical references, or fetches one Learn page. Output:
`Source: <url>`, other matches the agent can pass as `url`, and the page text.

| Parameter | Type | Meaning |
| --- | --- | --- |
| `query` (required) | string | What to search for |
| `url` | string | A Microsoft Learn URL to fetch instead |
| `maxLength` | integer | Maximum characters returned. Default 12000 (accepted range 1000 to 50000) |

```json
{ "query": "Chain of Command wrapping rules" }
```

How it searches: Microsoft Learn's public MCP endpoint (`https://learn.microsoft.com/api/mcp`, `microsoft_docs_search`)
first, then Learn's keyword search API. Questions about code get developer pages (`/dev-itpro/`) first. Only
`learn.microsoft.com` and `docs.microsoft.com` URLs are fetched; AX 2012 pages are refused with the advice to read the
D365FO element with `xpp_read_object`.

## xpp_get_guide

Returns the full F&O Studio development guide by topic. The instructions the agent always has are its summary; the
guide adds rules with examples and code templates. Without `topic` it lists the topics.

| Parameter | Type | Meaning |
| --- | --- | --- |
| `topic` | string | Words of a topic title, for example `ssrs`, `chain of command`, `event handlers`, `display methods`, `language reference` |

```json
{ "topic": "acceptance test library" }
```

Topics include: the tool-first directive, query size limits, what to do when the API you need is internal or not
extensible, JSON only, environment, workflow, critical rules, models and packages, ownership, the five extensibility
mechanisms, the X++ language reference, object types and properties, display and edit methods, the full decision tree,
naming conventions, best practices, tests with the Acceptance Test Library (ATL), and SSRS report patterns. One topic
is returned at a time, capped in size.

## How it works

| Tool | Implementation |
| --- | --- |
| `xpp_find_references` | `XRefQuery` ([XRefQuery.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/XRefQuery.cs)): SQL against the cross-reference database of the active configuration |
| `xpp_find_examples` | `CodeExamples` ([CodeExamples.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/CodeExamples.cs)) over the cross-reference database |
| `xpp_search_code` | `CodeSearch` ([CodeSearch.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/CodeSearch.cs)): parallel scan of the metadata files, parsing only files with a match |
| `xpp_find_message_source` | `MessageTrace` ([MessageTrace.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/MessageTrace.cs)): label texts of all packages (built once per server), then label usages from the cross-reference database |
| `xpp_analyze_security` | `SecurityAnalysis` ([SecurityAnalysis.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/SecurityAnalysis.cs)) |
| `xpp_analyze_performance` | Bridge action `analyze_performance` (`PerformanceAnalysisService`) |
| `xpp_analyze_trace` | `TraceService` in `server/Tracing`, F&O Studio's own `.etl` parser |
| `xpp_find_deprecations` | `DeprecationReport` plus bridge actions `extension_compatibility`, `extension_collisions` and `wrapper_drift` |
| `xpp_search_docs` | `DocSearchHandler` ([DocSearchHandler.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/DocSearchHandler.cs)) |
| `xpp_get_guide` | `AgentGuide` over the embedded `XppCopilotGuide.txt` |

All of these tools are registered as `ParallelRead`: they run in parallel with other calls. Those that need the
metadata API still wait for its lock.

## Limitations

- Where-used, examples, message usages and obsolete-API usages depend on the cross-reference database. Your own code is
  only in it after a build with cross-references; a deleted element's own entries are removed by F&O Studio.
- Performance findings are static heuristics, not measurements. Use traces for measurements.
- Security analysis works on metadata, not on the user-role assignments of an environment.
- `xpp_search_docs` needs internet access to Microsoft Learn.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `xpp_find_references` explains that the cross-reference database is missing or unusable | No XRef database for the configuration, or LocalDB not running | Restore it ([Connect-to-Environment](Connect-to-Environment)) or start LocalDB |
| Your own code is missing from where-used | The model was built without cross-references | Build with `xpp.build.crossReference` on ([Build-Project-and-Model](Build-Project-and-Model)) |
| `xpp_search_code` takes close to a minute | The files are not in the file cache yet | Limit with `objectTypes` or `model`; later searches are faster |
| `xpp_analyze_trace` reports no manifests found | The event manifests are not in the usual folders | Pass `manifestFolder` (or set `xpp.trace.manifestFolder` for the panel) |
| `Pass modelName.` from `xpp_find_deprecations` | `modelName` missing | Pass the model |
| `Only Microsoft Learn URLs are allowed` | `url` is not on learn.microsoft.com | Use `query` or a Learn URL |

## Related

- [MCP-Agent-Tools](MCP-Agent-Tools), [Agent-Tools-Metadata](Agent-Tools-Metadata)
- [Find-All-References](Find-All-References), [Search-Code](Search-Code),
  [Find-Similar-Implementations](Find-Similar-Implementations), [Find-Message-Source](Find-Message-Source)
- [Analyze-Performance](Analyze-Performance), [Analyze-Trace](Analyze-Trace), [Upgrade-Readiness](Upgrade-Readiness)
- [Security-View](Security-View), [Analyze-License](Analyze-License)
- [Scenario-Onboard-to-an-Existing-Codebase](Scenario-Onboard-to-an-Existing-Codebase)
