# Report Designer

The Report Designer lays out the precision design (SSRS RDL) of a D365FO report in VS Code: a page with margins,
header, body and footer, rulers in millimetres or inches, grid and snap, and textboxes, rectangles, lines, images and
tablixes you place to the tenth of a millimetre. It is the VS Code counterpart of Visual Studio's precision design
editor, with layout warnings for preprinted stationery, a scanned-form overlay and a preview by Microsoft's report
engine.

## When to use it

- You need exact positions: cheques, preprinted purchase orders, invoices, labels, forms with boxes.
- You want to change a precision design you generated from an auto design.
- You want to copy the layout of a standard report into your own report and adjust it.

For list-style reports whose layout SSRS can generate, an auto design is often enough (see
[Report-Element-Designer](Report-Element-Designer)).

## Before you start

- The report exists and has at least one dataset if you want to place fields (see [Report-Datasets](Report-Datasets)).
- To change a report, it must be in a model you can change. Standard reports open read-only.
- For the preview: Microsoft's Report Viewer runtime (see [Report-Preview](Report-Preview)).

## How to use it

### Open a design

- Element designer: right-click the report or a precision design → **Open Report Designer**, or double-click a
  precision design (or select it and press `Enter`).
- Application Explorer or project view: right-click a report → **Open Report Designer**.
- Command palette: **F&O Studio: Open Report Designer** asks for the report name.

Which design opens:

- You picked a design: that one.
- The report has several designs: a quick pick lists them. An auto design is marked "auto design: creates a precision
  design from it"; picking it runs **Create Precision Design…**.
- The report has no precision design: the designer shows the report's auto designs with a button **Create precision
  design from *name*…** for each, and **Create blank precision design** with a name box (default `Report`).

Each design opens once: opening it again shows the existing tab. The tab title is `Report.Design [Report]`, with `●` in
front while there are unsaved changes.

### The window

| Area | Content |
|---|---|
| Toolbar | Report name, the **Design** drop-down (switches design; auto designs are listed as "(auto design: create a precision design…)"), model name and "read-only" for standard reports, then the tool groups below. |
| Report data (left) | Datasets with their fields and types, **Parameters** (without the hidden `AX_*` ones), **Built-in fields**, and **Labels**. |
| Page (centre) | The sheet with rulers, margins (dashed), the page header, body and page footer, and the items. |
| Properties (right) | Properties of the selection, or of the page when nothing is selected. |
| Warnings | Layout warnings under the page. |
| Status bar | Pointer position in mm and inches, the selected item's position and size in mm from the sheet's top-left corner, and messages. |

The body area beyond the first page (a body taller than the paper) is hatched in red. Items whose Hidden is `true` are
drawn faded; items hidden by an expression have a dashed outline; textboxes that can grow have an orange corner mark.
Text shows fields as `«Field»`, parameters as `[@Parameter]`, built-in fields as `[&PageNumber]`, labels with their
text (when the label is found), and other expressions as `«Expr»`.

### Toolbar

| Group | Buttons |
|---|---|
| File | **Save** (`Ctrl+S`), **Undo** (`Ctrl+Z`), **Redo** (`Ctrl+Y`) |
| Add | **Textbox**, **Rectangle**, **Line**, **Image**: click the button, then click on the page. `Escape` cancels. |
| Arrange | **Align lefts / centers / rights / tops / middles / bottoms** (to the first selected item), **Make same width**, **Make same height** (two or more items), **Distribute horizontally / vertically** (three or more), **Bring to front**, **Send to back** |
| Zoom | **Zoom out**, **Zoom in** (steps of 25 %, from 25 % to 800 %), **Actual size (100%)** |
| Grid | **Show grid**, **Snap to grid**, grid size (0.5 mm, 1 mm, 2 mm, 0.1 in, 1/8 in, 5 mm), **Scan overlay**, **Measure** |
| Mode | **Design**, **Preview** |
| Other | **View the RDL** (opens the current RDL as an untitled XML document), **Report properties** (opens the report in the element designer) |

Zoom, grid settings and preview settings are remembered for the panel.

### Adding items

| Item | Created with |
|---|---|
| Textbox | 40 × 5 mm, Segoe UI 9 pt, no border, padding 0, Can grow off |
| Rectangle | 50 × 30 mm, solid border |
| Line | 50 mm horizontal, solid 1 pt |
| Image | asks for an image file (png, jpg, jpeg, bmp, gif, tif, tiff), embeds it in the report and places it at 30 × 20 mm, Fit proportional |

Items go into the section or rectangle you click in. New names are the type plus a number (`Textbox1`). Positions snap
to the grid when snap is on.

### Placing data

