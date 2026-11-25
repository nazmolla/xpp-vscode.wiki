# Wizard: Report

**New Report…** creates a complete SSRS report over one table with the report data provider (RDP) pattern: a TempDB table, an optional date-range contract, the data provider class, the controller, the report with a ready-to-run auto design, an output menu item and a privilege. You pick the table, the fields and an optional date filter; the report runs after a build and deploy. In Visual Studio you create these elements one by one.

This wizard is different from **New Element… > Report**, which creates an empty report as Visual Studio's Add New Item does.

## When to use it

- You need a list report of one table, with or without a From/To date filter.
- You want a starting point with the correct RDP plumbing (data set attribute, contract attribute, system parameters) and then refine the design.
- You want the menu item and the privilege created with the report.

For reports from a scanned or printed document, see [Scenario: Report from a Scanned Document](Scenario-Report-from-a-Scanned-Document).

## Before you start

- A D365FO project is open ([D365FO Projects](D365FO-Projects)); otherwise the wizard stops with *Open a D365FO project first: the new elements go to its model.*
- The metadata server runs ([Connect to Environment](Connect-to-Environment)).
- The source table exists in the metadata (standard or custom).
- Optional: an `en-US` label file in your model, for the report title label.

## How to use it

### Where to find it

| Place | How |
|---|---|
| Dynamics 365 view | **Create > New Report…** |
| New Element | **Wizards > Report (wizard)** |
| Command Palette | **F&O Studio: New Report…** |

### Prompts

| # | Prompt (title) | What to enter | Example |
|---|---|---|---|
| 1 | **New report: name** | Report name with your prefix. The classes and the table get `DP`, `Controller`, `Contract` and `Tmp` appended. | `ContosoCustInvoiceList` |
| 2 | **New report: title** | What users see on the menu and as the report title | `Customer invoices` |
| 3 | **New report: table** | The table the report lists | `CustInvoiceJour` |
| 4 | **New report: fields of CustInvoiceJour** | Pick one or more fields (multi-select). The description shows each field's EDT, enum or type. | `InvoiceId`, `InvoiceDate`, `InvoiceAmount`, `InvoiceAccount`, `CurrencyCode` |
| 5 | **New report: filter by a date?** | **No date range**, or one of the table's date fields (shown as *From/To date filter*). Asked only when the table has date or date-time fields. | `InvoiceDate` |

Only fields of these types are offered: string, integer, int64, real, date, date-time, enum, GUID and time. Container fields and other types are left out.

The grey text in the boxes is a placeholder, not a default. An empty box or Escape cancels without creating anything. When the table does not exist, the wizard stops with *Table ... not found.*

### Result

The progress notification **Creating report ContosoCustInvoiceList…** shows each element. The final message lists the elements and says: *Add the privilege ContosoCustInvoiceListView to a duty and the menu item to a menu, build, then deploy the report.* **Open Data Provider** opens the data provider class.

## Elements created

For base name `ContosoCustInvoiceList`:

| Element | Type | Content |
|---|---|---|
| `ContosoCustInvoiceListTmp` | Table | `TableType` = TempDB, `TableGroup` = Miscellaneous; one field per picked field, same name, same EDT or enum |
| `ContosoCustInvoiceListContract` | Class | Only with a date filter: `[DataContractAttribute]` with `parmFromDate` and `parmToDate` |
| `ContosoCustInvoiceListDP` | Class | Extends `SRSReportDataProviderBase`; data set method and `processReport` |
| `ContosoCustInvoiceListController` | Class | Extends `SrsReportRunController`; `main` runs the report's `Report` design |
| `ContosoCustInvoiceList` | Report | One data set, the parameters and an auto design named `Report` |
| `ContosoCustInvoiceList` | Output menu item | Label = title, Object type `Class`, Object = the controller |
| `ContosoCustInvoiceListView` | Security privilege | Entry point on the output menu item with `Read` access |

## Generated code

The data provider fills the temporary table in one set-based statement:

```xpp
/// <summary>
/// Data of the ContosoCustInvoiceList report: CustInvoiceJour rows in ContosoCustInvoiceListTmp.
/// </summary>
[SRSReportParameterAttribute(classStr(ContosoCustInvoiceListContract))]
class ContosoCustInvoiceListDP extends SRSReportDataProviderBase
{
    ContosoCustInvoiceListTmp contosoCustInvoiceListTmp;

    /// <summary>
    /// The rows of the report.
    /// </summary>
    /// <returns>The report data.</returns>
    [SRSReportDataSetAttribute(tableStr(ContosoCustInvoiceListTmp))]
    public ContosoCustInvoiceListTmp getContosoCustInvoiceListTmp()
    {
        select contosoCustInvoiceListTmp;
        return contosoCustInvoiceListTmp;
    }

    /// <summary>
    /// Fills the report data in one set-based statement.
    /// </summary>
    public void processReport()
    {
        ContosoCustInvoiceListContract contract = this.parmDataContract() as ContosoCustInvoiceListContract;
        CustInvoiceJour source;

        insert_recordset contosoCustInvoiceListTmp (InvoiceId, InvoiceDate, InvoiceAmount, InvoiceAccount, CurrencyCode)
            select InvoiceId, InvoiceDate, InvoiceAmount, InvoiceAccount, CurrencyCode from source
            where source.InvoiceDate >= contract.parmFromDate() && source.InvoiceDate <= contract.parmToDate();
    }

}
```

