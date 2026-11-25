# Analyze Performance

Analyze Performance is a static performance review of the X++ code and metadata of a class, table, form or data entity.
It reads the element from your local metadata, runs a set of rules over every method and over the element's properties,
and puts each finding in the **Problems** view on the element's code, with the reason and the fix. No environment,
database or trace is needed. Visual Studio has no equivalent command.

![Problems view with performance findings for a standard class](images/analyze-performance.png)

## When to use it

- Before you commit or open a pull request, to catch queries in loops and row-by-row writes in your own code.
- When a process is slow and you want a quick list of suspects in the classes, tables and forms it runs, before or
  after you take a trace (see [Analyze Trace](Analyze-Trace)).
- When you review a standard or ISV element you are about to extend, to know which of its methods are expensive.
- On a form that opens slowly: display methods in grids, data sources that fetch every field, and joined data sources
  that query again for every record.
- On a data entity before you expose it to OData or data management: public names, keys, staging fields, mandatory
  fields and set-based processing.

## Before you start

- An active D365FO configuration (any environment type: unified developer environment, cloud-hosted or VHD). The
  analysis reads metadata from the local `PackagesLocalDirectory` and your custom metadata folder, so standard,
  ISV and custom elements can all be analyzed.
- The element must be a class (`AxClass`), table (`AxTable`), form (`AxForm`) or data entity (`AxDataEntityView`).
  Other element types have no code to analyze; the server answers "Performance analysis covers classes, tables, forms
  and data entities".
- No build, no database access and no sign-in are needed.

## How to use it

You can start the command, **F&O Studio: Analyze Performance**, from five places:

| Where | How |
|---|---|
| Application Explorer or the project view | Right-click a class, table, form or data entity > **Analyze Performance**. |
| X++ code view | Right-click in the code of an element > **Analyze Performance**. |
| Dynamics 365 view | **Analyze** > **Analyze Performance…** |
| Command Palette | **F&O Studio: Analyze Performance**, then pick the element (classes, tables, forms and data entities are offered). |
| Hover | Hover the name of a class, table or form in X++ code and click the **Analyze performance** link. |

Then:

1. F&O Studio shows "Analyzing *ElementName*" in the status bar while the server reads the element.
2. When it finishes, a notification reports the totals, for example
   `CustCollectionLetterCreate: 18 performance finding(s), 5 warning(s), in 42 method(s).`
3. If there are findings, click **Show Problems** in the notification (or open the Problems view yourself).
4. The findings are listed under the element's code view document (for example `CustGroup.xpp`). Each one shows:
   - the message and the fix in one line, for example
     `select inside a loop: one query per row of the loop. Move the query out of the loop, or join it into the outer while select.`
   - the source **X++ performance** and the rule id in parentheses, for example `X++ performance(QueryInLoop)`;
   - the severity: **Warning** for problems that are slow in most cases, **Information** for problems that depend on
     data volume or context.
5. Click a finding to open the code view at the method and line. Findings about the element as a whole (table cache,
   form data sources and display methods, data entity readiness) have no method and point to the first line of the
   code view.
6. Fix the code, save, and run **Analyze Performance** again. A new run replaces the findings of that element; the
   findings are not refreshed while you type.

The full list of rules, with examples of slow code and the fix, is in the
[Performance Rules Reference](Performance-Rules-Reference).

### What it checks, by element type

| Element | Checks |
|---|---|
| Class | Every method (and member variables from the class declaration): queries and set-based statements in loops, row operations in loops, `crossCompany`, `while select` of every field, `forupdate` without a write, unbalanced transactions, set-based statements that fall back to row by row, `==` filters that no index starts with. |
| Table | The table's methods (same rules as a class) plus the table's **CacheLookup** against its **TableGroup**. |
| Form | The form's methods (same rules) plus display methods shown in grids without `cacheAddMethod`, data sources that should use **OnlyFetchActive**, and joined data sources with **LinkType** Delayed or Active shown in the parent's grid. |
| Data entity | The entity's methods (same rules) plus readiness for OData and data management: public names, entity key, staging table and staging fields, unmapped mandatory fields, set-based processing. |

### Reading the results

The findings are heuristics. They read the source text and the metadata; they do not run the code and do not know how
many rows a table has. Treat each finding as a question:

- A `select firstOnly` inside a `while select` over 10 setup rows is fine. The same lookup inside a loop over 100,000
  sales lines is the reason the job runs for an hour.
- An **Information** finding such as `NoMatchingIndex` matters on a large transaction table and not on a small
  parameter table.
- A `RowByRowFallback` warning tells you a set-based statement will not be set-based. Whether you can skip the
  table's `insert()` or delete actions is a functional decision.

When you want evidence, take a trace of the slow scenario and open it in [Analyze Trace](Analyze-Trace): the hot methods
and SQL tabs show which of the findings cost time.

## Where else the analysis runs

The same server analysis (bridge action `analyze_performance`) is used by:

- [Review My Changes](Review-My-Changes): for every changed class, table, form or data entity, the **Warning**
  findings are listed with the element, method and line, and added to the pull request summary.
- [Pre-Deploy Checklist](Pre-Deploy-Checklist): the **Performance** step counts the warnings in the project's
  elements. It reports them but does not fail the checklist.
- Copilot agents, through the MCP tool `xpp_analyze_performance` (see [Agent Tools: Analysis](Agent-Tools-Analysis)).
  The **F&O Performance** agent runs it on the classes, tables and forms involved in a slow process, and the review
  steps of the developer agents run it on changed elements. The default [team rules](Team-Rules) file asks agents to
  run it on changed classes and fix every Warning.

