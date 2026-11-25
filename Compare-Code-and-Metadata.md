# Compare Code and Metadata

**Compare Code…** shows the X++ code of two elements side by side in VS Code's diff editor. **Compare Metadata…** does the same with the whole element as readable text: its nodes, every property that has a value, and the code of its methods. They replace Visual Studio's **Compare** command; the content is the same, the view is VS Code's diff editor.

## When to use it

- Compare two similar elements before you copy a pattern: `CustGroup` and `VendGroup`, `SalesFormLetter_Invoice` and `PurchFormLetter_Invoice`.
- Check what differs between your duplicate and its original after **Duplicate…**.
- Compare two table extensions, two menu items or two security privileges property by property.
- Find the property that makes one form behave differently from another.

To compare one element with its own earlier versions, use [Element History](Element-History). To compare the standard methods you wrap between two application versions, use [Standard Code Drift](Standard-Code-Drift).

## Before you start

- An environment with metadata on this machine ([Connect to Environment](Connect-to-Environment)).
- No project is needed. Both commands work on standard elements and on your own.

## How to use it

### Where to find it

| Place | Compare Code… | Compare Metadata… |
|---|---|---|
| Application Explorer, right-click an element | Elements with code | All elements |
| D365FO Project view, right-click an element | Elements with code | All elements |
| Element Designer, right-click the root node | Elements with code | All elements |
| Dynamics 365 view | **View and run** > **Compare Code…** | **View and run** > **Compare Metadata…** |
| Command Palette | **F&O Studio: Compare Code…** | **F&O Studio: Compare Metadata…** |

Elements with code are classes, tables, forms, views, data entities, queries and maps.

### Steps

1. Right-click the first element, for example table `CustGroup`, and choose **Compare Code…** or **Compare Metadata…**.
   From the Command Palette or the Dynamics 365 view, you are first asked for the first element: type at least 3 characters (**Compare code: first element** / **Compare metadata: first element**) and pick it.
2. **Compare CustGroup with**: type at least 3 characters of the second element's name, for example `VendGroup`, and pick it. Only elements of the same type are offered.
3. The diff editor opens:
   - **Compare Code…**: the two code views, titled `CustGroup ↔ VendGroup`;
   - **Compare Metadata…**: the two metadata texts, titled `CustGroup ↔ VendGroup (metadata)`.

Use the diff editor as usual: next/previous change, inline or side-by-side view, collapse unchanged regions.

When you run **Compare Code…** on an element without code (for example from the Command Palette on an EDT), the metadata texts are compared instead.

### The metadata text

**Compare Metadata…** turns each element into an indented text, one line per node and property. For a table of your model it looks like this (shortened, values are illustrative):

```
// AxTable ContosoOrderStatusTable  [ContosoExtensions]
ContosoOrderStatusTable (Table)
    Label = @ContosoLabels:OrderStatus
    PrimaryIndex = StatusIdx
    ...
    [Fields]
        StatusId (TableFieldString)
            ExtendedDataType = ContosoOrderStatusId
            ...
    [Indexes]
        StatusIdx (TableIndex)
            ...
    [Methods]
        find()
        | public static ContosoOrderStatusTable find(ContosoOrderStatusId _statusId, boolean _forUpdate = false)
        | {
        |     ...
        | }
```
- The first line names the type, the element and its model.
- Each node shows its name and its type (without the `Ax` prefix).
- Properties with a value are listed, sorted by name. Empty and default-object values are left out. Multi-line values are shown on one line with `\n`.
- Child collections appear as `[Fields]`, `[Field Groups]`, `[Indexes]`, `[Relations]`, `[Data Sources]`, `[Controls]` and so on, with their items below.
- Methods are listed with `()` and their code, each line prefixed with `| `. A class declaration is shown under **Declaration** the same way.

Because properties are sorted and laid out the same for both elements, the diff lines up nodes and properties that match.

## Typical comparisons

| Goal | Command | Example |
|---|---|---|
| Copy a pattern from a similar standard table | **Compare Metadata…** | `CustGroup` with `VendGroup`: fields, indexes, relations, delete actions, `find` and `exist` methods |
| See how two posting classes differ | **Compare Code…** | `SalesFormLetter_Invoice` with `PurchFormLetter_Invoice` |
| Check a duplicate against its original | **Compare Metadata…** | `ContosoCustGroupCopy` with `CustGroup` after **Duplicate…** |
| Compare two of your table extensions | **Compare Metadata…** | `CustTable.ContosoExtensions` with `VendTable.ContosoExtensions` |
| Compare two security privileges | **Compare Metadata…** | Entry points, grants and data entity permissions side by side |

Tips:

- Start with **Compare Metadata…** when you do not know where the difference is: it includes the code too.
- In the metadata diff, differences inside methods appear as `| ` lines, property differences as `Name = value` lines.
- Select text in either pane of the diff editor to copy it.

## Options and settings

Compare has no settings. The diff editor follows VS Code's own diff settings (for example `diffEditor.renderSideBySide` and `diffEditor.ignoreTrimWhitespace`).

## How it works

- The command is `compareElements` in [src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts). It picks the elements, then runs VS Code's `vscode.diff` on two URIs.
- **Compare Code…** uses the code view URIs `xpp:/<AxType>/<Name>.xpp`, the same documents the [X++ Code View](XPP-Code-View) shows (declaration, methods inside the class body, closing brace).
- **Compare Metadata…** uses read-only documents with the scheme `xppmeta` (`xppmeta:/<AxType>/<Name>.xppmeta`), provided by `MetadataDocuments` in [src/diagrams.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/diagrams.ts). Their text comes from the bridge action `dump_element`, implemented in `MetaModelBridge.ElementDump.cs`: the server reads the element through Microsoft's metadata provider and walks it by reflection, using the same property and collection attributes as the [Element Designer](Element-Designer).
- The second element is found with `find_object`, limited to the first element's type.

## Limitations

- The two elements are found by type and name. Two versions of the same element (for example the same name in two models, or two application versions) cannot be compared this way. Use [Element History](Element-History) for versions in Git and [Standard Code Drift](Standard-Code-Drift) for application versions.
- Both elements must be of the same type. Comparing a table with its table extension is not offered.
- The metadata texts of **Compare Metadata…** are read-only. Change the elements in the code view or the designer.
- The metadata text leaves out properties without a value.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Nothing happens after typing the name | Fewer than 3 characters | Type at least 3 characters |
| *No element matching '…'.* | Wrong name, or no element of the first element's type matches | Check the name; only the first element's type is offered |
| One side shows `// <type> '<name>' not found.` | The element is not in the active configuration | Select the right environment |

## Related

- [Element History](Element-History)
- [Standard Code Drift](Standard-Code-Drift)
- [X++ Code View](XPP-Code-View)
- [Element Designer](Element-Designer)
- [Application Explorer](Application-Explorer)
- [Compared with Visual Studio](Compared-with-Visual-Studio)
