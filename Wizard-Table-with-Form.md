# Wizard: Table with Form

**New Table with Form…** creates a setup table with its list form, following the standard "group" pattern of `CustGroup`: a key EDT, a table with an alternate key, field groups and `find`/`exist` methods, a SimpleList form with a quick filter and a grid, a display menu item, and View and Maintain privileges. In Visual Studio you create these six elements by hand and apply the form pattern yourself.

## When to use it

- You need a new setup or reference table (groups, codes, types) that users maintain in a simple list.
- You want the table, its form, its menu item and its security in one step, consistent with standard setup forms.
- You plan to expose the table through a data entity afterwards ([Wizard Data Entity](Wizard-Data-Entity)).

## Before you start

- A D365FO project is open ([D365FO Projects](D365FO-Projects)).
- The metadata server runs ([Connect to Environment](Connect-to-Environment)).
- Optional: an `en-US` label file in your model, for the table and key field labels.

## How to use it

### Where to find it

| Place | How |
|---|---|
| Dynamics 365 view | **Create > New Table with Form…** |
| New Element | **Wizards > Table with form** |
| Command Palette | **F&O Studio: New Table with Form…** |

### Prompts

| # | Prompt (title) | What to enter | Example |
|---|---|---|---|
| 1 | **New table with form: name** | Table, form and menu item name with your prefix; the key field gets `Id` appended | `ContosoVehicleGroup` |
| 2 | **New table with form: label** | What users see as the form caption and menu item | `Vehicle groups` |
| 3 | **New table with form: key field label** | The label of the key field | `Vehicle group` |

The grey text in the boxes is a placeholder, not a default. An empty box or Escape cancels without creating anything.

### Result

The progress notification **Creating ContosoVehicleGroup…** shows each element. The final message says: *Add fields to ContosoVehicleGroup and its Overview field group, the menu item to a menu, and the privileges ContosoVehicleGroupView and ContosoVehicleGroupMaintain to duties.* **Open Table** and **Open Form** open the new elements in the designer.

## Elements created

For base name `ContosoVehicleGroup`:

| Element | Type | Content |
|---|---|---|
| `ContosoVehicleGroupId` | Extended data type | Extends `SysGroup`; label = the key field label |
| `ContosoVehicleGroup` | Table | Key field, `Description`, alternate key index, field groups, `find` and `exist` |
| `ContosoVehicleGroup` | Form | SimpleList pattern: action pane, quick filter, grid |
| `ContosoVehicleGroup` | Display menu item | Opens the form; label = the table label |
| `ContosoVehicleGroupView` | Security privilege | Read access to the menu item |
| `ContosoVehicleGroupMaintain` | Security privilege | Read, Update, Create and Delete access to the menu item |

### The table

| Part | Value |
|---|---|
| Fields | `ContosoVehicleGroupId` (EDT `ContosoVehicleGroupId`, Mandatory = Yes, AllowEdit = No) and `Description` (EDT `Description`) |
| Index | `ContosoVehicleGroupIdIdx` on the key field: no duplicates, alternate key |
| Primary index, cluster index, replacement key | `ContosoVehicleGroupIdIdx` |
| Field groups | `AutoLookup` (key, Description), `AutoIdentification` (key), `Overview` (key, Description) |
| Properties | Label = your label, `TableGroup` = Group, `CacheLookup` = Found, `TitleField1` = key, `TitleField2` = Description |

`AllowEdit = No` on the key means users enter the ID when they create a record and cannot change it afterwards.

### The form

| Part | Value |
|---|---|
| Data source | `ContosoVehicleGroup` on the table, InsertIfEmpty = No, with the two fields |
| Design | Caption = your label, Pattern `SimpleList` 1.1, Style SimpleList, Data source and Title data source = the table |
| `ActionPane` | Empty action pane for your buttons |
| `CustomFilterGroup` | Pattern `CustomAndQuickFilters`, with a `QuickFilter` control on the grid, default column the key field |
| `Grid` | Tabular grid with `Grid_ContosoVehicleGroupId` and `Grid_Description` |

The form opens in the [Form Designer and Preview](Form-Designer-and-Preview), which shows how the web client will render it.

## Generated code

The table's `find` and `exist` methods follow the standard setup table pattern:

