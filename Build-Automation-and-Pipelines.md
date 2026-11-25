# Build Automation and Pipelines

D365FO teams build their code twice: on each developer's machine while they work, and in an automated pipeline that
produces the deployable package for sandbox and production. F&O Studio covers the first part completely (build, label
and report compilation, best practice checks, build tasks you can chain). It does not define or run pipelines: the
automated build is general D365FO practice with Azure Pipelines and Microsoft's X++ build NuGet packages. This page
explains both, how they fit together, and what you can automate inside VS Code.

## When to use it

- You set up the team's build pipeline and want to know what F&O Studio projects need in it.
- You want to automate the local build-deploy-test loop with VS Code tasks.
- You want to know why a change builds on your machine but fails in the pipeline (or the other way round).

## Before you start

- For local builds: an active D365FO configuration and your models in its custom metadata folder (see
  [Build Project and Model](Build-Project-and-Model)).
- For a pipeline (general practice): an Azure DevOps organization with the **Dynamics 365 Finance and Operations Tools**
  extension, an Azure Artifacts feed with Microsoft's X++ build NuGet packages, and the repository holding your
  `Metadata` folder and a Visual Studio solution or projects.

## Part 1: what F&O Studio builds on the developer machine

**Build Project** (`Ctrl+Shift+B` in an X++ code view or on a `.rnrproj`) and **Build Model** build one package with
Microsoft's command-line tools from `PackagesLocalDirectory\bin`, the same tools Visual Studio's build calls:

| Step | Tool | Output |
| --- | --- | --- |
| C# projects and assemblies the X++ project references | MSBuild (`xpp.build.msbuildPath`, or Visual Studio's / Build Tools' MSBuild, else `dotnet msbuild`) | Copied into the package `bin` folder |
| Labels | `LabelC.exe` | `<Package>\Resources` |
| X++ | `xppc.exe` | `<Package>\bin\Dynamics.AX.<Package>.dll`, netmodules, PDBs; log in `<Package>\BuildLogs` |
| Reports | `reportsc.exe` | `<Package>\Reports` |
| Portable PDBs (for the UDE debugger) | Pdb2Pdb | In `<Package>\bin` |

With `xpp.build.crossReference` on (the default) xppc also updates the cross-reference database. With
`xpp.build.runAppCheckerRules` it runs AppChecker rules. Errors go to the Problems view. On cloud-hosted and VHD
environments, `xpp.build.restartLocalAos` restarts the running AOS hosts after a successful build.

**Run Best Practice Checks on Project** runs `xppbp.exe`. Both are described in
[Build Project and Model](Build-Project-and-Model) and [Best Practice Checks](Best-Practice-Checks).

### Automating the local loop with tasks

F&O Studio provides VS Code tasks of type `xpp`, so you can chain build, deploy and database sync, or bind them to keys.
They run the same code as the commands:

| `action` | Other properties | What it does |
| --- | --- | --- |
| `buildProject` | | Builds the open project's model and reports only the project's problems. |
| `buildModel` | `model` (default: the project's model) | Builds the whole model. |
| `deploy` | `dbSync`: `None`, `Module` or `Full` (any other value, such as `Incremental`, means `Module`) | Deploys the package of the project's model to the selected UDE, without prompts. |
| `syncDatabase` | `mode`: `Full` or `Module`; `modules`: comma-separated (default: the project's model) | Database sync on the UDE (on cloud-hosted/VHD: a full local sync). |

Example `tasks.json` that builds and then deploys with a module sync:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Build ContosoExtensions",
      "type": "xpp",
      "action": "buildModel",
      "model": "ContosoExtensions"
    },
    {
      "label": "Build and deploy",
      "type": "xpp",
      "action": "deploy",
      "dbSync": "Module",
      "dependsOn": "Build ContosoExtensions"
    }
  ]
}
```

A failed build ends the task with exit code 1, so dependent tasks do not run. More in [Build Tasks](Build-Tasks).

## Part 2: the automated build pipeline (general D365FO practice)

Microsoft documents two ways to build X++ in Azure Pipelines: a build VM, or Microsoft-hosted agents with NuGet
packages. The hosted approach needs these packages, downloaded from the Shared Asset Library in Lifecycle Services and
published to your Azure Artifacts feed:

| NuGet package | Contents |
| --- | --- |
| `Microsoft.Dynamics.AX.Platform.CompilerPackage` | The X++ compiler and build tools |
| `Microsoft.Dynamics.AX.Platform.DevALM.BuildXpp` | Platform reference binaries |
| `Microsoft.Dynamics.AX.Application1.DevALM.BuildXpp` | Application references, part 1 |
| `Microsoft.Dynamics.AX.Application2.DevALM.BuildXpp` | Application references, part 2 |
| `Microsoft.Dynamics.AX.ApplicationSuite.DevALM.BuildXpp` | Application Suite references |

A typical pipeline:

1. Restore the NuGet packages (a `packages.config` and `nuget.config` in the repository, `-ExcludeVersion` so paths stay
   stable).
2. Optionally update the model versions (task **Update Model Version**).
3. Build the solution or projects with MSBuild, pointing `/p:BuildTasksDirectory`, `/p:MetadataDirectory`,
   `/p:FrameworkDirectory`, `/p:ReferenceFolder`, `/p:OutputDirectory` and related arguments at the restored packages
   and the repository's `Metadata` folder.
4. Install NuGet 3.3.0 or earlier (required by the packaging task).
5. Create the deployable package (task **Create Deployable Package**, version 3 can also create a Power Platform
   unified package for unified environments).
6. Publish the package as a pipeline artifact for release.

Microsoft's documentation, which is the reference for this part:

- [Build automation that uses Microsoft-hosted agents and Azure Pipelines](https://learn.microsoft.com/dynamics365/fin-ops-core/dev-itpro/dev-tools/hosted-build-automation)
- [Create deployable packages in Azure Pipelines](https://learn.microsoft.com/dynamics365/fin-ops-core/dev-itpro/dev-tools/pipeline-create-deployable-package)
- [Tutorial: Set up a nightly build pipeline for finance and operations apps](https://learn.microsoft.com/power-platform/admin/unified-experience/tutorial-build-pipeline-azure-devops)
- [Continuous integration and deployment for the unified developer experience](https://learn.microsoft.com/power-platform/developer/unified-experience/finance-operations-pipelines)

### What the pipeline needs from an F&O Studio project

- **The projects.** A project created with **Create D365FO Project…** is the same MSBuild file Visual Studio writes: it
  sets `<Model>`, imports `Microsoft.Dynamics.Framework.Tools.BuildTasks.17.0.targets` from `$(BuildTasksDirectory)`, and
  writes a `.slnx` solution next to it. The pipeline overrides `BuildTasksDirectory` with the NuGet package path, as it
  does for Visual Studio projects.
- **Every element in the repository.** The pipeline compiles what is committed. An element created on your machine but
  not committed builds locally and fails in the pipeline. **Show Changed Elements** lists uncommitted elements.
- **Matching versions.** The NuGet packages must match the application version your developers build against. F&O
  Studio's version drift guard warns when the environment runs a newer application version than the metadata on the
  machine (see [Version Drift Guard](Version-Drift-Guard)); update the pipeline's packages at the same time.
- **Referenced C# projects** in the solution, so MSBuild builds them before the X++ projects.

### What F&O Studio does and does not do for the pipeline

| Pipeline step | F&O Studio |
| --- | --- |
| Define, edit or run a pipeline | No |
| Restore the X++ NuGet packages | No |
| Build in the pipeline | No; the pipeline uses MSBuild and Microsoft's targets |
| Show pipeline runs | **Open Pipelines** opens the Azure Pipelines list or the GitHub Actions page in the browser |
| Same compiler as the pipeline | Yes: xppc from your environment's `PackagesLocalDirectory\bin` (the pipeline's comes from the NuGet package; keep versions aligned) |
| Deployable package without a pipeline | **Create Deployment Package…** runs Microsoft's `RunPackageCreationAll.ps1` locally (see [Create Deployment Package](Create-Deployment-Package)) |

### An example of a CI build that uses the compiler package

F&O Studio's own release workflow,
[.github/workflows/release.yml](https://github.com/nazmolla/xpp-vscode/blob/main/.github/workflows/release.yml), restores
`Microsoft.Dynamics.AX.Platform.CompilerPackage` from a private GitHub Packages feed with `nuget install ... -ExcludeVersion`
and compiles F&O Studio's server against it on a `windows-latest` runner. It builds the extension, not X++ models, but it
shows the pattern: the Microsoft package comes from a private feed at build time and is never committed or shipped.

## Options and settings

| Setting | Default | Effect |
| --- | --- | --- |
| `xpp.build.crossReference` | `true` | Update the cross-reference database while building. |
| `xpp.build.runAppCheckerRules` | `false` | Run AppChecker rules during the build. |
| `xpp.build.saveBeforeBuild` | `true` | Save unsaved X++ code views before a build. |
| `xpp.build.restartLocalAos` | `true` | Cloud-hosted and VHD: restart the running AOS hosts after a successful build. |
| `xpp.build.msbuildPath` | empty | MSBuild for the C# projects the X++ project references. |

## How it works

- Local build: [src/build.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/build.ts) runs LabelC, xppc and
  reportsc with the paths of the active configuration; diagnostics are read from the tools' XML logs in `BuildLogs`.
- Tasks: [src/tasks.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/tasks.ts) registers the `xpp` task type
  with custom executions that call the builder and the deploy code.
- Pipelines link: [src/devops.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/devops.ts) (`openPipelines`).

## Limitations

- No pipeline templates, YAML generation or pipeline runs.
- F&O Studio's build does not call MSBuild on the `.rnrproj` for X++; it calls xppc directly. Pipeline-only MSBuild
  properties in the project are not used by the local build.
- `xppc` always compiles the whole package; **Build Project** only limits which problems are reported.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Builds locally, fails in the pipeline with a missing element | The element is not committed. | Run **Show Changed Elements**, commit the added elements. |
| Fails in the pipeline with an unknown standard method or field | The pipeline's NuGet packages are older than your environment's application version. | Update the packages in the feed and in `packages.config`. |
| Builds in the pipeline, fails locally | The machine's metadata is older than the pipeline's packages. | Update the environment's metadata (see [Version Drift Guard](Version-Drift-Guard)). |
| `xpp` task fails with "Open a D365FO project or set "model" in the task." | No project is open and the task has no `model`. | Open the project or add `"model"`. |

## Related

- [Build Project and Model](Build-Project-and-Model)
- [Build Tasks](Build-Tasks)
- [Create Deployment Package](Create-Deployment-Package)
- [Work Items and Pipelines](Work-Items-and-Pipelines)
- [Environments and Promotion](Environments-and-Promotion)
- [Models, Packages and Versioning](Models-Packages-and-Versioning)
