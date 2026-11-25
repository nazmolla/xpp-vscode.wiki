# Status Bar

F&O Studio shows up to five items on the left of VS Code's status bar: the environment, the database connection, the
metadata server's state, the active D365FO project with its last build and deploy state, and the Copilot checkpoint and
scope. Each item appears only when it has something to say, and each one opens the matching command or menu when you
click it. Short messages also appear there after a build or a best practice run.

![Status bar after a build](images/build-status.png)

## When to use it

- To see at a glance which environment this window works with, and whether its metadata matches the environment.
- To build the project with one click and see whether the last build succeeded.
- To know whether the environment runs your latest build or an older deploy (UDE).
- To see that the database is connected and until when the temporary credentials are valid.
- To notice that the metadata server stopped, and restart it.

## The items

From left to right:

| Item | Shown when | Text | Click |
|---|---|---|---|
| Environment | An environment configuration is active | Environment name, with a warning icon when the metadata is out of date or missing | **Environment…** menu |
| Database | A database connection is available | Database name (cloud-hosted/VHD), or the credential role and expiry time (UDE) | **Database** menu |
| X++ server | A metadata server is starting or has stopped | "X++ server" with a spinner, or "X++ server stopped" | Restart (when stopped) |
| Project | A D365FO project is open, or an X++ editor is visible | Project name with a state icon | **Build Project** |
| Copilot checkpoint | A Copilot checkpoint is open or a Copilot scope is set | Lock icon (scope) and history icon with the number of changed elements | **Copilot Checkpoint…** menu |

### Environment

- Text: the environment's name with a server icon. A warning icon replaces it when:
  - the environment now runs a newer application version than the metadata on this machine (see
    [Version Drift Guard](Version-Drift-Guard)); or
  - the environment selected in this window has no metadata on this machine, so the X++ tools use the machine-wide
    configuration.
- Tooltip: the environment name, the application version, the Finance and Operations URL, the version drift or
  mismatch note, or "Cloud-hosted or VHD environment (local AOS and PackagesLocalDirectory)".
- Click: the **Environment…** menu with **Select Environment…**, **Connect to Environment…**, **Check Environment
  Connection**, on a UDE **Check Application Version**, **Clean Up Old Versions…** and **Sign In (pac)**, then
  **Database…** and **Show Active Configuration**. When a newer version is available, **Update Metadata to <version>…**
  comes first.

See [Select Environment](Select-Environment) and [Connect to Environment](Connect-to-Environment).

### Database

- Cloud-hosted and VHD: the business database name (for example `AxDB`); tooltip "<database> on <server> (Windows
  authentication)".
- UDE: hidden until you have just-in-time credentials. Then it shows the role (Reader or Writer) and the time they
  expire, for example "Reader until 14:30"; the tooltip shows the database, server, user and expiry. It updates itself
  when the credentials expire.
- Click: the **Database** menu.

See [Database Access](Database-Access).

### X++ server

The metadata server loads the D365FO metadata for this window. The item is hidden while the server runs normally.

- While a server starts: "X++ server" with a spinning icon; tooltip "Loading the D365FO metadata…".
- When a server stopped unexpectedly: "X++ server stopped" on an error background; the tooltip shows the reason and
  "Click to restart; details are in the X++ output." Clicking runs **Restart X++ Server**.

See [Metadata Server](Metadata-Server).

### Project

The project item combines the open project, the last build and, on a UDE, the deploy state:

| Icon | Meaning |
|---|---|
| project icon | Project open, not built in this session |
| check mark | Last build of the project's model in this session succeeded, and the deploy is current (or there is nothing to deploy) |
| error icon | Last build of the project's model failed |
| cloud-upload icon | UDE: the model was built after its last deploy from this machine, or never deployed from this machine |

A failed build takes precedence over the deploy state.

The tooltip shows:

- the project name, its model and the number of elements, and the `.rnrproj` file name;
- the last build: "Last project build 10:42:13: succeeded, 0 error(s), 3 warning(s)" (or "model build"), or "Not built
  in this session";
- on a UDE, for a model built in this environment: either "Built <time>, deployed <time>: tests and the debugger run the
  older deployed code." (or "not deployed from this machine") with a **Deploy now** link, or "Deployed <time>: the
  environment runs the latest build.";
- "Click to build the project."

Click the item to run **Build Project**.

When no project is open but an X++ editor is visible, the item says "No D365FO project"; click it to run **Open D365FO
Project…**. Without a project and without an X++ editor, the item is hidden.

The item refreshes after every build, after a deploy, when you save a `.rnrproj` file and when `xpp.project` changes.

### Copilot checkpoint

