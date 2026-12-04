# Scenario: From Work Item to Deployed Change

For a D365FO developer on a team that uses Git, Azure Boards and a build pipeline. You follow one work item from the
board to a change that runs on your unified developer environment, passes review and is merged, and you see where the
pipeline and the release process take over. Every step names the F&O Studio command or agent to use.

## The situation

Work item **#4711** in Azure Boards: "Sales clerks need an order status on the sales order (Open, On hold, Released).
Invoicing must stop with an error when the order is on hold."

The team's repository `ContosoFinOps` (Azure Repos) holds the model `ContosoExtensions`; the project
`ContosoExtensionsProject` is already set up (see [Scenario: Set Up ALM for a Team](Scenario-Set-Up-ALM-for-a-Team)). The
change needs:

- an enum `ContosoOrderStatus` and a field on `SalesTable` (table extension);
- the field on the `SalesTable` form (form extension);
- a Chain of Command extension of `SalesFormLetter` that stops invoicing when the status is On hold;
- labels in `ContosoLabels`;
- a test.

## What you need

- Your UDE connected and selected, the repository cloned and linked (**Open Team Repository…**), the project open.
- `xpp.git.baseBranch` set to `main`.
- Access to the Azure DevOps project.

## Step by step

### Phase 1: Pick up the work item

1. Run **Open Work Item…** and enter `4711`. The work item opens in Azure Boards in your browser. Read the acceptance
   criteria and set it to Active.
2. In VS Code, pull `main` and create the branch `feature/4711-order-status` (Source Control view, or
   `git switch -c feature/4711-order-status`).
3. Run **Build Model** so the package matches the branch. See [Branching and Team Workflow](Branching-and-Team-Workflow).

### Phase 2: Make the change

1. Read the standard code first: **Open Element…** `SalesFormLetter`, check how invoicing runs; use **Find Similar
   Standard Implementations** for an existing validation pattern (see [Find Similar Implementations](Find-Similar-Implementations)).
2. **New Element…** > Enum `ContosoOrderStatus` with the values Open, OnHold, Released, each with a label
   (see [New Element](New-Element), [Label Editor](Label-Editor)).
3. In the Application Explorer, right-click `SalesTable` > **Create Extension**; add the field `ContosoOrderStatus`
   (see [Create Extension](Create-Extension)). Do the same for the `SalesTable` form and place the field.
4. Right-click `SalesFormLetter` > **Create Code Extension**, wrap the method that runs the posting and call `next`
   (see [Create Code Extension](Create-Code-Extension)). Example of the shape (adapt the method to the one you wrap):

   ```xpp
   [ExtensionOf(classStr(SalesFormLetter))]
   final class SalesFormLetter_Contoso_Extension
   {
       public void run()
       {
           // Validate before the standard logic runs; next must always be called.
           next run();
       }
   }
   ```

5. Watch the project view: the new elements are marked **A**, changed ones **M** (see
   [Git Changes in the Project View](Git-Changes-in-the-Project-View)).
6. **Build Project** (`Ctrl+Shift+B`). Fix every error in the Problems view (see
   [Build Project and Model](Build-Project-and-Model)).
7. **Generate SysTest Class** for the validation and write the test (see [Generate SysTest Class](Generate-SysTest-Class)).

### Phase 3: Commit with the work item

1. Run **Link Work Item…**, enter `4711`. The commit message box gets `#4711` and the Source Control view opens.
2. Write the message, for example `Order status on sales orders, block invoicing on hold #4711`, and commit.
3. Commit in small steps; link each commit.

See [Work Items and Pipelines](Work-Items-and-Pipelines).

### Phase 4: Deploy to your UDE and test

1. Run **Deploy Models to Environment**. `ContosoExtensions` is preselected. Choose **Module** for the database sync:
   the new field must be created in the database.
2. Wait for "Deployed ContosoExtensions." The project's status bar item no longer shows the cloud-upload icon.
3. **Run Tests** (or Test Explorer). They run the deployed code; if you build again later, F&O Studio warns and offers
   **Deploy First** (see [Run Tests](Run-Tests), [Status Bar](Status-Bar)).
4. Check the form in the browser (**Open in Browser**), or run **Verify Changes in the Running App (Copilot)**.

See [Deploy to Environment](Deploy-to-Environment) and [Environments and Promotion](Environments-and-Promotion).

### Phase 5: Review before the pull request

