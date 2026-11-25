# Go to Definition

Go to Definition (`F12`) and Peek Definition jump from a name in X++ code to where it is defined: an element's code
view, or the signature line of a method, also in a base class. `Ctrl+click` on the argument of an intrinsic function
such as `tableStr(CustTable)` or on a label literal such as `"@SYS7149"` opens that element or label. This is the
equivalent of Go To Definition in Visual Studio's X++ editor. F&O Studio resolves names through the metadata and does
not need the X++ language server.

## When to use it

- Follow a call such as `CustGroup::find(...)` or `salesTable.type()` to its code.
- Open the class a variable is declared as, or the base class of the current class (`super.`).
- Jump from `formControlStr(CustTable, Name)` or `menuItemDisplayStr(CustTable)` to the form or menu item.
- Open the label behind `"@SYS7149"` in the label editor.
- Go from X++ to the C# code of a project your X++ project references, and from C# back to X++.

## Before you start

- An active D365FO configuration. Definitions read the metadata of all installed models.
- The code must be in an X++ document: a code view (`xpp:`), an `.xpp` file or an untitled X++ editor (such as
  [Run Snippet](Run-Snippet)).
- No cross-reference database is needed for definitions. It is needed for references and implementations.

## How to use it

1. Put the cursor on a name in X++ code.
2. Press `F12` (Go to Definition), or right-click and choose **Go to Definition** or **Peek > Peek Definition**.
3. The target opens:
   - an element name opens the element's code view at the top;
   - a method opens the code view of the class (or table, form...) that declares it, at the signature line;
   - a field or enum value opens the element at the first line that names it, if there is one.

### What F&O Studio recognizes

| You put the cursor on | Resolved as |
|---|---|
| `CustGroup` (a type name, 3 characters or more, not a keyword) | The first element with that name, looked up in this order: class, table, enum, EDT, view, data entity, map, query, form |
| `method` in `CustGroup::find(` | Static method `find` of `CustGroup` |
| `Value` in `SalesStatus::Invoiced` | The member `Invoiced` of enum `SalesStatus` (enum values have no code) |
| `method` in `this.method(` or `element.method(` | Method of the current element |
| `method` in `super.method(` | Method of the base class (from the `extends` clause) |
| `method` in `variable.method(` | Method of the variable's declared type: the nearest declaration above the cursor, else a class member |
| `method(` with no qualifier | A method of the current element or one of its base classes; else a global function on class `Global` |
| `Namespace.Type::Member` (dotted) | A .NET name, sent to the C# navigation |

When a method is not found in the element's own code, F&O Studio follows the `extends` clause up to six levels of base
classes.

### Ctrl+click links

The code view also has links you `Ctrl+click`. Hover over them to see the tooltip ("Open CustTable",
"Open label @SYS7149").

| Code | Opens |
|---|---|
| `tableStr(X)`, `tableNum`, `fieldStr(X, F)`, `fieldNum`, `fieldPName`, `indexStr`, `indexNum`, `tableMethodStr`, `tableStaticMethodStr`, `tableFieldGroupStr`, `tablePName` | Table, view, data entity or map `X` (the first that exists) |
| `classStr`, `classNum`, `methodStr`, `staticMethodStr`, `delegateStr`, `attributeStr` | Class |
| `formStr`, `formControlStr`, `formDataSourceStr`, `formDataFieldStr`, `formMethodStr` | Form |
| `enumStr`, `enumNum`, `enumLiteralStr` | Enum |
| `extendedTypeStr`, `extendedTypeNum` | EDT |
| `queryStr`, `queryDataSourceStr`, `queryMethodStr` | Query |
| `menuItemDisplayStr`, `menuItemActionStr`, `menuItemOutputStr` | Menu item of that kind |
| `ssrsReportStr`, `dataEntityDataSourceStr`, `viewStr` | Report, data entity, view |
| `configurationKeyStr`, `configurationKeyNum`, `licenseCodeStr`, `licenseCodeNum` | Configuration key, license code |
| `menuStr`, `tileStr` | Menu, tile |
| `workflowApprovalStr`, `workflowTaskStr`, `workflowTypeStr` | Workflow approval, task, type |
| `dutyStr`, `roleStr`, `privilegeStr` | Security duty, role, privilege |
| `"@SYS7149"`, `"@ContosoLabels:OrderStatus"` | The label in the [Label Editor](Label-Editor) |

