# Build Tasks

F&O Studio contributes a task type `xpp` for VS Code's `tasks.json`. Its four actions build the project, build a
model, deploy to a unified developer environment and synchronize the database. Tasks run the same code as the
commands, so you can chain them with your own tasks (`dependsOn`), run them with **Tasks: Run Build Task**, and bind
them to keys. Visual Studio has no direct equivalent; this is how you automate the build-deploy-sync loop inside VS Code.

## When to use it

- You want one key or one command that builds, then deploys, then synchronizes.
- You want to run a script (for example a data reset or a test run) after a successful build.
- You want **Run Build Task** (`Ctrl+Shift+B` outside X++ editors) to build your X++ project.

## Before you start

- An open D365FO project for `buildProject` and `deploy`, and for `syncDatabase` with `mode: Module` when the task sets
  no `modules`. `buildModel` needs either a project or a `model` in the task.
- `deploy` and the Dataverse `syncDatabase` need a unified developer environment that you selected and signed in to
  (see [Connect to Environment](Connect-to-Environment) and [Sign In and Authentication](Sign-In-and-Authentication)).
- On cloud-hosted and VHD environments, `syncDatabase` runs SyncEngine locally and needs VS Code running as
  administrator.

## How to use it

### Run a contributed task without tasks.json

1. Run **Tasks: Run Task** from the command palette.
2. Pick **F&O Studio**. Four tasks are listed:
   - **Build project** (`action: buildProject`)
   - **Build model** (`action: buildModel`)
   - **Deploy models** (`action: deploy`, `dbSync: Incremental`, which runs a Module sync)
   - **Synchronize database** (`action: syncDatabase`, `mode: Module`)
3. The task opens a terminal that shows short status lines. The compiler output still goes to the **X++ Build** output,
   deploy and sync output to **X++ Deploy**.

The two build tasks are in the **Build** group, so **Tasks: Run Build Task** lists them.

### Define tasks in tasks.json

