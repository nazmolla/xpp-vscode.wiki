# Scenario: Extend a Standard Form and Table

This walkthrough is for developers who need to add a field to a standard table and show it on the standard form,
without changing Microsoft's code. You use a table extension, a form extension and, when needed, a Chain of Command
class, all in your own model. The result builds, deploys and shows up in the web client.

## The situation

Credit control wants to classify customer groups as low, medium or high credit risk. The classification belongs on
the customer group (`CustGroup` table) and must be visible and editable on the **Customer groups** form (`CustGroup`
form, menu item `CustGroup`), next to the existing fields.

You build it in the `ContosoExtensions` model:

| Element | Type | Purpose |
| --- | --- | --- |
| `ContosoCreditCategory` | Enum | Values Low, Medium, High. |
| `CustGroup.ContosoExtensions` | Table extension | New field `ContosoCreditCategory`. |
| `CustGroup.ContosoExtensions` | Form extension | The field on the form. |
| Labels in `ContosoLabels` | Label file | Field label, help text, enum value labels. |

![Application Explorer context menu on CustGroup](images/aot-context-menu.png)

## What you need

| Need | Why |
| --- | --- |
| A connected environment ([Connect-to-Environment](Connect-to-Environment)) | Metadata of `CustGroup`. |
| The `ContosoExtensions` project open ([D365FO-Projects](D365FO-Projects)) | New elements go to the project's model. The form layout needs a project to know where to write the extension. |
| A label file in `ContosoExtensions` (for example `ContosoLabels`) | Field and enum labels. |
| `ContosoExtensions` references ApplicationSuite | `CustGroup` is in ApplicationSuite. Check with **View Model Dependencies…**; add it with **Update Model Parameters…**. |
| A UDE, cloud-hosted or VHD environment | To deploy, sync and test. |

## Step by step

### Phase 1: Check the standard first

1. Open the table: `Ctrl+Alt+O`, type `t:CustGroup`. The element designer shows its fields, field groups, indexes,
   relations and methods; the Properties grid shows the properties. See [Element-Designer](Element-Designer).
2. Check that no existing field already does the job. Hover the fields' labels in the code view, or browse the data
   with **Browse Table Data**.
3. See who uses the table: **View Entity Relationship Diagram (ERD)** shows related tables, **Find References** where
   it is used. See [Entity-Relationship-Diagram](Entity-Relationship-Diagram).
4. See the form as users see it: right-click the `CustGroup` form and choose **Open Form Layout…**. It shows the form
   with every extension merged.
5. Check what other models already add: **Show Extensions and Handlers…** lists the table's extensions and handlers.
   A field with the same name in another extension would collide.

![CustGroup table designer](images/table-designer.png)

### Phase 2: Create the enum

1. In the project view, click `+` (or run **New Element…**), pick **Enum** under *Data types*, and name it
   `ContosoCreditCategory`. The element is created in the project's model, added to the project and opened. See
   [New-Element](New-Element).
2. In the designer, use **New…** on the enum to add the values `Low`, `Medium` and `High`.
3. For each value, set **Label** with the label picker: it finds an existing label or creates one in your label file.
   Set the enum's own **Label** too.
4. Set **IsExtensible** if other models should be able to add values later.

See [Properties-Grid-and-Pickers](Properties-Grid-and-Pickers) and [Label-Editor](Label-Editor).

### Phase 3: Create the table extension and the field

1. Right-click `CustGroup` (table) in the Application Explorer and choose **Create Extension**.
2. Accept the name `CustGroup.ContosoExtensions`. The name must start with `CustGroup.`. The extension is created in
   the project's model, added to the project and opened in the designer.
3. The designer shows the base table's nodes; your extension's own nodes are in **bold**.
4. Right-click **Fields** and choose **New…**, pick the enum field type, and name it `ContosoCreditCategory`.
5. In the Properties grid:
   - **EnumType**: press `Alt+Down` for the element picker and pick `ContosoCreditCategory`;
   - **Label** and **HelpText**: use the label picker;
   - leave **Mandatory** at No unless every group must have a value (a mandatory field raises
     "Field '…' must be filled in." on save).
