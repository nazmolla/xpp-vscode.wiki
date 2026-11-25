# Debugging

## Start

1. Build and deploy your code (the debugger needs the PDBs of the build that is deployed).
2. Set breakpoints in the X++ code view, or in the C# code your project references.
3. Run **Launch Debugger** (or Run and Debug → **X++**).
4. Reproduce the scenario in the web client.

While the debugger is stopped, the environment's server is paused **for every user**. Continue or disconnect promptly.

## How it works

### Unified developer environment

Visual Studio's default UDE debugging uses the Debug Adapter Protocol, and so does F&O Studio:

- The adapter is Microsoft's `Microsoft.Dynamics.AX.DebuggerProxy.exe` from the FinOps tools, started in **vsdbg** mode: `--port <free port> --remoteProxyHost <F&O host> --VSVersion vsdbg --accessToken <Dataverse token>`. It tunnels to the environment over `wss://<env>/___sidecar/AOS1/remote-debugger/connect`.
- F&O Studio attaches to `AXHost.exe`.
- PDB source documents are named `xppSource://Source/<model folder>\<AxType>_<Name>.xpp`. F&O Studio writes the complete source the compiler parsed to `%TEMP%\XppDebugSource`, maps breakpoints from the code view onto it, and maps stack frames back.
- For standard elements, only the PDB module that holds the element is loaded (`<module>.netmodule`), so symbol loading stays fast.

Set `xpp.debuggerProxyPath` if the proxy isn't in the default location.

### Cloud-hosted and VHD (*preview*)

The debugger attaches to the local AOS with the C# extension's debugger.

## Infolog

The **Infolog** panel shows the debugged code's messages, each with a link to **Find Message Source**.

![Infolog](images/infolog.png)

## Options

The debugger works without configuration. To change it, add an `xpp` configuration to `.vscode/launch.json`:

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

| Option | Description |
| --- | --- |
| `justMyCode` | On by default. Off makes every exception the environment throws go through the debugger, which can make the environment stop responding |
| `additionalModules` | More modules whose symbols load, in addition to your packages and the module of each standard element with a breakpoint. Wildcards allowed |
| `symbolOptions` | Replaces the symbol options (vsdbg `symbolOptions`) |
| `logging` | vsdbg logging, for example `{ "exceptions": false }` |
| `processName`, `sourceFileMap` | Process to attach to (`AXHost.exe`) and extra source mappings |

## Common problems

| Symptom | Cause / fix |
| --- | --- |
| Breakpoint stays hollow | The deployed build is older than your code. Build and **Deploy Models to Environment** again |
| Port in use | The proxy picks a free port; Visual Studio's default 5119 is avoided on purpose |
| Environment stops responding | Turn `justMyCode` back on and remove broad `additionalModules` |