### The agent tool

`xpp_analyze_performance` takes `objectType` (`AxClass`, `AxTable`, `AxForm` or `AxDataEntityView`) and `objectName`.
It returns text, at most 100 findings:

```text
ContosoOrderGroup: 2 performance finding(s) in 6 method(s).
- [Warning] QueryInLoop in recalculate line 9: select inside a loop: one query per row of the loop. Fix: Move the query out of the loop, or join it into the outer while select.
- [Info] TableCache in (table) line 0: ContosoOrderGroup (TableGroup Group) has CacheLookup None: setup data is read far more than written. Fix: Use Found, or EntireTable when the table is small.
```

## Options and settings

Analyze Performance has no settings. The rules and their thresholds are fixed in the server.

## How it works

1. The command ([src/performance.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/performance.ts)) resolves the
   element from the tree item, the code view URI or a picker, and calls the bridge action `analyze_performance` on the
   F&O Studio server.
2. The server's `PerformanceAnalysisService`
   ([server/Ported/MetaModel/PerformanceAnalysisService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/PerformanceAnalysisService.cs))
   reads the element through Microsoft's metadata API (`GetClass`, `GetTable`, `GetForm`, `GetDataEntityView`) and
   passes each method's source, with the class declaration, to `PerformanceRules.Analyze`.
3. `PerformanceRules`
   ([server/Analysis/PerformanceRules.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Analysis/PerformanceRules.cs))
   first blanks comments, strings and labels (keeping line breaks), so text inside them never matches. It then scans
   the method token by token:
   - `while`, `for`, `do` and `while select` open a loop when they are followed by a `{` block;
   - `select`, `while select`, `insert_recordset`, `update_recordset`, `delete_from` and calls such as
     `buffer.insert()` are checked against the loop depth;
   - variable types come from declarations in the method and the class declaration, so the rules know which
     variables are table buffers.
4. Table facts come from the metadata and are cached for the run: whether the table overrides `insert`, `update` or
   `delete`, has delete actions, is date-effective (ValidTimeStateFieldType), and the fields of every index, including
   indexes added by table extensions.
5. For tables, forms and data entities the service adds element-level checks (cache lookup, form display methods and
   data sources, entity readiness).
6. The result is JSON: rule, severity, method, line within the method, message and fix. The extension maps the method
   line to the code view line (`methodSpans` in
   [src/xppSource.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/xppSource.ts)) and sets the diagnostics in
   its own collection, `xpp-performance`.

Nothing is written. The analysis reads metadata only and runs under the server's metadata lock like other read actions.

## Limitations

- Static and text-based. It does not follow calls: a `CustTable::find()` call inside a loop is not reported, because
  the query is in another method. Only `select` statements written in the analyzed method count.
- A loop is only recognized when its body is a `{ }` block. A single-statement loop without braces is not tracked.
- Table buffers are recognized from declarations such as `CustTable custTable;`. Buffers declared with `var`, or
  reached through a method call, are not recognized as tables, so row-operation and index rules skip them.
- `NoMatchingIndex` only looks at `==` comparisons on fields of a declared buffer; it does not consider ranges, joins,
  the clustered index choice or the data. Tables without any index are not reported.
- Database log and alerts also force set-based statements to run row by row. They are environment setup, so they are
  not checked; the fix text reminds you of `skipDatabaseLog` and `skipEvents`.
- Data entity readiness checks the root data source for mandatory fields and the mapped fields for staging; computed
  and unmapped fields are not staged and are not reported.
- For live data (missing indexes reported by SQL Server, expensive queries, batch history), use
  [Database Performance Insights](Database-Performance-Insights). For runtime evidence, use [Analyze Trace](Analyze-Trace).

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Nothing happens after you pick the command on an element. | The element is not a class, table, form or data entity. | Run it on one of those types. For a form extension or class extension, run it on the extension class or the base element. |
| Error "Performance analysis covers classes, tables, forms and data entities; ... has no code to analyze." | The agent tool or bridge was called with another element type. | Use `AxClass`, `AxTable`, `AxForm` or `AxDataEntityView`. |
| Error "*Type* *Name* not found." | The element does not exist in the active configuration's metadata. | Check the name and the selected environment ([Select Environment](Select-Environment)). |
| Old findings still show after you fixed the code. | Findings are refreshed only when the command runs. | Run **Analyze Performance** again on the element. |
| A finding points to the first line of the code view. | It is an element-level finding (table cache, form data source, display method, entity). | Read the message: it names the property, data source or control to change in the designer. |
| A query in a loop is not reported. | The query is in a called method, or the loop has no braces, or the buffer is declared with `var`. | See Limitations. Use [Analyze Trace](Analyze-Trace) to find repeated queries at run time. |

## Related

- [Performance Rules Reference](Performance-Rules-Reference)
- [Analyze Trace](Analyze-Trace)
- [Telemetry Queries](Telemetry-Queries)
- [Database Performance Insights](Database-Performance-Insights)
- [Explain Plan](Explain-Plan)
- [Review My Changes](Review-My-Changes)
- [Pre-Deploy Checklist](Pre-Deploy-Checklist)
- [Agent Tools: Analysis](Agent-Tools-Analysis)
- [Scenario: Performance Tuning a Slow Process](Scenario-Performance-Tuning-a-Slow-Process)
