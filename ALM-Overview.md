# ALM Overview

Application lifecycle management (ALM) for Dynamics 365 Finance & Operations covers how X++ changes move from a
developer's machine to production: source control, work items, reviews, builds, deployable packages and environments.
This page maps that lifecycle and shows, step by step, which parts F&O Studio covers and which parts stay with your
existing tools (Git, Azure DevOps or GitHub, Lifecycle Services, the Power Platform admin center). Read it before the
other ALM pages: they go deeper into each step.

## When to use it

- You set up a new team or project and want to know where F&O Studio fits in your ALM.
- You come from Visual Studio and want to know which ALM commands have an equivalent in VS Code.
- You need to explain to a project lead what the extension does and does not automate.

## The lifecycle at a glance

| Stage | General D365FO practice | What F&O Studio does |
| --- | --- | --- |
| Plan | Work items in Azure Boards (or GitHub issues) | **Link Work Itemâ€¦** puts the work item in the commit message, **Open Work Itemâ€¦** opens it in Azure Boards |
| Code | Models and projects in a Git (or TFVC) repository, one developer environment per developer | Element designers, code view, project view with Git change marks, **Open Team Repositoryâ€¦** links a repository's packages |
| Review | Pull requests in Azure Repos or GitHub | **Review My Changes**, **Show Changed Elements**, **View History**, the F&O Code Reviewer agent |
| Build | Developer builds; an automated build pipeline produces the deployable package | **Build Project**, **Build Model**, build tasks for `tasks.json`; **Open Pipelines** opens your pipelines in the browser |
| Package | Deployable package (zip) from the build pipeline or from Visual Studio | **Create Deployment Packageâ€¦** runs the same script Visual Studio runs |
| Deploy to dev | Visual Studio deploys to the unified developer environment | **Deploy Models to Environment** and **Synchronize Database**, through the environment's Dataverse |
| Test | SysTest in Visual Studio or in the pipeline | **Run Tests**, Test Explorer, **Pre-Deploy Checklist** |
| Promote | Sandbox and production through Lifecycle Services or the Power Platform admin center | Nothing: F&O Studio never deploys to sandbox or production |

The last column is the complete list. F&O Studio has no pipeline definitions, no pipeline runner, no branch policies and
no release management of its own. Everything in the "General D365FO practice" column that is not repeated in the last
column is done with Microsoft's or your hosting provider's tools.

## Before you start

- A D365FO development environment configured on the machine: a unified developer environment (UDE) connected with
  **Connect to Environmentâ€¦**, or a cloud-hosted or VHD environment (see
  [Connect to Environment](Connect-to-Environment) and [Cloud-Hosted and VHD Environments](Cloud-Hosted-and-VHD-Environments)).
- Git installed and on the `PATH`. Every Git feature of F&O Studio calls `git` directly.
- Your models in a Git repository. Azure DevOps (Azure Repos) and GitHub are recognized for the work item and pipeline
  links; any Git host works for change marks, history and review.

## How the pieces fit together

