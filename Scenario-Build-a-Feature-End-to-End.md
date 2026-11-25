# Scenario: Build a Feature End to End

This walkthrough is for developers (and the consultants who work with them) who take one requirement from design to
a deployed, tested and reviewed change. It chains the wizards, extensions, Chain of Command, security, tests, review
and deploy, and shows where the F&O agents fit.

## The situation

Sales wants a **delivery priority** on sales orders: a small setup list (Standard, Express, Same day), a field on the
sales order header that defaults from the customer, and a way to turn the behaviour on or off per environment.

You build it in the `ContosoExtensions` model:

| Element | Created with | Purpose |
| --- | --- | --- |
| `ContosoDeliveryPriorityId` (EDT), `ContosoDeliveryPriority` (table, form, menu item), `ContosoDeliveryPriorityView` / `ContosoDeliveryPriorityMaintain` (privileges) | **New Table with Form…** | The setup list. |
| `CustTable.ContosoExtensions`, `SalesTable.ContosoExtensions` | **Create Extension** | The field on the customer and on the order header. |
| `SalesTable.ContosoExtensions` (form extension) | **Open Form Layout…** | The field on the Sales order form. |
| `SalesTable_ContosoExtensions_Extension` | **Create Code Extension** | Defaults the priority from the customer. |
| `ContosoDeliveryPriorityFeature` | **New Feature (Feature Management)…** | Turns the defaulting on or off. |
| `SalesOrderMaintain.ContosoExtensions` | **New Element…** > Security duty extension | Grants the setup form to the sales order duty. |
| `ContosoDeliveryPriorityTest` | **Generate SysTest Class with Test Data (ATL)** | Regression test. |

## What you need

| Need | Why |
| --- | --- |
| A connected UDE ([Connect-to-Environment](Connect-to-Environment)) | Metadata, deploy, tests. Cloud-hosted and VHD work too, but Run Tests and Deploy are UDE-only. |
| The `ContosoExtensions` project open | Wizards and new elements go to the project's model. |
| A label file in the model (with an en-US language) | Wizards put their captions in it; without one they use plain text, which best practice reports. |
| `ContosoExtensions` in Git, `xpp.git.baseBranch` set (for example `main`) | Review My Changes and Show Changed Elements. |
| Database access (optional) | To check data while testing. |

## Step by step

### Phase 1: Design

