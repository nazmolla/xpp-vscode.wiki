# Browse Table Data

Browse Table Data shows the rows of one table in an editor tab, the way a developer needs them: field labels, enum
names next to their numbers, a company filter, an as-of date for date-effective tables, column filters, sorting, CSV
export, and a record inspector that follows the table's relations to related rows. It is the F&O Studio counterpart
of Visual Studio's "Open table browser", but it reads the database directly and needs no web client.

## When to use it

- Check the setup a company has (for example `CustGroup` or `VendGroup` rows in `usmf`).
- Confirm what your code wrote after a test run.
- Follow a record to its related records: a `CustTable` row to its `CustGroup`, a `SalesTable` row to its customer.
- Grab a row as JSON, or a `WHERE` clause for a query, while you investigate.

To open the web client's table browser instead, use **Open Table Browser** (see
[Copy Name and Open in Browser](Copy-Name-and-Open-in-Browser)).

## Before you start

- Database access for the active environment: the local AxDB on a cloud-hosted or VHD machine, or JIT credentials on
  a unified developer environment. See [Database Access](Database-Access). If a UDE has no credentials yet, the tab
  asks in a modal dialog when it opens.
- The table must be in the metadata (F&O Studio reads labels, enums and relations from it) and in the database
  (synchronized). Temporary tables (`TempDB`, `InMemory`) have no rows to browse.

## How to use it

### Open a table

Any of these opens a tab named `<Table> [Data]`:

- **Application Explorer or the project view:** right-click a table and choose **Browse Table Data**.
- **Element designer:** right-click in the designer of a table and choose **Browse Table Data**.
- **Code view hover:** hover a table name in X++ code and click **Browse data**. See [Hover](Hover).
- **Dynamics 365 view:** Data > **Browse Table Data…**, then pick the table.
- **Command Palette:** **F&O Studio: Browse Table Data**, then pick the table.
- **Database menu** (status bar): **Browse Table Data…**.

If you run it on a table extension (for example `CustTable.ContosoExtension`), the base table opens.

The first 200 rows load immediately. The panel's tabs come back after a window reload.

### The toolbar

| Control | What it does |
|---|---|
| Title | The table name, and its label when it differs, for example `CustGroup (Customer group)` |
| **Company** | Shown for tables saved per company. Type a company ID (for example `usmf`) and press Enter or leave the box; empty (placeholder `all`) means all companies. The value is compared lower case against `DATAAREAID`. |
| **As of** | Shown for date-effective tables (valid time state other than None). Pick a date to see only the rows valid on that date; clear it to see all rows. |
| Rows | 100, 200 (default), 500, 1000 or 5000 rows. Applies on the next refresh. |
| Filter editor | A column, an operator and a value, then **Add filter** (or Enter in the value box) |
| **Refresh** | Loads the rows again with the current filters |
| **Cancel** | Stops a running load |
| **Open as SQL** | Opens the current view as an editable query in a new [SQL Query Panel](SQL-Query-Panel) |
| **Trace Origin** | Opens a prompt for the [F&O BI & Fabric Analyst](Agents-for-Functional-Consultants) to trace this table |
| Target (right) | The database and server, and the credential role on a UDE, for example `AxDB on localhost` |

### Filters

The column list holds the table's fields from the metadata (including fields added by table extensions). Operators:
`=`, `<>`, `<`, `<=`, `>`, `>=`, `contains` and `startsWith`. Each filter shows as a chip under the toolbar, for
example `CustGroup = 10`; click its `×` to remove it. All filters are combined with AND. Every change reloads the
rows.

Values are compared as SQL sees them: enum fields hold integers (filter `SalesStatus = 3`, not the name), dates
compare as SQL dates.

### Sorting

Click a column header (or focus it and press Enter or Space) to sort by it. Click again to switch between ascending
and descending. The sorted column shows an arrow. Sorting runs in the database, so it covers all rows, not only the
loaded ones.

### Reading the grid

- **Enum fields** show the value's name followed by the number in brackets, for example `Invoiced (3)`. The tooltip
  shows `SalesStatus::Invoiced`. The enum is found directly on the field or through its extended data type chain.
- **Values added by enum extensions** stay as numbers. Their tooltip explains that the number is assigned per
  environment, so F&O Studio does not guess the name.
- **Column header tooltips** show the field's label and its enum type or SQL type.
- `NULL` is shown for missing values; numbers are right-aligned.
- **Double-click a cell** to copy its value.
- RecId and other 64-bit values come back as text, so they are exact.
- The result header shows the row count, with `+` and "(limit reached)" when there are more rows than the limit.
  **Export CSV** saves the loaded rows.

Columns come from the database (`SELECT *`), labels from your local metadata. A field you added but have not deployed
and synchronized yet has no column in the grid.

### The record inspector

Click a row (or select it and press Enter) to show all of its fields in the panel next to the grid.

