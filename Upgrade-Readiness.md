# Upgrade Readiness

**Upgrade Readiness** tells you what in one of your models breaks or needs attention on the installed application
version. It reports three things: uses of APIs marked `[SysObsolete]` (with the replacement the attribute names),
extensions that no longer match the installed code (Chain of Command wrappers, event handlers, table, form and enum
extensions), and collisions with other models' extensions of the same elements. Run it after you download the metadata
of a new version and before you build. Visual Studio has no equivalent; there you find these problems as build errors,
one at a time.

![Results view with an Upgrade Readiness report](images/upgrade-readiness.png)

## When to use it

- After a platform or application update: connect to (or download) the new version's metadata, then check each of
  your models.
- Before you plan an upgrade: run it on the version you upgrade to, to size the work.
- When you install an ISV solution or another team's model next to yours, to find collisions.
- Periodically, to find obsolete calls before they become compile errors.

## Before you start

- The model must be one of your models in the custom metadata folder. The model picker lists only those, and the
  extension checks refuse other models.
- The obsolete API part reads the cross-reference database. It is as current as the last build with cross references
  (`xpp.build.crossReference`, on by default). Build the model first on the version you check.
- The extension checks read the metadata of the active configuration. Select the configuration of the version you
  want to check ([Select Environment](Select-Environment)).

## How to use it

1. Start it from one of these places:
   - Application Explorer: right-click one of your models (model node) > **Upgrade Readiness**.
   - **Dynamics 365** view: **Build and check > Upgrade Readiness…**.
   - Command Palette: **F&O Studio: Upgrade Readiness**.
   - The empty [Results view](Results-View): the **Upgrade Readiness** link.
2. Without a model from the context menu, a quick pick "Upgrade readiness: model" lists your models. The project's
   model is marked "project model".
3. Progress shows in the Results view: "Checking <model> for obsolete APIs…".
4. The Results view shows three sections:
   - **Obsolete API uses**
   - **Extension compatibility**
   - **Collisions with other models**

   Each section's description is its summary line; findings are listed below with error, warning or info icons.
5. Click a finding to open the element's code at the method (and line, for obsolete uses).
6. **Copy Report as Markdown** or **Export Report…** gives the full text report; **Run Again** checks the same model
   again.

## What it checks

### 1. Obsolete API uses

Every place the model's package uses a class, table or method marked `[SysObsolete]`, from the cross-reference
database. Each finding shows the method, the line, the obsolete API and the attribute's message (often the
replacement). Uses of APIs whose attribute is marked as an error (they stop compiling in a later version) are errors;
the others are warnings.

Summary line example:

```
Package ContosoExtensions: 3 use(s) of obsolete APIs, 1 of them marked as errors (they stop compiling in a later version).
- [error] ContosoSalesHelper.post line 42 uses SomeClass.oldMethod: Use SomeClass.newMethod instead.
- ContosoCustReport.run line 17 uses SomeTable.findOld: <SysObsolete message>
```

The report lists up to 500 uses. An obsolete element's own references to itself are left out. With no uses it says
"Nothing to change. The result is as current as the last build with cross references."

While you type, the editor also marks calls to obsolete APIs (see
[Syntax Check and Obsolete Warnings](Syntax-Check-and-Obsolete-Warnings)).

### 2. Extension compatibility

Every Chain of Command wrapper, event handler and metadata extension of the model, checked against the installed
code. The summary line counts what was checked:

```
Extension compatibility: 12 Chain of Command wrapper(s), 4 event handler(s) and 9 metadata extension(s) checked against the installed code; 2 finding(s):
- Error CocSignatureChanged: ContosoSalesFormLetter_Extension.run: The signature of Class SalesFormLetter.run changed: .... Update the wrapper's signature.
```

Rules:

| Rule | Severity | Applies to | Meaning |
|---|---|---|---|
| `CocTargetMissing` | Error | Wrapper | The class, table, form, data entity, view or form data source the extension targets no longer exists. |
| `CocMethodMissing` | Error | Wrapper | The target has no method of that name any more (also not in its base classes): the wrapper no longer compiles. |
| `CocNotWrappable` | Error | Wrapper | The target method is now `[Wrappable(false)]`, `[Hookable(false)]`, private, or final (without `[Wrappable(true)]`). |
| `CocInternal` | Warning | Wrapper | The target method is internal: it can only be wrapped from its own package. |
| `CocSignatureChanged` | Error | Wrapper | The target method's signature differs from the wrapper's (static, return type, parameters). |
| `CocTargetObsolete` | Warning | Wrapper | The target method is `[SysObsolete]`; move the logic to its replacement. |
| `CocNotChecked` | Info | Wrapper | The target method's signature could not be read; check it by hand. |
| `HandlerTargetMissing` | Error | Event handler | The class, form, table, method or delegate the handler subscribes to is gone, the table of a data event handler is gone, or the method is now `[Hookable(false)]` (pre/post handlers are no longer called). |
| `ExtensionBaseMissing` | Error | Metadata extension | The extended element no longer exists. |
| `ExtensionFieldMissing` | Error | Table extension | It modifies a field the table no longer has. |
| `ExtensionFieldGroupMissing` | Error | Table extension | It adds fields to a field group the table no longer has. |
| `ExtensionControlMissing` | Error | Form extension | It changes a control the form no longer has. |
| `ExtensionParentMissing` | Error | Form extension | It adds a control into a parent the form no longer has. |
| `ExtensionAnchorMissing` | Warning | Form extension | It places a control after a sibling the form no longer has. |
| `EnumNotExtensible` | Error | Enum extension | The enum is no longer extensible. |

