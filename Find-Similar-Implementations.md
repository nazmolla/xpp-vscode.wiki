# Find Similar Implementations

Find Similar Standard Implementations lists standard Microsoft elements to learn from or reuse. You either point it at
an element ("show me standard classes like this one") or describe a task in words ("batch job with contract",
"number sequence", "form with the ListPage pattern"). It answers the question every X++ developer asks before writing
new code: how does the standard application already do this? Visual Studio has no equivalent; there you would search
the Application Explorer by name and read code until you find a good example.

![Find Similar Implementations results for "batch job with contract"](images/find-examples.png)

## When to use it

- Before you write a new batch job, report data provider, service, lookup, business event or workflow: find a small
  standard example of the same framework pattern and follow its structure.
- When you inherit a custom class and want to see standard classes built the same way (same base class, interfaces,
  attributes and APIs).
- When you design a form and want standard forms with the same Design pattern (for example `SimpleList` or
  `DetailsMaster`).
- As a first step for Copilot: the agents use the same search (`xpp_find_examples`) before they design code.

## Before you start

- An active D365FO configuration ([Select Environment](Select-Environment)).
- The cross-reference database of the configuration must be reachable. On a UDE, F&O Studio restores it during
  [Connect to Environment](Connect-to-Environment). Without it you get
  `The cross-reference database is not available: <reason>`.