- `Row n of m` with **previous** and **next** buttons; the Up and Down arrow keys in the grid move the selection too.
- A **Field** search box filters the list by field name or label.
- Each field shows its value, with the enum name in brackets for enum fields, for example `3 (Invoiced)`.
- **Relation links.** For each relation of the table that uses the field, a link `→ <RelatedTable>` opens a new
  Browse tab on the related table, filtered on the relation's fields and on the row's company. On a `CustTable` row,
  for example, the customer group field links to `CustGroup`. Links are left out when the value is empty or `0`.
- **Copy as JSON** copies the row as a JSON object (column name to value).
- **Copy WHERE clause** copies a clause on the row's keys, for example
  `WHERE RECID = '5637144576' AND DATAAREAID = 'usmf'`.

Only relations with field constraints are followed (the same relations the [Entity Relationship Diagram](Entity-Relationship-Diagram)
shows). Fixed-value constraints do not become filters.

### Export CSV

**Export CSV** asks where to save and proposes `<Table>.csv`. The file holds the loaded rows (not the whole table),
RFC 4180 quoted, with the column names as the header row.

### Open as SQL

**Open as SQL** writes the current view as SQL and opens it in a new query tab, for example:

```sql
SELECT TOP (200) *
FROM [CustGroup]
WHERE DATAAREAID = 'usmf'
  AND [PaymTermId] = 'Net30'
ORDER BY [CUSTGROUP]
```

From there you can change the column list, add joins or run [Explain Plan](Explain-Plan).

## Options and settings

Browse Table Data has no settings of its own. Database access settings are on [Database Access](Database-Access).

## How it works

1. The extension opens a webview tab
   ([src/database/dataPanel.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/database/dataPanel.ts),
   [media/dataPanel.js](https://github.com/nazmolla/xpp-vscode/blob/main/media/dataPanel.js)).
2. It asks the metadata server for the table's shape with the bridge action `table_data_shape`
   ([TableDataShapeService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/TableDataShapeService.cs)):
   label, table type, whether data is saved per company, the valid time state, the effective fields (table extensions
   included) with labels and enum types, and each enum's values and whether it is extensible.
3. If the table type is `TempDB` or `InMemory`, the tab stops with a message.
4. It reads the table's relations with the bridge action `table_erd` and keeps those with field constraints for the
   inspector.
5. It sends a `browse` request to the data service (`xpp/data`) with the table, filters, company, as-of date, sort
   and row limit, and the connection.
6. The server ([DataQueryService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Host/DataQueryService.cs))
   reads the table's columns from `INFORMATION_SCHEMA.COLUMNS` and builds the statement itself:
   - column names are checked against that list and quoted; an unknown column fails with "Table X has no column Y.";
   - every value is a SQL parameter; `contains` and `startsWith` become `LIKE` with `%`, `_` and `[` escaped;
   - the company filter applies only when the table has a `DATAAREAID` column;
   - the as-of date applies only when the table has `VALIDFROM` and `VALIDTO`, as
     `VALIDFROM <= @date AND VALIDTO >= @date`, the rows X++ `validtimestate(date)` selects;
   - `SELECT TOP (limit + 1)` tells whether there are more rows.
7. The statement runs in a transaction that is rolled back, like every read. See [Database Access](Database-Access).

Business data never passes through the MCP server; the tab uses the extension's own server process.

## Limitations

- One table per tab, no joins. Use **Open as SQL** for joins and computed columns.
- Read-only. Changing rows needs the [SQL Query Panel](SQL-Query-Panel) with **Allow changes**.
- Filters on enum fields take the number, not the name.
- Rows beyond the limit are not loaded; raise the limit or add filters. Export CSV writes the loaded rows only.
- Labels and relations come from your local metadata; if it differs from the environment's application, they can
  differ from what the database holds.
- Values added by enum extensions show as numbers.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Table X not found." | The table is not in your metadata | Check the name; open it from Application Explorer |
| "X is a temporary table (TempDB); its rows exist only while code runs." | Temporary tables have no stored rows | Debug the code that fills it instead |
| "Table X is not in the database. Is it synchronized (or a temporary table)?" | The table was never synchronized on this environment | Deploy and run [Synchronize Database](Synchronize-Database) |
| "Table X has no column Y." | A filter or sort column exists in metadata but not in the database | Deploy and synchronize your changes |
| "No database access. Request credentials with F&O Studio: Request Database Credentials, then run again." | You declined the credentials dialog on a UDE | Run **Request Database Credentials** |
| Company box missing | The table is not saved per company | Nothing to do |
| No rows for a company that has data | Company IDs are compared lower case against `DATAAREAID` | Check the company ID |

## Related

- [Database Access](Database-Access)
- [SQL Query Panel](SQL-Query-Panel)
- [Entity Relationship Diagram](Entity-Relationship-Diagram)
- [Application Explorer](Application-Explorer)
- [Copy Name and Open in Browser](Copy-Name-and-Open-in-Browser)
- [Scenario: Investigate Why a Record Looks Wrong](Scenario-Investigate-Why-a-Record-Looks-Wrong)
