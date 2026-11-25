# Settings

Open **Settings** and search for `@ext:MNazmi.xpp-vscode`.

![Settings](images/settings.png)

## Environment and sign-in

| Setting | Default | Description |
| --- | --- | --- |
| `xpp.project` | | The project (`.rnrproj`) of a project workspace. Open D365FO Project writes it; ignored in user settings |
| `xpp.environmentUrl` | | Dataverse URL of your default UDE. **Select Environment…** picks one per workspace |
| `xpp.financeAndOperationsUrl` | | Web client URL for Open in Browser and Open Table Browser, used when the environment's configuration has none |
| `xpp.auth.clientId` | | Optional Microsoft Entra app (client) ID, if your tenant doesn't allow VS Code's default sign-in for Dataverse |
| `xpp.pacPath` | | Path to `pac`, for the `(pac)` commands |

## Build

| Setting | Default | Description |
| --- | --- | --- |
| `xpp.build.crossReference` | `true` | Update the cross-reference database while building |
| `xpp.build.runAppCheckerRules` | `false` | Run AppChecker rules during the build |
| `xpp.build.saveBeforeBuild` | `true` | Save unsaved code views before a build |
| `xpp.build.restartLocalAos` | `true` | Cloud-hosted/VHD: restart the AOS hosts after a successful build |
| `xpp.build.msbuildPath` | | MSBuild.exe for referenced C# projects; empty uses Visual Studio's or Build Tools', else the .NET SDK's |

## Debugging and traces

| Setting | Default | Description |
| --- | --- | --- |
| `xpp.debuggerProxyPath` | | Path to `Microsoft.Dynamics.AX.DebuggerProxy.exe` if not in the default location |
| `xpp.trace.manifestFolder` | | Folder with `DynamicsAXXppExecutionTraces.man`. Empty: found in `PackagesLocalDirectory\bin\Monitoring`, `AosService\WebRoot\Monitoring` or the registered providers' folder |

Debugger launch options are on [[Debugging]].

## Code intelligence

All `xpp.codeIntelligence.*` settings can also be switched in the Dynamics 365 view under Code Intelligence.

| Setting | Default |
| --- | --- |
| `outline`, `navigation`, `workspaceSymbols`, `completion`, `hover`, `codeLens`, `syntaxCheck`, `obsoleteWarnings`, `formatting` | `true` |
| `eventHandlerIndex` (slow the first time, then cached) | `true` |
| `semanticHighlighting` (slower) | `false` |
| `diagnosticsOnSave` (builds after each save, about 10 s) | `false` |

## Diagrams, review and security

| Setting | Default | Description |
| --- | --- | --- |
| `xpp.erd.depth` | `1` | Levels of relations the ERD follows |
| `xpp.erd.direction` | `outgoing` | `outgoing`, `incoming` or `both` |
| `xpp.erd.fields` | `keys` | `keys` or `all` |
| `xpp.git.baseBranch` | | Branch Show Changed Elements, Review My Changes and the project view's change marks compare with. Empty: only uncommitted changes |
| `xpp.security.sodRulesFile` | | Segregation of duties rules (JSON); empty uses the built-in rules |
| `xpp.usageStatistics` | `false` | Count command use on this machine only; nothing is sent |
