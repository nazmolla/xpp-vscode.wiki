# Standard Code Drift

**Standard Code Drift of Wrapped Methods…** compares the standard methods your Chain of Command code wraps between two
installed application versions, and shows a diff for each method whose code changed. A wrapper can still compile after
an update while the code around `next` now behaves differently: a new early `return`, a moved `ttsbegin`, a variable
your wrapper relies on that is set elsewhere. This report finds those methods so you can read them before you test.
Visual Studio has no equivalent.

## When to use it

- After an application update, together with [Upgrade Readiness](Upgrade-Readiness): Upgrade Readiness finds wrappers
  that break (missing methods, changed signatures); Standard Code Drift finds wrappers that still compile but may
  behave differently.
- To decide what to regression-test after an update: every method in the list is a place where your logic meets
  changed standard logic.

## Before you start

- Two application versions on this machine: the active one, and the earlier one's PackagesLocalDirectory. F&O Studio
  keeps each version under `%LOCALAPPDATA%\Microsoft\Dynamics365\<version>\PackagesLocalDirectory`.
  **Clean Up Old Application Versions…** keeps the newest older version by default, so it is still there for this
  comparison (see [Version Drift Guard](Version-Drift-Guard)).
- The earlier version can also be any other folder named `PackagesLocalDirectory`, for example a copy from another
  machine.
- The model must be one of your models in the custom metadata folder.
- The active configuration is the newer version ([Select Environment](Select-Environment)).

## How to use it

1. Start it from one of these places:
   - Application Explorer: right-click one of your models (model node) > **Standard Code Drift of Wrapped Methods…**.
   - **Dynamics 365** view: **Build and check > Standard Code Drift…** (wrapped methods).
   - Command Palette: **F&O Studio: Standard Code Drift of Wrapped Methods…**.
2. Without a model from the context menu, pick the model in "Standard code drift: model". The project's model is
   marked "project model".
3. Pick the version to compare with. The quick pick "Compare the standard code of <current version> with" lists the
   other versions under `%LOCALAPPDATA%\Microsoft\Dynamics365` that have a PackagesLocalDirectory.
   If there are none, or you press Escape, a folder dialog "PackagesLocalDirectory of the earlier version" opens;
   select the folder and click **Compare With This Version**.
4. Progress shows in the Results view: "Comparing the code <model> wraps…". The earlier version's metadata is loaded
   for this, which can take a while.
5. The [Results view](Results-View) shows one section, **Wrapped methods whose standard code changed**, with one
   finding per changed method:
   - label: the target and method, for example `Class SalesFormLetter.run`;
   - description: `<n> line(s) differ · wrapped by <your class>`.
6. Click a finding to open a diff editor: the earlier version's method on the left, the current version's on the
   right, titled for example `Class SalesFormLetter.run: 10.0.40.1 ↔ 10.0.41.0`.
7. Read the diff around the place your wrapper calls `next`, and decide whether your wrapper needs a change.

When no wrapped method changed, the section shows a pass icon and "none; formatting-only changes are ignored".

## What it compares

For every method of a class in your model that:

- is in a class with `[ExtensionOf(...)]`, and
- is a Chain of Command wrapper (it calls `next` on its own name),

F&O Studio finds the target method's code in both versions and compares it.

| Target in `ExtensionOf` | Where the method is looked up |
|---|---|
| `classStr(...)` | The class and its base classes |
| `tableStr(...)` | The table |
| `formStr(...)` | The form |
| `dataEntityViewStr(...)` | The data entity |
| `viewStr(...)` | The view |
| `formDataSourceStr(...)` | The form's data source |

The comparison ignores formatting: each line is trimmed, runs of whitespace are reduced to one space and blank lines
are dropped. A method whose code is the same after that counts as unchanged.

For a changed method, "line(s) differ" counts the lines of the current version that are not in the earlier one plus
the lines of the earlier version that are not in the current one. Methods are sorted by this count, largest first.

