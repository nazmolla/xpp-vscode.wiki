# Breakpoints and Source Mapping

You set X++ breakpoints in the element's code view, the same view you edit in. The debugger, however, binds
breakpoints to the source documents recorded in the compiled symbols (PDBs), and those documents are numbered the way
the X++ compiler sees the element, not the way the code view shows it. F&O Studio bridges the two: it writes a
*debug source* file per element, copies each code view breakpoint to the matching line of that file, sends it to the
debugger under the document name the symbols use, and shows every stop back in the code view. Visual Studio does the
same internally with its `xppSource:` protocol.

## When to use it

Read this page when a breakpoint does not bind, stops on an unexpected line, or when you want to understand what the
files in `%TEMP%\XppDebugSource` are.

## Before you start

- A debug session as described on [Debugger](Debugger).
- The element's code view: click a class in the [Application Explorer](Application-Explorer), or use **View Code** on a
  table, form, view, query, map or data entity. See [X++ Code View](XPP-Code-View).

## How to use it

1. Open the element's code view and set a breakpoint: click in the gutter or press F9 on the line.
2. Optional: right-click the breakpoint to add a condition, a hit count or a log message (logpoint). They are copied
   with the breakpoint.
3. Start the debugger (**F&O Studio: Launch Debugger**) or, if it is running, keep going: breakpoints you add, change,
   disable or remove during the session are copied right away.
4. Hover the breakpoint to see its state:

| Breakpoint | Meaning |
| --- | --- |
| Solid red dot | Bound: the debugger will stop here |
| Hollow, "Waiting for the symbols to load." | Copied, but the module holding the element has no symbols loaded yet. Run the code once (open the form) |
| Hollow, "This element was not prepared for debugging when the session started; restart the debugger." | The breakpoint is in a standard element that had no breakpoint when the session started. Restart the debugger |
| Hollow, another message | The debugger's own reason (for example no code on that line) |

5. When the debugger stops, VS Code shows the line in the element's code view, the same document you set the
   breakpoint in (for example `PurchTable.xpp`), not the debug source copy.

The **X++** output channel logs each change of a copy's state, for example
`Breakpoint axclass_contosoorderservice.xpp:57: bound` (the line of the debug source).

### Element types that can be debugged

Debug sources are written for these element types, the ones the compiler emits as their own source file in the
symbols:

| Element type | Debug source text |
| --- | --- |
| Class (`AxClass`) | Complete source as the compiler builds it |
| Form (`AxForm`) | Complete source: form methods, then data source classes and control classes |
| Query (`AxQuery`) | Complete source |
| Data entity (`AxDataEntityView`) | Complete source |
| Table (`AxTable`), view (`AxView`), map (`AxMap`) | Declaration and methods in the compiler's layout |

## Options and settings

| Where | Key | Effect |
| --- | --- | --- |
| `launch.json` | `sourceFileMap` | Extra path mappings, added to F&O Studio's (yours win on the same key) |

There is no setting to change the debug source folder.

## How it works

The code is in [src/debug.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/debug.ts).

### Three views of the same element

| View | Where | Used for |
| --- | --- | --- |
| Code view | `xpp:` document in the editor | Editing and setting breakpoints |
| Debug source | `%TEMP%\XppDebugSource\<model folder>\<axtype>_<name>.xpp` (lower case) | The text whose line numbers the symbols record |
| Document in the symbols | `xppSource://Source/<model folder>\<AxType>_<Name>.xpp` | What the debugger binds breakpoints to |

The *model folder* is the folder name the symbols record: for your model, its folder under the custom metadata folder;
for Microsoft's elements, the model's folder in PackagesLocalDirectory (for example `Foundation` for Application
Suite elements). Example: the `PurchTable` form's document is `xppSource://Source/Foundation\AxForm_PurchTable.xpp` and
its debug source is `%TEMP%\XppDebugSource\foundation\axform_purchtable.xpp`.

### Writing debug sources (complete_source)

When a session starts, F&O Studio writes a debug source for every element of the types above in **every custom model**
on the machine, and for each standard element that has a breakpoint ([Debugging Standard Code](Debugging-Standard-Code)).
The text comes from the metadata server's bridge action `complete_source`, which calls the metadata API's
`GetCompleteSource()` for classes, forms, queries and data entities. That is what the compiler parses: for a form it
includes the data source and control classes, which the code view does not show, and methods are separated by a blank
line. The PDB line numbers refer to this text, so breakpoints land on the right line. For other types (tables, views,
maps) the text is built from the element's declaration and methods in the compiler's layout (`compilerView` in
[src/xppSource.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/xppSource.ts)).

