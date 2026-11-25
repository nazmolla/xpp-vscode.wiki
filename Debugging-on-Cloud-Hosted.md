# Debugging on Cloud-Hosted

On cloud-hosted and VHD (downloadable virtual machine) environments, the AOS runs on the same machine as VS Code. F&O
Studio debugs it the way Visual Studio's F5 does: it attaches to the AOS process of the runtime host type you chose in
Visual Studio's Dynamics 365 options (the AOS site's application pool in IIS, or IIS Express), with no process list to
pick from. It uses the C# extension's .NET debugger (`clr`), converts the compiler's PDBs so that debugger can read
them, and restarts the AOS after each build so it runs what you built. This is a *preview*.

## When to use it

- You develop on a cloud-hosted environment or a VHD and want to debug X++ without Visual Studio.
- You want to debug the batch service (`Batch.exe`) on such an environment.

For a unified developer environment (UDE), see [Debugger](Debugger); the start is the same, the mechanism differs.

## Before you start

- **The active configuration is a local environment** (cloud-hosted or VHD). F&O Studio uses the local
  PackagesLocalDirectory, AOS and AxDB; there is no connection step. See
  [Cloud-Hosted and VHD Environments](Cloud-Hosted-and-VHD-Environments).
- **The C# extension** (`ms-dotnettools.csharp`). F&O Studio uses its .NET debugger. When it is missing, F&O Studio
  offers to install it; when it is installed but disabled, F&O Studio says so and opens its page so you can enable it.
  The C# extension downloads its debugger on its first activation; F&O Studio waits for that download (a cancellable
  notification "Waiting for the C# extension to install its debugger…").
- **The AOS is running.** Open the web client once so IIS or IIS Express starts the AOS process.
- **Run VS Code as administrator** if restarting the AOS after a build fails with "access denied", as Visual Studio
  must be run on these environments.
- **Your code is built.** The build converts the PDBs and restarts the AOS ([Build Project and Model](Build-Project-and-Model)).

## How to use it

1. Build your project or model. On success, the **X++ Build** output shows the conversion and the restart, for example:

```text
Converted 3 PDB(s) to portable PDBs for debugging in VS Code.
Restarting the local AOS so it loads the new build:
  Recycling application pool AOSService (IIS site AOSService): done.
  Restarting the batch service (DynamicsAxBatch): done.
```

2. Set breakpoints in the code view of your elements or of standard elements.
3. Run **F&O Studio: Launch Debugger** (or press F5 in Run and Debug with an `xpp` configuration).
4. A notification **Preparing X++ debugging…** shows *converting symbols to portable PDBs*, then *writing debug sources*.
5. F&O Studio starts one debug session per AOS process, named for example
   `Attach to the local AOS (w3wp.exe 9172, IIS site AOSService, application pool AOSService)`. The Call Stack view
   shows each session.
6. Use the web client. The debugger stops in the code view; step, inspect and continue.
7. Press **Stop** or **Disconnect**: the debugger detaches and the AOS keeps running.

### Debugging the batch service

Add a configuration to `.vscode/launch.json` with `processName`:

```json
{
  "type": "xpp",
  "request": "attach",
  "name": "Attach to the batch service",
  "processName": "Batch.exe"
}
```

Any process name other than `AXHost.exe` attaches by name (`.exe` is added if you leave it out). `AXHost.exe` (the
default, meant for a UDE) is ignored here and the runtime host type decides.

### Which process

| Runtime host type (Visual Studio's Dynamics 365 options) | Process attached |
| --- | --- |
| `IIS` (default) | The `w3wp.exe` worker processes of the application pool of the AOS site (`AosWebsiteName`, `AOSService` by default), found with `appcmd` |
| `IISExpress` | The `iisexpress.exe` processes |
| `processName` set in `launch.json` | Processes with that image name |

Visual Studio attaches to every process of the host; the .NET debugger takes one process per session, so F&O Studio
starts one session per process.

## Options and settings

| Where | Key | Default | Effect |
| --- | --- | --- | --- |
| Setting | `xpp.build.restartLocalAos` | `true` | After a successful build, restart the AOS hosts that are running (IIS Express, the AOS application pool in IIS, the batch service). The debugger detaches first |
| `launch.json` | `processName` | | Attach to this process instead, e.g. `Batch.exe` |
| `launch.json` | `justMyCode` | on, or off when there is a standard-code breakpoint | See [Debugger Options](Debugger-Options) |
| `launch.json` | `logging` | `{ "exceptions": false }` | vsdbg logging |
| `launch.json` | `additionalModules` | `[]` | More modules whose symbols load |
| `launch.json` | `sourceFileMap` | | Extra source path mappings |

`symbolOptions` in `launch.json` is not used on the local AOS: F&O Studio always builds its own symbol options there
(use `additionalModules`).

## How it works

The code is `attachLocal` in [src/debug.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/debug.ts), the AOS
discovery in [core/src/environment/localAos.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/environment/localAos.ts)
and the PDB conversion in [src/portablePdb.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/portablePdb.ts).

### Finding the AOS

F&O Studio reads the same places the environment's own tools record:

1. Visual Studio's Dynamics 365 options: `Documents\Visual Studio Dynamics 365\DynamicsDevConfig.xml`, falling back to
   the machine default (`DefaultConfig` under `HKLM\SOFTWARE\Microsoft\Dynamics\AX\Development`). From there:
   `RuntimeHostType` (IIS by default), `AosWebsiteName` (`AOSService` by default) and `WebRoleDeploymentFolder`.
2. The AOS `web.config`: in the web role folder, or the one the batch service (`DynamicsAxBatch`) runs with.
3. PackagesLocalDirectory: `aos.packagedirectory` or `common.bindir` from the web.config, or the folder of
   `DefaultConfig`; the first one that contains `bin\xppc.exe`.

No drive is assumed, so PackagesLocalDirectory on `K:` or `C:` both work.

### Portable PDBs

The X++ compiler writes Windows PDBs; the C# extension's debugger reads only portable PDBs. Before attaching (and after
every successful build), F&O Studio converts every Windows PDB in your packages' `bin` folders that has a matching
`.netmodule` or `.dll`, in place, with Microsoft's Pdb2Pdb (shipped in the extension under `tools\pdb2pdb`), four at a
time. A PDB the AOS has open cannot be overwritten but can be renamed: it is moved aside to
`<package>\BuildLogs\ReplacedPdbs` and deleted on a later conversion. Microsoft's own packages already ship portable
PDBs. Visual Studio's debugger reads both formats, so it debugs the converted PDBs too.

