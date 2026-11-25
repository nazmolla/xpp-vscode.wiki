# Review My Changes

**Review My Changes** reviews the elements you changed before you open a pull request. It finds the changed elements of
your models in Git, writes a pull request summary (elements by type, security impact, work items), and checks the
changed code: best practice (xppbp) and compiler warnings, performance heuristics, and Chain of Command wrappers that do
not call `next`. The result appears in the [Results view](Results-View) as clickable findings and as a Markdown report
you can paste into the pull request. Visual Studio has no direct equivalent.

## When to use it

- Before you commit or open a pull request: copy the summary into the pull request description.
- As a self-review step: fix the warnings in your changed elements before a colleague reviews them.
- After Copilot changed code, to see what changed and whether it breaks rules.
- When you review someone else's branch: check it out and run the review against the base branch (see
  [Scenario: Review a Pull Request](Scenario-Review-a-Pull-Request)).

## Before you start

- Your custom models must be in a Git repository, and `git` must be on the `PATH`. The change list is the one of
  [Show Changed Elements](Show-Changed-Elements).
- An active D365FO configuration (see [Select Environment](Select-Environment)): the review reads elements through the
  metadata server.
- Best practice checks run `xppbp.exe` from the `bin` folder of the active configuration.
- No project is needed: the review covers all your models.

## How to use it

1. Start the review from one of these places:
   - Command Palette: **F&O Studio: Review My Changes**.
   - **Dynamics 365** view: **Build and check > Review My Changes**.
   - Project view title bar: the **Check** menu > **Review My Changes** (shown when a project is open).
   - The empty [Results view](Results-View): the **Review My Changes** link.
2. An input box asks: "Compare with this branch (empty: only uncommitted changes)". The box is pre-filled with
   `xpp.git.baseBranch`, or `main` if the setting is empty.
   - Keep or type a branch name to review what the branch changed since it left that branch, plus your uncommitted
     changes.
   - Clear the box to review only uncommitted changes.
   - Press Escape to cancel.
3. The review runs with progress in the Results view: "finding changed elements", then one step per changed element,
   then "best practice checks". You can cancel it.
4. The Results view shows the report. Click a finding to open the element's code at that line.
5. Use **Copy Report as Markdown** in the Results view title bar to copy the full report for the pull request, or
   **Export Report…** to save it as a `.md` file. **Run Again** repeats the review with the same base branch.

If nothing changed, you see "No changed elements in your models since main (models must be in a Git repository)."
and no report is created.

## What it checks

### Pull request summary

Built from the list of changed elements (including deleted ones):

| Item | Content | Severity in Results |
|---|---|---|
| Elements by type | One line per element type, with the count and the names. New elements are marked `(new)`, deleted ones `(deleted)`. | info |
| Security impact | Lists the changed roles, duties and privileges (and their extensions) and reminds you to check role licenses (Security view > Analyze License) and segregation of duties. Otherwise "no roles, duties or privileges changed." | warning when security changed |
| New menu items need a privilege | Only when menu items were added: their names. | warning |
| Work items | Work item IDs found in the branch's commit messages (`#123` or `AB#123`). Without any: "none named in the commit messages (Link Work Item… adds one)." Only with a base branch. | warning when none |

The work items come from `git log --format=%B <base>..HEAD`. Use **Link Work Item…** to put the mention into the
commit message (see [Work Items and Pipelines](Work-Items-and-Pipelines)).

### Chain of Command

For each changed class (not deleted) that is a Chain of Command extension of a class, table or form
(`[ExtensionOf(classStr(...))]`, `tableStr` or `formStr`), the review reads the base element and checks every method
of the extension that has the same name as a method of the base element. If the method's code has no
`next <method>(` call, it is reported as an **error**:

```
ContosoSalesTable_Extension.validateWrite wraps SalesTable.validateWrite but never calls `next validateWrite(...)`:
the standard logic is skipped (only allowed for [Replaceable] methods).
```

Fix it by calling `next` in the wrapper:

```xpp
[ExtensionOf(tableStr(SalesTable))]
final class ContosoSalesTable_Extension
{
    public boolean validateWrite()
    {
        boolean ret = next validateWrite();
        // your checks
        return ret;
    }
}
```

When every wrapper calls `next`, the section shows "every wrapper calls next".

### Best practice and compiler

