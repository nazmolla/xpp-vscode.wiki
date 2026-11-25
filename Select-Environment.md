# Select Environment

**Select Environment…** switches the window to another environment that is already connected on this machine. Each workspace remembers its own environment, so two VS Code windows can work with two environments (or two application versions of different environments) at the same time. Switching does not reload the window: the metadata servers restart and the views reload. Visual Studio has one active configuration per machine; F&O Studio keeps that machine-wide configuration as the fallback and lets each workspace choose.

![The Dynamics 365 view with the Environment group](images/dynamics-365-view.png)

## When to use it

- You work with more than one unified developer environment, for example a personal environment and a shared one.
- You opened a second workspace for another environment and want it to use that environment's metadata.
- You want a workspace to go back to your default environment.

To add an environment that is not on this machine yet, use [Connect to Environment](Connect-to-Environment). On cloud-hosted and VHD environments there is nothing to select; see [Cloud-Hosted and VHD Environments](Cloud-Hosted-and-VHD-Environments).

## Before you start

- At least one environment connected on this machine with **Connect to Environment…**, or with Visual Studio's Power Platform Tools. Both write configuration files to `%LOCALAPPDATA%\Microsoft\Dynamics365\XPPConfig`.
- For a workspace-specific choice, open a folder or workspace. With no folder open, the choice is stored as your default.

## How to use it

1. Open the picker in one of these ways:
   - Status bar: click the environment item (it shows the environment name), then **Select Environment…**.
   - Dynamics 365 view: **Environment** group > **Select Environment…**.
   - Command Palette: **F&O Studio: Select Environment…**.
   - The **Get started** walkthrough: **Select an Environment**.
2. The picker's title is **Environment for this workspace** when a folder is open, or **Default environment** when none is. The placeholder shows the current environment (or "machine-wide configuration"), or "No environment is connected on this machine yet."
3. Each entry is one environment:
   - Label: the org name (the first part of the Dataverse host).
   - Description: the application version; `(current)` is added to the one in use.
   - Detail: the web client URL from the configuration (`CloudInstanceURL`), when it has one.
   - You can type to filter on the name, version or URL.
