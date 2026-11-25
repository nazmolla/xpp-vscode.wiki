# Telemetry Queries

**Telemetry Queries (Application Insights KQL)** opens a document with ready-made Kusto (KQL) queries for the telemetry
that Finance and Operations sends to Azure Application Insights: the most opened forms, the slowest form loads, the
most frequent X++ exceptions, exceptions per hour and custom events. Run from a form, the form queries are filtered to
that form. It gives you production numbers (how often, how slow, for how many users) to set next to what
[Analyze Performance](Analyze-Performance) and [Analyze Trace](Analyze-Trace) find in code and traces. Visual Studio
has no equivalent.

![Telemetry Queries document filtered to the CustGroup form](images/telemetry-queries.png)

## When to use it

- Before you tune a form: check how often it opens and how slow its loads are in production (average, 95th percentile,
  maximum), so you work on what users feel.
- After a release: compare the form's load times and the exception counts with the week before.
- When users report errors you can't reproduce: list the most frequent X++ exceptions with how many users hit them and
  when they last happened.
- To find which forms matter most in an environment (the most opened ones).
- To see the custom events your code sends with `SysApplicationInsightsTelemetryLogger` and data management job events.

## Before you start

The queries only return data when the environment sends telemetry to Application Insights. That is configured in
Finance and Operations, not in F&O Studio (general setup, see
[Get started with telemetry](https://learn.microsoft.com/dynamics365/fin-ops-core/dev-itpro/monitoring-telemetry/monitoring-getting-started)):

1. An Application Insights resource in Azure.
2. The **Monitoring and Telemetry** feature enabled in **Feature management**.
3. In **System administration** > **Monitoring and Telemetry parameters**: the environments, the Application Insights
   connection string per environment mode, and the types of telemetry to send (on the **Configure** tab).

To run the queries you need read access to that Application Insights resource (or its Log Analytics workspace) in the
Azure portal. F&O Studio itself needs no environment, database or sign-in for this command; it only writes the queries.

## How to use it

1. Open the command from one of these places:

   | Where | How |
   |---|---|
   | Application Explorer or the project view | Right-click a form > **Telemetry Queries (Application Insights KQL)**. The form queries are filtered to that form. |
   | Dynamics 365 view | **Analyze** > **Telemetry Queries…** (all forms). |
   | Command Palette | **F&O Studio: Telemetry Queries (Application Insights KQL)** (all forms). |

2. A new untitled document opens with the queries. Its language is **Kusto** when an installed extension provides a
   language with the id `kusto` (you then get its colouring); otherwise it is plain text.
3. Change the time range or the filters if needed (see below).
4. Copy one query (from its comment line to the blank line after it).
5. In the Azure portal, open the Application Insights resource > **Logs**, paste the query and run it.
6. Save the document if you want to keep your edited version; it is an untitled document and nothing is saved for you.

F&O Studio does not connect to Application Insights and does not run the queries.

## The queries

All queries look at the last 7 days (`timestamp > ago(7d)`).

| Query | Table | What it returns |
|---|---|---|
| Most opened forms | `pageViews` | The 20 forms opened most often, with the number of opens. |
| Slowest form loads | `pageViews` | Per form: opens, average, 95th percentile (P95) and maximum load time in seconds, ordered by P95. Only page views with a duration. |
| Most frequent X++ exceptions | `exceptions` | The 20 most frequent exceptions by `problemId` and `outerMessage`, with the count, the number of distinct users and the last time. |
| Exceptions per hour (spikes) | `exceptions` | Exceptions counted per hour, rendered as a time chart. |
| Custom events | `customEvents` | Custom events counted by name: events your code sends with `SysApplicationInsightsTelemetryLogger.trackEvent`, and data management (DMF) job events. |

Form loads are recorded as page views named after the form, so `name` is the form's AOT name (`CustGroup`, `SalesTable`).

### Filtered to a form

Run from a form in Application Explorer or the project view, both form queries get a filter on the form name, for
example for `CustGroup`:

```kusto
// Slowest form loads
pageViews
| where timestamp > ago(7d) and duration > 0
| where name == "CustGroup"
| summarize ['Opens'] = count(), ['Avg (s)'] = round(avg(duration) / 1000, 2), ['P95 (s)'] = round(percentile(duration, 95) / 1000, 2), ['Max (s)'] = round(max(duration) / 1000, 2) by name
| order by ['P95 (s)'] desc
```

The exception and custom event queries are not filtered by form.

### All forms

From the Dynamics 365 view or the Command Palette, the form queries cover every form except
`SysOperationSandboxForm`, `SysBoxForm` and `Dialog`, which are left out:

```kusto
// Most opened forms
pageViews
| where timestamp > ago(7d)
| where name !in ("SysOperationSandboxForm", "SysBoxForm", "Dialog")
| summarize ['Form opens'] = count() by name
| top 20 by ['Form opens'] desc
```

### Log Analytics workspaces

The queries use the Application Insights table names (`pageViews`, `exceptions`, `customEvents`). When you query the
Log Analytics workspace behind a workspace-based Application Insights resource instead, use `AppPageViews`,
`AppExceptions`, `AppEvents` and `AppTraces` (the document's first comment says so). Some column names differ there
too (for example `TimeGenerated` instead of `timestamp`); adjust the query before you run it.

### Adapting the queries

- Change `ago(7d)` to the window you need, for example `ago(1d)` after a release, or
  `between (datetime(2026-11-01) .. datetime(2026-11-08))` to compare two weeks.
- Change `top 20` to see more rows.
- Add `| where user_Id == "<user>"` to the exception queries to follow one user, or filter `outerMessage` with
  `has` to follow one message.
- Add a `bin(timestamp, 1d)` to the form query's `summarize` to see the load time per day.

## Options and settings

There are no settings. The time window and filters are in the query text; edit them in the document.

## How it works

[src/telemetry.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/telemetry.ts) builds the query text and opens
it with `vscode.workspace.openTextDocument`:

- When the command runs on a tree item that is a form (`AxForm`), its name is added as `where name == "<form>"`. Only
  letters, digits and underscores are kept from the name.
- Otherwise the form queries exclude `SysOperationSandboxForm`, `SysBoxForm` and `Dialog`.
- The document language is `kusto` when VS Code knows a language with that id, else `plaintext`.

No server call, no network access and no files are written.

## Limitations

- F&O Studio does not run the queries or show results; you run them in the Azure portal (or any tool that queries
  Application Insights).
- The queries cover forms, exceptions and custom events. Other telemetry (for example batch, database or integration
  telemetry) is not included; the Microsoft documentation and its sample dashboards cover those.
- The form filter applies to the form queries only.
- The command only filters on forms. From other element types it is not in the context menu.
- The queries return nothing when the environment does not send telemetry, or when that type of telemetry is not
  switched on in **Monitoring and Telemetry parameters**.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The query returns no rows. | The environment does not send telemetry, or not this type (form runs, exceptions). | Check the setup in **Monitoring and Telemetry parameters** and that the connection string points to the resource you query. |
| The query fails because the table `pageViews` (or `exceptions`, `customEvents`) can't be resolved. | You are querying a Log Analytics workspace. | Use `AppPageViews`, `AppExceptions` and `AppEvents`, and their column names. |
| The document has no colouring. | No installed extension provides the `kusto` language. | Install a Kusto language extension, or ignore it: the text is the same. |
| No form filter in the queries. | The command was run from the Dynamics 365 view or the Command Palette. | Right-click the form in Application Explorer or the project view instead. |

## Related

- [Analyze Performance](Analyze-Performance)
- [Analyze Trace](Analyze-Trace)
- [Database Performance Insights](Database-Performance-Insights)
- [Form Designer and Preview](Form-Designer-and-Preview)
- [Find Message Source](Find-Message-Source)
- [Scenario: Performance Tuning a Slow Process](Scenario-Performance-Tuning-a-Slow-Process)
