# Form Designer and Preview

When you open a form (or a form extension) in the [Element Designer](Element-Designer), a third pane draws the form the way the Finance and Operations web client shows it: the action pane, the page header, tabs, fast tabs, table of contents, grids, groups and fields. The preview follows the form pattern and the layout properties of the controls, updates when you change a property, and is linked to the node tree: click a control in the preview to select it in the tree, select a node in the tree to show it in the preview. Visual Studio's form designer has a preview pane too; F&O Studio's draws the web client's look.

![CustGroup form designer with the web client preview](images/form-designer.png)

## When to use it

- You want to see what a standard form looks like without opening the web client, for example to find where a field sits before you extend the form.
- You change layout properties on your own form (`Width`, `Columns`, `ArrangeMethod`, `DisplayLength`, ...) and want to see the effect immediately.
- You want to see which controls are hidden, which ones extensions added, and which ones depend on a configuration key.
- You want to find a control in a large form tree: click it in the preview.

To add fields and groups to a standard form through a form extension, use the form layout view instead: [Form Layout and Form Extensions](Form-Layout-and-Form-Extensions).

## Before you start

- F&O Studio is connected to an environment with metadata (UDE, cloud-hosted or VHD). The preview is drawn from local metadata only; it does not call the environment.
- Changing the form needs the form to be in one of your own models. Standard forms are read-only in the designer.

## How to use it

### Opening the form designer

1. In the Application Explorer or the project view, click a form, or right-click it > **Open Designer**.
2. The designer opens with the node tree, the Properties grid and, on the right, the preview.

A form extension (for example `CustGroup.ContosoExtensions`) opens the same way. Its preview shows the base form with all its extensions merged.

### Working with the preview

- **Click a control** in the preview: the tree expands to it and selects it, and the Properties grid shows its properties.
- **Select a node** in the tree: the preview highlights the control and scrolls to it. When the control is on a tab page that is not shown, in a closed fast tab, on another action pane tab or in the details view of a details form, the preview switches there first.
- **Click a tab header, action pane tab or fast tab header**: the preview switches tab or opens and closes the fast tab, and selects that page in the tree.
- **Menu buttons and drop dialog buttons** open their list below them, as in the web client. A drop dialog without items shows "Opens <caption> as a drop dialog". Click elsewhere to close the list.
- **Details forms** (patterns Details Master and Details Transaction) open on the list (grid) view, as the web client does. Click the link in the first grid column, or double-click the list, to open the details view. The back button or the form name link in the header returns to the list.

The other toolbar buttons (Edit or Save, search, More, Office, attachments, refresh, open in new window) are drawn for the look only; they do nothing.

### Show hidden controls and markers

The check box **Show hidden controls and markers** at the top of the preview:

- shows controls whose `Visible` is `No` (dimmed);
- outlines controls added by extensions with a green dashed line;
- outlines controls that a configuration key controls with an amber dotted line (amber dashed when both apply).

Hovering any control shows a tooltip with its name and, when it applies, "added by <extension>" and "configuration key <key>". The web client hides a control whose configuration key is off in the environment; the preview only marks these, because whether a key is on is environment data.

When you select a hidden control in the tree while the check box is off, the preview shows that control and its parents dimmed so you can find it.

### Changing the form

On a form of your own model, change properties in the Properties grid. After every property change the tree and the preview are reloaded, so the drawing follows your edit. Node operations (New, Rename, Duplicate, Move Up/Down, Delete, drag and drop) work as described in [Element Designer](Element-Designer). Undo a property change with **Ctrl+Z**.

## How the preview lays out a form

The preview applies the web client's layout rules. Knowing them helps you predict what a property change does.

### Page

- The **action pane** sits at the top as a card: a toolbar row with Back, then Edit (read mode) or Save (other forms with a data source, except dialogs), then the buttons placed directly on the action pane, then the action pane tabs. Without tabs, an **Options** tab is drawn. The active tab's button groups are shown below in a flyout, each group with its caption.
- **Command buttons without a label** show the web client's caption for their command: New, Delete, Save, Refresh, Edit, Copy, Paste, Print, Find. Menu item buttons without a label show the menu item's label.
- The **page header** shows the form caption and a "Standard view" selector. List pages, simple lists and details forms put the caption above the view selector (the details view shows the form name as a link back to the list); other forms put the view selector above the caption.
- Forms with a **Details** pattern open in read mode (fields read, underlined); other forms open in edit mode (fields boxed).
- A group with style `DetailTitleContainer` is the record title of details forms and is not drawn in the body.

### Tabs

A tab control is drawn by its `Style`: `FastTabs`, `VerticalTabs`, `Tabs` or `Panorama`. When the style is `Auto`, the form pattern decides:

| Pattern | Tab at the top levels is drawn as |
|---|---|
| Table of Contents | Vertical tabs (a navigation list on the left) |
| Details Master, Simple Details, Details Transaction | Fast tabs |
| Others | Tabs; deeper tabs whose pages hold only groups and tabs become fast tabs |

- **Fast tabs:** only the first one is open, as in the web client. Closed fast tabs show their summary fields in the header (controls with `FastTabSummary` = Yes), drawn as `--` because the preview has no data.
- **Table of contents:** the vertical tab's pages show their fast tabs as sections of a white panel.
- On **details forms**, the main tab with a `DetailsFormGrid` page and a `DetailsFormDetails` page (or the transaction variants) switches between list and details view instead of showing tab headers.

### Groups