1. Find out what standard offers. Use **Find Similar Standard Implementations** with a description ("setup table with
   SimpleList form", "default a sales order field from the customer") to find precedents. See
   [Find-Similar-Implementations](Find-Similar-Implementations).
2. Look at the standard objects you will touch: `SalesTable` (table and form), `CustTable`, and the method
   `SalesTable.initFromCustTable`. Use **Open Element…** (`Ctrl+Alt+O`), **View Entity Relationship Diagram (ERD)** and
   **Show Extensions and Handlers…** to see what other models already add.
3. Write down the elements, names with your prefix, labels and security. The table in *The situation* is the result.
4. The F&O Solution Designer agent can produce this design for you (see below).

### Phase 2: Create the setup list

1. Run **New Table with Form…** (Dynamics 365 view > Create, or **New Element…** > Wizards > Table with form).
2. Answer the prompts:
   - name: `ContosoDeliveryPriority`;
   - label: `Delivery priorities`;
   - key field label: `Delivery priority`.
3. The wizard creates, all or nothing: the EDT `ContosoDeliveryPriorityId` (extends `SysGroup`), the table with the
   key and `Description`, an alternate key, field groups and `find()`/`exist()`, a SimpleList form with a quick filter
   and grid, the display menu item, and the privileges `ContosoDeliveryPriorityView` and
   `ContosoDeliveryPriorityMaintain`. The result compiles without warnings.
4. Click **Open Table** or **Open Form** in the message. Add more fields if you need them, and add them to the
   **Overview** field group.

See [Wizard-Table-with-Form](Wizard-Table-with-Form).

### Phase 3: Extend the standard tables and form

1. Right-click `CustTable` in the Application Explorer > **Create Extension** > accept `CustTable.ContosoExtensions`.
   In the designer, add a string field `ContosoDeliveryPriorityId` with EDT `ContosoDeliveryPriorityId` (use
   `Alt+Down` for the picker). Do the same on `SalesTable` (`SalesTable.ContosoExtensions`).
2. Add a relation from each new field to `ContosoDeliveryPriority` under **Relations** in the extension, so lookups and
   validation work.
3. Right-click the `SalesTable` form > **Open Form Layout…**. Select the control the field should follow on the header,
   click **Add fields after…**, pick the `SalesTable` data source and the new field. The control is saved to
   `SalesTable.ContosoExtensions` (form extension). Do the same on the `CustTable` form if users set the default there.

See [Create-Extension](Create-Extension), [Form-Layout-and-Form-Extensions](Form-Layout-and-Form-Extensions) and
[Scenario-Extend-a-Standard-Form-and-Table](Scenario-Extend-a-Standard-Form-and-Table) for the details.

### Phase 4: Feature flag and logic

1. Run **New Feature (Feature Management)…**. Answer: class name `ContosoDeliveryPriorityFeature` (the prompt asks for
   a name ending with `Feature`), the name administrators see, a summary, the module, and **Off by default** or **On by default**. The
   message offers **Copy Check**, which copies the `isEnabled()` check. See
   [Wizard-Feature-Management](Wizard-Feature-Management).
2. Right-click `SalesTable` (table) > **Create Code Extension** > accept `SalesTable_ContosoExtensions_Extension`. The
   class opens with `[ExtensionOf(tableStr(SalesTable))]`.
3. Write the wrapper. Completion after `.` and `::` includes methods added by Chain of Command; **Go to
   Implementations** (`Ctrl+F12`) lists other wrappers and handlers of the same method.

   ```xpp
   [ExtensionOf(tableStr(SalesTable))]
   final class SalesTable_ContosoExtensions_Extension
   {
       void initFromCustTable()
       {
           next initFromCustTable();

           if (ContosoDeliveryPriorityFeature::isEnabled())
           {
               this.ContosoDeliveryPriorityId = CustTable::find(this.CustAccount).ContosoDeliveryPriorityId;
           }
       }
   }
   ```

4. Check the signature against the standard method: hover shows it, and the code lens above the method shows its
   references and Chain of Command classes. See [Code-Lens](Code-Lens) and
   [Implementations-and-Chain-of-Command](Implementations-and-Chain-of-Command).

### Phase 5: Security

1. Decide where the privileges go. **Analyze License** on `ContosoDeliveryPriorityMaintain` shows the license it needs;
   **Who Can Access** on the `SalesTable` menu item shows the duties and roles that already reach sales orders. See
   [Analyze-License](Analyze-License) and [Who-Can-Access](Who-Can-Access).
2. Run **New Element…** > **Security duty extension**, pick `SalesOrderMaintain`, accept
   `SalesOrderMaintain.ContosoExtensions`, and add `ContosoDeliveryPriorityView` to its privileges in the designer.
   Add `ContosoDeliveryPriorityMaintain` to the setup duty your team uses.
3. Run **Find Security Gaps** (Security view title, or Dynamics 365 view > Security). It lists menu items, forms and
   services of your model that no privilege covers. See [Find-Security-Gaps](Find-Security-Gaps).
4. To add a menu item to an existing or new privilege later, right-click the menu item > **Add to Privilege…**. See
   [Add-to-Privilege](Add-to-Privilege).

### Phase 6: Build and check

1. Run **Build Project** (`Ctrl+Shift+B`) until Problems shows no errors or warnings in your elements.
2. Run **Run Best Practice Checks on Project** (xppbp). See [Best-Practice-Checks](Best-Practice-Checks).
3. Run **Analyze Performance** on `SalesTable_ContosoExtensions_Extension`. See
   [Analyze-Performance](Analyze-Performance).

### Phase 7: Deploy and test

1. Run **Deploy Models to Environment**, pick `ContosoExtensions` and database sync **Module** (new tables and
   fields). Progress shows in **X++ Deploy**. See [Deploy-to-Environment](Deploy-to-Environment).
2. In the web client: Feature management > **Check for updates** lists the new feature; turn it on. Open the setup
   form with **Open in Browser** on the `ContosoDeliveryPriority` menu item and add Standard, Express and Same day.
3. Right-click `SalesTable_ContosoExtensions_Extension` > **Generate SysTest Class with Test Data (ATL)**. The prompt
   proposes `SalesTable_ContosoExtensions_ExtensionTest`; type `ContosoDeliveryPriorityTest` instead. Accept
   **Add References** if the model lacks the Acceptance Test Library packages. Write two tests: the priority defaults
   from the customer with the feature on, and stays empty with it off.
4. Build, deploy again, and run the tests from **Test Explorer** or **Run Tests**. Results go to **X++ Tests**. See
   [Run-Tests](Run-Tests) and [Test-Explorer](Test-Explorer).

### Phase 8: Review and release

1. Run **Review My Changes**: the changed elements against `xpp.git.baseBranch`, each with its best practice and
   performance findings, and a pull request summary to copy. See [Review-My-Changes](Review-My-Changes).
2. Run **Pre-Deploy Checklist**: build, best practice, performance, security gaps, the scratch class check and a
   reminder about tests, in one report in the **Results** view. When it passes it offers
   **Create Deployment Package** and **Deploy**. See [Pre-Deploy-Checklist](Pre-Deploy-Checklist).
3. Link the work item with **Link Work Item…**, commit and push. See
   [Work-Items-and-Pipelines](Work-Items-and-Pipelines).
4. For a release outside your UDE, **Create Deployment Package…** runs the same script Visual Studio runs. Moving the
   package to sandbox or production happens outside F&O Studio, by your team's process. See
   [Create-Deployment-Package](Create-Deployment-Package).

## Doing it with Copilot

Use one agent per stage, and hand off between them. Run **Start Copilot Checkpoint** before any agent that changes
elements, and watch **Copilot Activity**.

1. **F&O Fit-Gap Analyst** (consultants) classifies the requirement:

   > Sales wants a delivery priority per sales order, defaulted from the customer. Is this standard, configuration,
   > extension or ISV? Show the evidence.

2. **F&O Solution Designer** (read-only) writes the design:

   > Design the delivery priority feature for ContosoExtensions: setup table and form, field on CustTable and
   > SalesTable, default from the customer behind a Feature management flag, security and test scenarios.

3. **F&O Developer** builds it (handoff **Build it** from the Solution Designer, or ask directly):

   > Implement the design above. Use the table-with-form pattern for the setup list, extensions for CustTable,
   > SalesTable and the SalesTable form, a Chain of Command wrapper of SalesTable.initFromCustTable guarded by the
   > feature class, and add the View privilege to a SalesOrderMaintain duty extension. Build until clean and run the
   > best practice checks.

   It reads the standard elements and a precedent (`xpp_find_examples`, `xpp_read_object`, `xpp_get_form_layout`),
   confirms the plan when it creates several elements, creates them with `xpp_create_object` /
   `xpp_update_object` / `xpp_create_label`, adds them to the project, builds with `xpp_build` and checks with
   `xpp_check_best_practice`.

4. **F&O Security & License** (read-only) checks the security design: `xpp_analyze_security` with `op=placement`,
   `op=license` and `op=gaps`.

   > Where should ContosoDeliveryPriorityView and ContosoDeliveryPriorityMaintain go, what license do they need, and
   > are there gaps in ContosoExtensions?

5. **F&O Test Engineer** writes and runs the tests (handoff **Write tests** from F&O Developer). It runs them with
   `xppRunTests`, which asks first and warns when the deployed code is older than the build.

6. **F&O Code Reviewer** (read-only) reviews the branch with `xpp_diff_changes`, `xpp_check_best_practice`,
   `xpp_analyze_performance` and `xpp_analyze_security`, and checks by hand that the wrapper calls `next`.

7. **F&O Release Manager** runs the checks and creates the package with `xpp_package` (it asks first). It deploys only
   to development, sandbox or build environments and only with your permission; there is no deploy tool, so you run
   **Deploy Models to Environment** yourself.

8. **F&O Test Scenarios** and **F&O Release Notes** write the functional test steps and the user-facing notes.

Checkpoints:
- The design names a standard precedent per element before anything is created.
- Copilot Activity shows only `ContosoExtensions` elements changed.
- BUILD SUCCEEDED, best practice clean, no security gaps.
- Tests pass on the deployed code.
- **End Copilot Checkpoint (Keep Changes)** once reviewed, or **Revert Copilot Changes Since the Checkpoint…**.

## Checklist

- [ ] Design written: elements, names, labels, security, tests.
- [ ] Setup table, form, menu item and privileges created by the wizard.
- [ ] Table and form extensions created; relations added.
- [ ] Feature class created; logic guarded by `isEnabled()`.
- [ ] Chain of Command wrapper calls `next`.
- [ ] Privileges in duties; Find Security Gaps clean.
- [ ] Build, best practice and performance clean.
- [ ] Deployed with Module sync; feature turned on; setup data entered.
- [ ] Tests written and passing.
- [ ] Review My Changes and Pre-Deploy Checklist pass; work item linked.

## Related

- [Wizard-Table-with-Form](Wizard-Table-with-Form)
- [Wizard-Feature-Management](Wizard-Feature-Management)
- [Create-Extension](Create-Extension)
- [Create-Code-Extension](Create-Code-Extension)
- [Security-View](Security-View)
- [Generate-SysTest-Class](Generate-SysTest-Class)
- [Pre-Deploy-Checklist](Pre-Deploy-Checklist)
- [Agents-for-Developers](Agents-for-Developers)
- [Agents-for-Functional-Consultants](Agents-for-Functional-Consultants)
- [Scenario-From-Work-Item-to-Deployed-Change](Scenario-From-Work-Item-to-Deployed-Change)
- [Scenario-Prepare-and-Ship-a-Release](Scenario-Prepare-and-Ship-a-Release)
