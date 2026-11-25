# Best Practice Checks

**Run Best Practice Checks on Project** runs Microsoft's best practice checker (xppbp), the same checker Visual Studio
runs for **Dynamics 365 > Run best practice checks**, on your project's model and puts the findings for the project's
elements in the Problems view. Copilot agents run the same checks with the `xpp_check_best_practice` tool. Use it to
catch best practice violations before a code review or a deploy.

## When to use it

- Before you ask for a code review or open a pull request.
- After Copilot created or changed elements, to check them against the rules partner code reviews use.
- As part of the [Pre-Deploy Checklist](Pre-Deploy-Checklist) and [Review My Changes](Review-My-Changes), which run it
  for you.

## Before you start

- An open D365FO project whose model is one of your own models (see [D365FO Projects](D365FO-Projects)). The command
  fails with "Open a D365FO project first." without one.
- An active environment configuration: xppbp.exe is read from PackagesLocalDirectory\bin of the active configuration.
- Build the model first if you changed code: the checker reads the metadata and code on disk, and compile errors make
  its findings less useful. See [Build Project and Model](Build-Project-and-Model).

## How to use it

1. Start the checks in one of these ways:
   - **Dynamics 365** view: **Build and check > Best Practice Checks**;
   - **D365FO Project** view title bar: **Check** menu > **Run Best Practice Checks on Project**;
   - command palette: **F&O Studio: Run Best Practice Checks on Project**.
2. A notification shows "Best practice checks: <project>…". Click **Cancel** to stop the checker.
3. When it finishes, the status bar shows "Best practice: N error(s), M warning(s)" for 10 seconds.
4. Open the Problems view (`Ctrl+Shift+M`). Each finding is on the element's code view:
   - the problem code is the rule's moniker (its identifier);
   - findings on code have a line; findings on metadata (line 0) are shown on the first line of the code view;
   - errors and fatal findings show as errors, warnings as warnings, others as information.
5. Click a finding to open the element. Fix it, or decide that the warning stays and say why in your review.
6. The **X++ Build** output has the full log, starting with "=== Best practice checks <model> (<time>) ===" and ending
   with the counts.

Each run replaces the previous run's best practice findings. Compiler diagnostics from a build are kept separately and
are not cleared by a best practice run.

### Project scope

The checker always checks the whole model (`-all`); F&O Studio then keeps only the findings of elements in the project
(and findings that do not name an element). The counts in the status bar and the output are those of the project's
elements.

## Doing it with Copilot

Agents call `xpp_check_best_practice` after they create or change code, next to `xpp_build`. Its inputs:

| Input | Values | Default |
|---|---|---|
| `modelName` | a custom model | the active project's model |
| `scope` | `model` or `project` | `model` |

The result is text, errors first, at most 80 findings:

```text
BEST PRACTICE: ContosoExtensions (project XvsDemo only) in 63s - 0 error(s), 4 warning(s).
  WARNING AxClass ContosoOrderStatusHelper.run line 22:9 [<moniker>] <message>
  WARNING AxTable ContosoOrderStatusTable [<moniker>] <message>
```

Example prompt in agent mode with the **F&O Developer** or **F&O Code Reviewer** agent:

> Run the best practice checks on my project and fix the warnings in ContosoOrderStatusHelper.

See [Agent Tools: Analysis](Agent-Tools-Analysis) and [Agents for Developers](Agents-for-Developers).

## Options and settings

There are no settings for the best practice run itself. Related:

| Setting | Default | Effect |
|---|---|---|
| `xpp.build.runAppCheckerRules` | `false` | Runs AppChecker rules as part of the build (xppc `-RunAppcheckerRules`), not of the best practice run. |

## How it works

`XppBuilder.bestPractice` in [src/build.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/build.ts) runs:

```text
xppbp.exe -metadata=<custom metadata folder>
          -packagesRoot=<FrameworkDirectory (PackagesLocalDirectory)>
          -module=<package> -model=<model> -all
          -xmlLog=<package>\BuildLogs\Dynamics.AX.<package>.xppbp.xml
```

- The custom metadata folder is the source; the reference packages under `-packagesRoot` provide everything the model
  uses.
- The package is found from the model name (a package can hold a model with another name).
- The XML log has the same `<Diagnostic>` format as the compiler's, so it is parsed and mapped to code view lines the
  same way (see [Compiler Diagnostics](Compiler-Diagnostics)), into a separate diagnostic collection.
- If the checker writes no XML log (for example when you cancel), nothing is reported.

The agent tool runs the same command line in the metadata server, `BuildService.BestPracticeJson` in
[server/Ported/MetaModel/BuildService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/BuildService.cs).

Other features that run the checker:

- [Pre-Deploy Checklist](Pre-Deploy-Checklist): the "Best practice" step fails when the project's elements have best
  practice errors.
- [Review My Changes](Review-My-Changes): checks the changed elements of each model.

## Limitations

- The command checks the open project only; to check a whole model from the UI, ask an agent to run
  `xpp_check_best_practice` with `scope: model`.
- Only your own models can be checked.
- The checker takes a minute or more because it checks the whole model.
- Findings are not updated while you type; run the checks again after changes.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Open a D365FO project first." | No project is open. | Open your project. |
| No status bar message and no findings | The checker wrote no XML log (cancelled, or xppbp failed to start). | Read the **X++ Build** output. |
| Agent tool: "Model '...' is not one of your custom models." | The model is a standard model. | Pass one of your own models. |
| Agent tool: "scope 'project' needs an active project" | No project selected for the MCP server. | Select a project (`xpp_select_project`) or use `scope: model`. |
| Agent tool: "The best-practice checker wrote no results" | xppbp failed. | The tool result shows the end of its output. |

## Related

- [Build Project and Model](Build-Project-and-Model)
- [Compiler Diagnostics](Compiler-Diagnostics)
- [Pre-Deploy Checklist](Pre-Deploy-Checklist)
- [Review My Changes](Review-My-Changes)
- [Team Rules](Team-Rules)
- [Analyze Performance](Analyze-Performance)
- [Scenario: Review a Pull Request](Scenario-Review-a-Pull-Request)