- A group's caption shows when it has a label and its `FrameType` is not `None`.
- **Child groups side by side:** when every child of a group is a container (group, tab, grid, ...) and the group's `Columns` is Auto (-1) or more than 1, the children sit next to each other and wrap. With `Columns` = 1 they stack.
- **ArrangeMethod:** `HorizontalLeft`, `HorizontalRight` and `HorizontalWrap` put every child in one row (`HorizontalRight` aligns them right; only `HorizontalWrap` wraps). `Vertical` is the default and changes nothing.
- A group of fields with `Columns` greater than 1 flows its fields into that many columns.
- A tab page whose children are all containers also lays them out side by side.
- A group bound to a table field group (`DataGroup`) and without child controls shows the field group's fields.
- A group with style `CustomFilter` is the list page filter row: quick filter and filter fields side by side.
- With markers on, an empty group shows "empty".

### Fields

The field drawing follows the bound table field (or the control type when the control is not bound):

| Field | Drawn as |
|---|---|
| Enum `NoYes` (or boolean) | Toggle with "No" |
| Other enums, combo boxes | Drop-down |
| Integer and real | Number box |
| Int64 (reference), reference groups, segmented entries | Box with a drop-down arrow |
| Date, date-time | Box with a calendar icon |
| Text | Text box; multi-line text (`MultiLine` = Yes or `DisplayHeight` > 1) is `DisplayHeight` lines high (3 when not set) |

- The field label is the control's label, else the table field's label, else its EDT's (following `Extends`), else its enum's. `ShowLabel` = No hides it.
- `DisplayLength` (with `DisplayLengthMode` Fixed) sets the width: about 7.4 pixels per character plus padding.
- `Alignment` Right or Center aligns the value.
- Controls bind to derived data sources (table inheritance) and referenced data sources by name; labels resolve through them.

### Size properties

- `WidthMode` Manual with `Width`, and `HeightMode` Manual with `Height`, are pixels.
- `WidthMode` SizeToAvailable fills the space left in the container.
- Defaults are left out: `Width`/`Height` count only in Manual mode, `DisplayLength` only in Fixed mode.

### Grids

A grid draws its columns (labels as above, numbers right-aligned) and placeholder rows. The first column looks like the record link. `VisibleRows` (with `VisibleRowsMode` Fixed) sets the number of rows, up to 30; a grid with `HeightMode` SizeToAvailable shows 8 rows; otherwise 4. List views and trees are drawn like grids.

## Options and settings

The preview has no settings. The **Show hidden controls and markers** check box is per preview and is not saved.

## How it works

- The preview is [media/formPreview.js](https://github.com/nazmolla/xpp-vscode/blob/main/media/formPreview.js) with [media/formPreview.css](https://github.com/nazmolla/xpp-vscode/blob/main/media/formPreview.css). The same script draws the preview in the form layout view ([media/designer.js](https://github.com/nazmolla/xpp-vscode/blob/main/media/designer.js)). Sizes, fonts and colours were measured on a live web client page (light theme).
- The element designer ([src/elementDesigner.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/elementDesigner.ts)) loads the element tree and, for forms and form extensions, the bridge action `get_form_tree` for the base form.
- `get_form_tree` ([MetaModelBridge.Designer.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.Designer.cs)) builds the effective form: copies of the base form and of every form extension are merged with D365FO's extension merger ([MetaModelBridge.FormExtensions.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.FormExtensions.cs)). It returns the caption, pattern, extension names, data sources (with the extension that added them) and the control tree, at most 3,000 controls.
- Per control the server adds what the drawing needs ([MetaModelBridge.FormRender.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.FormRender.cs)): the resolved label, the field kind, the fields of a bound field group, style, columns, frame type, show label, visible, command, fast tab summary, configuration key (the control's own, else its menu item's), the extension that added it, and only the non-default size and arrangement properties.
- Labels are resolved from the en-US label text files and cached per file with its write time, so a label you create shows its text right away.
- Clicking in the preview sends the control name to the tree; form control names are unique in a form.

## Limitations

- The preview is a drawing, not a running form. There is no data, no lookups, no code, and the toolbar buttons do nothing.
- Configuration keys are marked, not evaluated.
- Form parts, custom controls and other control types the preview does not know are drawn as a box with their type and caption.
- **Forthcoming (unreleased after v0.19.1):** native tree controls may show a sample hierarchy, not live business
  data. Custom JavaScript-backed controls are placeholders in the preview; their scripts are not executed.
- Only en-US label texts are shown.
- Forms with more than 3,000 controls are cut off.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No preview pane | The element is not a form or form extension, or `get_form_tree` failed | Check the designer's error line; refresh with **Refresh Designer** |
| A control is missing from the preview | Its `Visible` is `No` | Turn on **Show hidden controls and markers**, or select the control in the tree |
| A field shows an `@...` reference instead of text | The label file or label was not found in en-US | Check the label in the [Label Editor](Label-Editor) |
| The preview did not change after a property edit | The edit failed (see the error line) or the property is not one the preview draws | Check the message; see the layout rules above |

## Related

- [Element Designer](Element-Designer)
- [Properties Grid and Pickers](Properties-Grid-and-Pickers)
- [Form Layout and Form Extensions](Form-Layout-and-Form-Extensions)
- [Event Handlers](Event-Handlers)
- [Scenario: Extend a Standard Form and Table](Scenario-Extend-a-Standard-Form-and-Table)
- [Compared with Visual Studio](Compared-with-Visual-Studio)
