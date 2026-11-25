# Form Layout and Form Extensions

The form layout view shows a form with every extension merged into it: an outline of all controls, the web client preview, and a small properties panel. From it you add fields and groups to a form and hide, show or relabel existing controls. Changes to a standard form go into a form extension in your project's model (`<Form>.<YourModel>`), which F&O Studio creates and adds to your project the first time. It is the counterpart of opening a form extension in Visual Studio's designer, but you start from the form and see the merged result.

![CustGroup form layout with its extensions](images/form-layout.png)

## When to use it

- You need to add a field from a form data source to a standard form, after a given control or at the end of a group, tab page or the design.
- You need a new group (for example a field group for your new fields) on a standard form.
- You want to hide a standard control, show a hidden one, or give a control a different label, without touching the standard form.
- You want to see which extensions already change a form and which controls each one added, before you add your own.

For full control over a form extension (data sources, every control property, methods, events) open the extension itself in the [Element Designer](Element-Designer).

## Before you start

- F&O Studio is connected to an environment with metadata (UDE, cloud-hosted or VHD).
- A D365FO project (`.rnrproj`) is open. Its model receives the form extension. Without a project you see "Open a D365FO project (.rnrproj) so changes go into a form extension in its model."
- The form is not in your project's model. For a form of your own model the view refuses with "<Form> is in your own model; edit it directly. The designer only writes extensions for now." Edit such a form in the [Element Designer](Element-Designer).
- If you extend data, add the table fields first (for example with a table extension; see [Create Extension](Create-Extension)). The field picker lists the fields of the table and all its table extensions.

## How to use it

### Opening the form layout

| Place | How |
|---|---|
| Application Explorer or project view | Right-click a form > **Open Form Layout…** |
| Element designer of a form or form extension | **Form Layout** in the editor title, or right-click the element node > **Open Form Layout…** |
| Command Palette | **F&O Studio: Open Form Layout…**, then type the form name |

From a form extension, the view opens the base form (`CustGroup.ContosoExtensions` opens `CustGroup`). One tab per form, titled `<Form> [Design]`; it comes back after a window reload.

### What you see

- **Toolbar:** the form name, its model, "(read-only, changes go to a form extension)" for forms outside your models, the number and names of the form's extensions, and **Refresh**.
- **Outline (left):** every control of the merged form, with its name and type. Controls added by an extension are shown in green with a dashed outline; their tooltip says "Added by <extension>". Controls whose `Visible` is `No` are dimmed. Click the arrow to collapse or expand a container.
- **Preview (middle):** the web client drawing described in [Form Designer and Preview](Form-Designer-and-Preview), including **Show hidden controls and markers**. Clicking a control selects it in the outline.
- **Properties (right):** for the selected control: Type, Label, Data source, Data field, Field group, Visible, Added by (`(base form)` for standard controls) and the number of children, followed by the action buttons.

### Adding fields

1. Select where the fields go:
   - select a **container** (the design, a group, a tab page...) to add the fields at its end; the button reads **Add fields inside…**;
   - select a **control** that is not a container to add the fields right after it; the button reads **Add fields after…**.
2. Click the button.
3. Pick the **data source** the fields are bound to. Data sources added by extensions say "added by <extension>".
4. Pick one or more **fields** of that data source's table (including fields of table extensions). Each entry shows the field type, the EDT or enum, and the label. The list filters on all of these.
5. F&O Studio places one control per field, named `<DataSource>_<Field>` (a number is added when the name is taken), in the order you picked them.
6. The status bar shows "Added N field(s) in <extension>" and the view reloads with the new controls marked as added by your extension.

### Adding a group

1. Select a container (group added at its end) or a control (group added after it).
2. Click **Add group inside…** or **Add group after…**.
3. Enter the group name (letters, digits and `_`).
4. Enter the caption: plain text or a label reference such as `@ContosoLabels:OrderDetails`. Leave it empty for no caption.
5. The group is added. Select it and use **Add fields inside…** to fill it.

### Hiding, showing and relabelling controls

Select any control except the design:

- **Hide** sets `Visible` to `No` in your extension; **Show** (on a hidden control) sets it back to `Yes`.
- **Change label…** asks for the new label: text or a label reference (`@File:Id`). It is saved as a control modification in your extension.

The note under the buttons reminds you: "Changes are saved to the form extension <Form>.<YourModel> in your project."

### Example

You want the customer group form `CustGroup` to show a new field `ContosoReviewRequired` that a table extension `CustGroup.ContosoExtensions` adds:

1. Open **Open Form Layout…** on `CustGroup`.
2. In the outline, select the grid (or the group) where the field belongs.
3. **Add fields inside…** > data source `CustGroup` > field `ContosoReviewRequired`.
4. The control `CustGroup_ContosoReviewRequired` appears in green. The form extension `CustGroup.ContosoExtensions` (named after your project's model) is created in your model and added to your project.
5. Build the model (see [Build Project and Model](Build-Project-and-Model)).

## Options and settings

The form layout view has no settings. The target model is the model of the active project (see [D365FO Projects](D365FO-Projects)).

## How it works

- The view is [src/designer.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/designer.ts) with the webview [media/designer.js](https://github.com/nazmolla/xpp-vscode/blob/main/media/designer.js) and the shared preview [media/formPreview.js](https://github.com/nazmolla/xpp-vscode/blob/main/media/formPreview.js).
- It loads the merged form with bridge action `get_form_tree`. The server reads the base form and every form extension named `<Form>.*`, works on copies, and merges them with D365FO's extension merger, recording which extension added each control and data source ([MetaModelBridge.FormExtensions.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.FormExtensions.cs), [MetaModelBridge.Designer.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.Designer.cs)). Extensions that cannot be read show as warnings.
- Field pickers use `get_table_fields`, which returns the table's fields plus the fields of all its table extensions.
- Changes are sent as an object update: `controls` (new controls with parent, position `end` or `after` and previous sibling) or `controlModifications` (Visible, Label). The first change creates the extension with `create_object` for `AxFormExtension` in the project's model and adds it to the project with `add_to_project`; later changes use `update_object`. These are the same bridge actions the agent tools `xpp_create_object` and `xpp_update_object` use.
- When several fields are added after a control, each one is sent separately so that each anchors on the one before; fields added at the end of a container go in one request.
- On the server, a form extension update:
  1. checks the placement before anything is written: the parent exists and can contain controls, the previous sibling is a direct child of the parent, names are unique in the whole form, data sources and fields exist (a group bound to a field group gets one control per field);
  2. sets the property values the form's patterns require for the new controls;
  3. saves through the metadata provider;
  4. runs the compiler's form extension checks and, if the change introduces an error the build would report, restores the previous version and refuses with the build's message;
  5. re-applies all extensions with D365FO's applier and verifies that each control landed where requested.
- Errors the form already had before your change are reported but do not block it.

## Limitations

- The view writes only form extensions. It does not change forms of your own model, and it does not remove, move or rename existing controls; use the [Element Designer](Element-Designer) on your extension for that.
- New controls are added at the end of a container or after a control; to put one at the beginning, use the extension's designer or an agent with `xpp_update_object`.
- Only `Visible` and `Label` are changed from this view. Other properties of base controls are changed in the extension's designer.
- The extension name is always `<Form>.<ProjectModel>`. To write into another existing extension, open it in the element designer.
- The preview does not evaluate configuration keys (see [Form Designer and Preview](Form-Designer-and-Preview)).

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Open a D365FO project (.rnrproj) so changes go into a form extension in its model." | No active project | Open or select a project ([D365FO Projects](D365FO-Projects)) |
| "<Form> is in your own model; edit it directly. The designer only writes extensions for now." | The form belongs to your project's model | Edit it in the [Element Designer](Element-Designer) |
| "Form extension not saved. Fix these and retry ..." with a list | The placement check failed (parent not found, not a container, sibling under another parent, name already used, field not found...) | Select another target, or rename; refresh the view if other extensions changed |
| "Form extension not saved (previous version kept): with this change the build would report: ..." | The change breaks a form pattern or another compiler check | Put the control in a container whose pattern allows it; read the reported pattern rule |
| "Saved AxFormExtension ..., but the placement check failed" | The merge put a control somewhere other than requested | Check the outline; move the control in the extension's designer |
| The field you need is not in the field list | The table extension that adds it is not saved or not in the metadata yet | Create the field first, then **Refresh** |
| "The form is still loading." | An action was clicked before the tree loaded | Wait and retry |

## Related

- [Form Designer and Preview](Form-Designer-and-Preview)
- [Element Designer](Element-Designer)
- [Create Extension](Create-Extension)
- [Event Handlers](Event-Handlers)
- [Agent Tools Metadata](Agent-Tools-Metadata)
- [Scenario: Extend a Standard Form and Table](Scenario-Extend-a-Standard-Form-and-Table)