1. Run **Review My Changes** and accept `main` as the base branch. The Results view shows:
   - **Pull request summary**: the changed elements by type (`ContosoOrderStatus (new)`, `SalesTable.ContosoExtensions`,
     ...), the security impact and the work items (`#4711`);
   - **Chain of Command**: an error for any wrapper that does not call `next`;
   - **Best practice and compiler** and **Performance** findings for the changed elements.
2. Fix what it reports. A new menu item would be flagged under "New menu items need a privilege".
3. Run **Pre-Deploy Checklist** for build, best practice, performance, security gaps and Run Snippet's scratch class in
   one report (see [Pre-Deploy Checklist](Pre-Deploy-Checklist)).
4. Use **View History** on an element to see what each commit changed in its code (see [Element History](Element-History)).

See [Review My Changes](Review-My-Changes).

### Phase 6: Pull request and pipeline

1. Push the branch.
2. Create the pull request in Azure Repos. In the Results view, **Copy Report as Markdown** and paste the review into
   the description. Check that #4711 is linked.
3. Run **Open Pipelines** and follow the pull request build. A failure that does not happen locally is usually an element
   you did not commit: run **Show Changed Elements** (see [Build Automation and Pipelines](Build-Automation-and-Pipelines)).
4. Address review comments in new commits (with **Link Work Item…**), push again.
5. After approval, complete the pull request. Switch to `main`, pull, delete the branch, build.

### Phase 7: Beyond your environment (general practice)

1. The pipeline builds `main` and publishes the deployable package.
2. The release manager deploys that package to the sandbox through Lifecycle Services or the Power Platform admin
   center; testers verify #4711 there.
3. Production follows by the team's change process.

F&O Studio's part ends at phase 6. See [Environments and Promotion](Environments-and-Promotion).

## Doing it with Copilot

| Phase | Agent | Example prompt | What it does |
| --- | --- | --- | --- |
| 2 | **F&O Developer** | "Work item 4711: add an order status enum (Open, On hold, Released) to SalesTable and its form in ContosoExtensions, and stop invoicing in SalesFormLetter when the status is On hold. Follow the team rules." | Reads the standard elements, finds a precedent, plans the elements, creates them with `xpp_create_object` / `xpp_update_object` and labels with `xpp_create_label`, builds with `xpp_build` and runs `xpp_check_best_practice`. |
| 2 | **F&O Test Engineer** | "Write and run tests for the order status validation." | Writes SysTest classes and runs them. |
| 5 | **F&O Code Reviewer** | "Review this branch against main." | Lists the changes with `xpp_diff_changes`, runs best practice, performance and security checks, checks `next` calls and the team rules; read-only. |
| 6-7 | **F&O Release Manager** | "Summarize the risk of this change for the sandbox release." | Runs the checks, summarizes `xpp_diff_changes` with database sync and security impact; asks before `xpp_package`; when asked, can use `xpp_deploy` for locally built packages on a connected UDE (not for sandbox or production promotion) after its resolved-plan confirmation; never deploys to production. |
| 7 | **F&O Release Notes** | "Write release notes for work item 4711 for the sales team." | Reads the changes, commit messages and linked work items and writes user-facing notes. |

Checkpoints:

- Run **Start Copilot Checkpoint** before the developer agent changes elements, so you can revert its changes (see
  [Copilot Checkpoints and Scope](Copilot-Checkpoints-and-Scope)).
- Read every element the agent created before you commit; the project view's **A** and **M** marks show which.
- The agents do not commit, push or link work items: you do that with **Link Work Item…** and the Source Control view.

## Checklist

- [ ] Work item opened and set to Active; branch created from the latest `main`.
- [ ] Model built after switching branches.
- [ ] Elements created as extensions; every wrapper calls `next`; texts are labels.
- [ ] Build without errors; tests written.
- [ ] Every commit mentions `#4711`.
- [ ] Deployed to your UDE with a module sync; tests pass on the deployed code.
- [ ] **Review My Changes** clean; **Pre-Deploy Checklist** passed.
- [ ] Pull request with the review report and the linked work item; pipeline green.
- [ ] After merge: branch deleted, `main` pulled and built.

## Related

- [ALM Overview](ALM-Overview)
- [Work Items and Pipelines](Work-Items-and-Pipelines)
- [Git Changes in the Project View](Git-Changes-in-the-Project-View)
- [Review My Changes](Review-My-Changes)
- [Deploy to Environment](Deploy-to-Environment)
- [Scenario: Build a Feature End to End](Scenario-Build-a-Feature-End-to-End)
- [Scenario: Review a Pull Request](Scenario-Review-a-Pull-Request)
- [Scenario: Prepare and Ship a Release](Scenario-Prepare-and-Ship-a-Release)