```xpp
/// <summary>
/// Finds a ContosoVehicleGroup record by its key.
/// </summary>
/// <param name="_contosoVehicleGroupId">The key.</param>
/// <param name="_forUpdate">Select for update.</param>
/// <returns>The record; empty when it does not exist.</returns>
public static ContosoVehicleGroup find(ContosoVehicleGroupId _contosoVehicleGroupId, boolean _forUpdate = false)
{
    ContosoVehicleGroup contosoVehicleGroup;

    if (_contosoVehicleGroupId)
    {
        contosoVehicleGroup.selectForUpdate(_forUpdate);
        select firstonly contosoVehicleGroup where contosoVehicleGroup.ContosoVehicleGroupId == _contosoVehicleGroupId;
    }
    return contosoVehicleGroup;
}

/// <summary>
/// Whether a ContosoVehicleGroup record with the key exists.
/// </summary>
/// <param name="_contosoVehicleGroupId">The key.</param>
/// <returns>true when it exists.</returns>
public static boolean exist(ContosoVehicleGroupId _contosoVehicleGroupId)
{
    return _contosoVehicleGroupId && (select firstonly RecId from ContosoVehicleGroup where ContosoVehicleGroup.ContosoVehicleGroupId == _contosoVehicleGroupId).RecId != 0;
}
```

Use them from other code:

```xpp
if (!ContosoVehicleGroup::exist(vehicleGroupId))
{
    throw error(strFmt("Vehicle group %1 does not exist.", vehicleGroupId));
}
Description description = ContosoVehicleGroup::find(vehicleGroupId).Description;
```

## After the wizard

1. Add more fields to the table in the [Element Designer](Element-Designer), and add them to the `Overview` field group and the grid if they should show in the list.
2. Add the menu item to a menu, for example with a menu extension of the module's setup menu.
3. Add the privileges to duties: `View` for users who read the setup, `Maintain` for those who change it ([Add to Privilege](Add-to-Privilege), [Security View](Security-View)).
4. Build, synchronize the database and deploy ([Build Project and Model](Build-Project-and-Model), [Synchronize Database](Synchronize-Database), [Deploy to Environment](Deploy-to-Environment)).
5. Open the form in the web client with [Copy Name and Open in Browser](Copy-Name-and-Open-in-Browser).
6. Use the key EDT on other tables' fields that refer to this table, and add a relation to the table.
7. Optional: expose the table with [Wizard Data Entity](Wizard-Data-Entity).

## Labels

The wizard creates two labels in the first `en-US` label file of your model: ID = the base name with your label (table, form caption, menu item and privileges), and ID = `<Base>Id` with the key field label (the EDT). Without a label file the plain texts are used.

## How it works

1. The prompts are in `newTableWithForm` in [src/scaffolding/wizards.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/wizards.ts); the elements are built by `tableFormElements` in [src/scaffolding/tableForm.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/tableForm.ts).
2. The table is sent with its fields, index, field groups, properties and methods; the form as typed metadata (data source, design and controls, including the quick filter's control extension properties). The metadata server saves both through Microsoft's metadata API.
3. **All or nothing:** if one element fails (for example the name is taken), the ones created before it are deleted again, and the error names the failing element.
4. `scripts/scaffold-test.js` creates a table with form with these builders, uses the table for the data entity test, builds the model and deletes everything. The generated code is meant to compile without errors or warnings.

## Limitations

- Two fields only (key and description); you add the rest.
- The form uses the SimpleList pattern. For tables with many fields, a SimpleListDetails or Details Master form fits better: create it with [Wizard Form from Pattern](Wizard-Form-from-Pattern), or apply that pattern to this form.
- The wizard does not add the menu item to a menu or the privileges to duties.
- Labels created before a failure stay in the label file.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *Edt ContosoVehicleGroupId: ... already exists ...* or *Table ContosoVehicleGroup: ... already exists ...* | A generated name is taken | Choose another base name |
| The wizard closes without creating anything | A prompt was empty or cancelled | Run it again and fill all three prompts |
| New fields do not show on the form | They are not in the grid | Add grid controls in the form designer |
| Users cannot open the form | The privileges are not in their roles | Add the privileges to duties and roles |

## Related

- [New Element](New-Element)
- [Wizard Data Entity](Wizard-Data-Entity)
- [Wizard Form from Pattern](Wizard-Form-from-Pattern)
- [Element Designer](Element-Designer)
- [Form Designer and Preview](Form-Designer-and-Preview)
- [Wizard Approval Workflow](Wizard-Approval-Workflow)
- [Scenario: Build a Feature End to End](Scenario-Build-a-Feature-End-to-End)
