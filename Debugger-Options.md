# Debugger Options

The X++ debugger works without any configuration: **F&O Studio: Launch Debugger** builds the attach configuration
for you. When you need something different (another process, more modules, quieter output), add an `xpp`
configuration to `.vscode/launch.json`. This page lists every option, its default on a unified developer environment
(UDE) and on cloud-hosted or VHD environments, and the one setting that affects the debugger proxy.

## When to use it

- Debug the batch service on a cloud-hosted or VHD environment (`processName`).
- Step into standard code beyond the element you set a breakpoint in (`additionalModules`).
- Stop the Debug Console from printing every exception (`logging`).
- Use a debugger proxy from another folder (`xpp.debuggerProxyPath`).

## Before you start

- A workspace folder (the configuration goes into its `.vscode/launch.json`).
- Read [Debugger](Debugger) first.

## How to use it

### Create the configuration

1. Open the **Run and Debug** view.
2. Choose **create a launch.json file** and pick **X++ (Dynamics 365 unified developer environment)**. VS Code writes
   the initial configuration:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "xpp",
      "request": "attach",
      "name": "Attach to Dynamics 365 (unified developer environment)"
    }
  ]
}
```

3. In an existing `launch.json`, choose **Add Configuration…** and pick the snippet **X++: Attach to Dynamics 365**.
4. Add options from the table below. VS Code offers them with completion and descriptions.
5. Start it from the Run and Debug view (select the configuration, press F5).

**F&O Studio: Launch Debugger** always uses the default configuration, not your `launch.json`. Start from the Run and
Debug view to use your options.

A fuller example:

```json
{
  "type": "xpp",
  "request": "attach",
  "name": "Attach to Dynamics 365",
  "justMyCode": true,
  "additionalModules": ["Dynamics.AX.ApplicationSuite.Forms.*.netmodule"],
  "logging": { "exceptions": false }
}
```

## Options

| Option | Type | UDE default | Cloud-hosted / VHD default | Effect |
| --- | --- | --- | --- | --- |
| `processName` | string | `AXHost.exe` | the runtime host type's AOS process | Process to attach to |
| `justMyCode` | boolean | on (debugger default) | off when a standard element has a breakpoint, else on | Step only through code with symbols loaded |
| `additionalModules` | string array | `[]` | `[]` | More modules whose symbols load, wildcards allowed |
| `symbolOptions` | object | F&O Studio's module filter | not used | Replaces the symbol options entirely |
| `logging` | object | debugger default | `{ "exceptions": false }` | vsdbg logging: `exceptions`, `moduleLoad` |
| `sourceFileMap` | object | F&O Studio's mappings | F&O Studio's mappings | Extra source path mappings, merged over F&O Studio's |

### processName

- **UDE:** the process in the environment that the debugger attaches to. Leave it at `AXHost.exe`, the process that
  runs the AOS in a UDE.
- **Cloud-hosted and VHD:** without it, F&O Studio attaches to the AOS of the runtime host type set in Visual Studio's
  Dynamics 365 options (the IIS application pool workers, `w3wp.exe`, or `iisexpress.exe`). Any other name attaches to
  processes with that image name, for example `"processName": "Batch.exe"` for the batch service. `AXHost.exe` is
  ignored there. See [Debugging on Cloud-Hosted](Debugging-on-Cloud-Hosted).

### justMyCode

With Just My Code on, the debugger steps only through code whose symbols are loaded and stops only on exceptions in
that code. **Keep it on, on a UDE.** Turning it off makes every exception the environment throws go through the
debugger, and X++ throws many; the environment can stop responding for every user while you are attached. Visual
Studio keeps it on too.

On cloud-hosted and VHD environments, F&O Studio turns it off by default only when you have a breakpoint in standard
code, and on otherwise. Set it explicitly to override. See [Debugging Standard Code](Debugging-Standard-Code).

### additionalModules

F&O Studio loads the symbols of only these modules (module filter `loadOnlyIncluded`):

- your packages' modules: `Dynamics.AX.<package>.*.netmodule` and `Dynamics.AX.<package>.*.dll` for the package of
  each custom model;
- the C# assemblies in your packages' `bin` folders that have a PDB ([Debugging C# Code](Debugging-CSharp-Code));
- for each standard element with a breakpoint, the one module that holds it, for example
  `Dynamics.AX.ApplicationSuite.Forms.16.netmodule`.

`additionalModules` adds names to that list. Wildcards are allowed, for example
`"Dynamics.AX.ApplicationSuite.Forms.*.netmodule"`. Empty entries are ignored. Each extra module makes loading slower,
and a broad wildcard over a standard package can make the environment slow to respond while symbols load. Prefer a
breakpoint in the element you need (its module is picked automatically) over a wildcard.

### symbolOptions

The debugger's own `symbolOptions` object (for example `moduleFilter`). On a UDE, when you set it, it **replaces**
F&O Studio's symbol options completely: your packages, referenced assemblies and standard modules are then loaded only
if your object says so. Use `additionalModules` to add modules instead. On cloud-hosted and VHD environments this option
is not used; F&O Studio always builds the symbol options there.

### logging

The debugger's logging options. `{ "exceptions": false }` stops printing each exception in the Debug Console;
`moduleLoad` controls the module load messages. On cloud-hosted and VHD environments F&O Studio sets
`{ "exceptions": false }` unless you give your own.

### sourceFileMap

Extra mappings from a path recorded in the symbols to a folder on this machine. F&O Studio already maps the compiler's
source roots to its debug source folder (`%TEMP%\XppDebugSource`; see
[Breakpoints and Source Mapping](Breakpoints-and-Source-Mapping)); your entries are added and win on the same key. Use it,
for example, when a C# assembly was built in another folder:

```json
"sourceFileMap": { "C:\\agent\\_work\\1\\s\\": "${workspaceFolder}\\" }
```

### Attributes F&O Studio fills in

On a UDE, F&O Studio also sets `console: "internalConsole"` and `requireExactSource: false`. On cloud-hosted and VHD
environments it sets `requireExactSource: false`, the process ID, and the symbol search paths. You do not need to add
these.

## Settings

| Setting | Default | Effect |
| --- | --- | --- |
| `xpp.debuggerProxyPath` | empty | Path to `Microsoft.Dynamics.AX.DebuggerProxy.exe` (UDE). Empty: the FinOps tools installed by **F&O Studio: Connect to Environment…**, in `%LOCALAPPDATA%\Microsoft\Dynamics365\<version>\FinOpsTools\DebuggerProxy`. Machine scope: only your user settings can set it, not a workspace, because F&O Studio runs that file |
| `xpp.build.restartLocalAos` | `true` | Cloud-hosted and VHD: restart the running AOS hosts after a successful build so they load it; the debugger detaches first |

## How it works

The options are declared in the `debuggers` contribution of
[package.json](https://github.com/nazmolla/xpp-vscode/blob/main/package.json) (debug type `xpp`, request `attach`) and
applied in `resolveDebugConfiguration` and `attachLocal` in
[src/debug.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/debug.ts).

- **UDE:** your configuration is passed on to the debugger with F&O Studio's values filled in where you gave none:
  `processName`, `console`, `requireExactSource`, `sourceFileMap` (merged) and `symbolOptions` (yours or F&O Studio's).
  `justMyCode` is only sent when you set it. The proxy path is resolved from `xpp.debuggerProxyPath`, else from the
  FinOps tools folder of the environment's application version, else of the active configuration's version.
- **Cloud-hosted and VHD:** F&O Studio builds a new `clr` configuration per AOS process and takes `processName`,
  `justMyCode`, `logging`, `sourceFileMap` and `additionalModules` from yours.

## Limitations

- **Launch Debugger** ignores `launch.json`; start from Run and Debug to use your options.
- There is no `launch` request; the debugger only attaches.
- `symbolOptions` has no effect on cloud-hosted and VHD environments.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| The environment stops responding while attached | `justMyCode: false`, or a wide `additionalModules` wildcard | Remove them and disconnect |
| Your packages' breakpoints stay hollow after adding `symbolOptions` | Your `symbolOptions` replaced F&O Studio's module filter | Remove `symbolOptions` and use `additionalModules` |
| "Microsoft.Dynamics.AX.DebuggerProxy.exe was not found. …" | Wrong or empty proxy path and no FinOps tools for this version | Run **F&O Studio: Connect to Environment…** or fix `xpp.debuggerProxyPath` |
| `processName` ignored on a VHD | It is `AXHost.exe` | Leave it out, or name the process you want (e.g. `Batch.exe`) |

## Related

- [Debugger](Debugger)
- [Debugging Standard Code](Debugging-Standard-Code)
- [Debugging C# Code](Debugging-CSharp-Code)
- [Debugging on Cloud-Hosted](Debugging-on-Cloud-Hosted)
- [Breakpoints and Source Mapping](Breakpoints-and-Source-Mapping)
- [Settings Reference](Settings-Reference)
