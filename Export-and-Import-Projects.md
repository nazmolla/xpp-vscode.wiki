# Export and Import Projects

**Export Project…** packs the open D365FO project and the metadata of its elements into an `.axpp` file. **Import Project…** unpacks an `.axpp` into your model and writes its project file. The format is the one Visual Studio's **Dynamics 365 > Import/Export project** uses, so `.axpp` files move freely between Visual Studio and VS Code.

## When to use it

- Hand a set of elements to someone who has no access to your source control: a colleague, a partner, support.
- Move a prototype from one development machine (or environment version) to another.
- Bring in an `.axpp` that someone exported from Visual Studio.
- Keep a snapshot of a project's elements outside Git.

For day-to-day teamwork, use source control instead ([Source Control for X++](Source-Control-for-XPP)); for deployment, build a deployable package ([Create Deployment Package](Create-Deployment-Package)). An `.axpp` holds metadata (source), not compiled code.

## Before you start

- Export: an open D365FO project ([D365FO Projects](D365FO-Projects)) whose elements are in your custom metadata folder.
- Import: an environment with metadata on this machine. The model in the `.axpp` must be one of your models, or not exist yet (F&O Studio then creates it).
- Both run in the F&O Studio metadata server.

## How to use it

### Where to find it

| Place | How |
|---|---|
| Dynamics 365 view | **Model and project** > **Export Project…** / **Import Project…** |
| Command Palette | **F&O Studio: Export Project…** / **F&O Studio: Import Project…** |

### Export a project

1. Open the project you want to export.
2. Run **Export Project…**. Without an open project you get *Select a D365FO project first (F&O Studio: Open D365FO Project).*
3. In the save dialog (**Export project <name>**, file type *Dynamics 365 project export*), keep the default `<project folder>\<project>.axpp` or choose another place.
4. F&O Studio writes the file and shows, for example, *Exported 6 element(s) of model ContosoExtensions to C:\Exports\ContosoProject.axpp.*
5. Elements listed in the project whose metadata file is missing are skipped and named: *Not found (skipped): AxClass\ContosoOldHelper.*

### Import a project

1. Run **Import Project…** and pick an `.axpp` file.
2. F&O Studio reads the file first and shows a summary, for example:
   *ContosoProject: 6 element(s) for model ContosoExtensions (the model will be created). 2 already exist.*
3. Choose:
   - **Import** — when none of the elements exist yet;
   - **Import and overwrite** — replace the elements that already exist with the ones in the file;
   - **Import new only** — import only the elements that do not exist; existing ones are kept.
4. Pick the **Folder for the project** (button **Import here**). The project file goes to `<folder>\<project name>\<project>.rnrproj`.
5. F&O Studio imports the elements, writes the project file, refreshes the Application Explorer and the project view, and shows *Imported 6 element(s) into model ContosoExtensions.* (plus *Kept existing: …* when you chose **Import new only**).
6. Click **Open This Project** in the message to open the imported project's workspace.

Then build the project ([Build Project and Model](Build-Project-and-Model)): an import writes metadata only.

## The .axpp format

An `.axpp` is a ZIP file. F&O Studio writes and reads the same entries as Visual Studio:

| Entry | Content |
|---|---|
| `Project\<Project>.rnrproj` | The project file, unchanged |
| `Model\<Model>.xml` | The model's `ModelInfo` (name, display name, publisher, layer, version, module references...), serialized with the .NET `DataContractSerializer` |
| `ProjectItem\<Model>\<AxType>\<Name>.xml` | One entry per project element: its metadata file |
| `ProjectItem\<Model>\AxLabelFile\LabelResources\<lang>\<Id>.<lang>.label.txt` | Label texts of an exported label file |
| `ProjectItem\<Model>\AxResource\ResourceContent\<Name>.*` | Content of an exported resource |
| `BA6BECB9-70B9-4E31-BD29-1A3725A0BA4F.xml` | The package descriptor: `PackageVersion` 1.1 and a `ContentResourceDictionary` that maps each label file or resource entry to its content entry |

Example of the entries for a small project:

```
Project\ContosoProject.rnrproj
Model\ContosoExtensions.xml
ProjectItem\ContosoExtensions\AxClass\ContosoOrderStatusService.xml
ProjectItem\ContosoExtensions\AxEnum\ContosoOrderStatus.xml
ProjectItem\ContosoExtensions\AxTableExtension\CustTable.ContosoExtensions.xml
ProjectItem\ContosoExtensions\AxLabelFile\ContosoLabels_en-US.xml
ProjectItem\ContosoExtensions\AxLabelFile\LabelResources\en-US\ContosoLabels.en-US.label.txt
BA6BECB9-70B9-4E31-BD29-1A3725A0BA4F.xml
```

## What export includes

- Every `Content` item of the `.rnrproj` of the form `<AxType>\<Name>` (items with a `DependentUpon` are left out), read from `<custom metadata folder>\<package>\<model>\<AxType>\<Name>.xml`.
- For a label file `<Id>_<lang>` (for example `ContosoLabels_en-US`), its `.label.txt` file for that language.
- For a resource, its files in `AxResource\ResourceContent`.
- The model's descriptor information (`Model\<Model>.xml`).

Not included: compiled binaries, referenced C# projects and assemblies (the `.rnrproj` keeps the reference items, but not the files), and elements that are not in the project.

## What import does

1. Reads `Model\<Model>.xml`. If no model of that name exists, it creates it with the archived `ModelInfo` (through the metadata API) and reloads the metadata.
2. Stops with *Model <name> is not one of your models; importing into it is not allowed.* if the model exists and is a standard model.
3. Extracts each `ProjectItem\<Model>\<AxType>\<Name>.xml` to `<custom metadata folder>\<package>\<model>\<AxType>\<Name>.xml`, skipping existing files unless you chose to overwrite. Read-only flags on existing files are cleared first.
4. Extracts the label and resource content that the descriptor maps to each element, into the target model's folder.
5. Writes the `.rnrproj` to `<folder>\<project name>\`. An existing project file there is overwritten.
6. Reloads the metadata and clears the caches.

Every extracted path is checked to stay inside the target folder; an entry that would land outside it stops the import (*Entry is outside the target folder: …*).

## Options and settings

Export and import have no settings.

## How it works

- Commands: `exportProject` and `importProject` in [src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts).
- Server: `ProjectPackageService` in [server/Ported/MetaModel/ProjectPackageService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/ProjectPackageService.cs), bridge actions `export_project` (`projectFile`, `outputFile`), `inspect_project_package` (`file`: project, model, whether the model exists, and each element with whether it exists) and `import_project` (`file`, `targetFolder`, `overwrite`). The format follows Visual Studio's `ProjectExporter` / `ProjectImporter` (descriptor namespace `Microsoft.Dynamics.Framework.Tools.ProjectSystem.ExportImport`).
- Element files are extracted as they are in the archive; F&O Studio does not convert them. A missing model is created with `IMetaModelService.CreateModel` of Microsoft's metadata API.

## Limitations

- Export works on the open project only.
- Import always targets the model named in the file. It cannot rename the model or import into a different model.
- Import does not merge into an existing project file; it writes the project file from the archive.
- Elements that are not in your custom metadata folder (for example standard elements listed by mistake in the project) are not exported.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *Select a D365FO project first (F&O Studio: Open D365FO Project).* | No project open | Open the project, then export |
| *The project's model '…' was not found.* | The `<Model>` of the `.rnrproj` is not in the active configuration | Select the right environment, or fix the project's model |
| *Not found (skipped): …* after export | Project items without a metadata file in your model | Remove them from the project, or restore the files |
| *Not a Dynamics 365 project export (.axpp).* | The ZIP has no `Project\` or `Model\` entry | Use a file exported by Visual Studio or F&O Studio |
| *Can't read <file>: …* | The file is damaged or not a ZIP | Export it again |
| *Model … is not one of your models; importing into it is not allowed.* | The archive's model is a standard model on this machine | Import on a machine where that model is yours, or move the elements into your model by hand |
| *Could not create model ….* | The metadata API refused the archived model | Check the custom metadata folder and the server log ([Troubleshooting](Troubleshooting)) |

## Related

- [D365FO Projects](D365FO-Projects)
- [Models and Model Dependencies](Models-and-Model-Dependencies)
- [Create Deployment Package](Create-Deployment-Package)
- [Source Control for X++](Source-Control-for-XPP)
- [Compared with Visual Studio](Compared-with-Visual-Studio)
