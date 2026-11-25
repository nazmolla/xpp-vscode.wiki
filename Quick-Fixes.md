# Quick Fixes

F&O Studio adds X++ code actions to the light bulb in the code editor: **Extract to label**, **Generate find() and
exist()**, **Implement missing interface methods** and **Create Chain of Command wrapper**. They automate the small,
repetitive edits that every D365FO developer makes many times a day. Visual Studio has no such light bulb actions for
X++; there you write these by hand or copy them from another object.

## When to use it

| Quick fix | Use it when |
|---|---|
| Extract to label | You typed a user-facing string in code and need a label for it (best practice requires labels). |
| Generate find() and exist() | You created a table and need the standard `find` and `exist` methods on its primary key. |
| Implement missing interface methods | Your class implements an interface and you need stubs for its methods. |
| Create Chain of Command wrapper | You read a standard method and want to extend it with Chain of Command. |

## Before you start

- The quick fixes work in X++ documents: the [X++ Code View](XPP-Code-View) of an element, and `.xpp` files.
- The edits go to elements in your models only. Standard elements are read-only in the code view; the only action
  offered there is the Chain of Command wrapper, which creates code in your model.
- Extract to label needs a label file in one of your models (create one with [New Element](New-Element)).
- Generate find() and exist() and the Chain of Command wrapper need the element's code view (they read the element's
  metadata).

## How to use it

1. Put the cursor where the action applies (see each section).
2. Press `Ctrl+.` or click the light bulb.
3. Choose the action. Some actions ask questions; others edit the code right away.
4. Save the document to write the change to the metadata (except the Chain of Command wrapper and labels, which are
   saved by the server directly).

## Extract to label

**Where:** cursor inside a string literal (`"..."`, `'...'`, or a verbatim `@"..."` / `@'...'`) in an editable
document. Not offered for strings that already start with `@` (a label reference), for empty strings, or inside a
`//` comment.

**Steps:**

1. Choose **Extract to label**.
2. Pick the label file. Only label files of your models are listed. With one label file there is no question. The
   file you used last is listed first.
3. Enter the label ID. The suggestion is the string in PascalCase, for example `"Customer not found"` gives
   `CustomerNotFound`. The ID must start with a letter or `_` and contain only letters, digits and `_`.
4. If a label with that ID already exists with a different text, a dialog asks:
   - **Use It**: use the existing label as it is;
   - **Overwrite**: replace its text with the string.

   If the existing label already has the same text, it is reused without a question.
5. The label is saved with the string as its text in every language of the label file. The string in code is replaced
   with `"@<LabelFile>:<LabelId>"`. Single-quoted and verbatim strings become double-quoted, because X++ resolves
   labels only in double-quoted strings.

Example, with label file `ContosoLabels`:

```xpp
// Before
throw error("Customer not found");

// After
throw error("@ContosoLabels:CustomerNotFound");
```

If the line changed while the dialogs were open, the label is still created and you see
`The label @<file>:<id> is ready, but the string moved; replace it by hand.`

To translate the new label into the other languages later, see [Label Tools](Label-Tools).

## Generate find() and exist()

**Where:** anywhere in the code view of a table in your model that lacks `find`, `exist` or both. The action is
titled with what is missing, for example **Generate find() and exist()** or **Generate exist()**.

**What it generates:** the methods use the fields of the table's primary index as parameters. When the table has no
primary index, or its primary index is the surrogate key, `RecId` is used. Parameter types are the fields' EDTs (or
enum, or base type when the field has neither). Each method gets an XML documentation comment.

Example for a table `ContosoOrderStatus` whose primary index has the field `StatusId` with the EDT
`ContosoStatusId`:

```xpp
/// <summary>
/// Finds the ContosoOrderStatus record by its primary key.
/// </summary>
/// <param name = "_statusId">The StatusId value.</param>
/// <param name = "_forUpdate">true to select the record for update; optional.</param>
/// <returns>The ContosoOrderStatus record, or an empty buffer when none is found.</returns>
public static ContosoOrderStatus find(ContosoStatusId _statusId, boolean _forUpdate = false)
{
    ContosoOrderStatus contosoOrderStatus;

    if (_statusId)
    {
        contosoOrderStatus.selectForUpdate(_forUpdate);

        select firstonly contosoOrderStatus
            where contosoOrderStatus.StatusId == _statusId;
    }

    return contosoOrderStatus;
}

/// <summary>
/// Checks whether a ContosoOrderStatus record exists.
/// </summary>
/// <param name = "_statusId">The StatusId value.</param>
/// <returns>true if the record exists; otherwise, false.</returns>
public static boolean exist(ContosoStatusId _statusId)
{
    return _statusId
        && (select firstonly RecId from ContosoOrderStatus
            where ContosoOrderStatus.StatusId == _statusId).RecId != 0;
}
```

With several key fields, every field becomes a parameter, the guard checks all of them (`&&`), and the `where` clause
compares each one. The methods are inserted before the closing brace of the table's code.

