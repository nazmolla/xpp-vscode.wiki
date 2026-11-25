# Outline and Workspace Symbols

The **outline** lists the members of the element in the active code view: the fields of its declaration and its
methods. It feeds VS Code's Outline view, the breadcrumbs above the editor and **Go to Symbol in Editor**. **Go to
Symbol in Workspace** (`Ctrl+T`) finds elements and methods across all models by name, from the cross-reference
database. Together they replace the method list of Visual Studio's code editor and part of its metadata search.

## When to use it

- Jump to a method in a long class such as `SalesFormLetter` or `SalesTable` without scrolling.
- See where you are in the code: the breadcrumbs show the element and the method around the cursor.
- Open `CustGroup.find` or `SalesFormLetter.run` from anywhere, by typing part of the name.

## Before you start

- For the outline: an X++ document. The element node and the fields appear in a code view (`xpp:`); other X++
  documents list their methods.
- For workspace symbols: the cross-reference database (see [Find All References](Find-All-References)).
- `xpp.codeIntelligence.outline` and `xpp.codeIntelligence.workspaceSymbols` on (the defaults).

## How to use it

### Outline view and breadcrumbs

1. Open a code view, for example `CustGroup.xpp`.
2. Open the **Outline** view in the Explorer side bar. It shows one root node, the element (a table shows as a
   structure, other elements as a class, with the element type such as `Table` or `Class` as detail), with:
   - the **fields** declared before the first method, with their types (`CustGroupId custGroupId`);
   - the **methods**, in code order, with the text of the signature before the name as detail (`public static
     CustGroup`).
3. Click an entry to move the cursor there. Use the Outline view's **Follow Cursor** and sorting options as usual.

The breadcrumbs above the editor show `AxTable > CustGroup.xpp > CustGroup > find`. Click a part to pick another
method.

A nested method document (a form data source or control method) shows just that method, without a root node.

### Go to Symbol in Editor

Run **Go to Symbol in Editor** and type part of a method name. Type `@:` to group by kind (fields, methods).

### Go to Symbol in Workspace

1. Press `Ctrl+T` (or run **Go to Symbol in Workspace**).
2. Type at least two characters:
   - `CustGr` finds elements whose name starts with it, such as the `CustGroup` table and form;
   - `CustGroup.find`, `CustGroup:find` or `CustGroup::find` finds methods: elements starting with `CustGroup` and
     methods starting with `find`.
3. Each result shows the name, its kind (class or method) and the element type or the owning element.
4. Pick one. An element opens in its code view; a method opens at its signature line.

Results come in this order of element types: classes, tables, forms, views, data entities, maps, queries. The server
returns up to 100 names (enums, EDTs and menu items among them are left out of the list).

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.codeIntelligence.outline` | `true` | Outline, breadcrumbs and Go to Symbol in Editor |
| `xpp.codeIntelligence.workspaceSymbols` | `true` | Go to Symbol in Workspace (`Ctrl+T`) over elements and methods of all models |

## How it works

**Outline.** `symbols` in [src/codeIntel/providers.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/codeIntel/providers.ts)
runs in the extension, without a server call:

- the methods come from `methodSpans` in [src/xppSource.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/xppSource.ts),
  the same parser the code view uses to save; each method range runs to the line before the next method, and the
  selection is the method name on its signature line;
- macro lines of the declaration (`#define...`) are not listed;
- fields are lines before the first method that look like `Type name;` or `Type name = value;`, with optional
  modifiers (`public`, `private`, `static`, `const`...) and array brackets; keywords are not taken as types, primitive
  types (`int`, `str`, `real`...) are.

**Workspace symbols.** `workspaceSymbols` sends `symbols` to the code intelligence server process. `Symbols` in
[server/Ported/Tools/CodeIntel.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/CodeIntel.cs)
runs prefix searches on the `Names` table of the cross-reference database, one per element folder
(`/Classes/CustGr%`, `/Tables/CustGr%`...). With a `.` or `:` in the query it searches
`/Classes/<prefix>%/Methods/<prefix>%`. The search uses the path index, so it is fast even over the whole application.
When you pick a method, the extension finds its signature line in the code view.

## Limitations

- Workspace symbols match the beginning of names, not the middle; use [Open Element](Open-Element) (`Ctrl+Alt+O`) to
  search inside names, or [Search Code](Search-Code) for text.
- Workspace symbols cover elements with code (classes, tables, forms, views, data entities, maps, queries). For enums,
  EDTs, menu items and other types use [Open Element](Open-Element).
- Only elements in the cross-reference database are found: a new element appears after a build with cross references.
- The outline is built from the text; a field declared on several lines, or several fields on one line, may be listed
  incompletely.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The Outline view is empty | `xpp.codeIntelligence.outline` is off, or the braces don't balance | Turn the setting on; fix the braces (the syntax check shows where) |
| `Ctrl+T` finds nothing for an X++ name | Fewer than 2 characters typed, `workspaceSymbols` off, or the cross-reference database not usable | Type more; turn the setting on; see [Find All References](Find-All-References) |
| Your new class is not found by `Ctrl+T` | Not built with cross references yet | Build the project, or use **Open Element…** |

## Related

- [X++ Code View](XPP-Code-View), [Open Element](Open-Element), [Search Code](Search-Code)
- [Go to Definition](Go-to-Definition), [Formatting and Folding](Formatting-and-Folding)
- [Code Intelligence Settings](Code-Intelligence-Settings)
