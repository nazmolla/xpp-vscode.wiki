# Branching and Team Workflow

This page describes a branching model and a day-to-day workflow for a D365FO team that develops with F&O Studio, and
which F&O Studio features support each step. The branching model itself is general D365FO and Git practice: F&O Studio
does not create branches, enforce policies or merge. What it adds is branch-aware tooling: change marks and reviews
against a base branch, element history, a shared repository setup and shared Copilot rules.

## When to use it

- You agree on a branching model for a new D365FO team.
- You move a team from Visual Studio and TFVC or Git to VS Code and want to keep the same workflow.
- You want every developer's F&O Studio set up the same way.

## Before you start

- A Git repository with your packages and projects (see [Source Control for X++](Source-Control-for-XPP)).
- One development environment per developer: a unified developer environment (UDE) or a cloud-hosted / VHD
  environment. D365FO developers do not share a development environment, because each one builds and deploys its own
  packages.

## A branching model that works for D365FO (general practice)

D365FO code ships as whole packages: a deployable package carries the full compiled package, not a diff. That favours
a simple model with short-lived branches:

| Branch | Purpose | Built by |
| --- | --- | --- |
| `main` | Integrated code that builds and passes tests. Source of the deployable package for sandbox. | The team's build pipeline |
| `feature/<work item>-<short name>` | One work item or a small set; merged by pull request. | The developer (F&O Studio build), optionally a pull request build |
| `release/<version>` or tags | Optional: what went to production, for hotfixes. Many teams tag `main` instead. | The build pipeline |
| `hotfix/<work item>` | Optional: fix on top of the production release, merged back to `main`. | The build pipeline |

Rules most teams keep:

- **Small branches, merged often.** X++ elements are XML files; long branches produce merge conflicts in large XML
  files (forms, tables) that are hard to resolve.
- **One model per concern.** Changes in different models conflict less; models also define what deploys together (see
  [Models, Packages and Versioning](Models-Packages-and-Versioning)).
- **Pull requests with a build.** The pull request build compiles the whole package, so a change that compiles only on
  one developer's machine is caught.
- **Production comes from the pipeline**, never from a developer machine.

## Daily workflow with F&O Studio

1. **Start from the latest base.** Pull `main` and create your branch with VS Code's Source Control view or
   `git switch -c feature/4711-order-status`.
2. **Build after switching branches.** A branch switch changes element files on disk. Run **Build Model** (or
   **Build Project**) so the package's assemblies match the branch. On a UDE, the status bar then shows that the build is
   newer than the last deploy, and Run Tests and the debugger offer **Deploy First**. If designers still show content
   from the other branch, restart the X++ server from its status bar item.
3. **Work.** Create and change elements. The project view marks them **M**, **A**, **D** or **R** (see
   [Git Changes in the Project View](Git-Changes-in-the-Project-View)).
4. **Commit with the work item.** Run **Link Work Item…** before each commit, so the commit links to Azure Boards (see
   [Work Items and Pipelines](Work-Items-and-Pipelines)).
5. **Review before the pull request.** Run **Review My Changes** with base branch `main`. Fix Chain of Command wrappers
   that skip `next`, best practice errors and performance warnings. Copy the report into the pull request (see
   [Review My Changes](Review-My-Changes)).
6. **Deploy to your own environment and test.** On a UDE, **Deploy Models to Environment**, then **Run Tests** (see
   [Deploy to Environment](Deploy-to-Environment), [Run Tests](Run-Tests)). Or run **Pre-Deploy Checklist** to do the
   checks in one report.
7. **Push and open the pull request** on Azure Repos or GitHub. Run **Open Pipelines** to watch the pull request build.
8. **Review a colleague's pull request:** check out their branch, build, and run **Review My Changes** against `main`, or
   ask the **F&O Code Reviewer** agent (see [Scenario: Review a Pull Request](Scenario-Review-a-Pull-Request)).
9. **After the merge**, switch back to `main`, pull, delete the feature branch and build again.

## Settings and files to agree on in the team

| Item | Where | Effect |
| --- | --- | --- |
| `xpp.git.baseBranch` = `main` | Each developer's user settings, or the workspace settings of the open project | Change marks and Show Changed Elements include everything the branch changed since `main`. |
| `.xpp/workspace.json` | Repository | The packages **Open Team Repository…** links for every developer. Written the first time a developer runs it on the repository; commit it. |
| `.xpp/agent-rules.md` | The first workspace folder (the project folder when a project is open); commit it with the project | Team rules for Copilot: naming prefix, model, patterns, review steps. Created by **Create Team Rules for Copilot** (see [Team Rules](Team-Rules)). |
| `.gitignore` | Repository | Keeps build output out of commits (see [Source Control for X++](Source-Control-for-XPP)). |

Opening a project writes its VS Code workspace file into F&O Studio's own storage, not into the repository, so
per-developer project workspaces never show up as changes. The workspace file keeps settings you add to it.

## Merge conflicts in X++ metadata

Conflicts happen in the element XML files. General guidance:

- **Methods** are in `<Method>` nodes with the source in CDATA. Conflicts between different methods usually merge
  cleanly; conflicts in the same method are resolved like any code conflict.
- **Forms and tables** have long lists of controls or fields. Keep both sides' new nodes; avoid reordering nodes by
  hand.
- After resolving, build the model; the compiler reports errors in the merged elements. Then commit.
- Use **View History** on the element to compare versions as X++ code rather than XML (see
  [Element History](Element-History)), and **Compare Code…** / **Compare Metadata…** to compare two elements (see
  [Compare Code and Metadata](Compare-Code-and-Metadata)).

F&O Studio has no merge tool of its own. VS Code's merge editor works on the XML files.

## Working with Visual Studio users on the same repository

The repository layout, the `.rnrproj` format and the metadata are the same in Visual Studio and F&O Studio, so a team
can mix both:

- Projects created in either tool open in the other.
- F&O Studio saves elements through the same metadata API as Visual Studio, so files written by one are read by the
  other.
- Both use the same configuration of the machine (see [Visual Studio Side by Side](Visual-Studio-Side-by-Side)).

## Options and settings

| Setting | Default | Effect |
| --- | --- | --- |
| `xpp.git.baseBranch` | empty | Base branch for change marks, Show Changed Elements and the proposed value in Review My Changes. |

## Limitations

- F&O Studio does not create, switch, merge or delete branches; use VS Code's Git features or `git`.
- No branch policy or pull request integration: policies are set in Azure Repos or GitHub.
- The deployed-or-not state is per machine and per environment: it only knows deploys run from this machine.

## Related

- [ALM Overview](ALM-Overview)
- [Source Control for X++](Source-Control-for-XPP)
- [Git Changes in the Project View](Git-Changes-in-the-Project-View)
- [Review My Changes](Review-My-Changes)
- [Build Automation and Pipelines](Build-Automation-and-Pipelines)
- [Environments and Promotion](Environments-and-Promotion)
- [Scenario: Set Up ALM for a Team](Scenario-Set-Up-ALM-for-a-Team)
