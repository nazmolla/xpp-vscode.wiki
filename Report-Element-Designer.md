# Report Element Designer

An SSRS report (`AxReport`) opens in the F&O Studio element designer with the same tree and Properties window as Visual
Studio's report designer: Datasets, Designs, Images and Parameters. You add datasets, create auto designs and their data
regions, and generate precision designs from auto designs, all through Microsoft's metadata API. The layout of a
precision design is edited in the [Report Designer](Report-Designer); this page covers the report element itself.

## When to use it

- You need a new report and want to build it yourself, element by element, as you would in Visual Studio.
- You want to look at how a standard report (for example `Cheque_US`, `SalesInvoice`, `PurchPurchaseOrder`) is built:
  its datasets, designs and parameters.
- You want a quick list-style report: an auto design with a table or list region generated from a dataset.
- You want to turn an auto design into a precision design for exact positioning (preprinted forms, cheques).

If you want the whole chain (temporary table, data provider, contract, controller, menu item, privilege) created for
you, use the report wizard instead: see [Wizard-Report](Wizard-Report).

## Before you start

- An active D365FO configuration and the F&O Studio metadata server running (see [Getting-Started](Getting-Started)).
- A model you can change. Reports in standard models open read-only; you can still browse them.
- For report data provider datasets: a cross-reference database. The list of data provider classes comes from it (see
  [Report-Datasets](Report-Datasets)).

## How to use it

### Create an empty report

1. Run **New Element…** (Application Explorer, project view or the command palette).
2. Under **Reports**, pick **Report** ("empty report: add datasets and designs in the designer"). The wizard entry
   **Report (wizard)** is the other option and runs **New Report…**.
3. Enter the name, for example `ContosoCustGroupList`. The report is created in your model and opens in the element
   designer.

To open an existing report, click it in the [Application-Explorer](Application-Explorer) or the project view, or use
**Open Designer** from its context menu.

### The report tree

The tree follows Visual Studio's report designer:

| Node | What it holds |
|---|---|
| **Datasets** | The report's datasets (`DataSets` in metadata). Each dataset has **Fields**, **Field Groups** and **Parameters**. |
| **Designs** | Auto designs and precision designs. |
| **Images** | The report's embedded images (`EmbeddedImages`). |
| **Parameters** | The parameters of the default parameter group, listed directly. |

Some details match Visual Studio on purpose:

- An auto design shows its data regions (table, list, matrix, chart) directly under it. A table or list shows
  **Groupings**, **Sortings**, **Filters** and **Data**; the fields sit directly under **Data**. A matrix shows
  **Row Groupings**, **Column Groupings**, **Filters** and **Data**; a chart shows **Series**, **Filters** and **Data**.
- Visual Studio has no **Data Methods** node; F&O Studio hides it too (the data methods stay in the metadata).
- A precision design's `Text` property (the whole RDL) is not shown in the Properties window. You edit it in the
  [Report-Designer](Report-Designer).
- Report sub-objects such as **Page Size**, **Margin**, **Interactive Size**, **Size To Fit**, padding and styles are
  expandable rows in the Properties pane (for example `PageSize.Width`), not tree nodes.
- Property categories are alphabetical, and enum values read as in Visual Studio ("Report Data Provider" for
  `ReportDataProvider`); the value saved is still the enum name.

See [Element-Designer](Element-Designer) and [Properties-Grid-and-Pickers](Properties-Grid-and-Pickers) for the general
behaviour of the tree and the Properties grid.

### Add a dataset

1. Right-click **Datasets** and choose **New…**, then **Data Set**. The new dataset starts with **Dynamic Filters** off,
   as in Visual Studio.
2. Set **Data Source Type** (Query, Report Data Provider or Enum Provider).
3. Click the `…` button of the **Query** property (or press `Alt+Down` on it) to pick the source and its fields. The
   fields, the dataset parameters and the report parameters are filled in for you.

The full flow is on [Report-Datasets](Report-Datasets).

You can also drag a query or a class from the Application Explorer onto **Datasets**: a query creates a Query dataset
(`SELECT * FROM <query>`), a class creates a Report Data Provider dataset on the temporary table named in its
`SRSReportDataSetAttribute`. Then use the **Query** `…` button to fill the fields. See [Drag-and-Drop](Drag-and-Drop).

### Add a design

Right-click **Designs**, choose **New…**, then:

- **Auto Design**: a design whose layout SSRS generates from its data regions.
- **Precision Design**: a fixed layout. A new precision design starts as an empty page (Letter portrait, half-inch
  margins, 2016 RDL schema), which the Report Designer opens.

### Add a data region to an auto design

1. Right-click an auto design, or the **Designs** folder, and choose **Add Data Region from Data Set…**.
2. On **Designs**, enter the name of the new auto design (default `Report`, or `Report1` when `Report` is taken).
3. If the report has several datasets, pick one.
4. Pick the layout:
   - **Table**: one row per record, a column per field.
   - **List**: fields side by side, a block per record.

F&O Studio adds `Table1` (or `List1`, numbered on when taken) with every field of the dataset, except fields marked
not to be created in a data region (enum fields from the schema). A new auto design gets Letter page and interactive
sizes, half-inch margins and the standard layout template `ReportLayoutStyleTemplate`; tables use
`TableStyleTemplate`, lists `ListStyleTemplate`.

