# Search Code

Search Code in All Packages finds text or a regular expression in the X++ source of every package on your machine,
standard and custom. It answers questions such as "where does standard code call `CustGroup::find(`?" or "which
classes use `NumberSeq::newGetNum(`?". Results come back as a pick list of matching lines, and selecting one opens the
code at that line. Visual Studio has no X++-aware equivalent: there you would run Find in Files over the XML files in
`PackagesLocalDirectory` and then locate the method yourself.

![Search Code results for CustGroup::find](images/search-code.png)

## When to use it

- You want to see how standard code uses an API before you call it yourself.
- You need precedents: every place that raises a certain error, sets a certain field, or uses a label ID.
- You look for a string, a field name or a method name in code, not for a typed reference. For typed references
  (where a table, class or method is used) prefer [Find All References](Find-All-References), which uses the
  cross-reference database and is exact.
- You want to find code in your own models that is not built yet. Search Code reads the source files, so it sees
  changes that the cross-reference database does not know about.

## Before you start

- An active D365FO configuration (see [Connect to Environment](Connect-to-Environment) and
  [Select Environment](Select-Environment)). Search Code reads the metadata folders of that configuration: the custom
  metadata folder and every reference metadata folder (for a UDE, the downloaded `PackagesLocalDirectory`).
- No cross-reference database is needed, no build is needed and no database access is needed.
- The first search over everything reads all source files from disk and can take 30 to 60 seconds. Later searches are
  much faster because Windows keeps the files in its file cache.

## How to use it

1. Start the command in one of these ways:
   - Press `Ctrl+Shift+Alt+F`. The shortcut works in an X++ editor and when Application Explorer, the D365FO Project
     view, the Dynamics 365 view or the Infolog view has focus.
   - Click the search icon in the title bar of **Application Explorer**.
   - In the **Dynamics 365** view, open **Find** and choose **Search Code…** ("all packages").
   - Run **F&O Studio: Search Code in All Packages** from the Command Palette.
2. An input box opens. If you selected text on a single line in the editor, that text is filled in. Otherwise the last
   pattern you searched for is filled in.
3. Use the two buttons on the right of the input box, as in the editor's Find widget:
   - **Regular expression** (regex icon) switches between literal text and a .NET regular expression.
   - **Match case** (case-sensitive icon) switches case-sensitive matching.

   The title of the input box shows the current state, for example
   `Search X++ code in all packages (regex off, match case off)`. Both switches are remembered for the next search.
4. Type the text and press `Enter`. With regex on, an invalid expression is reported under the input box before you
   can submit it.
5. A notification shows `Searching X++ code for <pattern>…` while the search runs.
6. The result pick list opens. Its title shows the number of matches, a `+` when the list was cut off, and the time
   the search took, for example `500+ match(es) for CustGroup::find( (4.2 s)`.

   Each entry shows:

   | Part | Content | Example |
   |---|---|---|
   | Label | `Object.method:line` | `PriceAttributeCustomerProvider.jumpRef:16` |
   | Description | The matching line, trimmed | `CustGroup custGroup = CustGroup::find(stringControl.text());` |
   | Detail | Model, element type, and for nested methods the path inside the element | `Foundation · Classes` |

   The line number counts from the first line of the method (the method header is line 1), not from the top of the
   object.
7. Type in the pick list to filter the results further. The filter also matches the matching line and the detail, so
   you can type a model name or a type such as `Forms` to narrow the list.
8. Select a result. F&O Studio opens it:
   - A method of a class, table, form, view, data entity, query or map opens in the [X++ Code View](XPP-Code-View) of
     the object, with the cursor on the matching line and column.
   - A method nested inside a form (on a data source, a data source field or a control) opens in its own method
     document at the matching line.
   - The declaration (`classDeclaration`) opens at the top of the object's code.

If nothing matches, you see `No X++ code matches <pattern>.`

### Examples

| Goal | Pattern | Regex |
|---|---|---|
| Calls of a find method | `CustGroup::find(` | off |
| A label used in code | `@SYS26332` | off |
| Assignments to `SalesQty` on a buffer named `salesLine` | `salesLine\.SalesQty\s*=` | on |
| Calls to `checkFailed` that mention a customer | `checkFailed\(.*Cust` | on |
| A method name in any object | `validateWrite` | off |

## What is searched

Search Code looks at the X++ source stored in the metadata files of these element types:

| Element type | What is searched |
|---|---|
| Classes | Declaration and every method |
| Tables | Declaration and every method |
| Forms | Declaration, form methods, data source methods, data source field methods, control methods |
| Views | Declaration and methods |
| Data entities | Declaration and methods |
| Queries | Declaration and methods |
| Maps | Declaration and methods |

