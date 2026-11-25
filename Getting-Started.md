# Getting Started

## Requirements

- Windows, VS Code 1.101 or later.
- One of:
  - **Unified developer environment (UDE):** a Power Platform environment with Finance and Operations developer tools. F&O Studio installs the metadata, compiler and FinOps tools on this machine.
  - **Cloud-hosted (CHE) or VHD environment:** run VS Code **as administrator**, as Visual Studio does, so builds can write to PackagesLocalDirectory.
- SQL Server LocalDB, for the cross-reference database (where-used, Find References).
- About **16 GB free** disk space for a UDE's metadata.
- GitHub Copilot, for the agents and agent tools.
- Optional: [Power Platform CLI](https://learn.microsoft.com/power-platform/developer/cli/introduction) (`pac`), only for the commands marked `(pac)`. Deploy and database sync don't need it.
- Optional: the report preview downloads Microsoft's Report Viewer runtime (about 15 MB) from nuget.org once, after you accept Microsoft's licence.

## Install

Install **F&O Studio for VS Code** (`MNazmi.xpp-vscode`) from the Extensions view, or:

```
code --install-extension MNazmi.xpp-vscode
```

Open the **F&O Studio** view in the activity bar. The **Get started with F&O Studio** walkthrough takes you through the steps below.

![Walkthrough](images/walkthrough.png)

## 1. Connect to an environment

### Unified developer environment

Run **Connect to Environment…** (Dynamics 365 view → Environment, or the command palette). It does what Visual Studio's *Connect to Dataverse* does:

1. Signs in to Dataverse with your Microsoft account and reads the environment's application and platform versions.
2. Downloads the standard metadata (PackagesLocalDirectory) and the cross-reference database for that version from Microsoft's developer tools service.
3. Restores the cross-reference database into SQL Server LocalDB.
4. Creates the runtime symbolic links and writes the configuration (`%LOCALAPPDATA%\Microsoft\Dynamics365\XPPConfig\<org>___<version>.json`) that Visual Studio reads too, and makes it the current configuration.

Each step shows its progress, and a failed step can be retried without starting over. If the setup can't finish, the manual steps documented by Microsoft give the same result.

You can connect several environments. **Select Environment…** (also in the status bar) switches between them. Each workspace remembers its own environment, so two windows can work with two environments.

### Cloud-hosted or VHD environment

Nothing to set up: F&O Studio uses the local PackagesLocalDirectory, AOS and AxDB.

## 2. Pick a starting point

- **Team repository:** **Open Team Repository…** (*preview*) clones or picks a repository, links its packages into the metadata folder and builds them in dependency order.
- **Your own project:** **Open D365FO Project…** or **Create D365FO Project…**. Projects are `.rnrproj` files, the same format as Visual Studio. A project is optional.
- **Just browsing:** use the **Application Explorer**.

The project view of a small demo project:

```text
D365FO Project   XvsDemo (testcust)
└─ XvsDemo  testcust
   ├─ References
   ├─ Action Menu Items      XvsDemoPost
   ├─ Base Enums             XvsDemoStatus
   ├─ Classes                XvsDemoPostContract, XvsDemoPostController, XvsDemoPostService
   ├─ Display Menu Items     XvsDemoGroup
   ├─ Extended Data Types    XvsDemoGroupId
   ├─ Forms                  XvsDemoGroup
   ├─ Label Files            XvsDemoLabels_en-US
   ├─ Security Privileges    XvsDemoGroupMaintain, XvsDemoGroupView, XvsDemoPostGenerate
   └─ Tables                 XvsDemoGroup
```

## 3. Work

| Task | How |
| --- | --- |
| Open any element | `Ctrl+Alt+O` (**Open Element…**) |
| Build the project | `Ctrl+Shift+B` in an X++ editor, or the status bar |
| Look at data | Right-click a table → **Browse Table Data** |
| Ask Copilot | Agent mode, pick an **F&O** agent in the agent picker |

Before you let Copilot change things, run **Start Copilot Checkpoint**. You can revert everything it changed afterwards.

![Dynamics 365 view](images/dynamics-365-view.png)

## Using Visual Studio as well

The configuration F&O Studio writes is the one Visual Studio reads, so both tools share the environment. **Check Visual Studio's FinOps Tools Version** installs the FinOps tools that match the environment's metadata into Visual Studio when they differ. F&O Studio itself never needs Visual Studio.
