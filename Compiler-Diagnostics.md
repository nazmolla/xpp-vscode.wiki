# Compiler Diagnostics

When you build, the X++ compiler (xppc) writes every error and warning to an XML log. F&O Studio reads that log and
shows each diagnostic in VS Code's Problems view, on the element's code view, at the line where the problem is. Click a
problem to open the code view at that line. This replaces Visual Studio's Error List after a build.

## When to use it

- After a [build](Build-Project-and-Model), to go from each error to the code that causes it.
- To check the warnings of your project's elements before a review or a deploy.
- With `xpp.codeIntelligence.diagnosticsOnSave`, to see compiler errors after every save.

## Before you start

- A build must have run: diagnostics come from the compiler, not from a live language server. For errors while you
  type, see [Syntax Check and Obsolete Warnings](Syntax-Check-and-Obsolete-Warnings).
- The code view of an element is a virtual document (scheme `xpp:`); see [X++ Code View](XPP-Code-View).

## How to use it

1. Build with **Build Project** (`Ctrl+Shift+B` in an X++ editor) or **Build Model**.
2. If the build fails, click **Show Problems** in the error message, or open the Problems view (`Ctrl+Shift+M`).
3. Problems are grouped by element. Each entry shows:
   - the severity icon (error, warning or information);
   - the message from the compiler;
   - the diagnostic's moniker (the compiler's rule or error code) as the problem code;
   - the diagnostic type reported by the compiler as the source.
4. Click a problem. F&O Studio opens the element's code view (for example `xpp:/AxClass/ContosoOrderStatusHelper.xpp`)
   and selects the reported line and columns.
5. Fix the code, save, and build again. Each build replaces the previous build's diagnostics.

### Severities

| Compiler severity | Problems view |
|---|---|
| Error | Error |
| Fatal (compiler crash) | Error |
| Warning | Warning |
| Anything else (for example Informational) | Information |

Fatal diagnostics count as errors and are shown even in a project build when they belong to elements outside the
project.

### Diagnostics without a line

Some diagnostics are about metadata, not code (a property, a field, a relation). They have no line, or line 0, which
means the element as a whole. They are shown on the first line of the element's code view, and when no line is reported,
the compiler's path is added to the message, for example:

```text
<message> (<path of the element node>)
```

### Project build or model build

- **Build Project** shows only the diagnostics of elements that are in the project, plus fatal errors and diagnostics
  that do not name an element.
- **Build Model** shows every diagnostic of the package.

The compiler compiles the whole package in both cases. If the result says the build failed but the Problems view has no
error, the error is in an element outside the project: run **Build Model**.

### The X++ Build output

Every diagnostic is also written to the **X++ Build** output, one per line, with its path and position:

```text
Error: dynamics://Class/ContosoOrderStatusHelper/Method/run(14,13): <message>
Warning: dynamics://Class/ContosoOrderStatusHelper/Method/main(31,9): <message>
```

The line numbers in the output are the compiler's own numbers (see below). The Problems view shows the converted line.

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.codeIntelligence.diagnosticsOnSave` | `false` | Runs **Build Project** after you save X++ code, so compiler errors reach the Problems view without a manual build (about 10 seconds per save). |
| `xpp.build.saveBeforeBuild` | `true` | Saves unsaved code views before a build, so the diagnostics match what you see. |
| `xpp.build.runAppCheckerRules` | `false` | Adds AppChecker rules to the build; their findings appear as diagnostics too. |

## How it works

### Reading the XML log

xppc is started with `-xmllog=<package>\BuildLogs\Dynamics.AX.<package>.xppc.xml`. Each `<Diagnostic>` element has a
`DiagnosticType`, `Severity`, `Path`, `Moniker`, `Message`, `Line`, `Column`, `EndLine` and `EndColumn`.
[src/diagnostics.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/diagnostics.ts) parses them
(`parseDiagnostics`) and finds the element each one belongs to (`diagnosticTarget`):

- code diagnostics use paths such as `dynamics://Class/<name>/Method/<method>`;
- the first segment is the element type (for example `Class` becomes `AxClass`), the second the
  element name;
