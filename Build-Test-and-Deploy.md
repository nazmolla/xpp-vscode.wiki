# Build, Test and Deploy

## Build

| Command | Scope |
| --- | --- |
| **Build Project** (`Ctrl+Shift+B` in an X++ editor, or the status bar) | The project's model; Problems shows only the project's elements |
| **Build Models…** | One or more whole models |
| **Build C# Project** | A referenced C# project |

![Build status in the status bar](images/build-status.png)

What a build does, the same way as Visual Studio:

1. Saves unsaved code views (`xpp.build.saveBeforeBuild`).
2. Builds the C# projects and assemblies the project references with MSBuild, and copies their copy-local files into `<package>\bin`.
3. Compiles labels with **LabelC**.
4. Compiles X++ with **xppc** (optionally updating cross references, `xpp.build.crossReference`, and running AppChecker rules, `xpp.build.runAppCheckerRules`).
5. Compiles reports with **reportsc**.
6. Puts errors and warnings in Problems at the right line. A failed build offers **Show Problems**.

On cloud-hosted and VHD environments, `xpp.build.restartLocalAos` restarts the AOS hosts after a successful build.

### Build tasks

```json
{
  "version": "2.0.0",
  "tasks": [
    { "type": "xpp", "action": "buildProject", "label": "Build X++ project", "group": "build" },
    { "type": "xpp", "action": "buildModel", "model": "MyModel", "label": "Build X++ model" },
    { "type": "xpp", "action": "deploy", "label": "Deploy to UDE" },
    { "type": "xpp", "action": "syncDatabase", "label": "Sync database" }
  ]
}
```

`model` defaults to the active project's model.

## Best practice

**Run Best Practice Checks on Project** runs **xppbp**, the checker Visual Studio runs, and puts its warnings in Problems.

## Tests

- **Run Tests** runs SysTest classes on the environment, like Visual Studio's Test Explorer.
- The project's test classes appear in VS Code's **Test Explorer**.
- Tests run the **deployed** code. You get a warning when your build is newer than the last deploy.
- **Generate SysTest Class** and **Generate SysTest Class with Test Data (ATL)** create test classes.

## Deploy

### Unified developer environment

**Deploy Models to Environment** deploys your packages **as built on this machine**, as Visual Studio does:

1. Zips each built package folder with `fnomoduledefinition.json` into `<package>_1_0_0_1_managed.zip`.
2. Creates an `msprov_fnopackages` record in Dataverse and uploads the zip.
3. Calls `msprov_deploypackagetofinopsasync` and follows the asynchronous operation until it finishes.

**Synchronize Database** runs a Full or Module sync through Dataverse (`msprov_dbsynctofinopsasync`).

F&O Studio never uses `pac package compile` for deployment: that recompiles a copy with pac's own SDK, so your local build and its PDBs (needed by the debugger) would not reach the environment.

### Cloud-hosted and VHD

- **Synchronize Database** runs SyncEngine locally.
- **Synchronize Tables** syncs only your project's tables.
- Deploy and Run Tests are UDE-only and hidden.

### Deployable packages

**Create Deployment Package…** runs the same script Visual Studio runs (`PackagesLocalDirectory\bin\RunPackageCreationAll.ps1`) and produces the deployable package zip for LCS or pipelines.

### With pac

**Initialize Deployment Solution (pac)** and **Sign In to Environment (pac)** set up a Power Platform CLI solution if you deploy with `pac` yourself. F&O Studio keeps one pac profile per environment.

## Status bar

The status bar shows the project and last build result, the deployed state (built later than deployed), the X++ server state (click to restart) and the database.