Details that avoid false alarms:

- A method counts as a Chain of Command wrapper when its code calls `next` on its own name (`next run(`). Event
  handlers are recognized by their handler attributes.
- Methods every table, form and form data source get from the kernel (for example `insert`, `validateWrite`,
  `modifiedField` on tables; `init`, `run`, `close` on forms; `executeQuery`, `active`, `write` on data sources) can be
  wrapped without an X++ override, so a missing override is not reported. Signature differences on these kernel
  methods are not reported either.
- For classes, the base classes' methods count. If a class derives from a kernel class without X++ metadata, missing
  methods are not reported.
- Controls added by your or other models' form extensions count as valid parents and anchors.
- For form fields and controls as targets, only the form's existence is checked.

### 3. Collisions with other models

Your model's extensions compared with the other installed models' extensions of the same elements:

| Rule | Severity | Meaning |
|---|---|---|
| `DuplicateTableExtensionMember` | Error | Another model's extension of the same table also adds a field, index or field group with the same name; the packages can't be deployed together. |
| `DuplicateEnumValue` | Error | Another model's extension of the same enum adds a value with the same name. |
| `DuplicateFormControl` | Error | Another model's extension of the same form adds a control with the same name. |
| `SameControlModified` | Warning | Another model's extension of the same form also changes the same control; which change wins depends on the deployment. |
| `SeveralWrappers` | Info | A method your model wraps is also wrapped by another of your models' classes: the order they run in is not defined, so none may depend on another's changes. |

Summary line example:

```
Collisions with other models: 9 extension(s) compared with the other installed models' extensions of the same elements; no clashes.
```

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.build.crossReference` | `true` | Update the cross-reference database while building. The obsolete API part needs it. |
| `xpp.codeIntelligence.obsoleteWarnings` | `true` | Live obsolete API warnings in the editor (not used by the report itself). |

## How it works

The command is in [src/upgrade.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/upgrade.ts). It calls the agent
tool `xpp_find_deprecations` with the model name, so the report is the same one Copilot gets. The tool
(`HandleFindDeprecations` in
[server/Ported/Tools/ToolRouter.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/ToolRouter.cs)):

1. Finds the model's package with bridge action `get_model_info` (the cross-reference database groups code by
   package).
2. Obsolete uses: `DeprecationReport`
   ([server/Ported/Tools/DeprecationReport.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/DeprecationReport.cs))
   reads the list of `[SysObsolete]` APIs (with their messages) from the cross-reference database and queries it for
   the references from the package's code to those APIs.
3. Extension compatibility: bridge action `extension_compatibility`.
4. Collisions: bridge action `extension_collisions`.

Both bridge actions are in `ExtensionCompatibilityService`
([server/Ported/MetaModel/ExtensionCompatibilityService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/ExtensionCompatibilityService.cs)).
They read the model's element files from the custom metadata folder and the installed code through Microsoft's
metadata API. Wrapper signatures are parsed from the method source and compared with the target method's signature.

The extension splits the text report into the three sections and turns each `- ...` line into a clickable finding.
Clicking runs a `find_object` lookup by name and opens the code view at the method.

The text report lists at most 300 compatibility findings and 200 collisions.

## Doing it with Copilot

The **F&O Upgrade Reviewer** agent runs `xpp_find_deprecations` on each custom model, reads the affected standard
elements to see what changed and what replaces an obsolete API, checks the model's dependencies with
`xpp_get_model_info`, and searches release notes with `xpp_search_docs`. It returns a readiness report with blockers,
required and recommended changes, and the test focus. See [Agents for Developers](Agents-for-Developers).

`xpp_find_deprecations` also takes `previousPackagesFolder` (the PackagesLocalDirectory of the earlier version); the
report then adds a "Standard code drift" section, like [Standard Code Drift](Standard-Code-Drift) but without the code.

Example prompt: "We are moving to the new version. Check ContosoExtensions for upgrade problems."

## Limitations

- One model per run.
- The obsolete API part is only as current as the cross-reference database: build with cross references first.
- Only names and signatures are checked. A wrapper whose target still compiles but behaves differently is not found
  here; use [Standard Code Drift](Standard-Code-Drift) for that.
- Collisions with ISV or other models are only found when those models are installed in the same metadata.
- The `SeveralWrappers` rule only looks at your own models in the custom metadata folder.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Model '...' is not one of your models in the custom metadata folder." | You picked a standard model, or the model is not in the custom metadata folder. | Run it on your own models only. |
| "The cross-reference database is not available: ..." | The XRef database could not be opened. | Check the configuration's cross-reference database ([Connect to Environment](Connect-to-Environment)). |
| 0 obsolete uses right after an update. | The cross-reference database has not been rebuilt for your model on the new version. | Build the model with `xpp.build.crossReference` on, then run it again. |
| `CocNotChecked` findings. | The target method's source could not be parsed. | Compare the signatures by hand. |
| Clicking a finding says "<name> was not found." | The element no longer exists (for example after a rename). | Search for it with [Open Element](Open-Element). |

## Related

- [Standard Code Drift](Standard-Code-Drift)
- [Results View](Results-View)
- [Syntax Check and Obsolete Warnings](Syntax-Check-and-Obsolete-Warnings)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Event Handlers](Event-Handlers)
- [Form Layout and Form Extensions](Form-Layout-and-Form-Extensions)
- [Version Drift Guard](Version-Drift-Guard)
- [Agent Tools: Analysis](Agent-Tools-Analysis)
- [Scenario: Upgrade to a New Version](Scenario-Upgrade-to-a-New-Version)
