# Version Drift Guard

Microsoft updates unified developer environments (UDE) to new application versions on its own schedule. The metadata on your machine (PackagesLocalDirectory and the cross-reference database) stays at the version you downloaded. When the two differ, builds compile against the old version and deploys can fail. The version drift guard compares the two, warns you, and offers **Update Metadata**, which downloads the new version with [Connect to Environment](Connect-to-Environment). **Clean Up Old Application Versions…** then frees the disk space the old versions take. Visual Studio has no equivalent; there you notice the drift when a deploy fails.

This feature is a *preview*: it has not been verified end to end on a live environment update.

## When to use it

- Always on: the check runs on its own after startup and when you switch environments.
- Run **Check Environment Application Version** after you hear that the environment was updated, or before an important deploy.
- Run **Clean Up Old Application Versions…** after an update, when your disk is filling up.

## Before you start

- A unified developer environment selected in this window ([Select Environment](Select-Environment)). The guard does nothing on cloud-hosted and VHD environments, where metadata and runtime are the same installation.
- A Microsoft account session for the environment in VS Code. The guard never shows a sign-in: if VS Code has no session for the org yet (for example right after installing), the check is skipped silently. Any command that signs in, such as **Connect to Environment…** or **Deploy Models to Environment**, creates the session.

## How to use it

### The automatic check

1. About 15 seconds after VS Code starts, and every time the window switches environment, F&O Studio reads the environment's current application version from Dataverse and compares it with the version of the active configuration.
2. If they differ, you see a warning:

   > The environment now runs application 10.0.y; this machine has the metadata of 10.0.x. Builds compile against the old version and deploys can fail.

   with the buttons **Update Metadata** and **Later**.
3. **Update Metadata** runs **Connect to Environment…** for the environment's Dataverse URL, without asking for the URL. The new version is downloaded into its own folder and becomes the active configuration. Your custom metadata folder is kept, so your models are built against the new version.
4. **Later** closes the warning. You are warned once per new version per VS Code session; the drift stays visible:
   - The status bar environment item shows a warning icon, and its tooltip says "The environment now runs 10.0.y: update the metadata (Dynamics 365 view > Environment)."
   - The Dynamics 365 view's **Environment** group shows a warning icon with the description `<name> · 10.0.y available`, is expanded, and has a first entry **Update Metadata to 10.0.y…** with the description `this machine: 10.0.x`.
   - The status bar menu (click the environment item) starts with **Update Metadata to 10.0.y…**.

### Check on demand

Run **F&O Studio: Check Environment Application Version** (in the status bar menu: **Check Application Version**). It runs the same comparison:

- Drift found: the status bar and view update. The warning with **Update Metadata** appears if you have not been warned about this version in this session yet; otherwise use **Update Metadata to 10.0.y…** in the view or the status bar menu.
- No drift: "The metadata on this machine matches the environment's application version (or the environment could not be reached without signing in)."

### Clean up old versions

Every application version leaves a folder `%LOCALAPPDATA%\Microsoft\Dynamics365\<version>` of about 16 GB.

1. Run **F&O Studio: Clean Up Old Application Versions…** (Dynamics 365 view > **Environment** > **Clean Up Old Versions…**, or the status bar menu).
2. A notification **Measuring application version folders…** appears while the sizes are counted.
3. A multi-select list titled **Delete application versions (active: 10.0.y)** shows every version folder except the active one:
   - Label: the version. Description: its size in GB.
   - Detail: "Used by the configuration of <org>, ... (it stops working)" or "No configuration uses it".
   - All versions are checked except the newest older one. That one is kept by default because [Upgrade Readiness](Upgrade-Readiness) and [Standard Code Drift](Standard-Code-Drift) compare against it. Check it too if you do not need those comparisons.
4. Confirm the modal dialog **Delete 10.0.a, 10.0.b (n GB)?**. It explains that configurations using these versions stop working until you connect to that version again, and that cross-reference databases are not removed.
5. F&O Studio deletes the folders and reports "Freed n GB." Folders that could not be fully deleted (for example files in use) are listed: "Not fully deleted (files in use?): ...".

If there is nothing to delete you see "No other application versions are on this machine."

## A typical update

