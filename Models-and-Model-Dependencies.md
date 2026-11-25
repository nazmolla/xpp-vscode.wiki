# Models and Model Dependencies

A model is the unit your elements belong to; a package (module) holds one or more models and is what xppc compiles into one assembly. F&O Studio covers Visual Studio's **Dynamics 365 > Model Management**: **Create Model…**, **Update Model Parameters…** and **View Model Dependencies…**. They read and write the model descriptor through Microsoft's metadata API, so Visual Studio sees the same models.

![Dependencies of a model: the packages it references](images/model-dependencies.png)

## When to use it

- You start a new customization or ISV solution and need a model of your own.
- The compiler cannot find a standard type (`CustTable`, `SalesFormLetter`, `LedgerJournalTable`) because your model does not reference its package.
- You want to know which packages your model depends on, or which models depend on yours, before you remove a reference or move code.
- You need to rename a model's display name or update its description.

## Before you start

- An environment with metadata on this machine ([Connect to Environment](Connect-to-Environment)).
- Create and update work only on **your own models**: models in the custom metadata folder (`ModelStoreFolder`). On cloud-hosted and VHD environments, where all packages share one folder, a package counts as standard when all its models have a publisher that starts with `Microsoft`.
- No project is needed.

## Models in the Application Explorer

The [Application Explorer](Application-Explorer)'s model view (**Switch to Model View (Elements by Model)**) lists every model by display name, your own models first with a package icon. The tooltip shows the display name, model name, package and folder. Right-click a model node for:

| Action | Shown on |
|---|---|
| **Update Model Parameters…** | Your own models |
| **View Model Dependencies…** | All models |
| **Upgrade Readiness** | Your own models ([Upgrade Readiness](Upgrade-Readiness)) |
| **Standard Code Drift of Wrapped Methods…** | Your own models ([Standard Code Drift](Standard-Code-Drift)) |

The commands are also in the **Dynamics 365** view: **Create** > **Create Model…**, and **Model and project** > **Update Model Parameters…**, **View Model Dependencies…** and **Refresh Models**. All three are in the Command Palette under **F&O Studio**.

## How to use it

### Create a model

1. Run **Create Model…**.
2. **Create model (1/4)** — the model name: letters, digits and underscores, starting with a letter. Example: `ContosoExtensions`.
3. **Create model (2/4)** — the publisher, for example `Contoso`. It may be empty.
4. **Create model (3/4): layer** — `USR`, `CUS`, `VAR` or `ISV`.
5. **Create model (4/4): referenced packages** — a multi-select list of all packages, each with the display names of its models. `ApplicationPlatform`, `ApplicationFoundation` and `ApplicationSuite` are preselected. Pick every package whose elements your code uses or extends.
6. F&O Studio creates the model and shows *Created model ContosoExtensions in package ContosoExtensions. Create a project for it with F&O Studio: Create D365FO Project, or add objects to it from the agent tools.*

The new model:

| Property | Value |
|---|---|
| Name, package (module) | The name you entered; the model gets its own new package |
| Display name | The name |
| Publisher, layer | As entered |
| Version | 1.0.0.0 |
| Customization | Allow |
| Module references | The packages you picked |
| Folder | `<custom metadata folder>\<Name>\<Name>`, with the descriptor in `<custom metadata folder>\<Name>\Descriptor\<Name>.xml` |

Next: [create a project for it](D365FO-Projects) and build once so the package exists for deployment.

### Update model parameters

1. Right-click your model in the model view and choose **Update Model Parameters…**, or run the command and pick one of your models.
2. **<model>: display name** — change or keep it.
3. **<model>: description** — change or keep it.
4. **<model>: referenced packages** — the package list with the current references checked. Check the packages to add, uncheck those to remove.
5. F&O Studio saves the descriptor and shows *Updated model <name>.*

The publisher, layer and version are not changed by this command. A standard model gives *<model> is not one of your models.*

Adding a package reference is the fix when the build reports that a type from another package is unknown. Removing one fails the build if your code still uses that package; check with **View Model Dependencies…** and [Find All References](Find-All-References) first.

