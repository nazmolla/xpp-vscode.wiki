# Pre-Deploy Checklist

The **Pre-Deploy Checklist** runs the checks you should pass before you package or deploy a D365FO project, in one
go: build, best practice, performance, security gaps, leftover scratch code, and a reminder about tests. The result
is one report in the [Results view](Results-View) that says "Ready to package and deploy." or "Not ready: fix the
failed steps first." When every blocking step passes, F&O Studio offers to create the deployable package or to deploy.
Visual Studio has no equivalent; there you run each of these checks by hand.

## When to use it

- Before **Create Deployment Package…** or **Deploy Models to Environment**.
- At the end of a work item, after [Review My Changes](Review-My-Changes).
- Before you hand a build to a tester or a sandbox.

## Before you start

- Open a D365FO project (see [D365FO Projects](D365FO-Projects)). The checklist works on the project's model and the
  project's elements. Without a project it stops with "Open a D365FO project first."
- An active D365FO configuration ([Select Environment](Select-Environment)).
- The build and best practice steps use the Microsoft tools in the configuration's `bin` folder (xppc, xppbp).

## How to use it

1. Start the checklist from one of these places:
   - Command Palette: **F&O Studio: Pre-Deploy Checklist**.
   - **Dynamics 365** view: **Build and check > Pre-Deploy Checklist**.
   - Project view title bar: **Check** menu > **Pre-Deploy Checklist**.
   - The empty [Results view](Results-View): the **Pre-Deploy Checklist** link.
2. Progress appears in the Results view (`Pre-deploy checklist: <project>`) with the current step: build, best
   practice, performance, security. You can cancel; a cancelled run shows no report.
3. The Results view shows one section per step, with a pass or error icon. Steps whose detail has several lines (the
   security step) list each line as a finding.
4. If every step passed, a notification "The checklist passed." offers:
   - **Create Deployment Package**: runs **Create Deployment Package…** (see
     [Create Deployment Package](Create-Deployment-Package)).
   - **Deploy**: runs **Deploy Models to Environment** (see [Deploy to Environment](Deploy-to-Environment)). This
     button is only offered when the active environment is not a local one (cloud-hosted or VHD).
5. If a step failed, fix it and use **Run Again** in the Results view title bar.

## The steps

| Step | What it does | Passes when | Detail shown |
|---|---|---|---|
| Build | Builds the project's model with xppc, like **Build Project**. Diagnostics are limited to the project's elements. | The build succeeds. | "Succeeded." or "Failed: fix the errors in the Problems view." |
| Best practice | Runs xppbp on the model and counts the results of the project's elements. | 0 best practice errors (warnings do not fail it). | `<n> error(s), <n> warning(s) in the project's elements.` or "Could not run." |
| Performance | Runs the static performance analysis on each class, table, form and data entity of the project and counts the warnings. | Always (informational). | `<n> warning(s); run Analyze Performance on the project's classes to see them.` or "No warnings." |
| Security | Runs the security gap analysis (`xpp_analyze_security` with `op=gaps`) on the model. | No finding of severity Error. | The first 12 lines of the gap report. |
| Scratch code | Looks for Run Snippet's scratch class `<Model>ScratchRunner` in the model. | The class is not in the model. | Tells you to delete the class (project view > Delete) before packaging. |
| Tests | Reminder only. | Always. | On a unified developer environment: run tests after deploying (Test Explorer or Run Tests). On a local VM: run tests on the VM. |

### Build

The build is the same as [Build Project and Model](Build-Project-and-Model): xppc always compiles the whole package,
but only the diagnostics of the project's elements are reported. A failed build fails the checklist.

### Best practice

The same checker as **Run Best Practice Checks on Project** (see [Best Practice Checks](Best-Practice-Checks)). The
results also go to the Problems view. Only errors block; warnings are counted.

### Performance

The same rules as [Analyze Performance](Analyze-Performance), including the data entity readiness rules for data
entities. Only Warning-level findings are counted. This step never blocks, because the rules are heuristics. To see
the findings, run **Analyze Performance** on the elements.

### Security

The gap analysis of [Find Security Gaps](Find-Security-Gaps) for the project's model. Errors block the deployment:

| Kind | Severity | Meaning |
|---|---|---|
| `UngrantedMenuItem` | Error | No privilege grants the menu item: users without System administrator cannot open it. |
| `MissingEntryPoint` | Error | A privilege points to a menu item that does not exist. |
| `MissingPrivilege` | Error | A duty contains a privilege that does not exist. |
| `MissingDuty` | Error | A role (or your role extension) contains a duty that does not exist. |
| `OrphanPrivilege` | Warning | The privilege is in no duty or role. |
| `EmptyPrivilege` | Warning | The privilege grants nothing. |
| `OverGrant` | Warning / Info | A View privilege grants more than Read, or an action menu item is granted more than Invoke. |
| `LicenseUpgrade` | Warning | A View privilege's grant needs a higher license. |
| `OrphanDuty` | Warning | The duty is in no role. |
| `UnsecuredEntity` | Warning | No privilege has permissions on the data entity. |

Each line has the form `- <Severity> <Kind> <ObjectType> <Name>: <message>`.

