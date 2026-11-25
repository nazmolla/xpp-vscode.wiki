# Completion and Signature Help

Completion suggests what you can type next in X++ code: the methods and fields of a type after `.` or `::`, enum
values, label references inside strings, and keywords. Signature help shows the parameters of the method you are
calling and highlights the one you are typing. This is the counterpart of IntelliSense in Visual Studio's X++ editor.
F&O Studio reads the members from the metadata, so methods that Chain of Command classes add to a type are listed
too.

![Completion after CustGroup:: lists the static methods of the table](images/completion.png)

## When to use it

- Find a static method such as `CustGroup::find` or `SalesTable::exist` without opening the table.
- See the fields and methods of a record variable after `custTable.`.
- Pick an enum value after `SalesStatus::`.
- Find a label of your model while writing `info("@...")`.
- Check the parameter order of a call while you type it.

## Before you start

- An active D365FO configuration; members are read from the metadata of all models.
- For methods added by Chain of Command classes: the extension index (see
  [Implementations and Chain of Command](Implementations-and-Chain-of-Command)).
- `xpp.codeIntelligence.completion` must be on (the default). It switches completion and signature help together.

## How to use it

### Members after `.` and `::`

Completion opens on its own when you type `.`, `::` or `@`, or when you press `Ctrl+Space`.

| You type | You get |
|---|---|
| `CustGroup::` | Static methods of `CustGroup` and its base types |
| `SalesStatus::` | The values of the enum, including values added by enum extensions |
| `custGroup.` (a variable) | Instance methods and fields of the variable's declared type |
| `this.` or `element.` | Instance members of the current element, including its private members |
| `super.` | Instance members of the base class |
| `Namespace.Type::` or `Namespace.` | .NET types and members from the C# projects of your solution |

Each entry shows:

- the name, with `()` for methods;
- on the right, the type that declares it, with "(extension)" when a Chain of Command class adds it;
- in the details, the full signature (methods) or the field type.

Private members are hidden unless you are inside the element that declares them. Members are listed from the type
itself and its base types: classes through `extends`, tables and views through their `Extends` property. Tables also
list the fields of their table extensions and the system fields and methods every table has (`RecId`, `DataAreaId`,
`insert`, `update`, `validateWrite`, `initValue` and so on).

When you accept a method, F&O Studio inserts `name()` with the cursor between the parentheses and opens signature help.

The type of a variable comes from the nearest declaration above the cursor (`CustGroup custGroup;` or a parameter
`CustGroup _custGroup`), else from a field of the class. A plain name before `::` or `.` that is not a variable is
taken as a type name.

### Label references in strings

1. Inside a string, type `"@`.
2. Keep typing part of a label ID or of its text, for example `"@Contoso` or `"@order status`.
3. The list shows up to 100 matches as `@File:Id` with the label text. The label comment, if any, shows in the details.
4. Accept one; the reference replaces what you typed after the quote.

Only label files of your own models are searched, in `en-US`. For standard labels use **Find Labels…**
([Label Tools](Label-Tools)).

### Keywords

Anywhere else, typing a word offers the X++ keywords (`select`, `firstonly`, `forupdate`, `ttsbegin`,
`changecompany`, `crosscompany`, `validtimestate` and others) together with the [Snippets](Snippets).

### Signature help

1. Type the name of a method and `(`, or a `,` inside a call.
2. A popup shows the method's signature with the current parameter in bold.
3. As you type commas, the bold parameter moves. Nested parentheses and brackets and commas inside strings are
   skipped.

Signature help works on calls F&O Studio can resolve: `Type::method(`, `this.method(`, `super.method(`,
`variable.method(`, unqualified calls of methods of the current element or its base classes, and global functions of
class `Global`. It looks back up to 10 lines for the open parenthesis, so it also works when a call spans several
lines. The signature comes from the member list (methods on several lines, kernel methods and Chain of Command
methods included), else from the method's signature line in code.

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.codeIntelligence.completion` | `true` | Completion after `.` and `::`, label references in strings, keywords, and signature help |

## How it works

1. `completion` in [src/codeIntel/providers.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/codeIntel/providers.ts)
   looks at the text before the cursor:
   - `"@...` inside a string: sends `labels` to the code intelligence server;
   - a dotted qualifier (`A.B::` or `A.B.`): asks the C# index (`clrNavigation.ts`);
   - `qualifier.` or `qualifier::`: finds the owner type (current element, base class, declared type or type name)
     and sends `members`;
   - otherwise: the keyword list.
2. `Members` in [server/Ported/Tools/CodeIntel.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/CodeIntel.cs)
   calls the bridge action `type_members`, which reads the type through the metadata provider and walks up to 12 base
   types, collecting methods (signature, static, access, doc), fields and enum values
   ([MetaModelBridge.Members.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.Members.cs)).
   Then it adds the non-private methods of every Chain of Command class of each type in the chain, from the extension
   index, marked as extension members.
3. Member lists are cached for 60 seconds, both in the server and in the extension. Saving an X++ document clears the
   extension's cache.
4. `Labels` reads the `*.en-US.label.txt` files of your custom packages, cached by file time, and matches the search
   text against the reference and the label text.
5. `signatureHelp` finds the open `(` of the call, resolves the name before it with the same logic as
   [Go to Definition](Go-to-Definition), and splits the signature's parameters on top-level commas.

## Limitations

- Type inference is textual: chained calls (`CustTable::find(x).`), method return values and `var` variables don't
  give a type, so you get no member list there.
- Label completion covers only your models' labels and only `en-US`.
- Signature help shows one signature (X++ has no overloads) and only for calls it can resolve.
- Members are read once a minute at most; a method you just added to another element appears after you save it.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No list after `variable.` | The variable's declaration was not found above the cursor, or its type is `var` | Declare the variable with its type |
| Chain of Command methods are missing | The extension index is not ready | Wait for `ready` on the Code Intelligence node in the Dynamics 365 view |
| `"@` offers no labels | No label file in your models has a matching label, or the files are not `en-US` | Create the label ([Label Editor](Label-Editor)) or use **Find Labels…** |
| Nothing at all | `xpp.codeIntelligence.completion` is off | Turn it on in **Configure Code Intelligence…** |

## Related

- [Hover](Hover), [Go to Definition](Go-to-Definition), [Snippets](Snippets)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Label Editor](Label-Editor), [Label Tools](Label-Tools)
- [Code Intelligence Settings](Code-Intelligence-Settings), [Solution View and C# References](Solution-View-and-CSharp-References)
