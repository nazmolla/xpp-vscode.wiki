# Source Control for X++

X++ source is metadata: every element (class, table, form, EDT...) is one XML file in its model folder, and each
package has a `Descriptor` folder that describes its models. Putting D365FO code under source control means putting
those folders, and the `.rnrproj` projects, in a repository, and keeping build output out of it. This page explains the
layout, what to commit and what to ignore, and how F&O Studio finds the repository of your models, even when the model
folders are links from the custom metadata folder into the repository. Visual Studio teams use the same layout, so a
repository works in both.

## When to use it

- You put a new model under source control.
- You set up the `.gitignore` of a D365FO repository.
- F&O Studio does not show change marks, history or review results and you want to know why.

## Before you start

- Git installed and on the `PATH`. F&O Studio supports Git only (no TFVC).
- Your custom models in the custom metadata folder of the active configuration (the `ModelStoreFolder` of the
  configuration, for example `C:\CustomXppMetadata...` on a UDE or `K:\AosService\PackagesLocalDirectory` on a
  cloud-hosted environment).

## How X++ metadata is laid out on disk

A package folder in the metadata folder looks like this (package `ContosoExtensions` with one model of the same name):

```text
<custom metadata folder>\
  ContosoExtensions\                 <- package folder
    Descriptor\
      ContosoExtensions.xml          <- model descriptor: name, layer, publisher, version, referenced packages
    ContosoExtensions\               <- model folder
      AxClass\
        ContosoOrderService.xml
        SalesFormLetter_Contoso_Extension.xml
      AxTable\
        ContosoOrderStatus.xml
      AxTableExtension\
        CustTable.ContosoExtensions.xml
      AxEdt\
      AxEnum\
      AxForm\
      AxLabelFile\
        ContosoLabels_en-US.xml
        LabelResources\
          en-US\
            ContosoLabels.en-US.label.txt
      ...
    bin\                             <- build output (Dynamics.AX.ContosoExtensions.dll, .netmodule, PDBs)
    BuildLogs\                       <- F&O Studio's build logs (xppc, LabelC, reportsc, xppbp)
    Resources\                       <- compiled labels (LabelC output)
    Reports\                         <- compiled reports (.rdl, reportsc output)
```

Each element is one file `<model folder>\<AxType>\<Name>.xml`. F&O Studio relies on this rule: a changed file
`AxClass/ContosoOrderService.xml` under a model folder is the class `ContosoOrderService`. Files elsewhere in the model
(for example label text files) are not reported as elements.

The project (`.rnrproj`) lives in its own folder, usually next to the metadata in the repository. A project created
with **Create D365FO Project…** also gets a `.slnx` solution file, as Visual Studio creates it.

## What to commit

| Commit | Why |
| --- | --- |
| `<Package>\Descriptor\*.xml` | The model definition; without it the package is not a package. **Open Team Repository…** finds packages by this folder. |
| `<Package>\<Model>\Ax*\*.xml` | The elements: the X++ source and metadata. |
| `<Package>\<Model>\AxLabelFile\...` | Label files and their `LabelResources\<language>\*.label.txt` texts. |
| Project folders: `*.rnrproj`, `*.slnx` / `*.sln` | Projects open in F&O Studio and Visual Studio. |
| C# projects the X++ project references | Their sources and `.csproj`; F&O Studio builds them and copies their output into the package `bin` before X++ is compiled. |
| `.xpp\workspace.json` | Written by **Open Team Repository…**: the package folders to link, so the next developer gets the same set. |
| `.xpp\agent-rules.md` | The team's rules for Copilot (see [Team Rules](Team-Rules)). |

## What to ignore

Build output is created on every machine and differs between builds. The following `.gitignore` is general D365FO
practice, adapted to the folders F&O Studio's build writes; adjust the paths to your repository layout.

```gitignore
# Build output inside each package folder
**/bin/
**/BuildLogs/
**/Resources/
**/Reports/
**/XppMetadata/

# C# and Visual Studio leftovers
**/obj/
.vs/
*.user

# Build result files Visual Studio writes into the package folder
BuildProjectResult.*
BuildModelResult.*
```

Notes:

- `Resources` and `Reports` at the package level are compiler output. The label sources are under the model's
  `AxLabelFile` folder, and the report sources are `AxReport\*.xml` elements; both are committed.
- If your C# projects keep assemblies in a `bin` folder on purpose (for example a reference assembly checked in),
  narrow the `bin` rule instead of ignoring every `bin` folder.
- F&O Studio does not create or change `.gitignore` files. The rules above are a starting point, not something the
  extension enforces.

The same files are kept out of deployments: F&O Studio's deploy skips the package's `BuildLogs` folder, the
`BuildProjectResult` / `BuildModelResult` log files and `.delete` files when it zips a package
([core/src/deploy.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/deploy.ts)).