A wrapper is "not found" when its target method has no X++ source in one of the versions, for example a kernel
method such as `insert` that the table does not override, or a target type not in the table above.

## The report

The Markdown report (Copy Report as Markdown, Export Report…):

```markdown
# Standard code drift: ContosoExtensions (10.0.40.1 → 10.0.41.0)

14 Chain of Command wrapper(s); 2 target method(s) changed, 9 unchanged, 3 not found in one of the versions.

- Class SalesFormLetter.run: 12 line(s) differ · wrapped by ContosoSalesFormLetter_Extension
- Table SalesTable.validateWrite: 3 line(s) differ · wrapped by ContosoSalesTable_Extension
```

The Results view header shows, for example, `10.0.40.1 → 10.0.41.0: 2 wrapped method(s) changed`. **Run Again** asks
for the version again.

## Options and settings

No settings. The version list comes from `%LOCALAPPDATA%\Microsoft\Dynamics365`.

## How it works

The command is in [src/upgrade.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/upgrade.ts)
(`xpp.standardCodeDrift`). It calls bridge action `wrapper_drift` with the model name and the earlier
PackagesLocalDirectory. The server side is `WrapperDriftJson` in
[server/Ported/MetaModel/ExtensionCompatibilityService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/ExtensionCompatibilityService.cs):

1. It checks that the model is one of yours and that the folder exists and is named `PackagesLocalDirectory`.
2. It creates a second, read-only view of the earlier version's metadata with Microsoft's metadata API (its own disk
   provider and metadata service), next to the active one.
3. It reads each wrapper class of the model from the active metadata, finds the target method in both versions and
   compares the normalized code.
4. It returns the counts (wrappers, unchanged, not found) and up to 200 changed methods with both versions of their
   code (each capped at 20,000 characters).

The extension keeps both versions of each method in memory as virtual documents (scheme `xpp-drift`) and opens them
with VS Code's diff editor when you click a finding. They are gone when you close VS Code.

## Doing it with Copilot

Agents get the same comparison through `xpp_find_deprecations` with `previousPackagesFolder`: the report adds a
"Standard code drift" section that names each changed method and the size of the change, without the code, and tells
the agent to read both versions and check the logic around `next`. Ask the **F&O Upgrade Reviewer** agent, for
example: "Compare the methods ContosoExtensions wraps with the previous version in
%LOCALAPPDATA%\Microsoft\Dynamics365\10.0.40.1\PackagesLocalDirectory." See
[Upgrade Readiness](Upgrade-Readiness) and [Agent Tools: Analysis](Agent-Tools-Analysis).

## Limitations

- Only Chain of Command wrappers are compared. Event handlers and metadata extensions are not (Upgrade Readiness
  checks that their targets still exist).
- It compares X++ source only. Changes in kernel methods without X++ source are not visible.
- A changed line count says how much changed, not whether it matters; read the diff.
- At most 200 changed methods are returned.
- Loading the earlier version's metadata takes time and memory.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Pass the PackagesLocalDirectory folder of the earlier version." | The selected folder does not exist or is not named `PackagesLocalDirectory`. | Select the `PackagesLocalDirectory` folder itself, not its parent. |
| "Model '...' is not one of your models in the custom metadata folder." | A standard model or an unknown model. | Pick one of your models. |
| No version is offered in the quick pick. | No other version folder with a PackagesLocalDirectory exists under `%LOCALAPPDATA%\Microsoft\Dynamics365`. | Use the folder dialog, or keep the older version when you run **Clean Up Old Application Versions…**. |
| Many wrappers "not found in one of the versions". | The targets are kernel methods without X++ source, or the method was removed. | Check removed methods with [Upgrade Readiness](Upgrade-Readiness). |

## Related

- [Upgrade Readiness](Upgrade-Readiness)
- [Results View](Results-View)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Version Drift Guard](Version-Drift-Guard)
- [Compare Code and Metadata](Compare-Code-and-Metadata)
- [Scenario: Upgrade to a New Version](Scenario-Upgrade-to-a-New-Version)
