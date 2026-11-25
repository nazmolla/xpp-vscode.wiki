# Element Designer

Every element type opens in a designer with a **node tree** and a **Properties grid**. Both are generated from the same metadata classes Visual Studio's designer uses (`[AxProperty]` attributes become properties, `[AxCollectionProperty]` become child nodes), so the node order, names and icons match.

![Table designer](images/table-designer.png)

## Properties grid

- Filter, categories, and changed values marked.
- **Label picker:** find an existing label or create one.
- **Element pickers** (`Alt+Down`) for properties that point to an element (EDT, enum, table, …).
- **Go to Referenced Element…** opens what a property points to.

## Editing

- **New** (any node type the folder accepts), **New Method…**, **Override Method…**
- **Rename…**, **Duplicate…**, **Move Up**, **Move Down**, **Delete**
- **Add from Application Explorer…**, or drag and drop from the Application Explorer with Visual Studio's drop rules (a table onto a form's data sources, a field onto a grid, …)
- Undo `Ctrl+Z`, redo `Ctrl+Y`

Renaming a field of your own table also updates the code and metadata of your other elements that use it.

## Events

- **Copy Event Handler Method** (or double-click an event) copies Visual Studio's handler code, with the right attribute, to the clipboard.
- **Find Event Handlers** lists the handlers that already subscribe.

## Forms

The form designer adds a preview drawn like the web client:

- the action pane with working tabs and menu buttons;
- list and details views of details forms;
- fast tabs that open and close, with their summaries;
- table of contents, grids and fields.

Width, Height, DisplayLength, ArrangeMethod, Columns, VisibleRows and multi-line show as you change them. Clicking a part of the preview selects its control. **Show hidden controls and markers** shows controls whose Visible is No and outlines what extensions added and what a configuration key controls.

![Form designer with preview](images/form-designer.png)

**Open Form Layout…** shows the effective layout of a standard form with all its extensions applied:

![Form layout](images/form-layout.png)

## Extensions

Extensions show the base element's nodes; the extension's own nodes are **bold**. Elements outside your models are read-only and the editor title offers **Create Extension**.

## Compare

**Compare Metadata…** shows two elements (or two versions) side by side in VS Code's diff editor; **Compare Code…** does the same for the X++ source.