- diagnostics whose path does not name an element are not attached to a code view; they still appear in the
  **X++ Build** output.

[src/build.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/build.ts) (`XppBuilder.publish`) then creates one
VS Code diagnostic per entry on the element's code view URI, sets the moniker as the code and the diagnostic type as
the source, and replaces the contents of the diagnostic collection. Compiler diagnostics and
[best practice](Best-Practice-Checks) diagnostics are kept in two separate collections, so a best practice run does not
clear build errors and the other way round.

### Converting compiler lines to code view lines

xppc does not count lines the way the code view shows them. It counts as if the element's text were the class
declaration without its closing brace, followed by each method back to back. The code view shows the declaration, then
the methods inside the class body (indented, with blank lines between them), then the closing brace, the way Visual
Studio shows it.

`compilerLineToDocumentLine` in [src/xppSource.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/xppSource.ts)
converts one to the other:

1. It finds the class layout in the code view text: the declaration and the start and end of every method.
2. Compiler lines up to the end of the declaration map one to one.
3. For later lines, it walks the methods in order, adding each method's line count, until it finds the method that
   contains the compiler line, and returns the same offset inside that method in the code view.
4. For elements whose code view is a list of method blocks without a class body (for example a form's
   `classDeclaration` followed by methods), each block is counted on its own.

The conversion reads the current text of the code view. If the text cannot be read, the compiler line is used as is.
The end line of a range keeps the same distance from the start line as the compiler reported. The repository's
`scripts/diag-test.js` checks this conversion.

### Builds by Copilot

The agent tool `xpp_build` reads the same XML log in the metadata server
([server/Ported/MetaModel/BuildService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/BuildService.cs))
and returns the diagnostics as text, errors first, at most 80 lines, with identical lines listed once with a count:

```text
BUILD FAILED: ContosoExtensions in 41s - 1 error(s), 2 warning(s).
  ERROR AxClass ContosoOrderStatusHelper.run line 14:13 [<moniker>] <message>
  WARNING AxTable ContosoOrderStatusTable [<moniker>] <message> (x2)
```

These line numbers are the compiler's own. The agent's diagnostics do not go to the Problems view.

## Limitations

- Diagnostics come only from a build; there is no incremental compile while you type. Syntax errors and obsolete API
  warnings while you type come from [Syntax Check and Obsolete Warnings](Syntax-Check-and-Obsolete-Warnings).
- Each build replaces all compiler diagnostics; a project build does not keep diagnostics from an earlier model build.
- Diagnostics on metadata (no line) point at the first line of the code view, not at the property in the
  [Element Designer](Element-Designer).

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The build failed but the Problems view is empty | The error is in an element outside the project (project build), or xppc failed without writing diagnostics. | Run **Build Model**; if still empty, open **X++ Build** and read the xppc log. |
| A problem points at the wrong line | The code view changed after the build (unsaved edits, or edits after the build). | Save and build again; keep `xpp.build.saveBeforeBuild` on. |
| Old problems stay after fixing the code | Diagnostics only change when you build. | Build again, or turn on `xpp.codeIntelligence.diagnosticsOnSave`. |
| A problem shows the compiler path in its text | The diagnostic has no line (metadata finding). | Open the element in the [Element Designer](Element-Designer) and fix the node named in the path. |

## Related

- [Build Project and Model](Build-Project-and-Model)
- [Best Practice Checks](Best-Practice-Checks)
- [Syntax Check and Obsolete Warnings](Syntax-Check-and-Obsolete-Warnings)
- [Quick Fixes](Quick-Fixes)
- [X++ Code View](XPP-Code-View)
- [Scenario: From Error Message to Fix](Scenario-From-Error-Message-to-Fix)
