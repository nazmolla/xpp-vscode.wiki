# Rename and Refactoring

F&O Studio renames X++ code across models, using the cross-reference database to find the uses:

- **Rename Symbol** (`F2`) on a method of your models renames the method and the calls the database knows.
- **Rename…** on a field of your table in the designer renames the field, the table's own field groups, indexes and
  relations, the X++ code that uses it and the metadata of your other elements.
- **Rename…** on one of your elements in the Application Explorer or the project view renames the element itself, the
  code that uses it and the metadata of your elements that name it.

Code changes always go through VS Code's refactor preview first, so you see every edit before anything changes.

## When to use it

- Fix a method name in your model before a release, with all its callers.
- Rename a field of your table and keep the forms, data entities and code that use it working.
- Rename a class or table of your model that has the wrong prefix or a misleading name.

For other refactorings, see [Quick Fixes](Quick-Fixes): extract to label, generate `find()` and `exist()`, implement
missing interface methods, and create a Chain of Command wrapper.

## Before you start

- The target must be in one of your models. Standard elements and methods can't be renamed; extend them instead.
- **Build with cross references first** (`xpp.build.crossReference`, on by default). The references come from the
  cross-reference database as of the last build; uses written since then are not found.
- Save your open code views: the rename edits the code views and saves them through the metadata API.
- Use source control, so you can review and undo the whole change (see [Source Control for X++](Source-Control-for-XPP)).

## How to use it

### Rename a method (F2)

1. In a [code view](XPP-Code-View), put the cursor on the method name: in its signature or in a call such as
   `this.contosoValidate()` or `ContosoOrderHelper::checkStatus(`.
2. Press `F2` (or right-click and choose **Rename Symbol**).
3. Type the new name and press `Enter`. The name must be letters, digits and `_`, not starting with a digit.
4. The refactor preview opens with "Rename ContosoOrderHelper.checkStatus to newName". It lists each change:
   - the method's own signature;
   - every call `checkStatus(` found at the references;
   - names in `methodStr(ContosoOrderHelper, checkStatus)`, `staticMethodStr(...)`, `tableMethodStr(...)` and other
     `...MethodStr(Type, name)` intrinsics.
5. Review, uncheck changes you don't want, and choose **Apply**.
6. Save the changed code views (`Ctrl+S`, or **File > Save All**). Each save writes the element through the metadata API.
7. Build to check ([Build Project and Model](Build-Project-and-Model)).

### Rename a field of your table

1. Open your table in the [Element Designer](Element-Designer).
2. Right-click the field under **Fields** and choose **Rename…**.
3. Type the new name (letters, digits and underscores, starting with a letter).
4. A confirmation tells you how many places change: "N place(s) in X++ code (shown in the refactor preview), the
   metadata of N other element(s) of your models, and N element(s) outside your models that can't be changed". Choose
   **Rename**.
5. The refactor preview opens for the code changes: `fieldNum(ContosoOrderTable, OldName)`, `fieldStr(...)`,
   `fieldPName(...)` and `.OldName` member access at each reference. Apply it.
6. F&O Studio renames the field (its own field groups, indexes and relations follow), saves the changed code views and
   updates the metadata of your other elements: form controls and data sources, data entity fields, relations and
   similar properties.
7. A message summarizes the result: code changes, metadata references, failures, and "Not changed (outside your
   models): ..." for elements it couldn't change. Build to check.

For a field of a table extension, or any other node whose rename F&O Studio doesn't carry through, the designer
renames only the node. When the field is used, it warns first: "N reference(s) in X++ code and other elements
(cross-reference database). They are not renamed." Choose **Rename Anyway** or cancel, and fix the others with
[Find All References](Find-All-References).

### Rename an element

1. In the [Application Explorer](Application-Explorer) or the project view, right-click one of your elements (not an
   extension) and choose **Rename…**. From the command palette, **F&O Studio: Rename…** asks for the element.
