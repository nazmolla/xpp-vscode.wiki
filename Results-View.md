# Results View

The **Results** view is the place where F&O Studio's checks put their findings: [Review My Changes](Review-My-Changes),
the [Pre-Deploy Checklist](Pre-Deploy-Checklist), [Upgrade Readiness](Upgrade-Readiness),
[Standard Code Drift](Standard-Code-Drift) and **Show Feature Usage**. Each run is a tree of sections and clickable
findings, with a Markdown version of the report that you can copy or export. The view keeps the earlier runs of the
session so you can switch back to them. It is the closest thing to Visual Studio's Error List for these reports, but
grouped by check.

![Results view with an Upgrade Readiness report](images/upgrade-readiness.png)

## When to use it

- To work through the findings of a check one by one: click, fix, go to the next.
- To paste a report into a pull request, a work item or an email (Copy Report as Markdown).
- To keep a report as a file (Export Report…), for example the Pre-Deploy Checklist of a release.
- To compare the current run with an earlier one in the same session.

## Where to find it

The Results view is in the **F&O Studio** panel, next to **Infolog** and **Copilot Activity**. It opens by itself
(without taking the keyboard focus) when a check finishes. To open it yourself, open the panel (View > Appearance >
Panel) and choose the **F&O Studio** tab.

When there is no run yet, the view shows "Checks of your code appear here, with findings you can click." and links to
**Review My Changes**, **Pre-Deploy Checklist** and **Upgrade Readiness**.

While a check runs, its progress shows in the view (for example "Reviewing your changes", "Checking ContosoExtensions
for obsolete APIs…").

## What you see

```
Results  Review My Changes since main · 14:32
  [report]  5 changed element(s) in 2 model(s)            <- summary (header)
  [info]    Pull request summary          5 element(s)
              Classes (2)                 ContosoSalesTable_Extension (new), ...
              Security impact             no roles, duties or privileges changed.
  [error]   Chain of Command              1
              ContosoSalesTable_Extension.validateWrite   does not call next (...)
  [pass]    Best practice and compiler    no warnings
  [warning] Performance                   2
              ...
  [history] Earlier runs
              Pre-Deploy Checklist: ContosoOrders         14:05:12
```

| Part | Content |
|---|---|
| View description | The current run's title and the time it ran (hours and minutes). |
| Header | The run's summary, with a report icon (not every check has one). |
| Section | A group of findings. Its icon is the worst severity in it; its description is a short status (for example "no warnings") or the number of findings. Sections with findings are expanded. |
| Finding | One result: a label (usually element and method), a description (line, message), and a tooltip with more detail (for example the suggested fix). |
| Earlier runs | The previous runs of this session, newest first, each with its time and an icon for its worst severity. |

### Severities

| Icon | Severity | Typical meaning |
|---|---|---|
| Error | error | Blocks: a failed checklist step, a wrapper that skips `next`, a broken extension. |
| Warning | warning | Should be looked at: performance findings, obsolete API uses, collisions that depend on deployment order. |
| Info | info | For information: summary lines, wrappers that could not be checked. |
| Pass | pass | The section or step passed. |

The icons use the theme's Problems and Testing colours.

Screen readers read each section and finding with its severity in words, for example "warning: ContosoSalesHelper.post,
line 42: uses ..." (see [Accessibility](Accessibility)).

## Working with findings

- **Click a finding** to open the element at the place it refers to:
  - findings with a method and line open the element's X++ code view at that line, counted from the method's first
    line;
  - findings with only a line open the code view at that line;
  - Upgrade Readiness findings look the element up by name first, then open its code;
  - Standard Code Drift findings open a diff editor instead.
- **Run Again** (refresh icon in the view title) repeats the current run with the same input (for example the same
  base branch or model). It is shown when the current run can be repeated.
- **Copy Report as Markdown** (copy icon) copies the current run's full report. The status bar says "Report copied as
  markdown" for a few seconds.
- **Export Report…** (save icon) saves the current run's report as a `.md` file you choose.
- **Clear Results** (clear-all icon) removes all runs.
- **Earlier runs**: click a past run to make it the current one again. Run Again, Copy and Export then apply to it.
- The view title also has **Collapse All**.

The four title commands are also in the Command Palette (category F&O Studio) while there is a run.

## The Markdown report

Every check builds a Markdown version of its report next to the tree. It is often more complete than the tree: for
example, Review My Changes' report has the pull request summary as text, and Upgrade Readiness' report has the full
text of all three checks. See the report formats on each check's page:

- [Review My Changes: the report](Review-My-Changes#the-report)
- [Pre-Deploy Checklist: the report](Pre-Deploy-Checklist#the-report)
- [Standard Code Drift: the report](Standard-Code-Drift#the-report)

## Options and settings

The Results view has no settings.

| Context key | True when |
|---|---|
| `xpp.results.hasRun` | There is at least one run (Copy, Export and Clear are shown). |
| `xpp.results.canRerun` | The current run can be repeated (Run Again is shown). |

## How it works

The view is `ResultsView` in [src/results.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/results.ts), a tree
view with the id `xpp.results`. Each check builds a `ResultRun`:

| Field | Content |
|---|---|
| `title`, `time` | Shown in the view description and in Earlier runs. |
| `summary` | Optional header line. |
| `sections` | Title, severity, description and findings. |
| `markdown` | The report for Copy and Export. |
| `rerun` | The command and arguments for Run Again. |

A finding opens either through its own command (Upgrade Readiness uses `xpp.results.goToElement`, which looks the
element up with bridge action `find_object`; Standard Code Drift uses `vscode.diff`) or through its location
(`xpp.results.goTo`), which opens the element's code view and finds the method's first line.

The view keeps the last 10 runs, in memory only: they are gone when you close the window. Nothing is written to disk
unless you export a report.

## Limitations

- Runs are not kept across restarts. Export a report to keep it.
- Copy, Export and Run Again work on the current run only. Click an earlier run first to use them on it.
- Findings are a snapshot: after you fix code, run the check again to update them.
- Clicking a finding of an element that no longer exists shows an error ("<name> was not found.").

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The view is empty after a check. | The check found nothing to report and said so in a message (for example "No changed elements in your models"), or it was cancelled. | Read the notification; run the check again. |
| Run Again is missing. | There is no run, or the current run cannot be repeated. | Start the check from its command. |
| A finding opens the code at the wrong line. | The code changed since the run. | Run the check again. |
| An earlier run disappeared. | Only the last 10 runs are kept. | Export reports you need to keep. |

## Related

- [Review My Changes](Review-My-Changes)
- [Pre-Deploy Checklist](Pre-Deploy-Checklist)
- [Upgrade Readiness](Upgrade-Readiness)
- [Standard Code Drift](Standard-Code-Drift)
- [Infolog](Infolog)
- [Copilot Activity](Copilot-Activity)
- [Accessibility](Accessibility)
- [Command Reference](Command-Reference)
