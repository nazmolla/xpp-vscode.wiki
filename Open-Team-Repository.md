# Open Team Repository

**Open Team Repository…** gets a new developer from "here is our Git repository" to "everything is built and the project is open" in one command. It clones a repository (or uses a folder already on the machine), finds the D365FO packages in it, links them into your custom metadata folder with directory junctions, builds them in dependency order and opens the repository's project. It automates what teams usually do by hand for Visual Studio: create junctions from `PackagesLocalDirectory` (or the custom metadata folder) to the packages in the source-controlled folder.

This feature is a *preview*: it has not been verified on a real team repository yet.

## When to use it

- You join a team and need its models on your machine.
- You set up a new environment or machine and want the team's packages linked and built.
- You cloned the repository yourself and now want the packages linked and built.

## Before you start

- An active environment: a unified developer environment connected with [Connect to Environment](Connect-to-Environment), or a cloud-hosted or VHD environment ([Cloud-Hosted and VHD Environments](Cloud-Hosted-and-VHD-Environments)). The packages are linked into its custom metadata folder (`ModelStoreFolder`).
- For cloning: VS Code's Git extension and access to the repository. The clone uses VS Code's Git sign-in.
- The repository holds package folders in the usual layout: `<Package>\Descriptor\<Model>.xml`, plus the element folders (`AxClass`, `AxTable`...). A typical layout is `Metadata\<Package>\...`.

## How to use it

1. Run **F&O Studio: Open Team Repository…** from the Command Palette, or from the Dynamics 365 view: **Model and project** > **Open Team Repository…**.
2. Choose the source:
   - **Clone a Repository…**: enter the URL (`https://...` or `git@...`; the placeholder shows an Azure DevOps URL such as `https://dev.azure.com/org/project/_git/repo`), then pick the parent folder and click **Clone Here**. VS Code's Git extension clones the repository and returns the new folder.
   - **Use a Folder Already on This Machine…**: pick the repository folder and click **Use Repository**.
3. A multi-select list titled **Packages to link into <custom metadata folder>** shows the packages found. Each shows its name and its path in the repository. All are checked; uncheck the ones you do not want.
4. F&O Studio links each package, refreshes the Application Explorer and builds the packages in dependency order. A cancellable notification **Building the team's packages** shows `<package> (n/m)`. Build output goes to **X++ Build** and errors to the Problems view, as for [Build Project and Model](Build-Project-and-Model).
5. A summary appears, for example "Linked 3 package(s) into C:\CustomXppMetadata...; all built." or "...; build failed for ContosoExtensions (see Problems).", with buttons:
   - UDE: **Deploy** ([Deploy to Environment](Deploy-to-Environment)) and **Synchronize Database** ([Synchronize Database](Synchronize-Database)).
   - Cloud-hosted or VHD: **Synchronize Database**.
6. If the repository contains `.rnrproj` projects, F&O Studio opens one: the only one directly, or the one you pick from **Open a project of the repository** (up to 20 are listed).

### Example

A repository with this layout:

```text
contoso-fno/
  .xpp/workspace.json
  Metadata/
    ContosoCore/
      Descriptor/ContosoCore.xml
      ContosoCore/AxClass/...
    ContosoExtensions/
      Descriptor/ContosoExtensions.xml      (references ContosoCore and ApplicationSuite)
      ContosoExtensions/AxClass/...
  Projects/
    ContosoExtensions/ContosoExtensions.rnrproj
```

Open Team Repository links `C:\CustomXppMetadata...\ContosoCore` and `...\ContosoExtensions` to the two folders, builds `ContosoCore` first and `ContosoExtensions` second (its descriptor references `ContosoCore`; `ApplicationSuite` is a standard package and is already built), then opens `ContosoExtensions.rnrproj`.

## The .xpp/workspace.json file

The first time packages are linked from a repository, F&O Studio writes `.xpp/workspace.json` at the repository root with the packages you chose, as paths relative to the root:

```json
{
  "packages": [
    "Metadata/ContosoCore",
    "Metadata/ContosoExtensions"
  ]
}
```

Commit it. The next developer who opens the repository gets exactly these packages offered, instead of a search. The file is never overwritten once it exists; edit it by hand when the team adds a package.

## Options and settings

There are no settings specific to this command. The build uses the build settings (for example `xpp.build.msbuildPath` for C# references, `xpp.build.restartLocalAos` on cloud-hosted and VHD environments); see [Settings Reference](Settings-Reference).

## How it works

The command is in [src/teamRepository.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/teamRepository.ts).

### Finding packages

1. If `.xpp/workspace.json` lists packages, those folders are used (only folders inside the repository that exist).
2. Otherwise the repository is searched up to 4 levels deep for folders that contain a `Descriptor` folder. Folders starting with `.`, and `node_modules`, `bin` and `obj`, are skipped. The search does not go below a package folder.
3. For each package, the model descriptors (`Descriptor\*.xml`) are read and the package names in `<ModuleReferences>` are collected.

If no package is found: "No D365FO packages found in <folder> (folders with a Descriptor folder holding model descriptors)."

### Linking

For each chosen package, a directory junction `<custom metadata folder>\<package name>` → `<repository>\...\<package>` is created. If something with that name already exists:

- a junction to the same repository folder is left as it is;
- anything else (a real folder, or a link to another place) is left untouched, and the summary says "<package>: <path> already exists and is not a link to this repository; it was left as it is."

Junctions do not need administrator rights. Because the files stay in the repository folder, every change you make in F&O Studio (or Visual Studio) shows up in Git.

### Build order

The chosen packages are sorted so that referenced packages come first. References to packages outside the repository (standard packages) are ignored because they are already built. Cycles do not loop. Each package is built with the same build as **Build Models…**; a failed build is recorded and the next package is still built. Cancel stops the build; the remaining packages are not built.

## Limitations

- Preview; not verified on a real team repository.
- Does not create branches, pull or switch branches. Use VS Code's Git features or [Branching and Team Workflow](Branching-and-Team-Workflow).
- Existing folders with the package's name in the metadata folder are not replaced. Remove them yourself if they are old copies.
- `.xpp/workspace.json` is written only once; it is not updated when you later choose other packages.
- Only up to 20 projects are listed.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "An https:// or git@ URL." | The URL does not start with `https://` or `git@` | Enter the clone URL from Azure DevOps or GitHub. |
| "No D365FO packages found in ..." | No `Descriptor` folder within 4 levels, or `.xpp/workspace.json` lists paths that do not exist | Check the layout; fix or remove `.xpp/workspace.json`. |
| "... already exists and is not a link to this repository; it was left as it is." | A folder or another junction with the package name is in the metadata folder | Rename or delete it (keep a copy), then run the command again. |
| "build failed for ... (see Problems)" | Compile errors, or a package depends on another that is not linked | Fix the errors, or link the missing package; build again with **Build Models…**. |
| "No active D365FO configuration found..." | No environment on this machine | Run **Connect to Environment…** first. |

## Related

- [Source Control for X++](Source-Control-for-XPP)
- [Branching and Team Workflow](Branching-and-Team-Workflow)
- [Build Project and Model](Build-Project-and-Model)
- [D365FO Projects](D365FO-Projects)
- [Models and Model Dependencies](Models-and-Model-Dependencies)
- [Scenario: Onboard to an Existing Codebase](Scenario-Onboard-to-an-Existing-Codebase)
- [Scenario: Set Up ALM for a Team](Scenario-Set-Up-ALM-for-a-Team)
- [Scenario: Set Up a New Developer Machine](Scenario-Set-Up-a-New-Developer-Machine)
