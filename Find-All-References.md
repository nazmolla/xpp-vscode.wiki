# Find All References

Find All References lists the places that use an element or a method: X++ code in every model, and metadata such as
form data sources, menu items, relations or security objects. It reads the cross-reference database that the X++
compiler fills during a build, the same database Visual Studio's Find References uses. In code you get VS Code's
References view (`Shift+F12`); from the Application Explorer, the project view, a designer or a hover you get a
picker with every reference and its kind.

![References view for CustGroup.find next to the CustGroup code view](images/find-references.png)

## When to use it

- Before you change the signature of a method, see who calls it.
- Find the code that reads or writes a field of a table.
- Find which forms, menu items, entities or security objects use an element.
- Understand how standard code uses a class you want to extend.

## Before you start

- **Cross-reference database.** Your D365FO configuration names it (on a unified developer environment usually
  `(LocalDB)\MSSQLLocalDB` with a database `XRef_<org><version>`). [Connect to Environment](Connect-to-Environment)
  restores Microsoft's database for the standard application.
- **Your own code** is in it only after a build with cross references. `xpp.build.crossReference` is on by default,
  so [Build Project and Model](Build-Project-and-Model) updates it. References in code you changed since the last
  build are not there yet.
- The element type must be one the database indexes: classes, tables, forms, enums, EDTs, views, queries, data
  entities, maps, menus, menu items, table and enum extensions, reports, security roles, privileges and duties, tiles
  and configuration keys.

## How to use it

### In code (References view)

1. In a [code view](XPP-Code-View), put the cursor on an element name or a method (`CustGroup`, `CustGroup::find`,
   `this.validateWrite`, `custGroup.find`).
2. Press `Shift+F12` to see the references in a peek window, or right-click and choose **Find All References** to see
   them in the References view.
3. VS Code lists the code locations, grouped by file. Each entry opens the code view at the line of the reference.
   Methods of form data sources and controls open in their own editor.

The symbol is resolved the same way as for [Go to Definition](Go-to-Definition): a method found in code is searched as
a member (`/Tables/CustGroup/Methods/find`), anything else as the element. For an element, references to its members
count too (a call to `CustGroup::find` is a reference to `CustGroup`).

In the editor list you see only references from code (classes, tables, forms, views, data entities, queries, maps). Use
the **Find References** command below to also see metadata references.

The [Code Lens](Code-Lens) above each method shows the reference count; clicking it peeks the same list.

### From the trees, designers and hover (picker)

Run **Find References** from:

- the context menu of an element in the [Application Explorer](Application-Explorer) or the project view;
- the context menu of the [Element Designer](Element-Designer): on the root node, or on a member such as a method or
  a field;
- the **Find references** link in the [Hover](Hover) over an element name;
- the **Find References…** node in the Dynamics 365 view, or the command palette (**F&O Studio: Find References**),
  which ask for an element name (at least 3 characters) and let you pick the element.

A notification shows "Finding references to X…". Then a picker opens with the title "N reference(s) to X" (`N+` when
there are more than 1,000). Each row shows:

| Part | Content |
|---|---|
| Label | The referencing element, for example `SalesTable` |
| Description | The member (method or node) that holds the reference, `line N`, and the reference kind |
| Detail | The element type and the module (package) |

You can type to filter on all three. Picking a row opens the code view at that line, the nested method's editor, or the
designer for elements without code.

When nothing references the target you see "No references to X from other elements."

### Reference kinds

The kind tells you how the target is used. The values come from the cross-reference database:

| Kind | Meaning |
|---|---|
| `MethodCall` | A call of the method |
| `TypeReference` | The type is used: a declaration, `tableStr()`, a property value |
| `InterfaceImplementation` | A class implements the interface |
| `ClassExtended` | A class extends the class |
| `TestCall`, `TestHelperCall` | Calls from test code |
| `Property` | A metadata property names the target |
| `Attribute` | An attribute uses the class (for example `[ExtensionOf(...)]`) |
| `Tag` | A tag (see [Find Tag References](Find-Tag-References)) |
| `MethodOverride` | A method overrides the target method |

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.build.crossReference` | `true` | Update the cross-reference database while building, so where-used includes your code |

## How it works

1. **Editor:** `provideReferences` in
   [src/navigation.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/navigation.ts) resolves the symbol and
   calls the bridge action `where_used` with the element, the member (for methods) and at most 200 results.
2. **Command:** `findReferences` in
   [src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts) calls `where_used` with at
   most 1,000 results.
3. **Server:** `XRefQuery.QueryJson` in
   [server/Ported/Tools/XRefQuery.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/XRefQuery.cs)
   checks the database health (configured, online, initialized, not empty, a schema version it knows; cached for two
   minutes), then runs one SQL query on the `Names`, `References` and `Modules` tables:
   - the target is the path `/Tables/CustGroup`, or `/Tables/CustGroup/Methods/find` or `/Fields/<name>` for a member;
     fields added by table extensions (`/TableExtensions/CustGroup.<suffix>/Fields/<name>`) count as fields of the table;
   - for an element, references from the element itself are left out; for a member, references from the member
     itself are left out (other methods of the same element are kept);
   - results are ordered by module, source and line.
4. Each reference comes back with the source path, member path, line, kind and module. The line is counted the way
   the compiler counts it; `compilerLineToDocumentLine` in
   [src/xppSource.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/xppSource.ts) maps it to the code view
   line.

The same query serves the agent tool `xpp_find_references` (see [Agent Tools: Metadata](Agent-Tools-Metadata)) and
the reference diagram ([Hierarchy and Reference Diagrams](Hierarchy-and-Reference-Diagrams)).

When you delete an element, F&O Studio removes the cross-reference entries from it (xppc only drops them on a full
model build), so where-used doesn't list deleted elements.

## Limitations

- The results are as of the last build with cross references. New code is not found until you build.
- Custom packages that were never built with cross references are missing; the server notes them as warnings.
- Packages marked as not local (typically test packages) are indexed but their source is not installed, so you can't
  open their code.
- The editor list shows at most 200 references and only code references; the picker shows at most 1,000.
- References are found by element and member, not by text. Dynamic calls (for example through `DictClass` or method
  names in strings) are not found.

## Troubleshooting

The server reports why the database can't be used. Typical messages:

| Message | Cause | Fix |
|---|---|---|
| "The active D365FO configuration does not define the cross-reference database ..." | The configuration has no `CrossReferencesDbServerName` / `CrossReferencesDatabaseName` | Re-run [Connect to Environment](Connect-to-Environment) or fix the configuration |
| "Cross-reference database '...' is ... not ONLINE." | The database is offline or restoring | Bring it online in SQL Server / LocalDB |
| "... exists but is not initialized ..." or "... is empty. Build the models with 'Build cross reference data' enabled." | No build has filled the database | Build with `xpp.build.crossReference` on |
| "Where-used is not available for AxX." | The type is not indexed by the database | Use [Search Code](Search-Code) instead |
| "No cross-reference entries for ..." | Nothing references it, the name is wrong, or its package was not built with cross references | Check the name; build the package |
| `$(warning)` in the status bar after `Shift+F12` | The query failed; the message says why | See the rows above |
| Your newest call is missing | It was written after the last build | Build the project |

## Related

- [Go to Definition](Go-to-Definition), [Code Lens](Code-Lens), [Call and Type Hierarchy](Call-and-Type-Hierarchy)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Hierarchy and Reference Diagrams](Hierarchy-and-Reference-Diagrams), [Find Tag References](Find-Tag-References)
- [Search Code](Search-Code), [Rename and Refactoring](Rename-and-Refactoring)
- [Build Project and Model](Build-Project-and-Model), [Settings Reference](Settings-Reference)
