# Debugging Standard Code

You can stop in Microsoft's own X++ code, for example the `init` method of the `PurchTable` form or
`SalesFormLetter.run`, on a unified developer environment and on cloud-hosted or VHD environments. Set the breakpoint
in the standard element's code view and start the debugger; F&O Studio loads the symbols of only the module that holds
that element, the way Visual Studio does, so the environment keeps responding. This is how you learn what standard
code does before you extend it with Chain of Command or an event handler.

## When to use it

- You want to see which branch standard code takes with your data (for example why `PurchTable` initialises a field).
- You are choosing where to hook in: which method runs, in which order, with which values.
- You want to confirm that your Chain of Command wrapper runs around the standard method (set breakpoints in both).

## Before you start

- Everything on [Debugger](Debugger): a selected environment, and on a UDE the FinOps tools from
  **F&O Studio: Connect to Environment…**.
- The standard element's package must be on this machine with its symbols (the `.pdb` files in
  `PackagesLocalDirectory\<package>\bin`). Connect to Environment downloads them for a UDE; cloud-hosted and VHD
  environments have them.
- **Run the code once before you start the debugger** (open the form, run the process). The module that holds the
  element is then already loaded in the server, and the breakpoint binds right away.

## How to use it

1. Open the standard element's code view. For example, find `PurchTable` with **Open Element** ([Open Element](Open-Element))
   and choose **View Code** on the form, or click `SalesFormLetter` in the [Application Explorer](Application-Explorer).
2. Set a breakpoint on a line inside the method you want (click in the gutter or press F9).
3. Start the debugger: **F&O Studio: Launch Debugger**. The **X++** output lists the standard elements prepared for
   this session, for example:

```text
Debugging standard code too: PurchTable (Dynamics.AX.ApplicationSuite.Forms.16, xppSource://Source/Foundation\AxForm_PurchTable.xpp).
```

   The module name in the parentheses is the one whose symbols load. When F&O Studio cannot find the module, the line
   says `all of <package>` instead and the symbols of all the package's modules load (slower).
4. Do what runs the code in the browser. The debugger stops in the code view of the standard element; step, inspect
   variables and continue.
5. Continue or disconnect promptly. While stopped, the environment's server is paused for every user.

### Adding breakpoints during a session

Breakpoints in your own models can be added at any time. A breakpoint in a **standard element that had no breakpoint
when the session started** cannot bind: its module was not included. It shows "This element was not prepared for
debugging when the session started; restart the debugger." Disconnect and start the debugger again. More breakpoints
in an element that was already prepared bind normally.

### Which element types

Breakpoints in standard classes, tables, forms, views, data entities, queries and maps are supported, the element types
the compiler emits as their own source file. See [Breakpoints and Source Mapping](Breakpoints-and-Source-Mapping).

## Options and settings

| `launch.json` option | Effect on standard code |
| --- | --- |
| `additionalModules` | More modules to load symbols for, with wildcards, for example `"Dynamics.AX.ApplicationSuite.Forms.*.netmodule"`. Use it to step into other standard code that is not in the prepared module. Each extra module makes loading slower |
| `justMyCode` | Leave it at the default. See below |
| `symbolOptions` | UDE only: replaces F&O Studio's module filter entirely, including the standard modules it picks |

Details: [Debugger Options](Debugger-Options).

## How it works

The code is in [src/debug.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/debug.ts)
(`standardBreakpointElements`, `moduleOfElement`, `includedModules`).

### Finding the standard elements

When the session starts, F&O Studio looks at every breakpoint in a code view. For each element of a debuggable type it
asks the metadata server for the element's model (`read_object`). If that model is not one of your custom models, the
element is standard: F&O Studio records its package, the model's folder name (for example `Foundation` for Application
Suite) and looks for the module that holds it.

### One module, not the whole package