## Implement missing interface methods

**Where:** cursor on the class declaration (any line up to the first `{`) of a class whose declaration has
`implements`, in an editable document.

**What it does:**

1. Reads the methods of every interface after `implements`.
2. Skips methods the class already has, including methods inherited from its base classes.
3. Adds a stub for each missing method, before the class's closing brace. The stub keeps the interface method's
   modifiers (without `abstract`; `public` is added when there is no access modifier), return type and parameters
   with their default values:

```xpp
public void run()
{
    throw error(Error::wrongUseOfFunction(funcName()));
}
```

The status bar shows `Added N method(s).` or `All interface methods are implemented.` If an interface cannot be read,
a warning lists it under `Not checked:`.

## Create Chain of Command wrapper

**Where:** cursor on the header of a method (the lines from the method name to its opening brace, including comment
and attribute lines above) in the code view of a **standard** class, table, form, view, data entity or map. Not
offered for `private` methods or the class declaration.

**Steps:**

1. Choose **Create Chain of Command wrapper for <method>**.
2. The model is your project's model; without a project you pick one of your models.
3. Enter the extension class name. The suggestion is `<Element>_<Model>_Extension`, for example
   `SalesFormLetter_ContosoExtensions_Extension`. The name must end with `_Extension`.
4. F&O Studio creates the class if it does not exist, with the `ExtensionOf` attribute that fits the element type
   (`classStr`, `tableStr`, `formStr` or `mapStr`):

```xpp
[ExtensionOf(classStr(SalesFormLetter))]
final class SalesFormLetter_ContosoExtensions_Extension
{
    public void run()
    {
        next run();
    }
}
```

   For a method that returns a value, the wrapper keeps the result:

```xpp
    public boolean validateWrite()
    {
        boolean result = next validateWrite();

        return result;
    }
```

5. The wrapper keeps the method's modifiers except `abstract`, `final`, `server` and `client`, and its parameters
   without default values.
6. If the extension class exists already, the wrapper is added to it. If it already wraps that method, you see
   `<class> already wraps <method>.` If the class exists but is not an extension of the element, or exists in a model
   that is not yours, the action stops with an error.
7. The class is added to the active project and opens in the code view at the new method.

See [Create Code Extension](Create-Code-Extension) for creating an extension class from Application Explorer, and
[Implementations and Chain of Command](Implementations-and-Chain-of-Command) to see existing wrappers.

## Options and settings

There are no settings for the quick fixes. Extract to label remembers the label file you used last.

## How it works

[src/productivity/quickFixes.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/productivity/quickFixes.ts)
registers a code action provider for X++ documents. For each light bulb request it checks the line under the cursor
and the document:

- whether the document can be saved (the code view marks standard elements read-only);
- string literals on the line (outside `//` comments);
- the methods of the document (with the same parser as the code view);
- the element behind the code view URI.

The actions call the metadata server (bridge actions):

| Action | Bridge actions |
|---|---|
| Extract to label | `label_file_entries` (languages, existing ID), `save_label` |
| Generate find() and exist() | `table_erd` (primary key and field types) |
| Implement missing interface methods | `type_members` (interface and class methods) |
| Create Chain of Command wrapper | `find_object`, `read_object`, `create_object` or `update_object`, `add_to_project` |

Find/exist and interface stubs are applied as a normal editor edit, so you can undo them and you save them yourself.
Labels are written to the label text files of your model by the server. The Chain of Command class is created or
updated through the metadata API.

## Limitations

- Extract to label only handles a string on one line.
- The label is created with the same text in every language of the label file; translate it afterwards.
- Generate find() and exist() uses the primary index. Tables keyed on another unique index need hand-written methods.
- Interface stubs throw an error until you write the body.
- The Chain of Command wrapper is offered only on standard elements and not on private methods.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `None of your models has a label file. Create one (Label File) in your model first.` | No label file in your models. | Create a label file with [New Element](New-Element). |
| `Label file <file> can't be changed.` | The label file is not in your custom metadata folder. | Pick a label file of your model. |
| `The class's closing brace was not found at the end of the document.` | The document does not end with `}`. | Fix the code layout so the class ends with its closing brace. |
| `Table <name> not found.` | The table is not in the metadata (not saved yet). | Save the table first. |
| `Could not read the header of <method>.` | The method header could not be parsed. | Put the cursor on the method's first line and try again. |
| `<class> exists but is not an extension of <element>.` | The class name is taken by another class. | Choose another name. |
| No light bulb on a standard method | The method is private, or the cursor is in the body. | Move the cursor to the method header. |

## Related

- [X++ Code View](XPP-Code-View)
- [Label Editor](Label-Editor)
- [Label Tools](Label-Tools)
- [Create Code Extension](Create-Code-Extension)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Rename and Refactoring](Rename-and-Refactoring)
- [Snippets](Snippets)