Add tasks of type `xpp` to `.vscode/tasks.json`. Every task needs `type`, `action` and a `label`:

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "X++: build project",
            "type": "xpp",
            "action": "buildProject",
            "group": { "kind": "build", "isDefault": true },
            "problemMatcher": []
        },
        {
            "label": "X++: build ContosoExtensions",
            "type": "xpp",
            "action": "buildModel",
            "model": "ContosoExtensions",
            "problemMatcher": []
        },
        {
            "label": "X++: deploy with module sync",
            "type": "xpp",
            "action": "deploy",
            "dbSync": "Module",
            "problemMatcher": []
        },
        {
            "label": "X++: sync module",
            "type": "xpp",
            "action": "syncDatabase",
            "mode": "Module",
            "modules": "ContosoExtensions",
            "problemMatcher": []
        }
    ]
}
```

No problem matcher is needed: build errors go to the Problems view directly (see
[Compiler Diagnostics](Compiler-Diagnostics)).

### Chain build and deploy

```json
{
    "label": "X++: build and deploy",
    "dependsOn": ["X++: build project", "X++: deploy with module sync"],
    "dependsOrder": "sequence",
    "problemMatcher": []
}
```

A failed build ends its task with exit code 1, so VS Code does not start the next task in the sequence.

### Bind a task to a key

In `keybindings.json`:

```json
{
    "key": "ctrl+alt+d",
    "command": "workbench.action.tasks.runTask",
    "args": "X++: build and deploy"
}
```

Note: `Ctrl+Shift+B` in an X++ code view (or with a `.rnrproj` file active) is bound to F&O Studio's **Build Project**
command, not to the default build task. Elsewhere it runs VS Code's **Run Build Task**.

## Task properties

| Property | Used by | Values | Default | Effect |
|---|---|---|---|---|
| `action` | all | `buildProject`, `buildModel`, `deploy`, `syncDatabase` | required | What the task does. |
| `model` | `buildProject`, `buildModel` | model name | the active project's model | Model to build. |
| `dbSync` | `deploy` | `None`, `Module`, `Full` | `None` | Database sync after the deploy. `Module` synchronizes the deployed package. |
| `mode` | `syncDatabase` | `Full`, `Module` | `Full` | Sync kind on a unified environment. |
| `modules` | `syncDatabase` with `mode: Module` | comma-separated module names | the active project's model | Modules to synchronize. |

Notes:

- `dbSync: "Incremental"` is still accepted and runs a Module sync. (It needed an argument file when deploy went
  through pac.) Any value other than `None` and `Full` is treated as `Module`.
- The contributed **Deploy models** task uses `Incremental`, so it runs a Module sync.

## What each action does

### buildProject

Builds the active project's model and reports only the problems of the project's elements, exactly as **Build Project**
(see [Build Project and Model](Build-Project-and-Model)). Without a project it fails with "Open a D365FO project or set
"model" in the task." (no `model` set) or "Open a D365FO project first." (`model` set). The terminal says "Building project <name>… (compiler output: X++ Build)", then "Build succeeded." or "Build
failed; see the Problems view." Closing the terminal cancels the build.

### buildModel

Builds `model` (or the project's model) and reports every problem of the package. Fails with "Open a D365FO project or
set "model" in the task." when neither is available.

### deploy

Deploys the package of the active project's model, as built on this machine, to the selected unified environment,
without the package and sync pickers that **Deploy Models to Environment** shows. See
[Deploy to Environment](Deploy-to-Environment).

- The project's package must have been built: otherwise "The package of <model> has not been built."
- Without a project: "Open a D365FO project first: the task deploys the package of its model."
- On success the terminal says "Deployed <models>." and the deploy is recorded, so the status bar no longer shows the
  build as newer than the deploy.
- On a cloud-hosted or VHD environment nothing is deployed: an information message explains that the models run on the
  local AOS once built, and the terminal says "Nothing was deployed."

### syncDatabase

- **Unified environment:** starts a Full or Module database sync through Dataverse, as **Synchronize Database** does.
  See [Synchronize Database](Synchronize-Database).
- **Cloud-hosted or VHD:** runs SyncEngine with a full sync of the local business database in a separate task terminal
  named "Synchronize database". `mode` and `modules` are not used there.

The terminal ends with "Database synchronization finished." or "Failed: <message>".

## How it works

[src/tasks.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/tasks.ts) registers a `TaskProvider` for type
`xpp` (the schema is `contributes.taskDefinitions` in
[package.json](https://github.com/nazmolla/xpp-vscode/blob/main/package.json)). Each task is a `CustomExecution` with a
pseudo-terminal:

- `BuildTerminal` calls the same `XppBuilder.build` as the commands
  ([src/build.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/build.ts)), passing the project's items for
  `buildProject`, and exits with 0 or 1.
- `DeployTerminal` calls the same deploy and sync code as the commands
  ([src/pac.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/pac.ts), which uses
  [core/src/deploy.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/deploy.ts)). Passing `dbSync`, `mode`
  or `modules` skips the questions the commands ask.

Because the tasks run inside the extension, they need the VS Code window: they cannot run on a build server. For
pipelines, see [Build Automation and Pipelines](Build-Automation-and-Pipelines).

## Limitations

- `deploy` deploys only the active project's package. To deploy several packages, use **Deploy Models to Environment**.
- Closing a deploy or sync task's terminal does not stop the job on the environment.
- Tasks run in VS Code only; they are not a command-line build.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Open a D365FO project first." or "Open a D365FO project or set "model" in the task." | `buildProject` and `deploy` need the active project; `buildModel` needs a project or `model`. | Open the project, or set `model`. |
| "The package of <model> has not been built." | `deploy` found no `bin\Dynamics.AX.<package>.dll`. | Run the build task first (`dependsOn`). |
| "Nothing was deployed." | Cloud-hosted or VHD environment. | Nothing to do: the build already updated the local AOS. |
| `syncDatabase` fails on a VM with SyncEngine exit code | SyncEngine needs administrator rights. | Run VS Code as administrator. |
| The task is not listed under **Run Build Task** | Only the two build actions are in the Build group. | Add `"group": "build"` to your own task definition. |

## Related

- [Build Project and Model](Build-Project-and-Model)
- [Deploy to Environment](Deploy-to-Environment)
- [Synchronize Database](Synchronize-Database)
- [Status Bar](Status-Bar)
- [Command Reference](Command-Reference)
- [Build Automation and Pipelines](Build-Automation-and-Pipelines)
