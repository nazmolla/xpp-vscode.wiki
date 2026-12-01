# Wizard: Form from Pattern

**New Form from Pattern…** creates a form from one of Dynamics 365 Finance & Operations' form patterns, the templates that decide how a form looks and that the build checks. You pick the pattern and the table, and F&O Studio creates every control the pattern requires, sets the property values it requires and then lets you map the table's fields into the pattern's slots. **Apply Form Pattern…** does the same for a form you already have.

A pattern such as Simple List requires an action pane, a custom filter group with a quick filter, and a grid with fixed property values. When one of them is missing or has the wrong value, the build fails with errors such as *PatternControlMissingChild* or *PatternPropertyRequiredValue*. Creating these controls by hand takes several passes through the build. Here they come from Microsoft's own pattern definitions, so the new form passes the pattern check right away.

## When to use it

- You need a new form for a table: a setup list, a list with details, a details form with a grid, a transaction form, a dialog, a workspace.
- You have a form without a pattern, or with a pattern whose controls are incomplete, and the build reports pattern errors.
- You want to change a form's pattern and keep its controls.

## Before you start

- The metadata server runs ([Connect to Environment](Connect-to-Environment)).
- The table exists, with its fields and field groups, if the form shows data. Dialogs and workspaces can do without one.
- A D365FO project is open if the form should be added to it ([D365FO Projects](D365FO-Projects)); otherwise you pick the model.

## How to use it

### Where to find it

| Place | How |
|---|---|
| Dynamics 365 view | **Create > New Form from Pattern…** |
| New Element | **User interface > Form from pattern** |
| Command Palette | **F&O Studio: New Form from Pattern…** |
| Apply to an existing form | Right-click one of your forms in the project view or Application Explorer > **Apply Form Pattern…**, or the element designer's `…` menu on a form |

### Prompts

| # | Prompt (title) | What to enter | Example |
|---|---|---|---|
| 1 | **New Form in &lt;model&gt;** | Form name with your prefix; a taken name is reported while you type | `ContosoVehicleGroup` |
| 2 | **New form &lt;name&gt;: pattern** | The pattern. The common ones come first; each shows the controls it requires | Simple List |
| 3 | **New form &lt;name&gt;: data source** | The table the form shows; leave empty for a form without a data source | `ContosoVehicleGroup` |
| 4 | **&lt;name&gt;: &lt;slot&gt;**, once per field slot | The fields or field groups that go into that grid, tab page or group. A grid starts with the fields of the table's `Overview` field group, the first details slot with the group itself | `ContosoVehicleGroupId`, `Description` |

Escape on prompts 1 to 3 cancels without creating anything. Escape on a slot leaves it empty.

### Result

The form is created in the model, the pattern is applied and the form is added to the project. The message says how many controls were added and whether the build's pattern check passes. **Open Designer** opens the form, and **Show Changes** opens the **X++ Form Patterns** output, which lists every control and property value set. If the pattern applies but leaves findings, for example a caption to replace with a label, they are listed there too.

### Apply Form Pattern on an existing form

1. Pick the pattern. The form's own pattern is first, marked *add what it is missing*.
2. A confirmation shows how many controls will be added and how many other changes are made; existing controls are kept. **Show Changes** lists them before anything is saved.
3. **Apply** saves. **Apply and Map Fields** first asks for the fields of the empty slots, as in the wizard.
4. When the form already has everything the pattern requires, nothing is changed and the message says so.

## What it creates

For Simple List on table `ContosoVehicleGroup`, with the key and description mapped into the grid:

| Control | Type | Content |
|---|---|---|
| Design | | Pattern `SimpleList` 1.1, Style SimpleList, data source and title data source = the table |
| `ActionPane` | Action pane | Style Standard, for your buttons |
| `CustomFilterGroup` | Group | Pattern `CustomAndQuickFilters`, Style CustomFilter and the other required values |
| `QuickFilter` | Quick filter | Filters `SimpleListGrid`, default column = its first column |
| `SimpleListGrid` | Grid | Style Tabular, sized to the form, bound to the data source |
| `SimpleListGrid_ContosoVehicleGroupId`, `SimpleListGrid_Description` | String controls | Bound to the fields |

