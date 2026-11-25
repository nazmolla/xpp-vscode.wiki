# Verify Changes in the Running App

**Verify Changes in the Running App (Copilot)** turns the elements you changed into a short check list (menu items to
open, controls a form extension adds, fields an entity extension adds) and hands it to Copilot in agent mode. Copilot
then runs the checks in the deployed environment with the Dynamics 365 ERP MCP server's form and data tools, reading
only, and reports PASS or FAIL per step. It is a quick smoke test after a deploy, done by the agent instead of by
clicking through the client. Visual Studio has no equivalent. This feature is a preview.

## When to use it

- Right after you deploy a change to a development or sandbox environment, to confirm that the new menu items open,
  the new controls are on the form and the entity returns the new fields.
- Before you hand a change to a functional consultant for testing, to catch the obvious problems first.
- After the [Pre-Deploy Checklist](Pre-Deploy-Checklist) and the deploy, as the last check on the test environment.

It does not replace functional testing: it checks that things open and show up, not that business logic is right.
For full scenarios use the [F&O Test Scenarios](Agents-for-Functional-Consultants#fo-test-scenarios) agent and
[Run Tests](Run-Tests).

## Before you start

| Need | Why |
|---|---|
| Your models in a Git repository | The changes come from Git (uncommitted changes and, optionally, the branch's commits). |
| The change built and deployed | The checks run against the deployed code. See [Deploy to Environment](Deploy-to-Environment). |
| GitHub Copilot in agent mode | F&O Studio opens the chat in agent mode with the prompt. |
| The Dynamics 365 ERP MCP server connected to VS Code | Copilot uses its form and data tools to open forms and read records. F&O Studio doesn't set it up; see Microsoft's [Use the Dynamics 365 ERP MCP server in VS Code](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/copilot/mcp/mcp-vscode). It must point at the environment you deployed to. |

Use a development, sandbox or build environment.

## How to use it

1. Build and deploy your change.
2. Run **F&O Studio: Verify Changes in the Running App (Copilot)** from the Command Palette, or click **Verify in the
   Running App** in the **Dynamics 365** view under **Build and check**.
3. If F&O Studio knows the deployed code is older than your last build of the project's model, it warns, for example:

   ```text
   ContosoExtensions was built (11/25/2026, 2:40:12 PM) after its last deploy (11/25/2026, 1:05:47 PM).
   The check uses the deployed code.
   ```

   - **Deploy First** starts the deploy command and stops the check. Run it again after the deploy.
   - **Continue** runs the check against what is deployed now.

4. F&O Studio collects the changed elements of your custom models (see below) and plans the steps ("Planning the
   check..." in the status bar).
5. Copilot Chat opens in agent mode with a prompt like this:

   ```text
   Verify my changes in the running Dynamics 365 Finance & Operations environment
   (https://yourenv.operations.dynamics.com) with the Dynamics 365 ERP MCP tools (form and data tools).
   Only read: do not save forms or change data. Close every form you open. For each step report PASS or FAIL with what you saw:
   1. Open menu item ContosoCreditHold (display); confirm it opens without an error.
   2. Open form CustGroup (through its menu item) and find the controls ContosoCreditHoldReason; confirm they are visible.
   3. Read one record of data entity CustCustomerGroupEntity and confirm the fields ContosoCreditHoldReason are returned.
   End with a table: step, result, notes. If the ERP MCP tools are not available, say so and stop.
   ```

6. Copilot runs the steps with the ERP MCP tools and ends with a table of step, result and notes. Look at each FAIL and
   the notes: a missing control, an error when opening, or a field that is not returned.

### Which changes are checked

The changed elements are the ones [Show Changed Elements](Show-Changed-Elements) uses: uncommitted changes in your
custom models' Git repositories, plus the commits of the current branch since it left the base branch. The base
branch is the `xpp.git.baseBranch` setting, or `main` when it is empty. Deleted elements are skipped.

| Changed element | Step planned |
|---|---|
| Display, output or action menu item (`AxMenuItemDisplay`, `AxMenuItemOutput`, `AxMenuItemAction`) | Open the menu item; confirm it opens without an error |
| Form extension (`AxFormExtension`) | Open the base form through its menu item and find the controls the extension adds (up to 10 names); confirm they are visible |
| Data entity extension (`AxDataEntityViewExtension`) | Read one record of the base entity and confirm the fields the extension adds (up to 10) are returned |
| New data entity (`AxDataEntityView`, added) | Read one record of the new entity |
| New form (`AxForm`, added) | Open the new form through its menu item; confirm it opens without an error |

Other element types (classes, tables, table extensions, existing forms you modified) get no step of their own.
Their effect shows through the forms and entities that use them.

If nothing is changed, F&O Studio says "No changed elements to verify (models must be in a Git repository)." If the
changes contain nothing a user can open, it says "The changes have nothing a user can open (menu items, forms or data
entities)." and no chat is opened.

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.git.baseBranch` | empty | Branch your work is compared with. Empty: Verify compares with `main` (other features use only uncommitted changes when it is empty). |

## How it works

1. [src/verify.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/verify.ts) reads the active environment (for
   its web client URL) and asks the deploy state whether the deployed code is current
   ([src/deployState.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/deployState.ts), using
   `staleDeployMessage` from [core](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/environment/deployState.ts)).
   The deploy state is the last build and the last deploy made from this machine, per environment and model.
2. [src/changes.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/changes.ts) (`changedElements`) runs
   `git status --porcelain` and `git diff --name-status <merge-base> HEAD` on each custom model folder and maps the
   files to elements.
3. For form and data entity extensions, the extension's server reads the element (bridge action `read_object`) to get
   the names of its controls or fields.
4. The prompt is opened with VS Code's `workbench.action.chat.open` command in agent mode.
5. From there everything is Copilot and the ERP MCP server: F&O Studio doesn't call the environment itself. The
   prompt tells Copilot to read only, not save forms, not change data, and close every form it opens.

## Limitations

- **Preview.** This feature has not been verified end to end on a live environment yet.
- The ERP MCP server is required and must target the environment you deployed to. If its tools are missing, Copilot
  is told to say so and stop.
- "Read only" is an instruction in the prompt. The ERP MCP server's tools can save forms and change data; run the check
  on a non-production environment.
- The steps check presence and opening, not behaviour, validations or posting logic.
- The deploy-state warning knows only builds and deploys made from this machine with F&O Studio.
- Changes outside Git, or models outside a Git repository, are not found.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "No changed elements to verify (models must be in a Git repository)." | No uncommitted changes and no branch commits since the base branch, or the model folder is not in Git | Check `xpp.git.baseBranch`; make sure the custom model folder is inside a Git repository. |
| "The changes have nothing a user can open..." | Only classes, tables or other non-UI elements changed | Test through the forms that use them, or with [Run Tests](Run-Tests). |
| Copilot says the ERP MCP tools are not available | The Dynamics 365 ERP MCP server is not connected | Connect it (Microsoft Learn link above) and run the command again. |
| A step fails because a control is not found, though it is in your extension | The deployed code is older than your build | Deploy, then run the check again (choose **Deploy First** at the warning). |
| A form can't be opened "through its menu item" | The form has no menu item, or the user of the ERP MCP connection has no access | Add a menu item and privilege, or check security with [Who Can Access](Who-Can-Access). |

## Related

- [Copilot Agents](Copilot-Agents)
- [Agents for Functional Consultants](Agents-for-Functional-Consultants)
- [Deploy to Environment](Deploy-to-Environment)
- [Show Changed Elements](Show-Changed-Elements)
- [Pre-Deploy Checklist](Pre-Deploy-Checklist)
- [Version Drift Guard](Version-Drift-Guard)
- [Scenario: Build a Feature End to End](Scenario-Build-a-Feature-End-to-End)
