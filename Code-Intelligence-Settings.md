# Code Intelligence Settings

Every code intelligence feature of F&O Studio can be switched on or off: outline, implementations and hierarchies,
workspace symbols, completion, hover details, code lens, live syntax check, obsolete API warnings, formatting, the
form and data event handler index, semantic highlighting and compile on save. You switch them in one picker,
**Configure Code Intelligence…**, or with the `xpp.codeIntelligence.*` settings. The Dynamics 365 view shows how many
are on and the state of the extension index.

![Configure Code Intelligence: the feature picker](images/code-intelligence-settings.png)

## When to use it

- Turn off a feature you don't use, or one that is slow on your machine.
- Turn on the slower features that are off by default: semantic highlighting and compile on save.
- Turn off the form and data event handler scan when you don't need those handlers and want the index to build faster.
- Check whether the extension index is ready and rebuild it.

## Before you start

Nothing; the settings work without an environment. Most features need an active D365FO configuration and some need
the cross-reference database to do anything (see the table below).

## How to use it

### Configure Code Intelligence…

1. Run **Configure Code Intelligence…** from the command palette, or click it under **Code Intelligence** in the
   Dynamics 365 view.
2. A picker titled "Code intelligence features" lists every feature with a checkbox and a description. Slow features
   are marked `slow`.
3. Check the ones you want, uncheck the others, and press `Enter` (or **OK**).
4. The settings are saved in your user settings and take effect right away: code lenses, semantic tokens and
   diagnostics refresh. Turning off the syntax check clears its problems; turning on the event handler index starts
   the scan.

### The Code Intelligence node

The Dynamics 365 view has a **Code Intelligence** node. Its description shows `N of 12 features on`, or `indexing…`
while the extension index builds. Hover it to see each feature with a check mark. Under it:

| Item | What it does |
|---|---|
| **Configure Code Intelligence…** | Opens the picker above |
| **Rebuild Extension Index** | Rebuilds the Chain of Command and event handler index; its description shows the index status |
| **Show Extensions and Handlers…** | Lists what extends an element ([Implementations and Chain of Command](Implementations-and-Chain-of-Command)) |

### Settings editor and settings.json

The same switches are in the Settings editor under **F&O Studio** (search for `xpp.codeIntelligence`), or in
`settings.json`:

```json
{
    "xpp.codeIntelligence.semanticHighlighting": true,
    "xpp.codeIntelligence.diagnosticsOnSave": false,
    "xpp.codeIntelligence.eventHandlerIndex": true
}
```

You can set them per workspace too, for example to turn on compile on save for one project only. The picker always
writes the user settings; a workspace value still overrides it.

## Options and settings

| Setting | Default | Picker label | Effect | Needs |
|---|---|---|---|---|
| `xpp.codeIntelligence.outline` | `true` | Outline and breadcrumbs | Methods and members of the open element in Outline, breadcrumbs and Go to Symbol in Editor | - |
| `xpp.codeIntelligence.navigation` | `true` | Implementations, call and type hierarchy | Go to Implementations (overrides, Chain of Command, event handlers, subclasses), call hierarchy and type hierarchy | Cross-reference database, extension index |
| `xpp.codeIntelligence.workspaceSymbols` | `true` | Go to Symbol in Workspace | `Ctrl+T` over elements and methods of all models | Cross-reference database |
| `xpp.codeIntelligence.completion` | `true` | Completion and signature help | Members after `.` and `::`, label references in strings, keywords; parameter hints | Metadata |
| `xpp.codeIntelligence.hover` | `true` | Hover details | Label texts, EDT and enum details on hover | Metadata |
| `xpp.codeIntelligence.codeLens` | `true` | Code lens | Reference, override, Chain of Command and handler counts above methods; what a Chain of Command or handler method wraps | Cross-reference database, extension index |
| `xpp.codeIntelligence.syntaxCheck` | `true` | Live syntax check | Syntax errors while you type, with the X++ compiler's parser | Compiler assemblies |
| `xpp.codeIntelligence.obsoleteWarnings` | `true` | Obsolete API warnings | Warnings (or errors) where code uses methods, classes and tables marked `[SysObsolete]` | Cross-reference database |
| `xpp.codeIntelligence.formatting` | `true` | Format document | 4-space Allman layout (Format Document / Format Selection) | - |
| `xpp.codeIntelligence.eventHandlerIndex` | `true` | Form and data event handlers (marked slow) | Include `[FormControlEventHandler]`, `[DataEventHandler]` and similar handlers. The first scan of all packages takes about a minute; it is cached afterwards | Reference packages on disk |
| `xpp.codeIntelligence.semanticHighlighting` | `false` | Semantic highlighting (marked slow) | Colour classes, tables, enums, EDTs, methods and fields by what they are; looks up every identifier of the open document | Metadata |
| `xpp.codeIntelligence.diagnosticsOnSave` | `false` | Compile on save (marked slow) | Build the project with the X++ compiler after saving code, so semantic errors reach Problems (about 10 s per save) | A D365FO project |

Features that are always on, with no setting: Go to Definition, Find All References, the element and method hover,
`Ctrl+click` links, folding, syntax colouring and snippets.

Related settings outside this group:

| Setting | Default | Effect |
|---|---|---|
| `xpp.build.crossReference` | `true` | Update the cross-reference database while building, so references, call hierarchy, code lens and symbols include your code |
| `xpp.build.saveBeforeBuild` | `true` | Save unsaved X++ code views before a build |

All F&O Studio settings: [Settings Reference](Settings-Reference).

## How it works

- The feature list (key, label, description, slow flag, default) is in
  [src/codeIntel/settings.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/codeIntel/settings.ts); the
  matching settings are declared in `package.json`.
- Every provider in [src/codeIntel/providers.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/codeIntel/providers.ts)
  and [src/productivity/obsolete.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/productivity/obsolete.ts)
  checks its setting each time it runs, so changes apply without a reload.
- A configuration change under `xpp.codeIntelligence` refreshes the code lenses, semantic tokens and the Dynamics 365
  view. It clears the syntax diagnostics when the syntax check is turned off and starts the index scan when the event
  handler index is turned on.
- The picker writes with `ConfigurationTarget.Global` (user settings).
- The code intelligence features run in a second server process, separate from the designers' server, so a slow
  index build doesn't block the designers. **Restart X++ Server** restarts both.

## Limitations

- The picker can't write workspace settings; edit `.vscode/settings.json` for that.
- Turning a feature off doesn't stop the extension index; the index builds when an X++ document opens, for
  implementations, code lens and completion alike.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A feature stays off after you checked it | A workspace setting overrides the user setting | Remove the value from `.vscode/settings.json` |
| The Code Intelligence node says `indexing…` for a long time | The first form and data event handler scan (about a minute) or a large cross-reference database | Wait; or turn off **Form and data event handlers** |
| Rebuild Extension Index shows `failed: ...` | The cross-reference database is not usable | See [Find All References](Find-All-References) troubleshooting |
| Every save takes about 10 seconds | Compile on save is on | Uncheck **Compile on save** |

## Related

- [Implementations and Chain of Command](Implementations-and-Chain-of-Command), [Code Lens](Code-Lens)
- [Completion and Signature Help](Completion-and-Signature-Help), [Hover](Hover)
- [Syntax Check and Obsolete Warnings](Syntax-Check-and-Obsolete-Warnings), [Formatting and Folding](Formatting-and-Folding)
- [Outline and Workspace Symbols](Outline-and-Workspace-Symbols), [Call and Type Hierarchy](Call-and-Type-Hierarchy)
- [Settings Reference](Settings-Reference)