Without a date filter, the class has no `SRSReportParameterAttribute`, no contract variable and no `where` clause.

When the date field is a date-time field, the range is converted to the company's time zone and the To date is inclusive:

```xpp
        where source.CreatedDateTime >= DateTimeUtil::newDateTime(contract.parmFromDate(), 0, DateTimeUtil::getCompanyTimeZone())
           && source.CreatedDateTime < DateTimeUtil::newDateTime(contract.parmToDate() + 1, 0, DateTimeUtil::getCompanyTimeZone());
```

The contract (with a date filter):

```xpp
[DataContractAttribute]
class ContosoCustInvoiceListContract
{
    FromDate fromDate;
    ToDate toDate;

    [DataMemberAttribute('FromDate')]
    public FromDate parmFromDate(FromDate _fromDate = fromDate)
    {
        fromDate = _fromDate;
        return fromDate;
    }

    [DataMemberAttribute('ToDate')]
    public ToDate parmToDate(ToDate _toDate = toDate)
    {
        toDate = _toDate;
        return toDate;
    }

}
```

The controller:

```xpp
public static void main(Args _args)
{
    ContosoCustInvoiceListController controller = new ContosoCustInvoiceListController();
    controller.parmReportName(ssrsReportStr(ContosoCustInvoiceList, Report));
    controller.parmArgs(_args);
    controller.startOperation();
}
```

(Doc comments are generated on every class and method; they are left out above for brevity.)

## The report element

| Part | Value |
|---|---|
| Data set | Named like the Tmp table; Data Source Type `ReportDataProvider`; Query `SELECT * FROM ContosoCustInvoiceListDP.ContosoCustInvoiceListTmp`; Dynamic Filters on |
| Data set fields | One per picked field. Enum fields are strings showing the enum's label. Dates and date-times are `System.DateTime`, reals `System.Double`. |
| Parameters | The hidden system parameters `AX_PartitionKey`, `AX_CompanyName`, `AX_UserContext`, `AX_RenderingCulture`, `AX_ReportContext`, `AX_RdpPreProcessedId`; with a date filter also the visible `FromDate` and `ToDate` |
| Design | Auto design `Report`: title = the report label, layout template `ReportLayoutStyleTemplate`, page 8.5 x 11 in, 0.5 in margins |
| Data region | A table with style `TableStyleTemplate` and one column per field (`=Fields!<Field>.Value`) |

Open the report in the [Report Element Designer](Report-Element-Designer) to change the design, or use **Create Precision Design…** on the auto design to get a precision design for the [Report Designer](Report-Designer).

## After the wizard

1. Add the privilege to a duty and the output menu item to a menu.
2. Build the project and the report ([Report Build](Report-Build), [Build Project and Model](Build-Project-and-Model)).
3. Check the layout locally with [Report Preview](Report-Preview).
4. Deploy ([Deploy to Environment](Deploy-to-Environment)) and run the menu item in the web client.

## Labels

The wizard creates one label with ID = the base name and text = the title, in the first `en-US` label file of your model, and uses it as the report title, menu item label and privilege label. Without a label file the plain title is used.

## How it works

1. The prompts are in `newReport` in [src/scaffolding/wizards.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/wizards.ts). The table's fields come from the `get_table_fields` bridge action.
2. The elements are built in [src/scaffolding/report.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/report.ts) (`reportElements`). The report is sent as typed metadata (data sets, parameter group, designs) and saved by the metadata server through Microsoft's metadata API.
3. Elements are created in order with `create_object` and added to the project. **All or nothing:** if one fails, the ones created before it are deleted again and the error names the failing element.
4. `scripts/scaffold-test.js` creates a report over `CustInvoiceJour` with a date filter, checks the saved data set and auto design, builds the model and deletes the elements. The generated code is meant to compile without errors or warnings.

## Limitations

- One source table, no joins, no grouping or totals. Extend `processReport` and the Tmp table for more.
- The date filter supports one field. Other filters come from the data set's dynamic filters or from new contract members.
- Fields of unsupported types (for example containers) are not offered.
- The wizard does not add the privilege to a duty or the menu item to a menu.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *Table ... not found.* | The table name is wrong | Check it with [Open Element](Open-Element) |
| A field is missing from the field list | Its type is not supported (for example a container) | Add it to the Tmp table and `processReport` by hand |
| No date question | The table has no date or date-time fields of a supported type | Add a contract by hand if you need other filters |
| *Table ContosoCustInvoiceListTmp: ... already exists ...* | A generated name is taken | Choose another base name |
| The wizard closes without creating anything | A prompt was empty or cancelled, or no field was picked | Run it again |

## Related

- [New Element](New-Element)
- [Report Element Designer](Report-Element-Designer)
- [Report Datasets](Report-Datasets)
- [Report Designer](Report-Designer)
- [Report Preview](Report-Preview)
- [Report Build](Report-Build)
- [Scenario: Report from a Scanned Document](Scenario-Report-from-a-Scanned-Document)