A standard package is compiled into hundreds of modules (`.netmodule` files with their `.pdb`). Loading the symbols of
all of them takes minutes, and on a UDE, loading them while attached made the environment stop responding. F&O Studio
reads the PDBs in `<PackagesLocalDirectory>\<package>\bin` and finds the one whose document list contains
`<model folder>\<AxType>_<Name>.xpp`, for example `Foundation\AxForm_PurchTable.xpp`. That PDB's module (for example
`Dynamics.AX.ApplicationSuite.Forms.16`) is the only standard module added to the debugger's module filter, as
`<module>.netmodule`. The exact document name, with its case as written in the PDB, becomes the name F&O Studio sends
breakpoints to. The result is cached for the rest of the VS Code session.

Never the package's main `Dynamics.AX.<package>.dll`: Visual Studio includes only the element's netmodule, and
including the main assembly was one of the causes of an unresponsive environment found in testing.

### Debug sources for standard elements

Only standard elements with a breakpoint get a debug source file (a standard package has tens of thousands of
elements). The file is written under the model folder the symbols record, for example
`%TEMP%\XppDebugSource\foundation\axform_purchtable.xpp`, with the text the compiler numbered (`complete_source`). See
[Breakpoints and Source Mapping](Breakpoints-and-Source-Mapping).

### Just My Code

Just My Code tells the debugger to step only through code that has symbols loaded and to stop only on exceptions in
that code.

- **UDE:** F&O Studio leaves Just My Code at the debugger's default, on, as Visual Studio's own launch file does. With
  it off, every exception `AXHost.exe` throws (X++ throws many) goes through the debugger and the environment hardly
  responds while attached. It also does not change symbols-on-demand or exception logging on a UDE. Only set
  `justMyCode` in `launch.json` if you know why.
- **Cloud-hosted and VHD:** unless you set `justMyCode`, F&O Studio turns Just My Code **off** when there is a
  standard-code breakpoint (and on otherwise), turns off exception logging (`logging.exceptions: false`), and lets the
  debugger load symbols on demand and from next to the modules. This configuration was verified on a VHD with a
breakpoint in `PurchTable.init`.

### Why the environment could hang, and what changed

An earlier version turned Just My Code off on a UDE, loaded symbols on demand, and included the package's main
assembly. Every hang happened when the element's module loaded while the debugger was attached. The current settings
match Visual Studio's (its `CloudRuntimeHostSupplier` and debugger symbol options) and were verified on a UDE: the
breakpoint in `PurchTable.init` bound at attach, stopped and stepped.

## Limitations

- A breakpoint added during a session in a standard element that was not prepared does not bind until you restart
  the debugger.
- Only the module that holds the element loads symbols. Stepping into other standard code (another class) shows no
  source unless you add its module with `additionalModules`.
- On a UDE, a module that loads *after* you attach was not retested with these settings. Run the code once before
  attaching, as advised.
- The module lookup reads PDB files from `PackagesLocalDirectory`; it needs the symbols that match the environment's
  version. If your local metadata is a different version from the environment, lines may not match
  ([Version Drift Guard](Version-Drift-Guard)).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| The X++ output says `all of <package>` for the element | No PDB in the package's `bin` names the element | Check that the package's symbols are present; loading will be slower |
| "This element was not prepared for debugging when the session started; restart the debugger." | The element got its first breakpoint during the session | Restart the debugger |
| Breakpoint hollow, "Waiting for the symbols to load." | The module has not loaded in the server yet | Run the code once (open the form), or restart the debugger after running it |
| The environment stops responding while attached | Just My Code turned off, or many modules added | Remove `justMyCode: false` and large `additionalModules` wildcards; disconnect |
| Stepping into another standard method shows no source | Its module is not loaded | Add it with `additionalModules`, or set a breakpoint in that element too and restart |

## Related

- [Debugger](Debugger)
- [Scenario: Debug Standard Code on UDE](Scenario-Debug-Standard-Code-on-UDE)
- [Breakpoints and Source Mapping](Breakpoints-and-Source-Mapping)
- [Debugger Options](Debugger-Options)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Create Code Extension](Create-Code-Extension)