1. For each model with changed elements, F&O Studio runs the best practice checks (xppbp, the same checker as
   Visual Studio's "Run best practice checks") and keeps the results of the changed elements. The report shows one line
   per model: `ContosoExtensions: 0 error(s), 2 warning(s) in the changed elements.`
2. It then collects the errors and warnings that are in the Problems view for each changed element (best practice,
   compiler, syntax check and obsolete API warnings), except the performance ones, which have their own section.

If xppbp could not run, the report says "Not run." and the section says "not run".

### Performance

For each changed class, table, form and data entity (not deleted), the review runs the same static analysis as
[Analyze Performance](Analyze-Performance) and keeps the findings of severity Warning. Each finding names the method and
line, the message, and the suggested fix (in the tooltip). The rules are listed in
[Performance Rules Reference](Performance-Rules-Reference); for data entities they include the data entity readiness
checks.

## The report

The Results view shows four sections:

| Section | Content |
|---|---|
| Pull request summary | The summary items above. |
| Chain of Command | Wrappers that do not call `next`. |
| Best practice and compiler | Errors and warnings from the Problems view for the changed elements. |
| Performance | Performance warnings. |

The header line says, for example, `5 changed element(s) in 2 model(s)`. The run is titled
`Review My Changes since main` (or `Review My Changes` without a base branch).

**Copy Report as Markdown** copies a report like this:

```markdown
# Review of my changes (since main, plus uncommitted)

## Pull request summary

4 element(s) in 1 model(s):

- **Classes** (2): ContosoSalesTable_Extension (new), ContosoOrderStatusService
- **Display Menu Items** (1): ContosoOrderStatus (new)
- **Security Privileges** (1): ContosoOrderStatusView (new)

**Security impact:** ContosoOrderStatusView changed; check role licenses (Security view > Analyze License) and segregation of duties.
New menu items need a privilege: ContosoOrderStatus.

**Work items:** #1234, #1240

## Best practice

- ContosoExtensions: 0 error(s), 1 warning(s) in the changed elements.

## Findings

- ContosoOrderStatusService.run line 14: <performance message> *<suggested fix>*
- ContosoOrderStatusService line 22: <best practice or compiler message> (<rule code>)

_Best-practice results are also in the Problems view. Performance findings are heuristics; confirm before changing code._
```

The "Findings" list combines the Chain of Command, performance and Problems findings, without duplicates. When there
are none, it says "No warnings."

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.git.baseBranch` | empty | Pre-fills the branch prompt. Empty pre-fills `main`. |

## How it works

The command is in [src/review.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/review.ts):

1. `changedElements(base)` from [src/changes.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/changes.ts) lists
   the changed elements (`git status` plus `git diff --name-status` from the merge base). Deleted elements are in the
   summary but not checked.
2. Work items: `branchWorkItems` in [src/devops.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/devops.ts).
3. For each changed `AxClass`, `AxTable`, `AxForm` and `AxDataEntityView`: bridge action `analyze_performance`.
4. For each changed class: bridge action `read_object` for the class and for the element it extends, then a text check
   for `next <method>(` in each wrapping method.
5. Per model: `XppBuilder.bestPractice` in [src/build.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/build.ts)
   runs `xppbp.exe -metadata=<custom metadata> -packagesRoot=<PackagesLocalDirectory> -module=<package> -model=<model> -all`
   and publishes the results of the changed elements to the Problems view.
6. The Problems view diagnostics of each changed element's code view are collected (errors and warnings, except source
   `X++ performance`).
7. The run goes to the [Results view](Results-View) with its Markdown and a rerun entry that keeps the base branch.

Everything runs on your machine; nothing is sent to an environment.

## Doing it with Copilot

The **F&O Code Reviewer** agent does the same kind of review in chat: it lists the changes with `xpp_diff_changes`
(base branch `main` unless you name another), reads each changed element, runs `xpp_check_best_practice` and
`xpp_analyze_performance`, `xpp_find_deprecations` when the model calls obsolete APIs, and `xpp_analyze_security`
(`op=gaps`) for new menu items, forms and services. It then checks what the tools miss (for example missing
`ttsbegin`/`ttscommit`, hard-coded text, team rules). See [Agents for Developers](Agents-for-Developers).

Example prompt: "Review my branch against main and list the findings by severity."

## Limitations

- Only your own models, and only elements under Git (see [Show Changed Elements](Show-Changed-Elements)).
- The Chain of Command check is a text check: it covers extensions of classes, tables and forms
  (`classStr`, `tableStr`, `formStr`), not form data source or control extensions. A method marked
  `[Replaceable]` that intentionally skips `next` is still reported; judge it yourself.
- Performance findings are heuristics. Only Warning-level findings are shown.
- The Problems-based findings depend on what is in the Problems view: compiler errors appear only after a build.
- Work items are only read with a base branch, and only from commit messages.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "No changed elements in your models since main (models must be in a Git repository)." | Nothing changed, the model folder is not in Git, or the base branch name cannot be resolved. | Check `git status` in the model folder; try `origin/main` as the base branch. |
| Best practice shows "Not run." | xppbp failed or the run was cancelled. | Run **Run Best Practice Checks on Project** and read the F&O Studio output. See [Best Practice Checks](Best-Practice-Checks). |
| Work items: "none named in the commit messages". | No `#123` or `AB#123` in the commit messages of the branch. | Use **Link Work Item…** before committing. |
| A wrapper is reported though it calls `next`. | The call is written differently, for example with a line break between `next` and the method name. | Write `next methodName(` on one line. |
| Compiler errors are missing. | The Problems view only has compiler errors after a build. | Build first ([Build Project and Model](Build-Project-and-Model)), then review. |

## Related

- [Show Changed Elements](Show-Changed-Elements)
- [Results View](Results-View)
- [Pre-Deploy Checklist](Pre-Deploy-Checklist)
- [Best Practice Checks](Best-Practice-Checks)
- [Analyze Performance](Analyze-Performance)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Work Items and Pipelines](Work-Items-and-Pipelines)
- [Scenario: Review a Pull Request](Scenario-Review-a-Pull-Request)
- [Scenario: Prepare and Ship a Release](Scenario-Prepare-and-Ship-a-Release)
