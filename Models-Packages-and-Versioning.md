# Models, Packages and Versioning

In D365FO, a **model** is a set of elements with a name, publisher, layer and version, and a **package** is the unit
that is compiled, deployed and referenced. Every model belongs to one package; a package can hold one or more models.
Your ALM decisions follow from that: packages decide what compiles into one assembly and what deploys together;
models and their descriptors are what you put under source control. This page explains the concepts as they appear on
disk, the F&O Studio commands that create and change models, and how versions are handled in packages and
deployments.

## When to use it

- You create the models of a new project and decide how to split them into packages.
- You change a model's referenced packages because a new element uses another package.
- You need a versioned deployable package and want to know which version ends up where.

## Before you start

- An active D365FO configuration with a custom metadata folder.
- Model changes need the metadata server (it starts with the extension).

## Models and packages on disk

```text
<custom metadata folder>\
  ContosoExtensions\                       <- package (module) "ContosoExtensions"
    Descriptor\
      ContosoExtensions.xml                <- descriptor of model "ContosoExtensions"
    ContosoExtensions\                     <- the model's elements
      AxClass\ ... AxTable\ ... AxForm\ ...
    bin\Dynamics.AX.ContosoExtensions.dll  <- the compiled package
```

The descriptor holds the model's name, display name, publisher, layer, version, description and the referenced
packages (`ModuleReferences`). F&O Studio reads `ModuleReferences` to show dependencies and to find the build order of a
team repository.

| Concept | Unit of | In F&O Studio |
| --- | --- | --- |
| Package | Compilation (one assembly), deployment, references | **Build Model** builds the model's package; deploy and deployable packages pick packages; the model view of the Application Explorer shows the package name |
| Model | Ownership of elements, layer, publisher, version | New elements go to the open project's model; projects (`.rnrproj`) belong to one model (`<Model>`) |
| Referenced packages | What the package may use | **Update Model Parameters…**, **View Model Dependencies…** |

General practice:

- **Extension models in their own packages.** Since D365FO no longer allows overlayering of standard code, every custom
  model is an extension model in its own package that references the standard packages it extends.
- **Few packages, split by deployment and dependency, not by developer.** Each package is a separate assembly and
  deployment unit. Split when parts must deploy separately (an ISV solution and its customer extensions) or when one
  part must not depend on another.
- **No cycles.** Package A cannot reference B when B references A.

## How to use it

### Create Model…

Where: command palette, or the **Dynamics 365** view (**Create** > **Create Model…**).

1. **Model name** (letters, digits and underscores, starting with a letter), for example `ContosoExtensions`.
2. **Publisher**, for example `Contoso`.
3. **Layer**: `USR`, `CUS`, `VAR` or `ISV`.
4. **Referenced packages**: a multi-select list of all packages, with `ApplicationPlatform`, `ApplicationFoundation`
   and `ApplicationSuite` preselected.

F&O Studio creates the model through Microsoft's metadata API in a new package with the same name, version 1.0.0.0,
customization set to Allow (an extension model). The message tells you to create a project for it with **Create D365FO
Project…**.

### Update Model Parameters…

Where: command palette, the **Dynamics 365** view (**Model and project**), or the context menu of a model in the
Application Explorer. Only your own models can be changed.

1. Pick the model (when not started from a model node).
2. Change the **display name** and **description**.
3. Change the **referenced packages**: the list shows every package with the model's current references checked.

Add a reference when the compiler reports that a type of another package is unknown. Commit the changed descriptor
with the elements that need it.

### View Model Dependencies…

Shows a diagram with two branches: **References** (the packages the model references, from its descriptor) and
**Referenced by** (the models whose descriptors reference this model's package). Use it before you remove a reference
or move elements between packages. See [Models and Model Dependencies](Models-and-Model-Dependencies).

![Model dependencies](images/model-dependencies.png)

### Export Project… and Import Project…

Visual Studio's `.axpp` project export: a zip with the project, the model information and the project's elements.
**Import Project…** shows how many elements the file holds, whether the model exists (it is created if not) and how
many elements already exist, then offers **Import and overwrite** or **Import new only**. Useful to move a project
between environments without source control; with a repository, prefer Git. See
[Export and Import Projects](Export-and-Import-Projects).

## Versioning

There are three version numbers, used by different tools:

| Version | Where | Who sets it |
| --- | --- | --- |
| Model version | The model descriptor (major, minor, build, revision) | Created as 1.0.0.0 by **Create Model…**. F&O Studio has no command to change it. In pipelines, Microsoft's **Update Model Version** task stamps it (general practice). |
| Deployable package version | The package created by `RunPackageCreationAll.ps1` | You enter it in **Create Deployment Package…** (default `1.0.0.0`, format `n.n.n.n`), or the pipeline sets it. `xpp_package` defaults to `1.0.0.0` too. |
| UDE deploy package version | `fnomoduledefinition.json` in the zip uploaded by **Deploy Models to Environment** | Computed from the current time, as Visual Studio and pac compute it. The zip is always named `<Package>_1_0_0_1_managed.zip`. |

A common convention (general practice): the pipeline stamps the model versions and names the deployable package with
the build number (for example `ContosoFinOps-2026.11.25.3.zip`), and the release tag in Git points at the commit that
was built. That makes the package in LCS traceable back to the commit.

## Options and settings

No settings affect models or versions. The model folder is the custom metadata folder of the active configuration
(see [Select Environment](Select-Environment)).

## How it works

- Model commands: [src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts) (`createModel`,
  `updateModel`, `modelDependencies`) call the bridge actions `create_model`, `get_model`, `update_model` and
  `list_packages` of the metadata server, which use `IMetaModelService.CreateModel` / `UpdateModel`
  ([server/Ported/MetaModel/ModelService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/ModelService.cs)).
- Dependencies are read from the descriptors' `ModuleReferences` without the server.
- Deployable package: `RunPackageCreationAll.ps1` from `PackagesLocalDirectory\bin` with `-packageNames`,
  `-metadataDir`, `-modelDir`, `-binDir`, `-packageVersion` and `-outputDir`, run as a VS Code task
  (see [Create Deployment Package](Create-Deployment-Package)).
- UDE deploy package: [core/src/deploy.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/deploy.ts)
  (`moduleDefinition`, `packageVersion`, `zipName`).

## Limitations

- No command to change the model version or layer after creation, to rename a model or to move elements between models.
- **Create Model…** always creates a new package; adding a model to an existing package is not offered.
- Only custom models (in the custom metadata folder) can be changed.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| "A model named '...' already exists." | Model names are unique across all packages. | Choose another name. |
| "Unknown package(s): ..." | A referenced package is not in the metadata. | Pick packages from the list only. |
| "(model) is not one of your models." | **Update Model Parameters…** on a standard model. | Only custom models can be changed. |
| Build error: a type from another package is unknown | The model does not reference that package. | **Update Model Parameters…**, add the package, build again. |

## Related

- [Models and Model Dependencies](Models-and-Model-Dependencies)
- [Source Control for X++](Source-Control-for-XPP)
- [Create Deployment Package](Create-Deployment-Package)
- [Deploy to Environment](Deploy-to-Environment)
- [Export and Import Projects](Export-and-Import-Projects)
- [Build Automation and Pipelines](Build-Automation-and-Pipelines)
- [ALM Overview](ALM-Overview)
