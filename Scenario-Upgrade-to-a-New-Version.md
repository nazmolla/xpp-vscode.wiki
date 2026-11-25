# Scenario: Upgrade to a new version

This walkthrough is for developers who own custom models when the application under them changes: Microsoft services
your unified developer environment (UDE) with a new application version, or your project moves to the next service
update. At the end your model builds against the new version, its Chain of Command wrappers, event handlers and
extensions still match the standard code, obsolete API calls are replaced, the tests pass, and the old version's
metadata is off your disk.

## The situation

Your model `ContosoExtensions` has been running for a year. It contains, among other things:

- `SalesFormLetter_Contoso_Extension`, a Chain of Command class that wraps `SalesFormLetter.run`;
- `CustTable_Contoso_Extension`, which wraps `CustTable.validateWrite`;
- table, form and enum extensions such as `CustTable.ContosoExtensions` and `SalesTable.ContosoExtensions`;
- a few event handlers on standard forms;
- some older code that still calls APIs Microsoft has since marked `[SysObsolete]`.

This morning VS Code shows: "The environment now runs application `<new>`; this machine has the metadata of `<old>`.
Builds compile against the old version and deploys can fail." You need to bring the machine up to date, find what
the update broke, and fix it before the next deploy.

The same steps apply when you plan an update in advance on a separate environment that already runs the target
version.

## What you need

- A UDE connected with **Connect to Environment…**, or a cloud-hosted or VHD environment with the new version
  installed. The version drift warning is for UDEs only.
- About 16 GB free on the system drive for the new version's PackagesLocalDirectory.
- SQL Server LocalDB, for the new cross-reference database.
- Your model in a project (optional, but it helps with build, tests and the Pre-Deploy Checklist).
- To compare standard code: the earlier version's PackagesLocalDirectory still on disk. F&O Studio keeps it under
  `%LOCALAPPDATA%\Microsoft\Dynamics365\<version>` until you remove it.

## Step by step

### Phase 1: Notice the new version

1. F&O Studio checks the environment's application version about 15 seconds after start and whenever you switch
   environments, without asking you to sign in. When the environment runs a newer version than your metadata, it
   shows the warning above with **Update Metadata** and **Later**. See [Version Drift Guard](Version-Drift-Guard)
   (*preview*).
2. To check by hand at any time, run **Check Environment Application Version**. If nothing differs it says "The metadata
   on this machine matches the environment's application version (or the environment could not be reached without
   signing in)."
3. Do not build and deploy against the old metadata in the meantime: builds compile against the old version and
   deploys can fail.

### Phase 2: Get the new metadata

1. Choose **Update Metadata** in the warning. It runs **Connect to Environment…** for the same environment.
2. Connect to Environment downloads the new version's metadata, restores the new cross-reference database and writes
   the configuration for the new version. It shows each step in the Dynamics 365 view and can retry a failed one. See
   [Connect to Environment](Connect-to-Environment).
3. The earlier version stays in `%LOCALAPPDATA%\Microsoft\Dynamics365\<old>`. Keep it for now: Standard Code Drift uses
   it in Phase 5.
4. When it is done, the Application Explorer, designers and code views use the new version. Run **Show Active
   Environment** to confirm: the output shows the active configuration, including its application version.
5. If you also use Visual Studio on this machine, run **Check Visual Studio's FinOps Tools Version**. Visual Studio's
   Application Explorer does not open when its FinOps tools differ from the metadata version; the command offers the
   matching tools. F&O Studio itself does not need Visual Studio. See
   [Visual Studio Side by Side](Visual-Studio-Side-by-Side).

### Phase 3: Build against the new version

1. Run **Build Model** and pick `ContosoExtensions` (or **Build Project** if the project covers the whole model).
2. Read the Problems view. Typical results after an update:
   - errors where a wrapped method changed its signature or disappeared;
   - errors or warnings where your code calls something marked `[SysObsolete]`;
   - errors in extensions whose base field, field group or control was removed.
3. Leave the fixes for later; first get the full picture in Phase 4. See [Build Project and Model](Build-Project-and-Model)
   and [Compiler Diagnostics](Compiler-Diagnostics).
4. In the code view, F&O Studio also warns on calls to `[SysObsolete]` APIs while you type
   (`xpp.codeIntelligence.obsoleteWarnings`). See [Syntax Check and Obsolete Warnings](Syntax-Check-and-Obsolete-Warnings).

### Phase 4: Run Upgrade Readiness

