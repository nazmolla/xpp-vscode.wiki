# Hover

Hover over a name in X++ code to see what it is without leaving the editor: the element type and model, its label,
links to open it, the signature of a method, the text of a label reference, the base type and size of an EDT, or the
values of an enum. It replaces the Quick Info tooltips of Visual Studio's X++ editor and adds a few one-click actions.

![Hover over a label reference shows the label text](images/hover.png)

## When to use it

- Read the text behind `"@SYS7149"` or `"@ContosoLabels:OrderStatus"` without opening the label file.
- Check which model an element comes from, and whether it is yours.
- See the signature of a method before you call it.
- See what an EDT is based on (type, size, enum, reference table) or which values an enum has.
- Jump from a name to its designer, its references, its table data or a performance analysis.

## Before you start

- An active D365FO configuration.
- The code in an X++ document (code view, `.xpp` file or untitled X++ editor).

## How to use it

Move the mouse over a name and wait, or put the cursor on it and use VS Code's **Show or Focus Hover** command.
Several hover sections can show at once.

### Element names

Hovering a type name such as `CustGroup` shows:

```
CustGroup · Table in model `<model>`
<label text of the table>
Open designer · Find references · Browse data · Analyze performance
```

- The first line: the element, its type, its model, and "(yours)" when it is in one of your models.
- The second line: the element's label, when it has one that resolves to text.
- The links:
  - **Open designer**: opens the [Element Designer](Element-Designer);
  - **Find references**: runs **Find References** ([Find All References](Find-All-References));
  - **Browse data**: tables only, opens the table data ([Browse Table Data](Browse-Table-Data));
  - **Analyze performance**: classes, tables and forms ([Analyze Performance](Analyze-Performance)).

### Methods

Hovering a method in `CustGroup::find(`, `this.validateWrite(`, `super.run(` or `salesTable.type(` shows the
declaring element and the signature:

```
CustGroup.find · method of Table CustGroup
public static CustGroup find(CustGroupId _custGroupId, boolean _forupdate = false)
```

When the method is inherited, the element shown is the base class that declares it. Fields, enum values and kernel
methods have no signature line in code; the hover then names the member and its element only.

### Label references

Hovering `@SYS7149` or `@ContosoLabels:OrderStatus` inside code shows the label text, for example
"**@GLS390**: Marking this field may cause inconsistency in calculation of Brazilian taxes."

The label literal is also a link: VS Code adds "Open label @X (ctrl + click)", which opens the
[Label Editor](Label-Editor) at that label.

### EDTs and enums

Hovering an EDT adds one line with what is set among its type, the EDT it extends, its string size, its enum type and
its reference table (for example `type ... · extends ... · size ...`), and the EDT's label. Hovering an enum lists its
values (`20` at most, then `…`) and its label.

### C# names

In X++ code, hovering a .NET type or member of the C# projects of your solution shows its C# declaration. See
[Solution View and C# References](Solution-View-and-CSharp-References).

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.codeIntelligence.hover` | `true` | The label text, EDT and enum details. The element and method hover and the label link are always on |

## How it works

Two hover providers are registered for X++ documents; VS Code shows their results together.

1. **Navigation hover** in [src/navigation.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/navigation.ts):
   resolves the name the same way as [Go to Definition](Go-to-Definition). For an element it calls the bridge action
   `find_object` (exact match) for the model and label, and builds the links as trusted command links (only the four
   commands above are allowed). For a method it finds the signature line in the owner's code view, following
   `extends` up to six base classes. Names that are not X++ go to the C# hover.
2. **Detail hover** in [src/codeIntel/providers.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/codeIntel/providers.ts):
   - a label reference (`@File:Id` or `@ABC123`) is read with the bridge action `read_label` (label file ID and label
     ID) and its text shown;
   - an EDT or enum is read with `read_object`; the EDT properties `EdtType`, `Extends`, `StringSize`, `EnumType`,
     `ReferenceTable` and `Label`, or the enum values and `Label`, are shown.
3. The `Ctrl+click` link on label literals comes from the document link provider in
   [src/codeLinks.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/codeLinks.ts).

## Limitations

- Name resolution is textual (see [Go to Definition](Go-to-Definition)): no hover for members of chained calls or of
  `var` variables.
- Element labels that are label references (`@SYS...`) are not resolved in the element hover.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No label text over `"@..."` | `xpp.codeIntelligence.hover` is off, or the label doesn't exist | Turn the setting on; check the label ID |
| No EDT or enum line | `xpp.codeIntelligence.hover` is off | Turn it on |
| No hover over a variable's method | The declared type was not found | Hover the type name, or declare the variable with its type |
| The links in the hover do nothing | The command failed; see the error message | Use **Show Log** in the error message |

## Related

- [Go to Definition](Go-to-Definition), [Completion and Signature Help](Completion-and-Signature-Help)
- [Label Editor](Label-Editor), [Label Tools](Label-Tools)
- [Find All References](Find-All-References), [Browse Table Data](Browse-Table-Data), [Analyze Performance](Analyze-Performance)
- [Code Intelligence Settings](Code-Intelligence-Settings)
