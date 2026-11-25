# Troubleshooting

## First steps

- **Output panel:** the F&O Studio and X++ channels show what each command did.
- **X++ server state** in the status bar: click to restart the server.
- **F&O Studio: Report a Problem…** collects versions, environment type and the session's recent failures, removes paths, URLs, names, GUIDs, tokens and quoted text, shows you the result to edit, and then files a GitHub issue only if you choose to.

## Setup

| Problem | Fix |
| --- | --- |
| Connect to Environment fails while downloading | Check free space (about 16 GB) and retry the failed step; finished steps aren't repeated |
| Cross-reference restore fails | Make sure SQL Server LocalDB is installed (`sqllocaldb info`) |
| Sign-in is refused for Dataverse | Your tenant may block VS Code's default app; set `xpp.auth.clientId` to an Entra app allowed for Dataverse |
| Visual Studio's Application Explorer doesn't open after connecting | Run **Check Visual Studio's FinOps Tools Version** to install the matching FinOps tools |
| "Newer application version" warning | The environment was updated: **Update Metadata** |

## Build

| Problem | Fix |
| --- | --- |
| Access denied on a cloud-hosted/VHD environment | Run VS Code as administrator |
| C# reference not found | Set `xpp.build.msbuildPath`, then **Build C# Project** |
| Build didn't pick up restored files | MSBuild compares timestamps; touch the files |

## Deploy, tests and debugging

| Problem | Fix |
| --- | --- |
| Tests or debugger use old code | Tests and the debugger run the **deployed** code: **Deploy Models to Environment** after building |
| Breakpoints don't bind | Deploy the build that matches your code; check the module is loaded (`additionalModules` for other standard modules) |
| Environment stops responding while debugging | Keep `justMyCode` on and the debugger stopped only briefly; the server is paused for every user |
| Debugger proxy not found | Set `xpp.debuggerProxyPath` or reconnect the environment to download the FinOps tools |

## Data

| Problem | Fix |
| --- | --- |
| Can't reach the database on a UDE | **Request Database Credentials** again: temporary credentials expire, and they are issued for this machine's IP address |
| Query refused | Only one read-only SELECT runs unless you tick **Allow changes** |

## Copilot

| Problem | Fix |
| --- | --- |
| No F&O tools in agent mode | Open the tools picker in agent mode and enable the **F&O Studio** MCP server; check an environment is configured (status bar) |
| Agent can't change a standard element | By design: create an extension in your model |
| Undo what an agent did | **Revert Copilot Changes Since the Checkpoint…** (start a checkpoint first) |