It does not search properties, labels, reports, security objects or any other metadata. To find label text use
[Label Tools](Label-Tools) (Find Labels). To find where an element is referenced in metadata use
[Find All References](Find-All-References).

Matching is per line: a pattern cannot match across two lines of code.

## Options and settings

| Setting or state | Default | Effect |
|---|---|---|
| Regular expression button | off | Treat the pattern as a .NET regular expression. Remembered between searches. |
| Match case button | off | Case-sensitive matching. Remembered between searches. |
| Last pattern | empty | Filled into the input box when no text is selected. |
| Keybinding `Ctrl+Shift+Alt+F` | declared by the extension | Change it in Keyboard Shortcuts (command `xpp.searchCode`). |

There are no `xpp.*` settings for Search Code. The options are kept in VS Code's global state for the extension.

## Limits

| Limit | Value | What happens |
|---|---|---|
| Minimum pattern length | 3 characters | Shorter patterns are refused by the server with `pattern must have at least 3 characters.` |
| Results | 500 | The search stops at 500 matching lines; the title shows `500+`. |
| Time | 90 seconds | The search stops and returns what it found, marked as cut off. |
| Regular expression time per file | 2 seconds | A pattern that takes longer on one file skips that file. |
| Matching line text | 300 characters | Longer lines are shortened in the result. |

When you hit a limit, make the pattern more specific.

## How it works

1. [src/productivity/searchCode.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/productivity/searchCode.ts)
   shows the input box and sends the language action `search_code` (pattern, regex, case sensitivity,
   `maxResults: 500`) to the language server process. That process is a second instance of the F&O Studio server
   that serves code intelligence, so a long search never blocks the designers or the agent tools.
2. The server's [CodeIntel.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/CodeIntel.cs)
   passes the request to
   [CodeSearch.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/CodeSearch.cs).
3. `CodeSearch` lists the folders to read: for each package and model under the custom metadata folder and the
   reference metadata folders of the active configuration, the `AxClass`, `AxTable`, `AxForm`, `AxView`,
   `AxDataEntityView`, `AxQuery` and `AxMap` folders. A model that exists in more than one root is read once.
4. It reads the files in parallel (half the processor count, at least two threads). A quick test on the raw file text
   skips every file without a match, so only matching files are parsed.
5. Matching files are parsed as XML. The declaration and every method source are split into lines and each line is
   tested. Each hit records the element type and name, the model, the member path (for example
   `DataSources/CustGroup/Methods/validateWrite`), the line inside the method, the column and the line text.
6. Hits are sorted by element type, element name, member path and line, then returned to the extension.
7. When you pick a result, `openSearchItem` opens the code view document of the object (or the nested method's own
   document), finds the method with the same parser the code view uses, and moves the cursor to the line and column.

The search reads the files directly from disk. It does not load the metadata API and does not use the
cross-reference database, so it also finds code that has never been built.

The same search is available to Copilot agents as the `xpp_search_code` tool, which can also limit the search to some
element types or to one model or package. See [MCP Agent Tools](MCP-Agent-Tools).

## Limitations

- Text search only: it does not understand X++ semantics. `find(` matches every method called `find`.
- One line at a time: a statement split over several lines can only be found by one of its lines.
- Comments and strings are searched like code.
- The command in VS Code always searches all packages and all code element types. Use Copilot with `xpp_search_code`
  when you want to narrow by model or element type.
- Results are capped at 500 lines.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `pattern must have at least 3 characters.` | The server needs at least 3 characters. | Type a longer pattern. |
| `Invalid regular expression: ...` under the input box | Regex is on and the pattern is not a valid .NET expression. | Fix the expression, or switch regex off to search the literal text (for example `CustGroup::find(` needs regex off or `\(`). |
| The first search takes a minute | All source files are read from disk the first time. | Wait; later searches use the file cache. |
| Title shows `+` | 500 results or 90 seconds reached. | Use a more specific pattern. |
| A recently changed method is not found | The change is not saved yet. | Save the object; the search reads the saved metadata files. |
| Nothing found in your own code | The active configuration points to another custom metadata folder. | Check the environment in [Select Environment](Select-Environment). |

## Related

- [Find All References](Find-All-References)
- [Find Similar Implementations](Find-Similar-Implementations)
- [Find Message Source](Find-Message-Source)
- [Go to Definition](Go-to-Definition)
- [Outline and Workspace Symbols](Outline-and-Workspace-Symbols)
- [X++ Code View](XPP-Code-View)
- [MCP Agent Tools](MCP-Agent-Tools)
- [Scenario: Onboard to an Existing Codebase](Scenario-Onboard-to-an-Existing-Codebase)