## Repository layouts

Two layouts are common. Both work with F&O Studio.

**1. Repository holds the package folders, linked into the metadata folder (recommended for teams).**

```text
C:\Repos\ContosoFinOps\
  .xpp\workspace.json
  .xpp\agent-rules.md
  Metadata\
    ContosoExtensions\               <- package folder (Descriptor + model)
    ContosoIntegration\
  Projects\
    ContosoExtensions\ContosoExtensions.rnrproj
```

Each package folder is linked into the custom metadata folder with a directory junction
(`<custom metadata folder>\ContosoExtensions` -> `C:\Repos\ContosoFinOps\Metadata\ContosoExtensions`). This is how
teams set up Visual Studio, and it is what **Open Team Repository…** does for you. Packages linked this way are listed,
built and offered for deploy like any other package in the folder.

**2. The repository is inside the metadata folder.** On cloud-hosted environments some teams map the repository to
`PackagesLocalDirectory` directly. Git then sees the package folders without links. This also works: F&O Studio only
needs each model folder to be inside a Git working tree.

## How F&O Studio finds the repository

F&O Studio never asks you for a repository path. It finds it from your models:

1. It lists your custom models (the models in the custom metadata folder).
2. For each model it resolves the **real path** of the model folder (`fs.realpath`), so a junction into the repository
   becomes the path inside the repository.
3. It runs `git rev-parse --show-toplevel` in that folder. A model folder that is not in a Git working tree is skipped.
4. It computes the model's path inside the repository and filters Git's output to files under it.

Each model is handled separately, so models in different repositories work at the same time. The work item and
pipeline commands look first at the workspace folders and then at your models' real folders, and use the first one
that is in a Git repository (see [Azure DevOps and GitHub Integration](Azure-DevOps-and-GitHub-Integration)).

## What source control gives you in F&O Studio

| Feature | What it uses |
| --- | --- |
| Change marks in the project view and on code view tabs | `git status` and, with a base branch, `git diff --name-status` ([Git Changes in the Project View](Git-Changes-in-the-Project-View)) |
| **Show Changed Elements** | The same list, in a quick pick ([Show Changed Elements](Show-Changed-Elements)) |
| **Review My Changes** | The same list, plus checks on each element ([Review My Changes](Review-My-Changes)) |
| **View History** | `git log` of the element's XML file and diffs of its code or metadata ([Element History](Element-History)) |
| `xpp_diff_changes` agent tool | The same list for Copilot ([Agent Tools: Build and Data](Agent-Tools-Build-and-Data)) |
| **Link Work Item…**, **Open Work Item…**, **Open Pipelines** | The `origin` remote URL ([Work Items and Pipelines](Work-Items-and-Pipelines)) |

Commits, branches, pushes, pulls and merges are done with VS Code's own Source Control view or the `git` command line.
F&O Studio does not replace them.

## Metadata changes and Git

- Designers and agent tools save elements through Microsoft's metadata API, which rewrites the element's XML file.
  Git sees that file as modified; the project view marks it with `M`.
- A new element is a new, untracked file; it shows as `A` (added) even before you stage it.
- Deleting an element removes its file; it shows as `D` in the lists, and cannot be opened from them.
- Renaming an element produces a delete and an add, or `R` when Git detects the rename.
- The `.rnrproj` file changes when you add or exclude project items. It is not an element, so it shows in VS Code's
  Source Control view but not in F&O Studio's change lists.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| "No changed elements in your models (they must be in a Git repository)." | No custom model folder resolves to a Git working tree. | Check that the model folder (or the folder its junction points to) is inside a cloned repository: run `git rev-parse --show-toplevel` in it. |
| Changes in the repository are not listed | The files are not under a model folder in the `<AxType>\<Name>.xml` form (for example label text files, descriptors, projects). | Expected: only element files are listed. Use VS Code's Source Control view for the other files. |
| A package from the repository is missing in the Application Explorer | The package is not linked into the custom metadata folder. | Run **Open Team Repository…** and pick the folder, or create the junction yourself and run **Refresh Application Explorer**. |
| Build output shows up as changes in VS Code's Source Control view | No `.gitignore` for `bin`, `BuildLogs`, `Resources`, `Reports`. | Add the rules above and remove the files from the index (`git rm -r --cached`). |

## Related

- [ALM Overview](ALM-Overview)
- [Open Team Repository](Open-Team-Repository)
- [Git Changes in the Project View](Git-Changes-in-the-Project-View)
- [Models, Packages and Versioning](Models-Packages-and-Versioning)
- [D365FO Projects](D365FO-Projects)
- [Branching and Team Workflow](Branching-and-Team-Workflow)