The data source is added to the form, with all the table's fields, when the form has none for the table. Controls are named after the pattern's parts, for example `DetailsHeader`, `MainGrid`, `TOCPageBodyGroup` and `DialogCommitContainer`. Mapped fields are named `<slot>_<field>`, and mapped field groups are named `<slot>_<group>`, with one control per field.

All 34 form patterns of the platform are supported, including Details Master, Details Transaction, Simple List and Details, List Page, Table of Contents, the dialogs, lookups, form parts, Task, Wizard and the workspaces. Nested patterns are applied too: a tab page gets Fields and Field Groups, a filter group gets Custom and Quick Filters, and a workspace section gets its section pattern.

## With Copilot

The agent tool `xpp_apply_form_pattern` uses the same engine ([Agent Tools: Metadata](Agent-Tools-Metadata)). Without a form it lists the patterns. With `preview: true` it shows the controls it would add and the field slots. With `bindings` it applies the pattern and fills the slots. The F&O Developer agent creates new forms this way instead of writing pattern controls by hand.

## How it works

1. The pattern definitions, the analyzer and the validator are Microsoft's (`Microsoft.Dynamics.AX.Metadata.Patterns` and the build's `AxFormPatternValidator`), read from your installation.
2. F&O Studio walks the pattern's tree and matches each of the form's controls to it. Where the form already has controls, Microsoft's pattern analyzer decides what matches what. Missing required controls are inserted in pattern order, and a container that gets a sub-pattern gets that pattern's required controls as well.
3. The property values the pattern requires are set by the analyzer's own findings, a few passes until nothing changes. The quick filter is pointed at its nearest grid, a grid's default action at its details button, and required captions get a readable placeholder.
4. The fields you pick become bound controls, of the control type that fits the field.
5. Before saving, the build's pattern validator runs on the result. What it still reports is listed, and the form is saved through Microsoft's metadata API.
6. Re-applying a form's own pattern adds only what that validator reports missing. Containers that pass are left alone, even where the analyzer can't tell their structure apart.
7. `scripts/form-pattern-test.js` applies every pattern to a new form, builds the model (no errors or warnings in those forms), checks that applying again adds nothing and that standard forms get nothing added, and cleans up.

## Limitations

- Patterns on single containers are applied as part of the form's pattern; you can't yet apply a sub-pattern to one group or tab page on its own.
- Captions that a pattern requires (workspaces and their sections) get the control's name as text; replace them with labels.
- Optional parts of a pattern (a footer, extra tab pages, custom filter fields) are not created; add them in the element designer or map fields into them.
- Buttons, menu items and form methods are yours to add.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *Form '…' belongs to …, which you can't change* | Apply Form Pattern works on forms of your own models | Create a form extension instead ([Form Layout and Form Extensions](Form-Layout-and-Form-Extensions)) |
| *field '…' not found on the data source* | The field isn't on the table or its extensions | Add the field to the table first |
| *a grid takes fields, not field groups* | A field group was mapped into a grid | Map its fields instead |
| The result lists remaining findings | The form had controls the pattern doesn't allow there, or a caption is required | Read the findings in the **X++ Form Patterns** output and change those controls |
| Nothing is added on an existing form | It already has everything its pattern requires | Nothing to do; the remaining findings, if any, are about other controls |

## Related

- [Wizard Table with Form](Wizard-Table-with-Form)
- [New Element](New-Element)
- [Element Designer](Element-Designer)
- [Form Designer and Preview](Form-Designer-and-Preview)
- [Form Layout and Form Extensions](Form-Layout-and-Form-Extensions)
- [Agent Tools: Metadata](Agent-Tools-Metadata)