2. Type the new name.
3. The confirmation explains what will happen: the element "is copied to NewName in ContosoExtensions and then deleted", the
   number of code places, the metadata of your elements, and the elements outside your models that can't be changed.
   For a table it adds: "Data in the old table is not moved: the next database sync drops it."
4. Choose **Rename**, then apply the refactor preview.
5. F&O Studio:
   1. duplicates the element under the new name in the same model and adds it to the project;
   2. replaces the old name in the copy's own code (`OldName::find()`, `new OldName()`);
   3. saves the changed code views of the elements that use it;
   4. updates the metadata of your elements that name it;
   5. deletes the original;
   6. opens the renamed element in the designer.
6. Build to check.

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.build.crossReference` | `true` | Keep the cross-reference database current when you build, so renames find your code |

## How it works

### Method rename

`XppRename` in [src/rename.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/rename.ts) is the rename provider
for X++ documents:

1. `prepareRename` resolves the symbol ([Go to Definition](Go-to-Definition) rules) and checks that it is a method
   with code, and that its owner is in a custom model (bridge action `find_object`).
2. `provideRenameEdits` asks for the references with the declaration included (the same `where_used` query as
   [Find All References](Find-All-References), up to 200).
3. At each reference line and the two lines after it (a reference can point a line or two before the call, for
   attributes or wrapped statements), it replaces `name(` and `...MethodStr(Type, name)` with the new name. Every
   edit is marked as needing confirmation, which opens the preview.

### Field and element rename

[src/refactor.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/refactor.ts):

1. `where_used` returns up to 1,000 references. More than that is refused ("rename it in smaller steps").
2. References in code (with a line, in a code element) become text edits in the code views, applied with
   `isRefactoring`, so the preview shows them.
3. References without a line or in elements without code are metadata references. Elements in your models get the
   bridge action `replace_references` (old name, new name, and the table for a field); others are listed as "not
   changed".
4. The field is renamed with `rename_element_node`; an element is copied with `duplicate_object`, added with
   `add_to_project` and removed with `delete_object`.

Every write goes through the metadata API in the server, which only allows changes in your models
([Security Model](Security-Model)).

## Limitations

- Only methods, table fields and elements of your models. Extensions can't be renamed this way: duplicate them under
  the new suffix and delete the original.
- Uses not recorded in the cross-reference database are not changed: code written since the last build, dynamic calls
  (method names built in strings, `DictClass`), and packages built without cross references.
- References in standard elements or other models can't be changed; they are listed in the result.
- Renaming a table creates a new table: the data stays in the old table and the next database sync drops it.
- Element types the cross-reference database doesn't index (some menu item kinds, for example) are renamed without
  updating references.

## Troubleshooting

| Message | Cause | Fix |
|---|---|---|
| "Rename works on method names." | The cursor is not on a method | Put the cursor on the method name; use the designer or Application Explorer for fields and elements |
| "X is not a method in code." | The name resolves to a field, enum value or kernel method | Rename it in the designer |
| "X.m belongs to a standard model; only methods of your models can be renamed." | Standard method | Wrap it with Chain of Command instead |
| "X is not in one of your models; only your own elements can be renamed." / "... add a field through a table extension instead." | Standard element or table | Extend it |
| "... Rename needs the cross-reference database: build the model with cross references first." | The database is not usable | Build with `xpp.build.crossReference` on |
| "X has more than 1000 references; rename it in smaller steps." | Too many references | Rename per area, or by hand with [Find All References](Find-All-References) |
| "... was not renamed: ... Undo the code changes (Ctrl+Z) before saving them." | The metadata rename failed after the code edits were applied | Undo the edits in the open code views, fix the cause, retry |
| A call was not renamed | Written after the last build with cross references | Rename it by hand, or build and run the rename again |

## Related

- [Find All References](Find-All-References), [Go to Definition](Go-to-Definition)
- [Quick Fixes](Quick-Fixes), [Element Designer](Element-Designer), [Application Explorer](Application-Explorer)
- [Build Project and Model](Build-Project-and-Model), [Synchronize Database](Synchronize-Database)
- [Source Control for X++](Source-Control-for-XPP)
