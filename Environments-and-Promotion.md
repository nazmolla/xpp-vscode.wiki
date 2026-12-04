# Environments and Promotion

A D365FO change passes through several environments: the developer's own development environment, then usually a
build environment or pipeline, a sandbox (test, UAT), and finally production. Promotion between them is done with
deployable packages through Lifecycle Services (LCS) or, for unified environments, the Power Platform admin center. F&O
Studio works with development environments only: it builds, deploys and synchronizes on the environment you develop
against, and helps you check a change before it leaves your machine. This page describes the environment types, what
F&O Studio does in each, and where its job ends.

## When to use it

- You plan the environments of a project and want to know which ones F&O Studio is used with.
- You want to know how a change moves from your UDE to a sandbox.
- You wonder why there is no "deploy to sandbox" command.

## Environment types and F&O Studio

| Environment | What it is | F&O Studio |
| --- | --- | --- |
| Unified developer environment (UDE) | A Power Platform hosted environment with Finance and Operations, one per developer. Code is built on the developer's machine and deployed to the environment. | Full support: build locally, **Deploy Models to Environment**, **Synchronize Database**, **Run Tests**, debugger, database access. |
| Cloud-hosted environment (CHE) | An LCS-deployed VM in your Azure subscription with the AOS, database and Visual Studio on the same machine. | Supported on the VM: build, local database sync (**Synchronize Database** runs SyncEngine; **Synchronize Table(s) with the Database** syncs only chosen tables), debugger (preview). Nothing to deploy: the local AOS runs what was built. |
| VHD (local VM) | The downloadable development VM. | Same as cloud-hosted. |
| Build environment / pipeline | Builds the deployable package from the repository. | Not used; see [Build Automation and Pipelines](Build-Automation-and-Pipelines). |
| Sandbox (tier 2+) | Test and UAT, Microsoft-managed. | Not deployed to by F&O Studio. Functional agents can look at it through the Dynamics 365 ERP MCP server when you connect it; their rules allow changes only with your permission and never in production. |
| Production | Microsoft-managed. | Never deployed to by F&O Studio. |

See [Connect to Environment](Connect-to-Environment), [Select Environment](Select-Environment) and
[Cloud-Hosted and VHD Environments](Cloud-Hosted-and-VHD-Environments) for setting up development environments.

## Before you start

- A development environment configured on the machine (UDE connected, or a cloud-hosted / VHD environment).
- For deploying to a UDE: signed in with the Microsoft account that has access to the environment's Dataverse
  organization (see [Sign-In and Authentication](Sign-In-and-Authentication)).

## Promotion path (general practice)

```text
Developer machine ──build──> UDE (Deploy Models to Environment)            F&O Studio
        │
        └─commit/push──> Repository ──pipeline──> Deployable package        Azure Pipelines (general practice)
                                                     │
                                                     ├──> Sandbox (test, UAT)   LCS or Power Platform admin center
                                                     └──> Production            LCS or Power Platform admin center
```

1. **Develop and test on your own environment.** Build with F&O Studio; on a UDE deploy with **Deploy Models to
   Environment** and test there. Run **Pre-Deploy Checklist** for build, best practice, performance, security and
   scratch code checks in one report.
2. **Commit and merge.** The pull request build proves the change compiles from the repository alone.
3. **Build the release package.** The pipeline builds `main` (or a release branch) and creates the deployable package.
   Microsoft's **Create Deployable Package** task can create the classic LCS package and the Power Platform unified
   package.
4. **Deploy to sandbox.** Upload the package to the LCS Asset library and apply it to the sandbox, or, for environments
   managed in the Power Platform admin center, deploy the unified package there (for example with `pac package deploy`
   or the Power Platform Build Tools in a release pipeline).
5. **Test and sign off** in the sandbox.
6. **Deploy to production** with the same package, through the same channel, by your change process.

Steps 3 to 6 are not done by F&O Studio. For development, the **F&O Release Manager** can use `xpp_deploy` to upload
locally built packages to the connected UDE or synchronize its database after the resolved action is confirmed. It does
not promote packages to sandbox or production; those still go through Lifecycle Services or the Power Platform admin
center by the customer's process.

## Deploying to your UDE