- Form pattern searches read the form files from disk the first time (see [How it works](#how-it-works)).

## How to use it

### For an element

1. Right-click an element in **Application Explorer** or the **D365FO Project** view and choose
   **Find Similar Standard Implementations**. The command is also in the context menu of the
   [Element Designer](Element-Designer) root node.
2. A notification shows `Finding implementations like <element>…`.
3. A pick list opens. Its title explains what was searched, for example
   `objects sharing the most distinctive references (base class, interfaces, attributes, APIs, tables) with <element>`.

For a menu item, F&O Studio compares what the menu item opens (its form, class or report), because a menu item itself
references very little. The title then starts with `<menu item> opens <target>`.

### For a description, or the element in the editor

1. Run **F&O Studio: Find Similar Standard Implementations** from the Command Palette, or in the **Dynamics 365**
   view open **Find** and choose **Find Similar Standard Implementations…**.
2. An input box asks you to describe what you need, for example
   `batch job with contract, number sequence on a new table, form with list page pattern`.
3. If an X++ code view is active, you can leave the box empty: F&O Studio then searches for implementations like the
   object in the editor.
4. Press `Enter`. The pick list title shows how F&O Studio read your text, for example
   `SysOperation controllers (batch jobs with a contract and a service); data contract classes ([DataContract])`.

### The result list

Each entry shows:

| Part | Content | Example |
|---|---|---|
| Label | Element name | `CustPrepaymentAutoSettlementController` |
| Description | Element type and model | `Classes · ApplicationSuite` |
| Detail | Why it was listed | `extends SysOperationServiceController (2 methods)` |

Up to 50 elements are listed, best first. Type in the list to filter by name, type, model or reason. Select an entry
to open it: classes open in the [X++ Code View](XPP-Code-View), other elements in the
[Element Designer](Element-Designer).

If nothing is found you see `No similar standard implementations found for <subject>.` followed by the
interpretation, which tells you what F&O Studio tried.

## What a description finds

F&O Studio recognizes framework patterns by key words in your text. Up to three patterns are used per search.

| Words in your text | What is listed |
|---|---|
| sysoperation, batch, batch job, service operation, controller | Classes that extend `SysOperationServiceController` |
| data contract, contract, parameters class | Classes attributed with `[DataContract]` |
| runbase, dialog | Classes that extend `RunBaseBatch` (legacy; prefer SysOperation for new code) |
| number sequence, numseq | Classes that extend `NumberSeqApplicationModule` |
| business event | Classes that extend `BusinessEventsBase` |
| report, ssrs, data provider, dp class | Classes that extend `SrsReportDataProviderBase` |
| report controller, print management, printmgmt | Classes that extend `SrsPrintMgmtController` |
| ui builder | Classes that extend `SysOperationAutomaticUIBuilder` |
| custom service, web service, service class, json service, entry point | Code attributed with `[SysEntryPoint]` |
| lookup, systablelookup | Code that uses `SysTableLookup` |
| workflow | Classes that extend `WorkflowDocument` |
| chain of command, coc, extension class, extensionof | Classes attributed with `[ExtensionOf]` |
| data event, event handler | Data event handlers (`[DataEventHandler]`) |
| form event | Form event handlers (`[FormEventHandler]`) |
| delegate, subscribes, subscriber | Delegate subscribers (`[SubscribesTo]`) |
| test, unit test, systest | Classes that extend `SysTestCase` |
| query builder, query run, dynamic query | Code that uses `QueryBuildDataSource` |
| feature, feature management, feature flag | Code that uses `IFeatureMetadata` |
| infolog, message, action center | Code that uses the `Message` API |
| multithread, task bundle, batch task, parallel | Classes that extend `SysOperationServiceBase` |
| data entity, entity | Data entities with code |
| excel, export to excel | Office and Excel integration (`ExportToExcelDataEntityContext`) |
| email, mail | Code that uses `SysMailerMessageBuilder` |
| file upload, upload, download, file | File upload and download (`FileUploadTemporaryStorageResult`) |
| json, rest, http | JSON serialization (`FormJsonSerializer`) |

For these patterns the smallest elements come first (fewest methods): a small, focused example is the easiest to read
and copy. The detail shows the method count, for example `extends SysOperationServiceController (3 methods)`.

### Form patterns

When your text names a form Design pattern, forms with that pattern are listed, smallest file first. Recognized
patterns: DetailsMaster, DetailsTransaction, ListPage, SimpleList, SimpleListDetails, TableOfContents, Dialog,
DropDialog, Lookup, Wizard, Workspace, Operational Workspace, FormPart, FactBox, SimpleDetails, TaskSingle,
TaskDouble, HubPart. Write the pattern as one word (`simplelist`) or as separate words (`simple list`).

### Free text

When no pattern is recognized, F&O Studio looks for classes whose names contain the most of your words, then for
classes with methods whose names contain them. Common words (how, the, create, example, similar...) are ignored, and
simple endings are removed (`posting` becomes `post`). Up to five words are used. The detail shows
`name matches <words>` or `method <name> matches <words>`.

## Similar to an element: how the ranking works

For an element, F&O Studio collects everything the element and its methods reference in the cross-reference database:
calls, type references, the base class and attributes. It then finds other elements of the same kind (for example
other classes) that use the same targets, and scores each one:

- Every shared target adds `1 / log(1 + n)`, where `n` is the number of elements that use that target. A rare target
  (a specific framework class) counts much more than a common one.
- Targets with fewer than 2 or more than 4,000 references in the database, and targets that only one element of that
  kind uses, are ignored.

The detail of each result shows how many distinctive references it shares, and for the top five results the four
rarest shared targets, for example `shares 12 distinctive reference(s): SysOperationServiceController, ...`.

## What is left out

- Your own models (every model under the custom metadata folder) are never listed: the command finds standard
  examples.
- Microsoft test packages (models whose name contains `Test`) are left out unless your text mentions tests.

## Options and settings

There are no settings for this command. The number of results is fixed at 50 in the command (the agent tool defaults
to 15).

## How it works

1. [src/productivity/findExamples.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/productivity/findExamples.ts)
   takes the element from the tree node, or asks for a description, and sends the language action `find_examples`
   to the language server process.
2. [CodeIntel.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/CodeIntel.cs) passes it to
   [CodeExamples.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/CodeExamples.cs).
3. `CodeExamples` opens the cross-reference database (SQL Server, usually `(LocalDB)\MSSQLLocalDB`) and runs:
   - for an element: the similarity query over the `References` and `Names` tables described above;
   - for a description: one query per recognized pattern (elements that extend, call, or are attributed with the
     framework class), then a count of methods per candidate;
   - for free text: `LIKE` queries over class and method names.
4. Form patterns are not in the cross-reference database. F&O Studio scans the `Design` element of every form file
   once and caches the result in `%LOCALAPPDATA%\XppVsCode\cache\form-patterns.json`. The cache is rebuilt when the
   number of form files or the form folders' timestamps change.
5. Results from all sources are merged, duplicates removed (best score kept), custom and test models filtered out,
   and the top results returned with their reason.

Copilot agents call the same search through the `xpp_find_examples` tool and then read the best results with
`xpp_read_object`. See [MCP Agent Tools](MCP-Agent-Tools).

## Limitations

- Depends on the cross-reference database. Standard code is fully covered on a UDE (the database ships with the
  metadata); elements in your models only count after a build with cross-reference data
  (`xpp.build.crossReference`).
- The description search knows the patterns in the table above. Other text falls back to name matching, which finds
  classes by name only.
- "Similar to an element" compares elements of the same kind (classes with classes, forms with forms).
- It lists elements, not methods. Open the element and read it.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `The cross-reference database is not available: ...` | The database in the active configuration cannot be opened. | Check the environment in [Select Environment](Select-Environment); on a UDE, rerun the setup in [Connect to Environment](Connect-to-Environment). |
| Unknown objectType error | The element type has no cross-reference folder. | Run it on a class, table, form, menu item or another referenced element type. |
| Results are only name matches | No pattern word was recognized. | Use words from the table above, for example `batch job` or `lookup`. |
| First form pattern search is slow | Every form file is scanned once. | Wait; later searches use the cache. |
| No results for an element of your model | The element was not built with cross-reference data. | Build with `xpp.build.crossReference` on, see [Build Project and Model](Build-Project-and-Model). |

## Related

- [Search Code](Search-Code)
- [Find All References](Find-All-References)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Call and Type Hierarchy](Call-and-Type-Hierarchy)
- [New Element](New-Element)
- [Wizard: Batch Job](Wizard-Batch-Job)
- [Agents for Developers](Agents-for-Developers)
- [Scenario: Build a Feature End to End](Scenario-Build-a-Feature-End-to-End)