### The attach configuration

For each process F&O Studio starts a `clr` attach session with:

- `processId` of the process;
- `justMyCode`: your value, else off when a standard element has a breakpoint and on otherwise;
- `logging`: your value, else `{ "exceptions": false }`;
- `requireExactSource: false`;
- `sourceFileMap`: `xppSource:\\Source\` and the compiler's source root (`e:\source\`) to the debug source folder
  `%TEMP%\XppDebugSource`, plus yours;
- `symbolOptions`: search paths = your packages' `bin` folders and the `bin` folders of standard packages with
  breakpoints; no Microsoft symbol server; module filter `loadOnlyIncluded` with your packages' modules, referenced C#
  assemblies, the module of each standard element with a breakpoint and your `additionalModules`; symbols next to
  modules and on demand.

The debug sources and breakpoint copies are the same as on a UDE
([Breakpoints and Source Mapping](Breakpoints-and-Source-Mapping)).

### Stop only detaches

Stopping an attach session sends `disconnect` with `terminateDebuggee: true`, and the .NET debugger would then end
`w3wp.exe` (or the batch service) for every user. F&O Studio's tracker on the `clr` sessions it started changes that to
`false`, so stopping always detaches.

### Restart after build

After a successful build (unless `xpp.build.restartLocalAos` is off) F&O Studio detaches the local debug sessions
first, then restarts the hosts that are running, as Visual Studio does:

| Host | Action |
| --- | --- |
| IIS Express | Stopped and started again with its own command line |
| IIS | The AOS site's application pool is recycled (`appcmd recycle apppool`) |
| Batch service `DynamicsAxBatch` | The process is ended and the service started again right away. Batch tasks that were running are cut off |

Hosts that are not running are left alone. The build output says how many sessions were detached; start debugging
again when the AOS is back.

## Limitations

- **Preview.** Verified on a VHD (10.0.46) on IIS and on IIS Express: build converts the PDBs and restarts the AOS,
  attach without a process list, breakpoints in your own and in standard code stop, step, continue, Infolog; stopping
  leaves the AOS running. **Cloud-hosted environments use the same code path but have not been tested.** The current
  way of restarting the batch service has not been run on a VHD yet.
- Deploy and Run Tests are UDE-only; on these environments the build itself updates the running AOS.
- The restart cuts off running batch tasks.
- One session per process: with several worker processes you see several sessions.
- When stopped, the AOS process is paused for every user of the environment.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| "The local AOS was not found: neither Visual Studio's Dynamics 365 options nor the batch service name its web.config and PackagesLocalDirectory." | None of the sources above lead to a PackagesLocalDirectory with `bin\xppc.exe` | Check Visual Studio's Dynamics 365 options and the batch service |
| "No IIS site AOSService (w3wp.exe) process is running. Open the web client once to start the AOS, then try again. …" | The AOS has not started since the last restart | Open the web client, then start the debugger again |
| "IIS is not installed on this machine (appcmd.exe not found). …" | Runtime host type is IIS but IIS is missing | Set Runtime host type to IISExpress in Visual Studio's Dynamics 365 options |
| "The C# extension (ms-dotnettools.csharp) is installed but disabled. …" | The C# extension is disabled | Enable it (**Show C# Extension**), then start again |
| "The C# extension's debugger is not installed yet. Check the C# output, then start debugging again." | The C# extension's debugger download did not finish | Check the C# output; try again |
| "<file> was not converted to a portable PDB, so its breakpoints will not bind: …" in the X++ output | Pdb2Pdb failed for that PDB | Rebuild; check that the file is not locked by another tool |
| Restart step "FAILED … Run VS Code as administrator, as Visual Studio must be on this environment." | Restarting IIS or the service needs elevation | Run VS Code as administrator |
| "Warning: the AOS may still run the previous build until it is restarted." | A restart step failed | Restart the AOS yourself |
| "read error" in the Debug Console after disconnect | The C# extension reports it when its debugger exits | Harmless |

## Related

- [Debugger](Debugger)
- [Cloud-Hosted and VHD Environments](Cloud-Hosted-and-VHD-Environments)
- [Debugging Standard Code](Debugging-Standard-Code)
- [Breakpoints and Source Mapping](Breakpoints-and-Source-Mapping)
- [Debugger Options](Debugger-Options)
- [Build Project and Model](Build-Project-and-Model)
- [Visual Studio Side by Side](Visual-Studio-Side-by-Side)