**Deploy Models to Environment** (command palette; in the **Dynamics 365** view: **Deploy** > **Deploy Models to Online
Environment…**) uploads your packages as built on this machine. It is hidden on cloud-hosted and VHD environments.

1. Pick the packages. Every package in the custom metadata folder that has been built (`bin\Dynamics.AX.<Package>.dll`
   exists) is listed, including packages linked in with a junction; the open project's package is preselected.
2. Pick the database sync: **None**, **Module** (the tables of the deployed packages) or **Full** (slow).
3. Progress shows in a notification and in the **X++ Deploy** output.

Before the upload, F&O Studio builds and copies the C# projects and assemblies the X++ project references into the
package, and converts the package's PDBs to portable PDBs for the UDE debugger. Nothing is recompiled: the environment
runs the exact build you debug. Details: [Deploy to Environment](Deploy-to-Environment) and
[Synchronize Database](Synchronize-Database).

### How the deploy works

[core/src/deploy.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/deploy.ts), the way Visual Studio and
pac deploy:

1. Check that the Dataverse organization has the Finance and Operations deployment solution
   (`msprov_fnouploadersolution`); otherwise it is not a UDE.
2. For each package: zip the package folder as `<Package>/...` plus `fnomoduledefinition.json` into
   `<Package>_1_0_0_1_managed.zip` (skipping `BuildLogs`, build result logs and `.delete` files).
3. Create an `msprov_fnopackages` row (build type Full, package type Dev, the sync option and, for a module sync,
   `{"Modules":[...]}`), and upload the zip to its `msprov_packagepayload` column (in blocks above 100 MB).
4. Call `msprov_deploypackagetofinopsasync` and poll the system job (`asyncoperations`) every 15 seconds until it
   ends, for at most 4 hours. Cancelling stops waiting; the deployment keeps running on the environment.

### Built versus deployed

On a UDE the environment runs the code last deployed to it, not what you built. F&O Studio records, per environment
and model, when the model was last built and last deployed from this machine:

- The project's status bar item shows a cloud-upload icon when the build is newer than the deploy; its tooltip has the
  times and a **Deploy now** link.
- **Run Tests**, the debugger and Verify in the Running App warn first: "ContosoExtensions was built (...) after its last deploy
  (...)." with **Deploy First** and **Continue**.
- Deploys from other machines or pipelines are not known.

## Options and settings

| Setting | Default | Effect |
| --- | --- | --- |
| `xpp.build.msbuildPath` | empty | MSBuild for the C# projects copied into the package before a deploy. |
| `xpp.build.restartLocalAos` | `true` | Cloud-hosted / VHD: restart running AOS hosts after a build, so the environment runs the new build. |

## Limitations

- No deployment to sandbox or production, no LCS or Power Platform admin center integration, no package upload to the
  LCS Asset library.
- Deploy is for unified developer environments only.
- The deployed state only knows deploys run from this machine.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| "Nothing to deploy: no package in (folder) has been built. Build your model first." | No package in the custom metadata folder has its `Dynamics.AX.<Package>.dll`. | Build the model. |
| "(URL) has no Finance and Operations deployment support (solution msprov_fnouploadersolution). Is it a unified developer environment?" | The selected Dataverse organization is not a UDE. | Select the right environment (see [Select Environment](Select-Environment)). |
| "This is a cloud-hosted or VHD environment: your models run on the local AOS once they are built, so there is nothing to deploy." | Deploy on a local environment. | Expected; build instead. |
| "Stopped waiting. The deployment keeps running on the environment (system job ...)." | You cancelled the progress. | Wait, then check the environment. |
| "The deployment ended with status ...: ..." | The environment's apply step failed. | Read the message; fix and deploy again. |

## Related

- [ALM Overview](ALM-Overview)
- [Deploy to Environment](Deploy-to-Environment)
- [Synchronize Database](Synchronize-Database)
- [Create Deployment Package](Create-Deployment-Package)
- [Pre-Deploy Checklist](Pre-Deploy-Checklist)
- [Status Bar](Status-Bar)
- [Build Automation and Pipelines](Build-Automation-and-Pipelines)
- [Scenario: Prepare and Ship a Release](Scenario-Prepare-and-Ship-a-Release)