1. **Repository layout.** The team keeps each custom package (its models' metadata and the `Descriptor` folder) and the
   `.rnrproj` projects in one repository. See [Source Control for X++](Source-Control-for-XPP).
2. **Getting the code onto a machine.** A developer clones the repository and links its packages into the custom
   metadata folder of the active configuration. **Open Team Repositoryâ€¦** does this and builds the packages in
   dependency order. See [Open Team Repository](Open-Team-Repository).
3. **Working on a change.** The developer creates a branch, opens the project (**Open D365FO Projectâ€¦**) and edits.
   The project view marks every changed element with Git's letter (M, A, D, R). See
   [Git Changes in the Project View](Git-Changes-in-the-Project-View).
4. **Linking the work item.** **Link Work Itemâ€¦** adds `#123` (Azure Repos) or `AB#123` (GitHub repositories connected to
   Azure Boards) to the commit message in VS Code's Source Control view. See [Work Items and Pipelines](Work-Items-and-Pipelines).
5. **Reviewing.** **Review My Changes** lists the changed elements since the base branch, with a pull request summary,
   work items found in the commits, Chain of Command, best practice and performance findings. See
   [Review My Changes](Review-My-Changes).
6. **Deploying to the developer's own environment.** **Deploy Models to Environment** uploads the packages as built on
   this machine. See [Deploy to Environment](Deploy-to-Environment).
7. **Pull request and pipeline.** The developer pushes and creates the pull request with VS Code's Git tools or the
   hosting site. The team's build pipeline (general practice, not part of F&O Studio) compiles the models and produces
   the deployable package. **Open Pipelines** opens the pipeline list. See
   [Build Automation and Pipelines](Build-Automation-and-Pipelines).
8. **Promotion.** The package from the pipeline goes to sandbox and then production through Lifecycle Services or the
   Power Platform admin center. See [Environments and Promotion](Environments-and-Promotion).

## F&O Studio commands for ALM

All commands are in the command palette under the category "F&O Studio" and in the **Dynamics 365** view.

| Command | Where in the Dynamics 365 view | Page |
| --- | --- | --- |
| Open Team Repositoryâ€¦ | Model and project | [Open Team Repository](Open-Team-Repository) |
| Show Changed Elements | Model and project | [Show Changed Elements](Show-Changed-Elements) |
| Review My Changes | Build and check (also the project view's **Check** menu) | [Review My Changes](Review-My-Changes) |
| Pre-Deploy Checklist | Build and check (also the project view's **Check** menu) | [Pre-Deploy Checklist](Pre-Deploy-Checklist) |
| View History | Context menu of your elements, code view editor menu | [Element History](Element-History) |
| Link Work Itemâ€¦ | Deploy | [Work Items and Pipelines](Work-Items-and-Pipelines) |
| Open Work Itemâ€¦ | command palette only | [Work Items and Pipelines](Work-Items-and-Pipelines) |
| Open Pipelines | Deploy | [Work Items and Pipelines](Work-Items-and-Pipelines) |
| Create Deployment Packageâ€¦ | Deploy | [Create Deployment Package](Create-Deployment-Package) |
| Deploy Models to Environment | Deploy (labelled "Deploy Models to Online Environmentâ€¦") | [Deploy to Environment](Deploy-to-Environment) |
| Synchronize Database | Deploy | [Synchronize Database](Synchronize-Database) |
| Create Modelâ€¦, Update Model Parametersâ€¦, View Model Dependenciesâ€¦ | Create; Model and project | [Models, Packages and Versioning](Models-Packages-and-Versioning) |
| Export Projectâ€¦, Import Projectâ€¦ | Model and project | [Export and Import Projects](Export-and-Import-Projects) |
| Create Team Rules for Copilot | Copilot | [Team Rules](Team-Rules) |

Agents that support ALM work (pick them in the Copilot chat's agent picker): **F&O Code Reviewer** (reviews the branch
with `xpp_diff_changes`), **F&O Release Manager** (checks, change summary, `xpp_package`) and **F&O Release Notes**
(user-facing notes from the changes and linked work items). See [Copilot Agents](Copilot-Agents).

## Options and settings

| Setting | Default | Effect on ALM features |
| --- | --- | --- |
| `xpp.git.baseBranch` | empty | Branch your work is compared with (for example `main`). Show Changed Elements, Review My Changes and the change marks in the project view include what the current branch changed since it left this branch. Empty: only uncommitted changes. |
| `xpp.project` | empty | The D365FO project of the workspace, written by **Open D365FO Projectâ€¦** into the project's own workspace. |
| `xpp.build.crossReference` | `true` | Updates the cross-reference database while building. |
| `xpp.build.msbuildPath` | empty | MSBuild used for the C# projects the X++ project references, before X++ is compiled and before a deploy. |

## How it works

- Git features run the `git` command line from the extension
  ([src/changes.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/changes.ts),
  [src/devops.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/devops.ts),
  [src/history.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/history.ts)) and, for the agent tool
  `xpp_diff_changes`, from the metadata server
  ([server/Ported/Tools/ChangedElementsReport.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/ChangedElementsReport.cs)).
- Model folders are often junctions from the custom metadata folder into the repository. F&O Studio resolves the real
  path of each of your models before it asks Git, so the repository is found even when the workspace is not inside it.
- Azure DevOps and GitHub are recognized from the `origin` remote URL only. F&O Studio calls no Azure DevOps or GitHub
  API: it builds browser URLs and edits the commit message box.
- Deploy goes through the environment's Dataverse
  ([core/src/deploy.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/deploy.ts)); the deployable package
  is made by Microsoft's `RunPackageCreationAll.ps1` from `PackagesLocalDirectory\bin`
  ([src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts)).

## Limitations

- No build or release pipeline is created, run or monitored by F&O Studio. **Open Pipelines** only opens a web page.
- No Azure DevOps or GitHub sign-in, API call, pull request creation or work item query. Use VS Code's Git features,
  the GitHub Pull Requests extension, or the hosting site.
- TFVC is not supported; every source control feature needs Git.
- Deploy works only on unified developer environments. Sandbox and production deployments are out of scope.

## Related

- [Source Control for X++](Source-Control-for-XPP)
- [Branching and Team Workflow](Branching-and-Team-Workflow)
- [Azure DevOps and GitHub Integration](Azure-DevOps-and-GitHub-Integration)
- [Models, Packages and Versioning](Models-Packages-and-Versioning)
- [Scenario: Set Up ALM for a Team](Scenario-Set-Up-ALM-for-a-Team)
- [Scenario: From Work Item to Deployed Change](Scenario-From-Work-Item-to-Deployed-Change)