The server side is `CompleteSourceJson` in
[MetaModelBridge.ElementDump.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.ElementDump.cs).

### Copying breakpoints

For each breakpoint in a code view, F&O Studio:

1. Finds the element's model folder (from the element's model, or from the standard element's package).
2. Finds the line of the debug source that holds the same code: the same non-blank text (whitespace normalised) at the
   same occurrence. The code view adds blank lines and its own layout around the same method bodies, so text matching
   is more reliable than arithmetic. If the text is not found, it falls back to converting the code view line to the
   compiler's line numbering (`documentLineToCompilerLine`).
3. Adds a breakpoint at that line of the debug source with the same enabled state, condition, hit condition and log
   message. If a copy with different settings exists, it is replaced. Disabling the code view breakpoint disables the
   copy, so it does not stop.
4. Removes copies whose code view breakpoint moved or was removed. F&O Studio remembers which debug source
   breakpoints are copies (in the workspace state); breakpoints you set on a debug source file yourself are left alone.

Copy passes run one after another, so a change made during a pass is handled by the next one.

```text
code view (xpp:)                 debug source (%TEMP%\XppDebugSource)        symbols
ContosoOrderService.xpp:42  -->  contosoextensions\axclass_contosoorderservice.xpp:57  -->  xppSource://Source/<folder>\AxClass_ContosoOrderService.xpp:57
        ^                                                                               |
        +-------------------- stack frame shown at line 42 of the code view <----------+
```

### Sending breakpoints to the debugger

The code view is not a document the debugger knows, so F&O Studio answers `setBreakpoints` for the code view itself:
each code view breakpoint gets the state of its copy (bound or not, and the message). When the debugger later reports
that a copy became bound, the code view breakpoint is updated too.

The copies on debug source files go to the debugger. On a UDE the adapter replaces the debug source path with the
symbols' document name (`xppSource://Source/...`) in `setBreakpoints`, `breakpointLocations` and `source` requests;
a local path mapped with `sourceFileMap` does not bind to those documents. The debugger answers with the document name
either as is or under its local cache (`...\VSDbg\xppSource:\Source\<folder>\<AxType>_<Name>.xpp`); both are mapped back
to the debug source file.

On cloud-hosted and VHD environments the `clr` debugger gets a `sourceFileMap` that maps `xppSource:\\Source\` to the
debug source folder instead.

On both, the source root that compiled packages can record (`e:\source\`) also maps to the debug source folder.

### Showing stops in the code view

When the debugger returns a stack trace, each frame in a debug source file is moved to the same line of the element's
code view. F&O Studio maps every line of the debug source to the code view line with the same text, in order. Lines
the code view does not show (for example a form's data source and control methods) keep pointing at the debug source
file, so VS Code opens that file instead. Debug source files are the compiler's view, not code to edit; F&O Studio does
not check them.

## Limitations

- Debug sources are written when the session starts. Changing code during a session does not update them; build,
  deploy (on a UDE) and restart the debugger.
- A breakpoint on a line that has no code in the compiler's view (a blank line, a comment) does not bind.
- When the same line text appears in a method the code view does not show (forms), the occurrence count can differ;
  the fallback numbering is used when the text is not found.
- Writing debug sources for every element of every custom model takes longer for large models.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Breakpoint hollow, "Waiting for the symbols to load." | The module that holds the element has not loaded yet, or its symbols are not included | Run the code once; for standard code see [Debugging Standard Code](Debugging-Standard-Code); check `additionalModules` |
| "This element was not prepared for debugging when the session started; restart the debugger." | Breakpoint added during the session in a standard element | Restart the debugger |
| Breakpoint binds but stops one method off or never | The environment runs a different build than the code you see | Build and deploy, then restart the debugger |
| VS Code opens `axform_<name>.xpp` instead of the code view | The stop is in code the code view does not show (data source or control method) | Expected; step on in that file |
| A breakpoint appears in `%TEMP%\XppDebugSource` you did not set | It is the copy of a code view breakpoint | Leave it; it is removed with the code view breakpoint |

## Related

- [Debugger](Debugger)
- [Debugging Standard Code](Debugging-Standard-Code)
- [Debugging on Cloud-Hosted](Debugging-on-Cloud-Hosted)
- [Debugger Options](Debugger-Options)
- [X++ Code View](XPP-Code-View)
- [Compiler Diagnostics](Compiler-Diagnostics)