Drag from the **Report data** pane:

| Dragged | Onto the page | Into a tablix cell |
|---|---|---|
| Dataset field | Textbox `=First(Fields!Name.Value, "DataSet")` | `=Fields!Name.Value` when the tablix uses the same dataset |
| Parameter | `=Parameters!Name.Value` | same |
| Built-in field | `=Globals!PageNumber` (also TotalPages, OverallPageNumber, OverallTotalPages, ExecutionTime, ReportName, RenderFormat.Name) | same |

Labels: type a label reference in the **Labels** box (`@SYS12345` or `@File:Id`) and click the add button. A textbox
`=Labels!@…` is placed at 5 mm, 5 mm in the body. Double-click a textbox to jump to its **Value**.

### Selecting, moving and resizing

- Click an item to select it; `Ctrl`+click or `Shift`+click adds or removes items. The first selected item is the
  reference for align and same-size.
- Drag on an empty area to select with a rectangle (items fully inside).
- Drag an item to move it; drag one of the eight handles to resize it (one item selected). Moves snap to the grid when
  snap is on.
- Click the table grip on a tablix to select the tablix; click a cell to select its textbox.
- Items inside tablix cells don't move or resize with the mouse or keys; change column widths and row heights instead.

### Keyboard

The page must have focus (click it first).

| Key | Action |
|---|---|
| Arrow keys | Move the selection by the grid size (snap on) or 0.5 mm (snap off) |
| `Ctrl`+arrow keys | Move by 0.1 mm |
| `Shift`+arrow keys | Resize by the same step (`Ctrl`+`Shift`+arrow: by 0.1 mm) |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy, cut, paste. Pasted items are renamed and offset by 2 mm; they go into the selected rectangle or the selection's container. |
| `Ctrl+D` | Duplicate (copy and paste) |
| `Delete` | Delete the selection. In a tablix cell, clears the textbox's value. |
| `Ctrl+A` | Select every item of the body |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo (up to 200 steps) |
| `Ctrl+S` | Save |
| `Escape` | Cancel the add or measure tool and clear the selection |
| `Alt`+drag | Measure |

### Properties

With one item selected:

| Group | Properties |
|---|---|
| General | **Name** (letters, digits, underscores; must be unused) |
| Position (mm from the container) | **x**, **y**, **Width**, **Height**, **Z-order**; a hint shows the position on the sheet |
| Visibility | **Hidden**: `true`, `false` or an expression |
| Text (textbox) | **Value** (text or expression), **Can grow**, **Can shrink**, **Format** (.NET format such as `N2`, `d`, `dd/MM/yyyy`) |
| Font (textbox) | **Family** (suggests the fonts D365FO reports offer, marked when installed here), **Size (pt)**, **Weight**, **Style**, **Decoration**, **Color** |
| Alignment and padding (textbox) | **Horizontal**, **Vertical**, **Padding left/right/top/bottom (pt)** |
| Border and fill (textbox, rectangle, image) | **Border**, **Border width**, **Border color**, **Background** |
| Line | **Style**, **Width**, **Color** |
| Image | **Source** (Embedded, Database, External), **Value**, **Sizing** (AutoSize, Fit, FitProportional, Clip), **Embed image…** |
| Tablix | **Dataset**, **Keep together**, **No rows message**, column widths and row heights in mm, its groups |
| Cell (item in a tablix) | **Column left**, **Column right**, **Delete column**, **Row above**, **Row below**, **Delete row**, **Column width (mm)**, **Row height (mm)**, **Select tablix** |

With several items selected, the panel says how many and points to the toolbar.

With nothing selected, the panel shows the page:

| Group | Properties |
|---|---|
| Paper (mm) | **Size** presets (Letter portrait/landscape, Legal portrait, A4 portrait/landscape, A5 portrait, Executive portrait, Cheque 8.5 x 3.5 in, or Custom), **Width**, **Height** |
| Margins (mm) | **Left**, **Right**, **Top**, **Bottom** |
| Body (mm) | **Width**, **Height**, **Fit width to page** |
| Page header / Page footer | **Show**, **Height (mm)**, **First page**, **Last page** |
| Design | **Units for new sizes** (inches, centimetres, millimetres) and the RDL schema version |
| Scan overlay | See [Scan-Overlay-and-Measure](Scan-Overlay-and-Measure) |

Values you type are in mm; the designer writes them back in the unit the RDL already used for that value (inches stay
inches). New values use the design's unit (`rd:ReportUnitType`), or the one you pick under **Units for new sizes**.

### Warnings

Shown under the page while you design, and again after saving:

- Body width plus margins wider than the page: every page gets an extra blank page.
- Body height taller than the space between header and footer: the body breaks onto another page.
- A font that is not in Microsoft's list of fonts available to D365FO reports (the cloud substitutes another), or that
  is not installed on this machine (the preview substitutes it).
- A textbox that can grow and pushes the items below it down.
- An item that ends right of the body's edge.

### Saving

**Save** (`Ctrl+S`) stores the RDL as the precision design's text through the metadata API. Images embedded in the RDL
become the report's embedded images. The status bar says to build the model to compile the report (see
[Report-Build](Report-Build)).

Unsaved changes are kept as a draft. When you reopen the design after closing VS Code or the tab, you are asked
**Restore Changes** or **Discard**. Closing the tab with unsaved changes shows a warning. Switching designs with unsaved
changes asks **Discard and Switch**.

### Standard reports

A report in a model you can't change opens read-only, with a banner and **Duplicate into my model…**. Duplicate the
report into your model (Microsoft's extension pattern for report layouts), change the copy, then select it in print
management or redirect the controller to it.

## Options and settings

No settings. Zoom, grid, preview settings and the scan placement are stored in the panel's state.

## How it works

- The panel is [src/reports/reportDesigner.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/reports/reportDesigner.ts);
  the editor is [media/reportDesigner.js](https://github.com/nazmolla/xpp-vscode/blob/main/media/reportDesigner.js).
  The RDL is edited as an XML DOM in the webview, so every element the designer doesn't touch (charts, gauges, maps,
  subreports, custom properties, code) is kept as it was, with its schema version (2005 to 2016) and units.
- Loading uses the bridge actions `report_info` and `get_report_design`, which return the RDL, the labels it uses with
  their text, the fonts D365FO supports (with an installed flag), the embedded images, datasets and parameters
  ([MetaModelBridge.Reports.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.Reports.cs)).
- **Save** calls `set_report_design` (a write action), which checks that the text is RDL in a known namespace, sets
  `AxReportPrecisionDesign.Text` and imports the embedded images. **Create blank precision design** saves the blank
  Letter design the same way.
- Warnings are computed in the webview and by `RdlPreview.Check` on the server
  ([server/Host/Reports/RdlPreview.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Host/Reports/RdlPreview.cs)).
  The supported font list is Microsoft's published list of fonts for D365FO reports, embedded in the server.
- Drafts are kept in the workspace state; the panel is restored after a window reload.

## Limitations

- Charts, gauges, maps, subreports and custom report items are drawn as placeholders ("kept as is"); change them in the
  RDL.
- Tablix: columns can be inserted and deleted only in tablixes without column groups (not in a matrix); rows only next
  to fixed rows (headers and footers), not inside a group.
- Rich text: the **Value** edits the first text run of the first paragraph; other runs and paragraphs are edited in the
  RDL.
- Borders set per side are drawn, but edited in the RDL.
- There is no expression editor: type expressions in **Value**, **Hidden** or the other fields.
- SSRS keeps overlapping items in PDF and print, but moves them apart in interactive (HTML) viewing; the preview renders
  like PDF and print.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "The design is not valid XML; open it as RDL text to fix it." | The saved RDL doesn't parse. | Fix it with **View the RDL** or the agent tools, then save it again. |
| "The design is not a report definition (root <Report> in one of the RDL 2005-2016 namespaces)." | Saving text that isn't RDL. | Keep the `Report` root and its namespace. |
| "'…' is not a valid, unused name." | The item name is taken or has other characters. | Use letters, digits and underscores, and a name not used in the design. |
| "This tablix has column groups (a matrix); change its columns in the RDL." | Column insert/delete on a matrix. | Edit the RDL. |
| "Rows can be added next to the tablix's fixed rows (headers and footers)…" | Row insert inside a group. | Edit the RDL. |
| Every page is followed by a blank page | Body width plus margins exceed the paper width. | Use **Fit width to page** under Body. |
| Nothing moves with the arrow keys | The page doesn't have focus, or the item is in a tablix cell. | Click the page first; change cell sizes through column widths and row heights. |
| Toolbar and properties are disabled | The report is in a model you can't change. | **Duplicate into my model…** |

## Related

- [Report-Element-Designer](Report-Element-Designer)
- [Report-Datasets](Report-Datasets)
- [Report-Preview](Report-Preview)
- [Scan-Overlay-and-Measure](Scan-Overlay-and-Measure)
- [Report-Build](Report-Build)
- [Agent-Tools-Reports](Agent-Tools-Reports)
- [Scenario-Report-from-a-Scanned-Document](Scenario-Report-from-a-Scanned-Document)
- [Compared-with-Visual-Studio](Compared-with-Visual-Studio)