### View model dependencies

1. Right-click any model and choose **View Model Dependencies…**, or run the command and pick a model.
2. A panel titled **Dependencies of <display name> [<name>], package <package>** opens with two groups:
   - **References (n)** — the packages the model references (outgoing), each marked `package`;
   - **Referenced by (n)** — the models whose package references this model's package (incoming), with their model names.
3. Like the other diagram panels, it can be exported as Mermaid ([Hierarchy and Reference Diagrams](Hierarchy-and-Reference-Diagrams)).

Example: for `ApplicationSuite` (display name **Application Suite**, folder `Foundation`), **Referenced by** lists every model that builds on top of it, standard and yours. For your model `ContosoExtensions`, **References** typically lists `ApplicationPlatform`, `ApplicationFoundation`, `ApplicationSuite` and whatever else you picked.

### Refresh

**Refresh Models** (Dynamics 365 view) and **Refresh Application Explorer** read the model list from disk again, for example after Visual Studio or a Git pull added a model.

## Options and settings

Model management has no settings. The models come from the active configuration; see [Select Environment](Select-Environment).

## How it works

- Commands: `createModel`, `updateModel` and `modelDependencies` in [src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts).
- **Create** and **update** go to the metadata server (bridge actions `create_model`, `update_model`, `get_model`, `list_packages`), implemented by `ModelService` in [server/Ported/MetaModel/ModelService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/ModelService.cs). It builds a `ModelInfo` and calls `IMetaModelService.CreateModel` or `UpdateModel` of Microsoft's metadata API, the same calls Visual Studio's model wizard makes. The disk provider writes the descriptor in the custom metadata folder. The server checks the name, that no model of that name exists, the layer, and that every referenced package exists (*Unknown package(s): …*). After a change it reloads the metadata so the new model is visible at once.
- `update_model` refuses models that are not yours: *Only your own models can be changed.*
- **View Model Dependencies…** does not call the server. It reads `<ModuleReferences>` from each model's descriptor file (`<package>\Descriptor\<Model>.xml`) and shows the result with the diagram panel of [src/diagrams.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/diagrams.ts).
- Whether a model is yours: in the Application Explorer by the folder it is in (see [Application Explorer](Application-Explorer#how-it-works)); for write checks on the server by the same rule (`IsCustomModel`). Writes to standard models are refused everywhere ([Security Model](Security-Model)).
- For agents, `xpp_list_models` and `xpp_get_model_info` return the models, their layer, version and dependencies ([Agent Tools: Metadata](Agent-Tools-Metadata)).

## Limitations

- Create Model always creates a new package with the model's name. Adding a model to an existing package (the old overlayering setup) is not offered.
- The layer list offers `USR`, `CUS`, `VAR` and `ISV`.
- Update Model Parameters does not change the publisher, layer, version or model name.
- Models are not deleted from F&O Studio. Remove a model's folders yourself, or use Microsoft's tooling.
- View Model Dependencies shows direct references only, not the full transitive chain.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *A model named '…' already exists.* | The name is taken (also by a standard model) | Choose another name |
| *Unknown package(s): …* | A referenced package is not in the active configuration | Pick packages from the list only |
| *<model> is not one of your models.* | Update on a standard model | Update your own model |
| Build error: a standard type is not found | Your model does not reference its package | **Update Model Parameters…** and add the package |
| A new model does not appear | The model list is cached | **Refresh Models** |
| **Create D365FO Project…** says no custom model exists | No model of yours in this configuration | **Create Model…** first |

## Related

- [D365FO Projects](D365FO-Projects)
- [Application Explorer](Application-Explorer)
- [Models, Packages and Versioning](Models-Packages-and-Versioning)
- [Build Project and Model](Build-Project-and-Model)
- [Upgrade Readiness](Upgrade-Readiness)
- [Create Deployment Package](Create-Deployment-Package)
- [Scenario: Set Up a New Developer Machine](Scenario-Set-Up-a-New-Developer-Machine)