1. In the Application Explorer, right-click the model `ContosoExtensions` and choose **Upgrade Readiness**, or run it
   from Dynamics 365 view > Build and check and pick the model (the project's model is marked "project model").
2. The report opens in the **Results** view with three sections:

   | Section | What it lists |
   | --- | --- |
   | Obsolete API uses | Every place your code uses a class, table or method marked `[SysObsolete]`, with the attribute's message (often the replacement) and whether it is marked as an error (it will stop compiling). Read from the cross-reference database. |
   | Extension compatibility | Chain of Command wrappers whose target method is gone, changed its signature (static, return type, parameters) or can no longer be wrapped (private, final, `Wrappable(false)`, `Hookable(false)`, internal); event handlers whose class, method, delegate or table is gone; table, form and enum extensions whose base element, fields, field groups or controls are gone. |
   | Collisions with other models | The same field, index, field group, enum value or form control added by another model's extension, and several wrappers of one method. |

3. Click a finding to open the element at the method and line. Findings marked as errors come first in importance:
   they block the build.
4. Use **Copy Report as Markdown** or **Export Report…** to keep the list as your upgrade work list. See
   [Upgrade Readiness](Upgrade-Readiness) and [Results View](Results-View).

### Phase 5: See what changed under your wrappers

A wrapper can still compile while the standard code around `next` changed its behaviour. Standard Code Drift shows
those cases.

1. Right-click the model in the Application Explorer and choose **Standard Code Drift of Wrapped Methods…**, or run it
   from Dynamics 365 view > Build and check.
2. Pick the earlier version. F&O Studio lists the application versions under `%LOCALAPPDATA%\Microsoft\Dynamics365`
   that still have a PackagesLocalDirectory. If none is there (for example on a cloud-hosted environment), it asks for
   the folder: "PackagesLocalDirectory of the earlier version", button **Compare With This Version**.
3. The Results view lists, per wrapped method whose standard code changed, the number of lines that differ and the
   wrapper class: for example `SalesFormLetter.run: 12 line(s) differ · wrapped by SalesFormLetter_Contoso_Extension`.
   Formatting-only changes are ignored. The summary line counts the wrappers, the changed and unchanged targets, and
   the ones not found in one of the versions.
4. Click an entry to open a diff of the standard method: old version on the left, installed version on the right.
5. For each changed method, decide whether your code before or after `next` still does the right thing. Typical
   cases: a value you set before `next` is now overwritten inside the method, or a new parameter or early return
   changes when your code runs. See [Standard Code Drift](Standard-Code-Drift).

### Phase 6: Fix the findings

Work through the list from Phase 4 and 5. Useful tools:

1. **Go to Definition** (`F12`) on the standard method to read its new code. See [Go to Definition](Go-to-Definition).
2. **Go to Implementations** (`Ctrl+F12`) on a standard method to see every Chain of Command class and handler that
   wraps it, including other models' wrappers that may collide with yours. See
   [Implementations and Chain of Command](Implementations-and-Chain-of-Command).
3. **Search Code in All Packages** (`Ctrl+Shift+Alt+F`) for the replacement API named in the `[SysObsolete]` message,
   to see how Microsoft's own code calls it. See [Search Code](Search-Code).
4. **Find Similar Standard Implementations** when a whole pattern changed (for example a new extension point that
   replaces your wrapper). See [Find Similar Implementations](Find-Similar-Implementations).
5. **Compare Code…** between your wrapper and the standard method, or two standard classes, in VS Code's diff editor.
   See [Compare Code and Metadata](Compare-Code-and-Metadata).
6. For a broken extension (a field group that is gone), open the extension in the designer and move or remove the
   node. See [Element Designer](Element-Designer).
7. After each group of fixes, run **Build Model** again and use **Run Again** on the Upgrade Readiness report until it
   has no errors.

### Phase 7: Check and test

1. **Run Best Practice Checks on Project**. New versions sometimes come with new rules. See
   [Best Practice Checks](Best-Practice-Checks).
2. On a UDE, run **Deploy Models to Environment** with a **Module** sync (your table extensions need it if base
   tables changed), then **Run Tests** or the **Test Explorer**. Tests run against the deployed code; F&O Studio
   warns first when your build is newer than the last deploy. See [Deploy to Environment](Deploy-to-Environment) and
   [Run Tests](Run-Tests).
3. On cloud-hosted and VHD environments, a successful build restarts the running AOS hosts so they load it; run tests
   on the VM.
4. Debug what still behaves differently: set a breakpoint in the standard method that changed (for example
   `SalesFormLetter.run`) and in your wrapper, and step through both. See
   [Debugging Standard Code](Debugging-Standard-Code).
5. Run the **Pre-Deploy Checklist** before you hand the update over. See [Pre-Deploy Checklist](Pre-Deploy-Checklist).

### Phase 8: Free the disk

1. When the update is done, run **Clean Up Old Application Versions…**.
2. F&O Studio measures each version folder and lists the ones that are not active, with their size and the
   configurations that use them ("Used by the configuration of ... (it stops working)").
3. The newest older version is not selected by default, so you can keep it for Standard Code Drift. Select what to
   remove and confirm **Delete**. Cross-reference databases are not removed. See
   [Version Drift Guard](Version-Drift-Guard).

### Planning an update in advance

- To prepare before your UDE moves, connect a second workspace to an environment that already runs the target
  version (**Select Environment…** remembers the environment per workspace) and run Phases 3 to 7 there.
- **View Model Dependencies…** shows which models yours depends on; an ISV model that yours depends on must be
  available for the new version too. See [Models and Model Dependencies](Models-and-Model-Dependencies).

## Doing it with Copilot

Pick **F&O Upgrade Reviewer** in the agent picker. It is read-only: it reports and recommends, and hands fixes to the
F&O Developer.

Example prompts:

- "The UDE moved to a new application version. Check ContosoExtensions for upgrade issues and give me a readiness
  report."
- "Compare the standard code that ContosoExtensions wraps with the previous version in
  %LOCALAPPDATA%\Microsoft\Dynamics365\<old>\PackagesLocalDirectory. Which wrappers need a second look?"
- "Search the release notes and deprecated features for the target version and tell me what affects our model."

What the agent does:

| Step | Tool |
| --- | --- |
| Obsolete API uses, extension compatibility and collisions; with the earlier PackagesLocalDirectory also the wrapped methods whose standard code changed | `xpp_find_deprecations` (with `previousPackagesFolder`) |
| Reads the affected standard elements and the `SysObsolete` message | `xpp_read_object` |
| Checks the model's dependencies | `xpp_get_model_info` |
| Searches release notes and deprecated-feature lists | `xpp_search_docs` |

The answer is a readiness report per model: blockers, required changes, recommended changes, the replacement for
each obsolete call, and the test focus for the update.

Then use the handoff **Fix the upgrade issues**, which switches to **F&O Developer**. Before it changes code, run
**Start Copilot Checkpoint** so you can undo the whole session with **Revert Copilot Changes Since the Checkpoint…**
(see [Scenario: Work Safely with Copilot](Scenario-Work-Safely-with-Copilot)). Example prompts for the developer:

- "Replace the obsolete calls in the readiness report with the replacements their SysObsolete messages name. Build
  after each class."
- "SalesFormLetter.run changed between the versions. Read both versions and adjust
  SalesFormLetter_Contoso_Extension.run so our logic still runs after the standard posting."

The developer agent builds with `xpp_build` until there are no errors or warnings in your elements, runs
`xpp_check_best_practice`, and runs tests with `xppRunTests` when they exist. The **F&O Performance** agent helps
when a process got slower after the update (see
[Scenario: Performance Tuning a Slow Process](Scenario-Performance-Tuning-a-Slow-Process)).

## Checklist

- [ ] Version drift warning handled: **Update Metadata** (or Connect to Environment…) for the new version.
- [ ] Visual Studio's FinOps tools match, if you use Visual Studio on this machine.
- [ ] Build Model run once to see the raw errors.
- [ ] Upgrade Readiness: no errors in Obsolete API uses or Extension compatibility; collisions reviewed.
- [ ] Standard Code Drift: every changed wrapped method reviewed against your wrapper.
- [ ] Obsolete calls replaced; broken extensions fixed.
- [ ] Build Model succeeds; best practice checks clean.
- [ ] Deployed (UDE) and tests pass; key processes debugged where behaviour changed.
- [ ] Pre-Deploy Checklist passes.
- [ ] Old versions removed with Clean Up Old Application Versions… (newest older one kept if you still need it).

## Related

- [Version Drift Guard](Version-Drift-Guard), [Connect to Environment](Connect-to-Environment),
  [Select Environment](Select-Environment)
- [Upgrade Readiness](Upgrade-Readiness), [Standard Code Drift](Standard-Code-Drift), [Results View](Results-View)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command),
  [Syntax Check and Obsolete Warnings](Syntax-Check-and-Obsolete-Warnings), [Search Code](Search-Code)
- [Build Project and Model](Build-Project-and-Model), [Run Tests](Run-Tests),
  [Debugging Standard Code](Debugging-Standard-Code)
- [Visual Studio Side by Side](Visual-Studio-Side-by-Side), [Models and Model Dependencies](Models-and-Model-Dependencies)
- [Agents for Developers](Agents-for-Developers), [Scenario: Prepare and Ship a Release](Scenario-Prepare-and-Ship-a-Release)
