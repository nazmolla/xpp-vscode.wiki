# Create Deployment Package

**Create Deployment Package…** makes a deployable package (a `.zip`) of your models' last build with the same Microsoft
script Visual Studio runs for **Dynamics 365 > Deploy > Create Deployment Package**: `RunPackageCreationAll.ps1` from
PackagesLocalDirectory\bin. Copilot agents can create the same package with the `xpp_package` tool. Use the package to
move your code to sandbox and production environments the way your project does.

## When to use it

- When a release is ready and you need a deployable package for the next environment (test, sandbox, production).
- On a cloud-hosted or VHD environment, where there is no [Deploy to Environment](Deploy-to-Environment): the package is
  how your code leaves the VM.
- After a passed [Pre-Deploy Checklist](Pre-Deploy-Checklist), which offers **Create Deployment Package** directly.

Note: to put your code on your own unified developer environment, use [Deploy to Environment](Deploy-to-Environment)
instead; it does not need a deployable package.

## Before you start

- **Build the models first.** The script packages what is in the package folders now; it does not compile. See
  [Build Project and Model](Build-Project-and-Model). If your models reference C# projects, the build copies their
  assemblies into the package's `bin` folder, so they are part of the package.
- The models must be your own models (in the custom metadata folder).
- An active environment configuration: the script and the tools it uses come from its PackagesLocalDirectory\bin.

## How to use it

1. Click **Deploy > Create Deployment Package…** in the **Dynamics 365** view, or run **F&O Studio: Create Deployment
   Package…** from the command palette.
2. In **Create deployment package: packages**, select one or more packages. The list shows your custom models by package
   name, with the model's display name as description.
3. In **Package version**, enter a four-part version. The default is `1.0.0.0`; anything else must look like
   `1.2.3.4` ("Use a version like 1.0.0.0").
4. Pick the **Output folder for the deployable package** and click **Create package here**.
5. A task terminal named **Create deployment package** runs the script and shows its output. The deployable package is
   written to the folder you picked.

Cancel any of the prompts to stop without creating anything.

### With the Pre-Deploy Checklist

[Pre-Deploy Checklist](Pre-Deploy-Checklist) builds the project, runs best practice, performance and security checks,
and looks for leftover Run Snippet scratch code. When every step passes, it asks "The checklist passed." with
**Create Deployment Package** (and **Deploy** on a UDE). The checklist fails while Run Snippet's scratch class is still
in the model, so it does not end up in the package.

### With Copilot

The agent tool `xpp_package` creates the package without prompts:

| Input | Effect | Default |
|---|---|---|
| `modelNames` | Custom models to package; each one's package is included once. | The active project's model |
| `version` | Package version, `n.n.n.n`. | `1.0.0.0` |

The package goes to `%LOCALAPPDATA%\XppVsCode\packages\<yyyyMMdd-HHmmss>`. The result starts with "PACKAGE CREATED:"
and the path of the zip, or "PACKAGE FAILED (exit N)." with the end of the script's output. The tool is meant to be
called only when you ask for a package; it deploys nothing. The **F&O Release Manager** agent uses it in its release
checklist. See [Agent Tools: Build and Data](Agent-Tools-Build-and-Data).

Example prompt:

> Build ContosoExtensions, check best practice, and create a deployable package version 1.4.0.0.

## Options and settings

There are no settings for packaging.

## How it works

The command is `createDeploymentPackage` in
[src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts). It runs Windows PowerShell as a
VS Code task:

```text
powershell.exe -NoProfile -ExecutionPolicy Bypass -Command
  & '<PackagesLocalDirectory>\bin\RunPackageCreationAll.ps1'
    -packageNames @('ContosoExtensions')
    -metadataDir '<custom metadata folder>'
    -modelDir '<custom metadata folder>'
    -binDir '<PackagesLocalDirectory>\bin'
    -packageVersion '1.0.0.0'
    -outputDir '<the folder you picked>'
```

- The script is Microsoft's, from your installation; F&O Studio only passes the arguments Visual Studio passes. What
  goes into the zip is decided by the script.
- Package names and paths are quoted for PowerShell; the version is validated before it is used.

The agent tool runs the same command line in the metadata server (`BuildService.PackageJson` in
[server/Ported/MetaModel/BuildService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/BuildService.cs)),
with the output folder under `%LOCALAPPDATA%\XppVsCode\packages`, and reports success only when the script exits with 0
and a `.zip` exists in the output folder.

### Where the package goes next

Deploying a deployable package to sandbox or production is not done by F&O Studio. In general D365FO practice, you
upload it to the project's asset library in Lifecycle Services, or deploy it through the Power Platform admin center
or a release pipeline, depending on how your environments are managed. See
[Environments and Promotion](Environments-and-Promotion) and
[Build Automation and Pipelines](Build-Automation-and-Pipelines).

## Limitations

- No build is run: the package holds whatever the package folders contain now, normally the last build. Build every
  selected model first.
- Only custom models can be packaged.
- The command packages the selected packages only; it does not add packages they depend on.
- F&O Studio does not upload or deploy the package anywhere.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Use a version like 1.0.0.0" | The version is not four numbers. | Enter for example `1.0.0.0`. |
| The terminal shows a PowerShell error from the script | The script failed. | Read the error; check that every selected package was built, then create the package again. |
| Agent tool: "Model '...' is not one of your custom models." | A standard model was passed. | Pass your own models. |
| Agent tool: "version must look like 1.0.0.0." | Invalid version. | Pass a four-part version. |
| Agent tool: "PACKAGE FAILED (exit N)." | The script failed or wrote no zip. | Read the output included in the result; build first. |

## Related

- [Build Project and Model](Build-Project-and-Model)
- [Pre-Deploy Checklist](Pre-Deploy-Checklist)
- [Deploy to Environment](Deploy-to-Environment)
- [Models, Packages and Versioning](Models-Packages-and-Versioning)
- [Environments and Promotion](Environments-and-Promotion)
- [Scenario: Prepare and Ship a Release](Scenario-Prepare-and-Ship-a-Release)