### Scratch code

[Run Snippet](Run-Snippet) creates a scratch class in your model to run code. Its name is the model name without
non-word characters, followed by `ScratchRunner` (for model `ContosoExtensions`: `ContosoExtensionsScratchRunner`).
If that class is in the project's model, the step fails, because the class would ship in the package.

## The report

The Markdown report (from **Copy Report as Markdown** or **Export Report…**) looks like this, with a pass or fail mark
before each step name:

```markdown
# Pre-deploy checklist: ContosoOrders (ContosoExtensions)

**Not ready: fix the failed steps first.**

## Build

Succeeded.

## Best practice

0 error(s), 3 warning(s) in the project's elements.

## Performance

2 warning(s); run Analyze Performance on the project's classes to see them.

## Security

2 security finding(s) in ContosoExtensions:
- Error UngrantedMenuItem AxMenuItemDisplay ContosoOrderStatus: No privilege grants this menu item: users without System administrator cannot open it.
- Warning OrphanPrivilege AxSecurityPrivilege ContosoOrderStatusView: The privilege is in no duty or role, so nobody gets it.

## Scratch code

No scratch runner in the model.

## Tests

Run them after deploying: Test Explorer or Run Tests (they run against the deployed code).
```

The Results view header shows "Ready to package and deploy" or "Not ready: fix the failed steps first".

## Options and settings

The checklist has no settings of its own. The build steps follow the build settings, for example:

| Setting | Default | Effect |
|---|---|---|
| `xpp.build.crossReference` | `true` | Update the cross-reference database while building. |
| `xpp.build.runAppCheckerRules` | `false` | Run AppChecker rules during the build. |
| `xpp.build.saveBeforeBuild` | `true` | Save unsaved X++ code views before a build, so the compiler sees your latest changes. |

## How it works

The command is in [src/checklist.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/checklist.ts):

1. `readProject()` gives the project's model and items.
2. Build: `XppBuilder.build(model, token, items)` in
   [src/build.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/build.ts).
3. Best practice: `XppBuilder.bestPractice(model, token, items)` (xppbp).
4. Performance: bridge action `analyze_performance` for each `AxClass`, `AxTable`, `AxForm` and `AxDataEntityView` of
   the project.
5. Security: agent tool `xpp_analyze_security` with `op=gaps` and the model, run in-process. A line starting with
   `- Error ` makes the step fail.
6. Scratch code: bridge action `find_object` for the exact class name, filtered to the project's model.
7. Tests: reads whether the active environment is local.
8. The report goes to the [Results view](Results-View) with a rerun entry.

Nothing is sent to an environment by the checklist itself; only the **Deploy** button deploys.

## Doing it with Copilot

The **F&O Release Manager** agent prepares a release in chat: it runs `xpp_build` for every model to release,
`xpp_check_best_practice`, `xppRunTests`, `xpp_analyze_security` (`op=gaps`) and checks labels; summarizes the changes
with `xpp_diff_changes` and their risk; creates the deployable package with `xpp_package` (which asks first); and
deploys only to development, sandbox or build environments with your permission. See
[Agents for Developers](Agents-for-Developers).

Example prompt: "Get the ContosoExtensions model ready to deploy and tell me what blocks it."

## Limitations

- It checks one project and its model. To release several models, run it per project.
- It does not run tests. On a unified developer environment tests run against deployed code, so run them after
  deploying ([Run Tests](Run-Tests), [Test Explorer](Test-Explorer)).
- It does not check for uncommitted Git changes; use [Show Changed Elements](Show-Changed-Elements) for that.
- Performance warnings never block.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Open a D365FO project first." | No project is open, or the project has no model. | Open a project with **Open D365FO Project…**. |
| Build: "Failed: fix the errors in the Problems view." | Compiler errors in the model. | Fix them; see [Compiler Diagnostics](Compiler-Diagnostics). |
| Best practice: "Could not run." | xppbp failed or was cancelled. | See the F&O Studio output; run **Run Best Practice Checks on Project** alone. |
| Security fails with `UngrantedMenuItem`. | A new menu item is not in any privilege. | Add it to a privilege ([Add to Privilege](Add-to-Privilege)). |
| Security: "Could not run." | The security analysis failed. | Run **Find Security Gaps…** to see the error. |
| Scratch code fails. | Run Snippet's scratch class is still in the model. | Delete the class from the project view, then run the checklist again. |
| No **Deploy** button after a pass. | The active environment is local (cloud-hosted or VHD). | Use **Create Deployment Package** and deploy through your usual process. |

## Related

- [Review My Changes](Review-My-Changes)
- [Results View](Results-View)
- [Build Project and Model](Build-Project-and-Model)
- [Best Practice Checks](Best-Practice-Checks)
- [Analyze Performance](Analyze-Performance)
- [Find Security Gaps](Find-Security-Gaps)
- [Run Snippet](Run-Snippet)
- [Create Deployment Package](Create-Deployment-Package)
- [Deploy to Environment](Deploy-to-Environment)
- [Scenario: Prepare and Ship a Release](Scenario-Prepare-and-Ship-a-Release)