4. Pick an environment. F&O Studio finds its Dataverse URL (see [How it works](#how-it-works)). If it cannot, it asks: **Dataverse URL of <org>**, prefilled with `https://<org>.crm.dynamics.com`. The URL must start with `https://<org>.` of the picked environment.
5. The window switches. The status bar briefly shows `X++ environment: <org> (<version>)`.

Other entries at the bottom of the picker:

| Entry | What it does |
|---|---|
| **Connect to Another Environment…** | Runs [Connect to Environment](Connect-to-Environment). |
| **Use the Default Environment** | Shown only when this workspace has its own choice. Removes it, so the workspace follows `xpp.environmentUrl` again (or the machine-wide configuration when that setting is empty). The description names the default environment. |

Picking the environment that is already current does nothing.

### The status bar item and environment menu

The status bar item on the left shows the active environment's name with a server icon. It shows a warning icon when:

- the selected environment has no metadata on this machine, so F&O Studio uses the machine-wide configuration (the tooltip says "<url> has no metadata on this machine; this is the machine-wide configuration. Connect to Environment downloads it."), or
- the [Version Drift Guard](Version-Drift-Guard) found a newer application version on the environment.

The tooltip also shows the application version, the web client URL and whether this is a cloud-hosted or VHD environment or the machine-wide configuration shared with Visual Studio. Clicking the item (command **F&O Studio: Environment…**) opens a menu:

| Menu entry | Command | Shown on |
|---|---|---|
| Update Metadata to <version>… | Connect to Environment… for the new version | when drift is found |
| Select Environment… | Select Environment… | all |
| Connect to Environment… | Connect to Environment… | all |
| Check Environment Connection | Check Environment Connection | all |
| Check Application Version | Check Environment Application Version | UDE |
| Clean Up Old Versions… | Clean Up Old Application Versions… | UDE |
| Sign In (pac) | Sign In to Environment (pac) | UDE |
| Database… | Database | all |
| Show Active Configuration | Show Active Environment | all |

The **Environment** group of the Dynamics 365 view has the same entries (without Check Application Version and Database). While **Connect to Environment…** runs, the group shows the setup phases instead.

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.environmentUrl` | empty | Dataverse URL of your default unified developer environment (user setting). Every window without its own choice uses it. Changing it switches those windows. |

The per-workspace choice is not a setting. It is stored in VS Code's workspace state (key `xpp.environmentUrl`), so it is never written to `.vscode/settings.json` or committed with the repository. Every developer has an environment of their own.

## How it works

The selection is in [src/environment.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/environment.ts); the picker, status bar item and Environment group are in [src/environmentPicker.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/environmentPicker.ts). Reading configurations is in the core library: [core/src/environment/discovery.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/environment/discovery.ts).

### Which environment a window uses

The selected Dataverse URL is, in order:

1. the workspace's own choice (workspace state), else
2. the `xpp.environmentUrl` user setting, else
3. none.

When a URL is selected and this machine has a configuration for its org, that configuration is used. Otherwise F&O Studio falls back to:

1. the machine-wide configuration named in the registry value `CurrentMetadataConfig` under `HKCU\Software\Microsoft\Dynamics\AX7\Development\Configurations` (shared with Visual Studio), if it is a `.json` file that exists, else
2. a configuration made from the local AOS of a cloud-hosted or VHD environment, else
3. the error "No active D365FO configuration found. Connect to a unified developer environment first, or work on a cloud-hosted or VHD environment (AosService\PackagesLocalDirectory)."

The result is cached for 5 seconds, because many parts of the extension ask at the same time (status bar, trees, the MCP server).

### Listing environments

The picker lists the files in `%LOCALAPPDATA%\Microsoft\Dynamics365\XPPConfig` named `<org>___<application version>.json`. When an org has several (an application update leaves the old configuration), only the newest version is listed. Environments are sorted by name.

### Finding the Dataverse URL

A configuration file only names the org. F&O Studio assumes the UDE's finance and operations host `https://<org>.operations.dynamics.com` and looks up `<org>.crm.dynamics.com`, `<org>.crm2.dynamics.com` up to the other regional Dataverse hosts in DNS. The first one that resolves is used. If none does, you are asked for the URL.

### Storing the choice

When you select an environment (or **Connect to Environment…** finishes):

- With a folder open, the URL goes into the workspace state. The user setting `xpp.environmentUrl` is also set, but only if it is still empty: your first environment becomes the default.
- With no folder open, the URL goes into the user setting `xpp.environmentUrl`.

**Check Environment Connection** does not switch: it only selects the environment when none is selected yet, and otherwise offers **Use This Environment**.

### What happens on a switch

An environment change event restarts both metadata server processes (designers and language features), refreshes the Application Explorer and the project view, refreshes open element designers and reloads open code views that have no unsaved changes. The MCP server definition for Copilot changes too, so Copilot's tools use the new configuration (the server is started with `--config <configuration file>`). The [Version Drift Guard](Version-Drift-Guard) checks the new environment.

When the active environment is cloud-hosted or VHD, the context key `xpp.localEnvironment` is set. It hides UDE-only commands from the Command Palette (Check Environment Application Version, Clean Up Old Application Versions…, Deploy Models to Environment and the `(pac)` commands), and the Dynamics 365 view hides its UDE-only entries (such as Run Tests and Deploy Models to Online Environment…).

## Limitations

- Only environments connected on this machine are listed. Use **Connect to Another Environment…** to add one.
- Only the newest application version of each org is listed. To go back to an older version's configuration, the file must be the newest one for that org.
- Finding the Dataverse URL assumes the UDE naming (`<org>.operations.dynamics.com` and `<org>.crmN.dynamics.com`); otherwise you type it.
- The machine-wide registry value is changed only by **Connect to Environment…**, not by **Select Environment…**. Visual Studio keeps using its own active configuration when you switch in VS Code.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The picker is empty ("No environment is connected on this machine yet.") | No configuration in `XPPConfig` | Run **Connect to Environment…**. |
| Status bar shows a warning and the tooltip says the selected environment has no metadata on this machine | The workspace or default points to an org without a configuration here | Run **Connect to Environment…** for it, or **Use the Default Environment**. |
| You are asked for the Dataverse URL after picking | The regional Dataverse host could not be found by DNS | Paste the Environment URL from the Power Platform admin center. |
| "The URL must start with https://<org>." | The URL entered belongs to another org | Enter the URL of the picked environment. |
| "No environment selected. Run "F&O Studio: Connect to Environment" or "F&O Studio: Select Environment" first." | A cloud operation (deploy, tests, database credentials) needs a selected UDE | Select or connect an environment. |
| The status bar item is hidden | No configuration could be loaded | Connect to an environment, or check the error with **Show Active Environment**. |

## Related

- [Connect to Environment](Connect-to-Environment)
- [Cloud-Hosted and VHD Environments](Cloud-Hosted-and-VHD-Environments)
- [Version Drift Guard](Version-Drift-Guard)
- [Visual Studio Side by Side](Visual-Studio-Side-by-Side)
- [Status Bar](Status-Bar)
- [Settings Reference](Settings-Reference)
- [MCP Agent Tools](MCP-Agent-Tools)
