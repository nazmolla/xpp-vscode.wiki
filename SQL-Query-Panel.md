# SQL Query Panel

The SQL query panel runs T-SQL against the active environment's business database in an editor tab. It is read-only
by default: one `SELECT` (or `WITH … SELECT`), always rolled back. It shows several result sets, exports CSV, and
explains the estimated plan of a query without running it. When you really need to change data on a development
database, **Allow changes** commits a batch after a confirmation each run. Visual Studio has no built-in equivalent;
there you would switch to SQL Server Management Studio.

## When to use it

- Joins and aggregates that a single-table [Browse Table Data](Browse-Table-Data) tab cannot show.
- Checking what a `while select` in your code really reads, then looking at its plan with [Explain Plan](Explain-Plan).
- Running a [Database Performance Insights](Database-Performance-Insights) query and adjusting it.
- Fixing test data on a development database (with **Allow changes**, knowing it skips X++ logic).

## Before you start

- Database access for the active environment. See [Database Access](Database-Access). On a unified developer
  environment the panel asks for JIT credentials the first time you run something.
- SQL names are the database names: tables and fields in upper case as SQL Server stores them (for example
  `CUSTTABLE.ACCOUNTNUM`), company in `DATAAREAID` in lower case (`'usmf'`).
- To change data you need a local database (cloud-hosted or VHD) or **Writer** credentials on a UDE.

## How to use it

### Open the panel

- **Command Palette:** **F&O Studio: New SQL Query** opens an empty tab named `SQL query`.
- **Dynamics 365 view:** Data > **New SQL Query**.
- **Database menu** (status bar or Data > **Database…**): **New SQL Query**.
- From a Browse tab: **Open as SQL** opens the current view as a query.
- From [Database Performance Insights](Database-Performance-Insights): the chosen query opens and runs.

Query tabs come back after a window reload with their SQL, but they do not run again by themselves.

### Write and run a query

1. Type the query in the editor. The placeholder shows the form:

   ```sql
   SELECT TOP 100 ACCOUNTNUM, PARTY FROM CUSTTABLE WHERE DATAAREAID = 'usmf'
   ```

2. Choose the row limit: 100, 200 (default), 500, 1000 or 5000 rows per result set.
3. Click **Run (Ctrl+Enter)**, or press Ctrl+Enter in the editor.
4. While it runs, the status line shows `Running…` and **Cancel** is enabled. Cancel stops the SQL command on the
   server. Closing the tab cancels too.
5. The results appear below the editor, one grid per result set, each with its row count and an **Export CSV**
   button. The status line shows the elapsed time, for example `184 ms`, or `no rows returned`.