If the report has no dataset yet, you get a warning to add one first.

### Create a precision design from an auto design

1. Right-click an auto design and choose **Create Precision Design…**.
2. Enter the name of the new design (default `<auto design>Precision`; letters, digits and underscores).
3. F&O Studio runs Microsoft's report generator on the auto design, saves the result as a new precision design and
   opens it in the [Report-Designer](Report-Designer). The auto design stays as it is.

The auto design must have at least one data region. When a data region is shown in the document map, the new precision
design keeps that setting, as in Visual Studio.

### Open the Report Designer

- Right-click the report (root node) or a precision design and choose **Open Report Designer**.
- Double-click a precision design, or select it and press `Enter`.
- In the Application Explorer or project view, **Open Report Designer** is on the context menu of every report.

When the report has several designs and you didn't pick one, a quick pick asks which design to open. Picking an auto
design runs **Create Precision Design…** for it.

## Commands

| Command | Where | Effect |
|---|---|---|
| **New Element…** → Report | Application Explorer, project, command palette | Creates an empty report. |
| **New Report…** | command palette, New Element → Report (wizard) | Runs the report wizard. |
| **Open Report Designer** | report in Application Explorer or project; report root or precision design in the element designer; command palette | Opens the precision design in the Report Designer. From the palette it asks for the report name. |
| **Create Precision Design…** | auto design in the element designer (editable reports only) | Generates a precision design from the auto design. |
| **Add Data Region from Data Set…** | auto design or **Designs** folder in the element designer (editable reports only) | Adds a table or list region. |

**Create Precision Design…** and **Add Data Region from Data Set…** are not in the command palette; they need the node
they work on.

## How it works

- The element designer is generated from Microsoft's metadata classes (`AxReport`, `AxReportDataSet`,
  `AxReportAutoDesign`, `AxReportPrecisionDesign`…). Node order, folder labels, hidden nodes and the expandable
  sub-objects for reports are defined in
  [server/Ported/MetaModel/MetaModelBridge.ElementDesigner.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.ElementDesigner.cs).
- **New…** lists the concrete metadata types a collection accepts; for reports they are named as in Visual Studio's New
  menu (Data Set, Auto Design, Precision Design, Table, List…), and the abstract base design type is left out
  ([MetaModelBridge.DesignerActions.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.DesignerActions.cs)).
- **Add Data Region from Data Set…** calls the bridge action `add_report_data_region`; **Create Precision Design…**
  calls `create_precision_design`. Both are write actions on the report and are saved through the metadata API
  ([MetaModelBridge.Reports.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.Reports.cs)).
- The precision design is generated by `ReportGenerator` from `Microsoft.Dynamics.Framework.Tools.Reports.Build.dll`
  in your `PackagesLocalDirectory\bin`, in Designer mode, the generator `reportsc` uses
  ([server/Host/Reports/ReportDesignGenerator.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Host/Reports/ReportDesignGenerator.cs)).
  F&O Studio does not ship it. Images embedded in the generated RDL become the report's embedded images.
- The commands live in
  [src/reports/reportDesigner.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/reports/reportDesigner.ts); the
  element designer's context keys (`xppReportName`, `xppReportDesign`) come from
  [media/element.js](https://github.com/nazmolla/xpp-vscode/blob/main/media/element.js).

## Limitations

- Standard reports can't be changed in place. Duplicate the report into your model (see
  [Report-Designer](Report-Designer), **Duplicate into my model…**).
- **Add Data Region from Data Set…** creates tables and lists only. Matrix and chart regions can be added with **New…**,
  but their contents are set up in the tree by hand.
- Precision designs are laid out in the Report Designer, not in the tree. An auto design can't be saved as a precision
  design under its own name.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "*Report* has no datasets yet: add one under Data Sets first" | **Add Data Region from Data Set…** needs a dataset. | Add a dataset and set its Query first. |
| "Auto design '…' has no data regions yet" | **Create Precision Design…** on an empty auto design. | Run **Add Data Region from Data Set…** first. |
| "Report '…' already has a design '…'" | The precision design name is taken. | Pick another name. |
| "The report generator (Microsoft.Dynamics.Framework.Tools.Reports.Build.dll) is not in this environment's bin folder." | The generator assembly is missing from `PackagesLocalDirectory\bin`. | Check the active configuration's metadata; see [Select-Environment](Select-Environment). |
| "Design '…' is a precision design: lay it out in the Report Designer." | You tried to add a data region to a precision design. | Use the Report Designer, or add the region to an auto design. |
| Create Precision Design and Add Data Region are missing from the menu | The report is in a model you can't change. | Duplicate the report into your model. |

## Related

- [Report-Datasets](Report-Datasets)
- [Report-Designer](Report-Designer)
- [Report-Preview](Report-Preview)
- [Report-Build](Report-Build)
- [Wizard-Report](Wizard-Report)
- [Element-Designer](Element-Designer)
- [Agent-Tools-Reports](Agent-Tools-Reports)
- [Scenario-Report-from-a-Scanned-Document](Scenario-Report-from-a-Scanned-Document)