Shown only while a Copilot checkpoint is open or a Copilot scope is set:

- a lock icon when a scope limits which elements Copilot may change;
- a history icon with the number of elements changed since the checkpoint started (refreshed every 10 seconds).

The tooltip explains both; click for the **Copilot Checkpoint…** menu (review or revert). See
[Copilot Checkpoints and Scope](Copilot-Checkpoints-and-Scope).

### Messages after a command

Some commands show a short message in the status bar instead of a notification:

| Message | After | Shown for |
|---|---|---|
| "Build succeeded" or "Build succeeded: N warning(s)" | **Build Project**, **Build Model** | 10 s |
| "Best practice: N error(s), M warning(s)" | **Run Best Practice Checks on Project** | 10 s |
| "X++ environment: <org> (<version>)" | **Select Environment…** | 5 s |

## Built versus deployed

On a unified developer environment the environment runs the code last deployed to it, not your last build. F&O Studio
keeps track of both, per environment and model:

- **Built:** recorded when a build from F&O Studio's commands or tasks succeeds (also builds started by the
  Pre-Deploy Checklist, Run Snippet and Open Team Repository). Builds by Copilot's `xpp_build` tool run in the metadata
  server and are not recorded.
- **Deployed:** recorded when **Deploy Models to Environment** or the `deploy` task succeeds, for every model in the
  deployed packages.
- **Stale:** the model was built after its last deploy, or was built but never deployed from this machine.

The state is stored in VS Code's global state for the extension (key `xpp.deployState`), so it survives restarts and
is shared by all windows on this machine. It is not shared with other machines, Visual Studio or pipelines: a deploy
made elsewhere is not known.

The same state drives the warnings elsewhere:

- [Run Tests](Run-Tests), the [Debugger](Debugger) and
  [Verify Changes in the Running App](Verify-Changes-in-Running-App) ask "<model> was built (...) after its last deploy
  (...). <action> uses the deployed code." with **Deploy First** and **Continue**.
- The `xpp_run_tests` agent tool adds a warning to its result.

On cloud-hosted and VHD environments there is no deploy: the build updates the local AOS, so no deploy state is shown.

## Options and settings

| Setting | Effect on the status bar |
|---|---|
| `xpp.project` | The project shown by the project item (see [D365FO Projects](D365FO-Projects)). |

VS Code lets you hide any item: right-click the status bar and clear the item ("X++ Environment", "F&O Studio database",
"F&O Studio server", "F&O Studio project", "Copilot checkpoint").

## How it works

| Item | Source |
|---|---|
| Environment | `EnvironmentStatus` in [src/environmentPicker.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/environmentPicker.ts) |
| Database | `DatabaseAccess` in [src/database/connection.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/database/connection.ts) |
| X++ server | [src/serverStatus.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/serverStatus.ts), from the state events of each server client |
| Project | [src/projectStatus.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/projectStatus.ts), from the builder's results and the deploy state |
| Copilot checkpoint | `AgentSession` in [src/agentSession.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/agentSession.ts) |

The built-versus-deployed logic is split between
[src/deployState.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/deployState.ts) (recording and prompts) and
[core/src/environment/deployState.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/environment/deployState.ts)
(the key `<environment>/<model>` in lower case, the stale rule and the message text).

The last build result is kept in memory only; after a restart the project item shows "Not built in this session" while
the deploy state is still known.

## Limitations

- The last build result is per VS Code session.
- The deploy state knows only deploys from this machine through F&O Studio.
- The project item reflects the project's model only, not other models you built.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No F&O Studio item at all | No active configuration, no project and no X++ editor. | Connect or select an environment; open a project. |
| The project item keeps the cloud-upload icon after a deploy | The deploy was made from Visual Studio, another machine or a pipeline, or it was cancelled. | Deploy from F&O Studio, or ignore the warning if you know the environment is current. |
| "X++ server stopped" | The metadata server process ended. | Click to restart; read the **X++** output for the reason. |
| Environment item shows a warning icon | Version drift, or no local metadata for the selected environment. | Read the tooltip; run **Update Metadata** or **Connect to Environment**. |
| Database item disappeared on a UDE | The credentials expired or were forgotten. | Request new credentials from the **Database** menu. |

## Related

- [Build Project and Model](Build-Project-and-Model)
- [Deploy to Environment](Deploy-to-Environment)
- [Select Environment](Select-Environment)
- [Version Drift Guard](Version-Drift-Guard)
- [Database Access](Database-Access)
- [Copilot Checkpoints and Scope](Copilot-Checkpoints-and-Scope)
- [Metadata Server](Metadata-Server)