6. Messages from SQL Server (for example the warning "Null value is eliminated by an aggregate or other SET
   operation", or `PRINT` output in a batch with changes allowed) show under the results, at most 50.
7. Errors show in a red box above the results.

Example: customers per customer group in one company.

```sql
SELECT CUSTGROUP, COUNT(*) AS Customers
FROM CUSTTABLE
WHERE DATAAREAID = 'usmf'
GROUP BY CUSTGROUP
ORDER BY Customers DESC
```

Example with a common table expression (allowed, it is one statement that starts with `WITH`):

```sql
WITH Lines AS (
  SELECT SALESID, COUNT(*) AS LineCount
  FROM SALESLINE
  WHERE DATAAREAID = 'usmf'
  GROUP BY SALESID
)
SELECT TOP 20 s.SALESID, s.CUSTACCOUNT, l.LineCount
FROM SALESTABLE s
JOIN Lines l ON l.SALESID = s.SALESID
WHERE s.DATAAREAID = 'usmf'
ORDER BY l.LineCount DESC
```

### The toolbar

| Control | What it does |
|---|---|
| **Run (Ctrl+Enter)** | Runs the editor's text |
| **Cancel** | Stops the running query |
| Rows | The row limit per result set |
| **Explain Plan** | Shows the estimated plan of the SELECT without running it. See [Explain Plan](Explain-Plan). |
| **Allow changes** | Commits the batch (asks every time). Disabled unless the database is local or the credentials are Writer; its tooltip says why. |
| Target (right) | Database, server and credential role, for example `AxDB on localhost` |

### Read-only rules

Without **Allow changes**, the server refuses a batch before it runs when:

| Message | Why |
|---|---|
| "The query is empty." | Nothing to run |
| "Run one statement at a time." | More than one statement (a `;` other than a trailing one) |
| "Only SELECT queries run in read-only mode." | The batch starts with something other than `SELECT` or `WITH` |
| "'INTO' is not allowed in read-only mode." (or another keyword) | A write or session keyword appears outside strings, quoted names and comments |
| "A string is not closed." / "A quoted name is not closed." / "A comment is not closed." | The check could not parse the batch |

The refused keywords include `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `INTO`, `EXEC`, `DECLARE`, `SET`, `BEGIN`,
`USE`, `WAITFOR` and others; the full list is on [Database Access](Database-Access). So `SELECT … INTO #temp`,
variables and stored procedure calls are not possible in read-only mode.

Even when a batch passes the check, it runs in a transaction that is rolled back. Words inside string literals,
`[quoted names]` and comments do not count, so `WHERE NAME = 'Update'` is fine.

### Allow changes

1. Check **Allow changes**.
2. Click **Run**. A modal asks: `Run this batch with changes on <database>?` and explains that changes made in SQL
   skip X++ business logic: insert/update/delete methods, validation, the database log, events, number sequences and
   the server's caches. The changes are committed and cannot be undone here.
3. Choose **Run and Commit** to run, or close the dialog to cancel.
4. The status line shows `<n> row(s) changed and committed`.

With **Allow changes** the read-only check is skipped: the batch may hold several statements. It still runs in one
transaction, committed only when the whole batch succeeds; on an error it is rolled back.

Example of a small test-data fix on a development database:

```sql
UPDATE CUSTGROUP SET NAME = 'Wholesale customers'
WHERE DATAAREAID = 'usmf' AND CUSTGROUP = '10'
```

Do not use this for anything that X++ would normally do: posting, number sequences, or tables with database log or
business events.

### Export CSV

**Export CSV** on a result set asks where to save and proposes `query.csv`. The file holds the loaded rows of that
result set, RFC 4180 quoted, with the column names as the header row.

## Options and settings

The panel has no settings. The time limit per query is 60 seconds. See [Database Access](Database-Access) for the
access settings.

## How it works

1. The panel is a webview
   ([src/database/dataPanel.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/database/dataPanel.ts),
   [media/dataPanel.js](https://github.com/nazmolla/xpp-vscode/blob/main/media/dataPanel.js)). Every value is
   written as text, never as HTML.
2. **Run** sends a `query` request with the SQL, the row limit and the `allowWrite` flag through `DataClient`
   ([core/src/data/client.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/data/client.ts)) to the
   extension's own server process (`xpp/data`), with the connection attached.
3. The server ([DataQueryService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Host/DataQueryService.cs))
   checks read-only batches with
   [ReadOnlySql.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Host/ReadOnlySql.cs), opens a
   connection, starts a `READ COMMITTED` transaction and runs the batch.
4. It reads up to 5 result sets, each up to the row limit (at most 10,000), then rolls the transaction back (read
   only) or commits it (changes allowed).
5. Values come back exact: 64-bit integers (RecId) and decimals as text, dates as `yyyy-MM-ddTHH:mm:ss.fff`, binary
   as hex (first 64 bytes), text cut at 4,000 characters.
6. Each run has an ID. **Cancel** sends `cancel` with that ID and the server calls `SqlCommand.Cancel`.

The same read-only path serves the agent tool `xpp_query_data`, which never sets `allowWrite`. See
[Database Access](Database-Access).

## Limitations

- One statement per read-only run; no variables, temporary tables or procedure calls.
- At most 5 result sets and the chosen row limit per set; `+` and "(limit reached)" mark a cut result.
- No syntax highlighting or completion in the editor.
- Changes skip X++ business logic. On a UDE they need Writer credentials.
- SQL names can differ from AOT names: the elements of an array field after the first have their own columns, such
  as `FIELD2_`.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| **Allow changes** is disabled | Reader credentials on a UDE | Request new credentials with the Writer role (**Request Database Credentials**) |
| "Only SELECT queries run in read-only mode." | The batch does not start with `SELECT` or `WITH` | Rewrite as a SELECT, or use **Allow changes** if you meant to change data |
| "Run one statement at a time." | Two statements in one batch | Run them one by one |
| "Invalid object name 'CUSTTABLE'." (SQL error) | The table is not in this database, or the name is wrong | Check the SQL name; synchronize the table |
| `Cancelled.` | You pressed Cancel or ran another query | Run again |
| A query stops after about a minute | The 60-second time limit | Add filters or `TOP`; check the plan with **Explain Plan** |
| "No database access. Request credentials with F&O Studio: Request Database Credentials, then run again." | You declined the credentials dialog | Run **Request Database Credentials** |

## Related

- [Database Access](Database-Access)
- [Browse Table Data](Browse-Table-Data)
- [Explain Plan](Explain-Plan)
- [Database Performance Insights](Database-Performance-Insights)
- [Open in SSMS](Open-in-SSMS)
- [Agent Tools: Build and Data](Agent-Tools-Build-and-Data)
