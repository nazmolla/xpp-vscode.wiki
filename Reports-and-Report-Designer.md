# Reports and Report Designer

## Create a report

- **New Element… → Report** creates an empty report, as Visual Studio's *Add New Item* does.
- **New Report** (wizard) builds the whole chain: TempDB table, contract, report data provider, controller, report with a design, output menu item and privilege.

## The report in the element designer

The designer shows Datasets, Designs, Images and Parameters with Visual Studio's property names and categories. Sub-objects (Page Size, Margin, Interactive Size, Size To Fit, padding, styles) are expandable rows in the Properties pane.

- **Datasets:** New → Data Set, then the **Query** property's `…` picks the source by Data Source Type: a report data provider class (and its table), a query or an enum, then its fields. Fields and parameters (the hidden `AX_*` ones, the contract's, the dynamic filter) are created with Microsoft's own schema analyzers.
- **Designs:** New → Auto Design or Precision Design.
  - Auto designs list their data regions (table, list, matrix, chart) with Groupings, Sortings, Filters and Data.
  - **Add Data Region from Data Set…** adds a table or list with the dataset's fields.
  - **Create Precision Design…** on an auto design generates a precision design with Microsoft's report generator, as Visual Studio does.
  - Right-click a precision design → **Open Report Designer** (or double-click).

## Report Designer

The Report Designer lays out precision designs (SSRS RDL):

- page view with margins, page header, body and page footer; rulers in mm or inches, grid and snap; zoom;
- select, move and resize with the mouse; arrow keys move by the grid, `Ctrl`+arrows by 0.1 mm, `Shift`+arrows resize;
- align, same size, distribute, bring to front, send to back; copy, paste, duplicate, delete, undo, redo;
- textboxes, rectangles, lines and embedded images; drag fields, parameters, built-in fields and labels onto the page or into a tablix cell;
- tablix cells, column widths and row heights, insert and delete columns and rows;
- properties for text (value or expression, font, size, alignment, padding, format, can grow), borders and fill, visibility, images and the page (paper presets, margins, body, header, footer).

### Warnings while you design

- body wider than the page (blank pages);
- items outside the body;
- growing textboxes that push others down;
- fonts that D365FO doesn't offer or that aren't installed.

### Scan overlay (preprinted stationery)

Lay a scanned form under the page at its paper size, with opacity and offset (never saved), and use the **measure** tool to place fields on cheques, invoices or other preprinted forms.

### Preview

**Preview** renders the design with Microsoft's own report engine, as PDF and print do, with sample data or your own rows, labels in the chosen language, and the scan under the page to compare. The first time, **Install Report Preview Runtime** downloads Microsoft's Report Viewer runtime from nuget.org after you accept its licence; F&O Studio doesn't ship it.

Standard reports open read-only with **Duplicate into my model…**. The designer keeps the RDL's schema version, units and everything it doesn't edit; charts, gauges, maps and subreports are kept but edited in the RDL.

## Build

**Build** compiles your reports with Microsoft's `reportsc` into the package, as Visual Studio does, so deployed reports run.

## With Copilot

The **F&O Report Builder** agent turns a scanned document into a report: it measures the scan (`xpp_measure_image`), picks the data source, writes the precision design to the measured positions (`xpp_set_report_design`), renders it (`xpp_render_report`) and compares it with the scan (`xpp_compare_layout`) until every field is in place. See [[Copilot Agents]].
