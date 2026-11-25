# Report Datasets

A report dataset says where a report's rows come from: a report data provider (RDP) class and its temporary table, an
AOT query, or an enum. F&O Studio sets a dataset's source the way Visual Studio's report designer does: you pick the
source and its fields, and the dataset's fields and parameters and the report's parameters are created by Microsoft's
own schema analyzers. This replaces Visual Studio's "Select a Report Data Provider", "Select a Query" and "Select
Fields" dialogs.

## When to use it

- You created an empty report and need its data.
- You changed a data provider's temporary table or contract and want the dataset's fields and parameters to follow
  (Visual Studio's **Restore**).
- You need an enum dataset for a parameter drop-down.

## Before you start

- The report is in a model you can change.
- For **Report Data Provider**: the cross-reference database is available and your data provider class has been built
  with cross-references (setting `xpp.build.crossReference`, on by default). The list of data provider classes comes
  from it.
- The data provider class has at least one method with `[SRSReportDataSetAttribute]` returning a table record.

## Choosing the data source type

| Data Source Type | Use it when | Query written to the dataset |
|---|---|---|
| **Report Data Provider** | The rows need X++: calculations, aggregation, business logic, data from several sources combined into a temporary table. | `SELECT * FROM <Class>.<TempTable>` or `SELECT <fields> FROM <Class>.<TempTable>` |
| **Query** | The rows are a selection or join of tables with no X++ calculation; users filter through the query dialog. | `SELECT * FROM <Query>` or `SELECT <fields> FROM <Query>` |
| **Enum Provider** | A parameter that shows the values of an enum. | The enum name, for example `NoYes` |

The metadata enum also has **Business Logic** and **Database Stored Procedure**. F&O Studio doesn't pick a source for
those; it tells you to type the Query in the property.

A minimal data provider for a dataset looks like this:

```xpp
[SRSReportParameterAttribute(classStr(ContosoCustGroupContract))]
class ContosoCustGroupDP extends SrsReportDataProviderPreProcessTempDB
{
    ContosoCustGroupTmp custGroupTmp;

    [SRSReportDataSetAttribute(tableStr(ContosoCustGroupTmp))]
    public ContosoCustGroupTmp getCustGroupTmp()
    {
        select custGroupTmp;
        return custGroupTmp;
    }

    public void processReport()
    {
        // Fill custGroupTmp here.
    }
}
```

## How to use it

1. Open the report in the element designer (see [Report-Element-Designer](Report-Element-Designer)).
2. Select a dataset under **Datasets**, or create one: right-click **Datasets** → **New…** → **Data Set**.
3. Set **Data Source Type** in the Properties window.
4. Click the `…` button on the **Query** property (or press `Alt+Down` on it). What follows depends on the type.

### Report Data Provider

1. A quick pick lists the classes that extend `SrsReportDataProviderBase`, directly or through other classes (for
   example `SrsReportDataProviderPreProcessTempDB`). Pick your class.
2. F&O Studio reads the class and its base classes for methods with `[SRSReportDataSetAttribute]` that return a record.
   - One data table: it is used directly.
   - Several (a provider can return several datasets): pick the table, shown as `Class.Table`.
   - None: you get a warning that the class has no data tables.
3. The field picker opens with every field selected. Each entry shows the field name, its label and, below,
   `alias (type)`. Clear the fields you don't want and confirm.
4. The dataset is saved. The status bar shows a summary such as "Set ContosoCustGroupList.CustGroup to
   ContosoCustGroupDP.ContosoCustGroupTmp: 5 field(s), 5 added, 7 parameter(s)."

### Query

1. Pick an AOT query in the element picker.
2. The field picker opens with the query's fields, all selected. Confirm.
3. The dataset is saved.

### Enum Provider

1. Pick an enum in the element picker.
2. There is no field picker. The dataset gets the fields `Name` (string), `Value` (integer) and `Label` (string), as
   standard enum datasets have, and the framework parameters.

### Selecting all fields or some

- Keep every field selected: the Query is written as `SELECT * FROM …`, so fields added to the source later are picked
  up the next time you set the Query.
- Select some fields: the Query lists their aliases, for example `SELECT AccountNum,Name FROM ContosoCustDP.ContosoCustTmp`.

## What gets filled in

When you confirm, F&O Studio updates the dataset and the report the way Visual Studio does when the Query changes.

### Dataset fields

- Fields are matched to the source by alias. Existing fields keep their names; their data type is updated.
- New source fields are added. A name that is taken gets a number (`Name1`).
- Fields whose alias ends in `()` (methods) become calculated fields.
- Enum fields are marked not to be created automatically in data regions.
- Fields that are no longer in the source are removed, unless you added them yourself (`UserDefined`).
- New fields get the source's label as caption (or the field name when there is none).

### Dataset and report parameters

- Every parameter the schema reports (the contract's data members, the framework parameters) becomes a dataset
  parameter tied to a report parameter in the default parameter group (**Parameters**).
- Framework parameters (`AX_PartitionKey`, `AX_CompanyName`, `AX_UserContext`, `AX_RenderingCulture`,
  `AX_ReportContext`…) are created hidden; all but `AX_CompanyName` also allow blank and null values.
- A report parameter with the same name is reused; otherwise a new one is added.
- An empty prompt string is filled from the contract's label.
- Data types and multi-value follow the source.

### Dynamic filters

When the dataset's **Dynamic Filters** property is on, F&O Studio adds the dynamic filter parameter Visual Studio
creates: `<provider class, at most 21 characters>_DynamicParameter`, of type
`Microsoft.Dynamics.AX.Framework.Services.Client.QueryMetadata`, hidden, allowing blank and null, with its AOT query
set. This applies to a report data provider with `[SRSReportQueryAttribute]` and to Query datasets. New datasets start
with **Dynamic Filters** off: turn it on first, then set the Query.

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.build.crossReference` | `true` | Builds update the cross-reference database. Your data provider classes only appear in the picker after a build with cross-references. |

## How it works

- The `…` button on a dataset's Query sends `pickReportQuery` from
  [media/element.js](https://github.com/nazmolla/xpp-vscode/blob/main/media/element.js) to
  [src/elementDesigner.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/elementDesigner.ts), which runs
  `pickDataSetQuery` in
  [src/reports/reportDesigner.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/reports/reportDesigner.ts).
- The data provider list is the language action `report_providers`: a recursive cross-reference query for classes that
  extend `SrsReportDataProviderBase`
  ([server/Ported/Tools/CodeIntel.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/CodeIntel.cs)).
- Data tables and fields come from the bridge action `report_datasource_schema`; saving is `set_report_dataset_query`
  (a write action)
  ([MetaModelBridge.ReportDataSets.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.ReportDataSets.cs)).
- The schema is read with Microsoft's analyzers in `Microsoft.Dynamics.AX.Metadata.Extensions` (from your
  `PackagesLocalDirectory\bin`): `AxReportProviderMetadata.GetSchemaAnalyzer` for a data provider and
  `AxQuerySchemaAnalyzer` for a query, the ones Visual Studio's designer calls. Framework parameters are recognised with
  Microsoft's `AxSchemaAnalyzerHelper.IsFrameworkParameter`.
- The report is saved through the metadata API, then the element designer reloads the tree and properties.

## Limitations

- Business Logic and Database Stored Procedure datasets: type the Query yourself.
- The picker shows data provider classes only from the cross-reference database. A new class appears after a build
  with cross-references.
- An enum dataset has no field selection.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "The cross-reference database is not available. The report data provider list comes from it." | No cross-reference database for the active configuration, or it can't be opened. | Check the configuration (see [Select-Environment](Select-Environment)); build with `xpp.build.crossReference` on. |
| Your data provider class is not in the list | The class wasn't built with cross-references yet, or it doesn't extend `SrsReportDataProviderBase`. | Build the model (see [Build-Project-and-Model](Build-Project-and-Model)) and check the class's `extends`. |
| "*Class* has no data tables: a report data provider returns them from methods with [SRSReportDataSetAttribute]." | No method with the attribute returns a record. | Add a getter with `[SRSReportDataSetAttribute(tableStr(…))]` returning the temporary table. |
| "F&O Studio picks the Query of Report Data Provider, Query and Enum Provider datasets. For … type it in the property." | The Data Source Type is Business Logic or Database Stored Procedure. | Type the Query in the property. |
| "… has no fields to use among the selected ones." | The field selection matched nothing. | Pick at least one field. |
| "Could not read …: …" | The class, table or query can't be analyzed (not found, not built). | Check the name and build the model. |
| The dynamic filter parameter is missing | **Dynamic Filters** was off when the Query was set. | Turn it on and set the Query again. |

## Related

- [Report-Element-Designer](Report-Element-Designer)
- [Report-Designer](Report-Designer)
- [Report-Preview](Report-Preview)
- [Wizard-Report](Wizard-Report)
- [Properties-Grid-and-Pickers](Properties-Grid-and-Pickers)
- [Find-All-References](Find-All-References)
