# Call and Type Hierarchy

The **call hierarchy** shows who calls a method (incoming calls) and what a method calls (outgoing calls), as a tree
you can expand level by level. The **type hierarchy** shows the base classes and the subclasses of a class. Both read
the cross-reference database, so they cover all models, not just the files you have open. Visual Studio offers Find
References and the class hierarchy in Application Explorer; F&O Studio puts both into VS Code's hierarchy views.

![Incoming calls of CustGroup.find](images/call-hierarchy.png)

## When to use it

- Trace how a method is reached: from `CustGroup::find` up through its callers to a form or a batch job.
- See what a method depends on before you wrap or replace it.
- See every subclass of `SalesFormLetter` and pick the one that handles invoices.
- Walk up from a class to its base classes.

## Before you start

- The cross-reference database, with your own code built with cross references (`xpp.build.crossReference`, on by
  default). See [Find All References](Find-All-References).
- `xpp.codeIntelligence.navigation` on (the default).
- The code in a [code view](XPP-Code-View).

## How to use it

### Call hierarchy

1. Put the cursor on a method: on its name in the signature, on a call such as `CustGroup::find(`, or anywhere inside
   the method's body.
2. Right-click and choose **Show Call Hierarchy** (or run it from the command palette).
3. The Call Hierarchy view opens on **incoming calls**: each caller method, grouped by method, with its element in the
   description. Expand a caller to see its callers.
4. Use the button in the view title to switch to **outgoing calls**: the methods this method calls. Expand them to go
   deeper.
5. Click an entry to open the code view at the call. With several calls in the same method, each call site is
   listed.

Callers and callees without code (for example kernel methods) are left out. Each level shows up to 200 calls;
outgoing calls are grouped by target, up to 100 targets.

Use **Peek Call Hierarchy** to see the same tree in a peek window.

### Type hierarchy

1. Put the cursor on a class name (in code or on the class declaration line), or anywhere in a class's code view.
2. Right-click and choose **Show Type Hierarchy**.
3. The Type Hierarchy view shows the class. Switch between **supertypes** (the base class, then its base class...)
   and **subtypes** (classes that extend it, then theirs).
4. Click an entry to open its code view.

![Subtypes of SalesFormLetter](images/type-hierarchy.png)

Only classes have a type hierarchy. For tables, and for a diagram of a class hierarchy you can export, use **View
Hierarchy** ([Hierarchy and Reference Diagrams](Hierarchy-and-Reference-Diagrams)).

### Related views

- The code lens counts ([Code Lens](Code-Lens)) show how many callers a method has.
- [Find All References](Find-All-References) lists every kind of reference, not only calls.
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command) lists overrides and Chain of Command
  wrappers, which the call hierarchy doesn't show.

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.codeIntelligence.navigation` | `true` | Call hierarchy, type hierarchy and Go to Implementations |
| `xpp.build.crossReference` | `true` | Keep your code's calls in the cross-reference database when you build |

## How it works

The providers are in [src/codeIntel/providers.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/codeIntel/providers.ts);
they ask the code intelligence server process (`xpp/lang`).

**Call hierarchy**

1. `prepareCallHierarchy` resolves the method at the cursor ([Go to Definition](Go-to-Definition) rules) or takes
   the method that encloses the cursor.
2. Incoming and outgoing calls send `calls` with `direction: in` or `out`. `Calls` in
   [server/Ported/Tools/CodeIntel.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/CodeIntel.cs)
   runs one SQL query on the cross-reference tables `Names` and `References` for the method's path (for example
   `/Tables/CustGroup/Methods/find`), with reference kinds `MethodCall`, `TestCall` and `TestHelperCall`.
3. Each call has the source or target path and the compiler line; `compilerLineToDocumentLine` in
   [src/xppSource.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/xppSource.ts) maps it to the code view
   line.

**Type hierarchy**

1. `prepareTypeHierarchy` takes the class at the cursor, or the class of the code view.
2. Supertypes come from the `extends` clause in the class's code view.
3. Subtypes send `subtypes`; the server returns the classes with a `ClassExtended` reference to the class (up to 500).

## Limitations

- Calls are as of the last build with cross references.
- Event handlers and delegate subscribers are not called by the code they handle, and dynamic calls (`DictClass`,
  `callStatic`) are not recorded, so they are not edges in the call tree; see
  [Implementations and Chain of Command](Implementations-and-Chain-of-Command).
- Up to 200 calls per level (100 call targets for outgoing calls).
- The type hierarchy covers classes only; interfaces they implement are not shown.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No incoming calls for your new method | Not built with cross references yet | Build the project |
| Show Call Hierarchy does nothing | The cursor is not in or on a method, or `navigation` is off | Put the cursor on a method name; turn the setting on |
| Show Type Hierarchy does nothing on a table | Only classes are supported | Use **View Hierarchy** |
| The hierarchy is always empty | The cross-reference database is not usable (the server returns no calls) | Check it with **Find References**; see [Find All References](Find-All-References) troubleshooting |

## Related

- [Find All References](Find-All-References), [Code Lens](Code-Lens)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Hierarchy and Reference Diagrams](Hierarchy-and-Reference-Diagrams)
- [Code Intelligence Settings](Code-Intelligence-Settings)