6. Changed values are marked in the grid. `Ctrl+Z` undoes, `Ctrl+Y` redoes.

See [Create-Extension](Create-Extension).

**Need a default or a check in code?** Right-click `CustGroup` and choose **Create Code Extension**. It proposes
`CustGroup_ContosoExtensions_Extension` (the name must end with `_Extension`), creates the class with
`[ExtensionOf(tableStr(CustGroup))]` and opens it. Write the wrapper; the **create a Chain of Command wrapper** quick
fix (`Ctrl+.`) and the Chain of Command snippet help. A wrapper must call `next`. See
[Create-Code-Extension](Create-Code-Extension) and [Implementations-and-Chain-of-Command](Implementations-and-Chain-of-Command).

### Phase 4: Put the field on the form

1. Right-click the `CustGroup` form in the Application Explorer and choose **Open Form Layout…** (also in the element
   designer's title bar as **Form Layout**). The tab is called `CustGroup [Design]`.
2. In the control outline, select the control the new field should follow (for example the payment terms field in
   the grid), or a group or grid to add inside it.
3. Click **Add fields after…** (or **Add fields inside…** on a container).
4. Pick the data source `CustGroup`, then the field `ContosoCreditCategory`. The field list includes fields from table
   extensions.
5. The control is saved to the form extension `CustGroup.ContosoExtensions` in your project's model. If it doesn't
   exist yet, it is created and added to the project. The status bar says "Added 1 field(s) in
   CustGroup.ContosoExtensions".
6. Use **Change label…**, **Hide** or **Show** on a control when you need it. These changes go to the same extension.
7. Check the preview: it is drawn like the web client. In the element designer of the form extension, **Show hidden
   controls and markers** outlines what extensions added.

If the form is in your own model, the layout view refuses and tells you to edit it directly; it writes extensions
only. See [Form-Layout-and-Form-Extensions](Form-Layout-and-Form-Extensions) and
[Form-Designer-and-Preview](Form-Designer-and-Preview).

![CustGroup form design view with extensions](images/form-layout.png)

### Phase 5: Build, deploy and synchronize

1. Run **Build Project** (`Ctrl+Shift+B`). Fix every error and warning in Problems. See
   [Build-Project-and-Model](Build-Project-and-Model).
2. Run **Run Best Practice Checks on Project**: missing labels or help text show here. See
   [Best-Practice-Checks](Best-Practice-Checks).
3. The table changed, so the database must be synchronized:
   - **UDE**: **Deploy Models to Environment**, pick `ContosoExtensions`, database sync **Module**. Progress is in the
     **X++ Deploy** output. See [Deploy-to-Environment](Deploy-to-Environment).
   - **Cloud-hosted or VHD**: right-click the `CustGroup` table and choose
     **Synchronize Table(s) with the Database** (it syncs only the tables you pick), or run **Synchronize Database**
     from the command palette, which runs a full SyncEngine sync of the local AxDB. The successful build already
     restarted the local AOS. See [Synchronize-Database](Synchronize-Database).

### Phase 6: Verify

1. Right-click the `CustGroup` menu item and choose **Open in Browser**. The Customer groups form shows the new
   column. Set a value on a group and save.
2. Right-click the `CustGroup` table and choose **Browse Table Data**: the new column shows the enum name next to its
   value.
3. Optional: **Verify Changes in the Running App (Copilot)** (*preview*) turns your changed elements into check steps
   for Copilot agent mode with the Dynamics 365 ERP MCP server. See
   [Verify-Changes-in-Running-App](Verify-Changes-in-Running-App).

![CustGroup form designer with the web client preview](images/form-designer.png)

### Phase 7: Check the impact

1. **Who Can Access** on the `CustGroup` menu item shows the roles that reach the form, so you know who sees the new
   field. Field-level security is not needed for this change. See [Who-Can-Access](Who-Can-Access).
2. Integrations: the standard entity `CustCustomerGroupEntity` (OData `CustomerGroups`) does not carry the new field
   until you extend it. See [Scenario-Expose-Data-to-an-Integration](Scenario-Expose-Data-to-an-Integration).
3. Run **Upgrade Readiness** on `ContosoExtensions` before the next version update: it reports table, form and enum
   extensions that no longer match and collisions with other models' extensions (the same field or form control). See
   [Upgrade-Readiness](Upgrade-Readiness).
4. Run **Review My Changes** and commit. See [Review-My-Changes](Review-My-Changes).

## Doing it with Copilot

**F&O Solution Designer** (read-only) writes the design first:

> Credit control wants a credit category (Low, Medium, High) on customer groups, visible and editable on the
> Customer groups form. Check whether standard already has something similar, then design the extension in
> ContosoExtensions: elements, names, labels, security and test scenarios.

It searches documentation and standard precedents (`xpp_search_docs`, `xpp_find_examples`), reads `CustGroup` and the
form layout (`xpp_read_object`, `xpp_get_form_layout`) and returns the design. Use the handoff **Build it** to switch
to **F&O Developer**.

**F&O Developer** builds it:

> Implement the design: enum ContosoCreditCategory with labelled values, table extension CustGroup.ContosoExtensions
> with the field ContosoCreditCategory, and the field on the CustGroup form after the payment terms in the grid
> through a form extension. Use labels in ContosoLabels. Build until there are no errors or warnings in these elements,
> run the best practice checks, and open the form extension.

Before you send it, run **Start Copilot Checkpoint**. The agent reads the form's patterns with `xpp_get_form_layout`,
creates the elements with `xpp_create_object` (form controls are placed and checked against the form's patterns),
creates labels with `xpp_create_label`, adds them to the project, builds with `xpp_build` and runs
`xpp_check_best_practice`. Every write is all or nothing and goes only to your models; an existing name is never
overwritten. Follow the calls in **Copilot Activity**; each changed element links to its designer.

**F&O Code Reviewer** reviews before merge:

> Review my branch against main: the CustGroup extensions and the enum. Check labels, extension naming and anything
> that could collide with other models.

When you're happy, **End Copilot Checkpoint (Keep Changes)**. If not, **Revert Copilot Changes Since the Checkpoint…**.

Checkpoints:
- The plan names the elements before anything is created.
- No standard element changed; only `ContosoExtensions` elements in Copilot Activity.
- BUILD SUCCEEDED and no best practice errors.
- The field appears in the form layout and, after deploy and sync, in the web client.

## Checklist

- [ ] Standard checked: no existing field does the job; no collision in other extensions.
- [ ] Enum created with labelled values.
- [ ] Table extension `CustGroup.ContosoExtensions` with the labelled field.
- [ ] Form extension `CustGroup.ContosoExtensions` with the control in the right place.
- [ ] Build and best practice clean.
- [ ] Deployed with Module sync (UDE) or tables synchronized (cloud-hosted/VHD).
- [ ] Field visible and editable in the web client; value in Browse Table Data.
- [ ] Integration and upgrade impact checked.
- [ ] Changes reviewed and committed.

## Related

- [Create-Extension](Create-Extension)
- [Create-Code-Extension](Create-Code-Extension)
- [Element-Designer](Element-Designer)
- [Properties-Grid-and-Pickers](Properties-Grid-and-Pickers)
- [Form-Layout-and-Form-Extensions](Form-Layout-and-Form-Extensions)
- [Form-Designer-and-Preview](Form-Designer-and-Preview)
- [Label-Editor](Label-Editor)
- [Synchronize-Database](Synchronize-Database)
- [Scenario-Build-a-Feature-End-to-End](Scenario-Build-a-Feature-End-to-End)
- [Scenario-Expose-Data-to-an-Integration](Scenario-Expose-Data-to-an-Integration)