1. Microsoft updates your environment from 10.0.x to 10.0.y.
2. The next time you start VS Code (or switch to that environment), the warning appears. Click **Update Metadata**.
3. [Connect to Environment](Connect-to-Environment) runs for 10.0.y: it downloads PackagesLocalDirectory, the cross-reference database and the FinOps tools for 10.0.y into a new version folder, writes `<org>___10.0.y.json` and makes it active. Your custom metadata folder stays the same.
4. Build your models again ([Build Project and Model](Build-Project-and-Model)) and fix any new errors or warnings.
5. Optionally run [Upgrade Readiness](Upgrade-Readiness) and [Standard Code Drift](Standard-Code-Drift) to see what changed in the standard code you extend or wrap.
6. Deploy ([Deploy to Environment](Deploy-to-Environment)).
7. If you also use Visual Studio, update its FinOps tools ([Visual Studio Side by Side](Visual-Studio-Side-by-Side)).
8. When you no longer need 10.0.x, run **Clean Up Old Application Versions…**.

## Options and settings

There are no settings for the guard. It uses the selected environment (`xpp.environmentUrl` or the workspace choice, see [Select Environment](Select-Environment)) and the sign-in settings in [Sign-In and Authentication](Sign-In-and-Authentication).

## How it works

The guard and the clean-up are in [src/versionGuard.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/versionGuard.ts). The status bar and view entries are in [src/environmentPicker.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/environmentPicker.ts).

### The comparison

1. The active configuration is read. The check stops (no drift) when it is a local environment, has no application version, or no environment URL is selected.
2. The local version comes from the configuration file name `<org>___<application version>.json`.
3. The Dataverse URL is the selected environment's (a finance and operations URL is resolved to the regional Dataverse host).
4. A token is requested silently from VS Code's Microsoft account. No token: no check.
5. The Dataverse message `msprov_getfinopsapplicationdetails` returns `applicationversion` (together with `RetrieveFinanceAndOperationsIntegrationDetails`, the same read [Connect to Environment](Connect-to-Environment) does).
6. If the remote version differs from the local one, a drift `{ local, remote, dataverseUrl }` is recorded and the status bar and view update.

Errors during the check (network, permissions) count as "no drift"; nothing is shown.

### Why a new version gets its own folder

[Connect to Environment](Connect-to-Environment) puts each application version in `%LOCALAPPDATA%\Microsoft\Dynamics365\<version>\` and writes a new configuration `<org>___<version>.json`. The old configuration stays, which is why the clean-up lists which configurations use a folder. [Select Environment](Select-Environment) always lists the newest configuration of each org.

### The clean-up

- Only folders named like a four-part version (`10.0.x.y`) directly under `%LOCALAPPDATA%\Microsoft\Dynamics365` are listed. The folder of the active configuration's version is never offered.
- Sizes are measured by walking every file.
- Folders are deleted with the Windows long-path prefix (`\\?\`), because PackagesLocalDirectory has paths longer than 260 characters.
- Configuration files in `XPPConfig`, cross-reference databases in LocalDB and the runtime links are not deleted.

## Limitations

- Preview; not verified end to end on a live update.
- The check needs an existing VS Code session for the org; it never asks you to sign in.
- One warning per new version per VS Code session.
- Only the application version is compared, not the platform version.
- Clean-up removes version folders only. Old cross-reference databases remain in LocalDB; remove them with SQL Server tools if you need the space.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No warning although the environment was updated | No VS Code session for the org yet, or the check failed silently | Run any command that signs in (for example **Check Environment Connection**), then **Check Environment Application Version**. |
| "The metadata on this machine matches ... (or the environment could not be reached without signing in)." | Versions match, or no silent token | Same as above if you expected drift. |
| Builds fail with unknown standard elements or methods after an update | Drift: the local metadata is older | **Update Metadata**. |
| A configuration stopped working after clean-up | Its version folder was deleted | Run **Connect to Environment…** for that environment again. |
| "Not fully deleted (files in use?): ..." | A process (Visual Studio, the metadata server, a terminal) holds files in that folder | Close the process and run the clean-up again. |

## Related

- [Connect to Environment](Connect-to-Environment)
- [Select Environment](Select-Environment)
- [Sign-In and Authentication](Sign-In-and-Authentication)
- [Upgrade Readiness](Upgrade-Readiness)
- [Standard Code Drift](Standard-Code-Drift)
- [Scenario: Upgrade to a New Version](Scenario-Upgrade-to-a-New-Version)
- [Status Bar](Status-Bar)