The link is on the first argument (the element name). Classes open in the code view; every other element type opens
in the [Element Designer](Element-Designer). Links inside comments are ignored. When no element of the expected types
exists, you see "X was not found."

### X++ and C#

- In X++ code, a name that is not an X++ element goes to the C# projects of your solution: definition and hover show
  the .NET type or member from their source. See [Solution View and C# References](Solution-View-and-CSharp-References).
- In a C# file that uses `Dynamics.AX.Application`, Go to Definition on an X++ type goes to its X++ code view.

### Designers

In the [Element Designer](Element-Designer), right-click a node or property that names another element and choose
**Go to Referenced Element…**. One reference opens directly; several open a picker (for example the EDT, the enum and
the label of a field). See [Properties Grid and Pickers](Properties-Grid-and-Pickers).

## Options and settings

Go to Definition and the `Ctrl+click` links are always on; no setting switches them off. The related hover is
described in [Hover](Hover).

## How it works

- [src/navigation.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/navigation.ts) (`XppNavigation`) is the
  definition provider for X++ documents. `resolve` reads the word at the cursor and the text before and after it on
  the line, and decides between a type, a qualified member (`::`, `.`) and an unqualified call.
- Type names are looked up with the bridge action `find_object` (exact match). Results are cached per name for the
  session.
- Declared types are found by `declaredType`, a text search for `Type name` declarations in the document.
- `definition` opens the owner's code view (`xpp:/AxClass/Name.xpp`), finds the method with `methodSpans` from
  [src/xppSource.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/xppSource.ts), and returns the line of
  the signature. For a base class it reads the `extends` clause of the code view.
- The `Ctrl+click` links come from `XppReferenceLinks` in
  [src/codeLinks.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/codeLinks.ts). They run the internal command
  `xpp.openReference`, which looks up the name with `find_object` and opens the first match among the expected
  types.
- Designer references use `xpp.goTo.referenced` in
  [src/goTo.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/goTo.ts); the server reports which properties
  of a node name other elements.
- C# names go through `clrNavigation.ts` (the C# projects of the solution).

## Limitations

- Name resolution is textual, not a full compiler analysis. A variable's type comes from the nearest declaration
  above the cursor; chained calls such as `CustTable::find(x).name()` don't resolve the second member, and `var`
  declarations don't give a type.
- When a name exists as several element types (for example a table and a class with the same name), the first in the
  lookup order wins.
- Fields, enum values and kernel methods have no code; F&O Studio opens the owning element instead. For elements
  without X++ code (EDTs, enums), use the **Open designer** link in the [Hover](Hover).
- Methods added by a Chain of Command class are not found by Go to Definition on the base type; use
  [Implementations and Chain of Command](Implementations-and-Chain-of-Command).

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Nothing happens on `F12` right after startup | The server is still starting; type lookups are not cached until it answers | Wait a moment and try again |
| `F12` on a short name does nothing | Names shorter than 3 characters and keywords are not looked up as types | Put the cursor on the method or a longer name |
| `F12` on `obj.method()` opens nothing | The variable's declared type was not found in the document | Use the type name: `Type::method`, or open the type with **Open Element…** |
| "X was not found." after `Ctrl+click` | No element of the expected types has that name | Check the spelling; for a label, check the label file ID |

## Related

- [X++ Code View](XPP-Code-View), [Hover](Hover), [Find All References](Find-All-References)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command), [Call and Type Hierarchy](Call-and-Type-Hierarchy)
- [Open Element](Open-Element), [Label Editor](Label-Editor), [Solution View and C# References](Solution-View-and-CSharp-References)
