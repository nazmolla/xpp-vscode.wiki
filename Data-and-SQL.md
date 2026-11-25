# Data and SQL

## Database access

| Environment | Database | Credentials |
| --- | --- | --- |
| Unified developer / sandbox | The environment's database | **Request Database Credentials**: temporary just-in-time credentials, the same request Visual Studio makes (Dataverse action `msprov_getfinopssqljitaccessasync`). Kept in VS Code's secret storage until they expire |
| Cloud-hosted / VHD | Local AxDB | Windows authentication |

**Open Database in SQL Server Management Studio** opens SSMS on the same database.

## Browse Table Data

Right-click a table (or use its designer) → **Browse Table Data**:

- enum names next to their values;
- company filter, and an as-of date for date-effective tables;
- column filters, sorting, a row limit, Export CSV;
- a record inspector that follows relations;
- **Open as SQL** turns the view into an editable query.

## SQL queries

**New SQL Query** opens a query panel:

- **Read-only by default:** one SELECT, always rolled back.
- **Explain Plan** shows the query plan.
- **Allow changes** commits after a confirmation each run, with a warning that X++ business logic (validation, events) is skipped.

## Database Performance Insights

Needs database access: missing indexes, the most expensive queries, batch job history, and number sequences that slow posting. See [[Performance and Trace Analysis]].

## Try Data Entity and service operations (*preview*)

- **Try Data Entity (OData)…** queries an entity on the active environment.
- **Try Service Operation…** calls a custom service with a request body filled from its data contract.

Both save the request as an `.http` file. The access token is never written to the file.

## Copilot and data

`xpp_query_data` lets an agent run **one read-only, row-limited SELECT** after you confirm it. The agent never sees credentials. Database queries run in F&O Studio's own server process started with `--allow-data`; the MCP server used by agents never gets that switch.
