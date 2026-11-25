# Syntax Check and Obsolete Warnings

F&O Studio checks X++ code while you type, before you build. The **live syntax check** runs the X++ compiler's own
parser on each method and reports syntax errors in Problems within a second. **Obsolete API warnings** mark calls to
methods, and uses of classes and tables, that carry the `[SysObsolete]` attribute, with the message the attribute
gives. **Compile on save** (off by default) runs a full project build after each save so semantic errors reach
Problems too. Visual Studio shows syntax errors as you type and obsolete warnings only when you build.

## When to use it

- Catch a missing `;`, a wrong `select` clause or an unbalanced brace while you type.
- See right away that `SomeClass::oldMethod()` is obsolete and what to call instead.
- Prepare an upgrade: obsolete APIs are the first things to replace (see [Upgrade Readiness](Upgrade-Readiness)).

## Before you start

- An active D365FO configuration. The syntax check uses the compiler parser from the packages `bin` folder of your
  installation.
- Obsolete warnings need the cross-reference database (it records which elements use the `SysObsolete` attribute).
- Both checks are on by default; compile on save is off.

## How to use it

### Live syntax check

1. Open or edit code in a [code view](XPP-Code-View), an `.xpp` file or an untitled X++ editor.
2. 600 ms after you stop typing, the changed code is parsed.
3. Errors are underlined in the editor and listed in **Problems** with the source `X++ syntax` and the compiler's
   diagnostic code. Warnings from the parser show as warnings.

How the document is checked:

| Document | Parsed as |
|---|---|
| A class layout (declaration, methods inside the braces) | The declaration (closed with its brace) as a class or interface, and each method on its own |
| A form-style layout (`classDeclaration` first, then methods) | The declaration and each method on its own |
| One method (a nested method document) or a single block | One method |

Because each method is parsed on its own, an error in one method doesn't hide errors in the others, and the line
numbers in Problems point into the right method. Unchanged methods are not parsed again (results are cached by their
text).

The debugger's copies of source files are not checked.

### Obsolete API warnings

1. Write or open code that uses an obsolete API.
2. 600 ms after the last change, the use is marked with a strikethrough and listed in **Problems** with the source
   `X++ obsolete`:

```
ContosoOrderHelper::findOld is obsolete: Use ContosoOrderHelper::find instead.
```

The text after "is obsolete:" is the message of the `[SysObsolete]` attribute (or "marked [SysObsolete]." when it has
none). When the attribute's second argument is `true` (the API is an error to use), the problem is an error; otherwise
it is a warning.

What is found:

| Code | Reported when |
|---|---|
| `Type::method(` | `method` of `Type` is obsolete |
| `variable.method(` | The variable is declared with a type that has an obsolete method of that name |
| A class or table name | The whole class or table is obsolete |

Uses inside the obsolete element itself are not reported. `this.`, `super.` and `element.` calls are not checked.

The list of obsolete APIs is loaded once and reloaded when you run **Rebuild Extension Index**.

### Compile on save

Turn on **Compile on save** (`xpp.codeIntelligence.diagnosticsOnSave`) when you want semantic errors (unknown
methods, type mismatches, missing references) without building by hand:

1. Save an X++ document.
2. F&O Studio runs **Build Project**, which compiles the project with xppc (about 10 seconds per save).
3. Compiler errors and warnings for the project go to **Problems**, at the right line of the code view.

Only one build runs at a time; a save during a build doesn't start a second one. See
[Build Project and Model](Build-Project-and-Model) and [Compiler Diagnostics](Compiler-Diagnostics).

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.codeIntelligence.syntaxCheck` | `true` | Syntax errors while you type, with the X++ compiler's parser. Turning it off clears the problems it reported |
| `xpp.codeIntelligence.obsoleteWarnings` | `true` | Warnings (or errors) where code uses `[SysObsolete]` methods, classes and tables |
| `xpp.codeIntelligence.diagnosticsOnSave` | `false` | Build the project after saving code (slow) |

All three are also in **Configure Code Intelligence…** ([Code Intelligence Settings](Code-Intelligence-Settings)).

## How it works

### Syntax check

- `scheduleSyntax` and `checkSyntax` in
  [src/codeIntel/providers.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/codeIntel/providers.ts) split the
  document into blocks with `methodSpans` from
  [src/xppSource.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/xppSource.ts) and send one `syntax` request per
  block to the code intelligence server process, with the element type and name.
- `Syntax` in [server/Ported/Tools/CodeIntel.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/CodeIntel.cs)
  calls Microsoft's parser (`Pass1.ParseClassOrInterface` for a declaration, `Pass1.ParseMethod` for a method, from
  `Microsoft.Dynamics.AX.Framework.Xlnt.XppParser`) with an empty macro library and collects the diagnostics: line,
  column, severity, moniker (shown as the code) and message.
- The extension shifts each diagnostic by the block's first line. Results are cached per block text (up to 2,000
  blocks).

### Obsolete warnings

- `ObsoleteWarnings` in [src/productivity/obsolete.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/productivity/obsolete.ts)
  sends the `obsolete` request once.
- The server (`CodeExamples.Obsolete`) finds every element and method that references `SysObsoleteAttribute` (or
  `SysObsolete`) as an attribute in the cross-reference database, reads the attribute in its source to get the
  message and the error flag, and caches the list in `%LOCALAPPDATA%\XppVsCode\cache\obsolete-<database>.json` until
  the database changes.
- The extension scans each line of the document, with strings and comments blanked out, for the three patterns above.
  Variable types come from the nearest declaration (the same rule as [Go to Definition](Go-to-Definition)).

### Compile on save

The save handler runs the command `xpp.buildProject` when the setting is on and no compile-on-save build is running.

## Limitations

- The syntax check parses without metadata: it finds syntax errors only. Unknown types, methods or fields are found
  by the build.
- The parser runs with an empty macro library; macro libraries (`#SysAdmin` and similar) are not loaded for the
  syntax check.
- Obsolete warnings are textual: they don't follow inheritance (a variable declared as a subclass whose base method is
  obsolete is not flagged), method return values or `var` variables. Obsolete fields and EDTs are not checked.
- The obsolete list covers what the cross-reference database knows; your own `[SysObsolete]` methods appear after a
  build with cross references and **Rebuild Extension Index**.
- Compile on save builds the whole project, which takes about 10 seconds per save.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No syntax errors appear | `xpp.codeIntelligence.syntaxCheck` is off, or the code intelligence server is not running | Turn the setting on; run **Restart X++ Server** |
| No obsolete warnings | The cross-reference database is not usable ("Obsolete API list unavailable" in the X++ output) | See [Find All References](Find-All-References) troubleshooting |
| A new `[SysObsolete]` of yours is not reported | The list is cached | Build with cross references, then run **Rebuild Extension Index** |
| Each save takes 10 seconds | Compile on save is on | Turn off `xpp.codeIntelligence.diagnosticsOnSave` |

## Related

- [Compiler Diagnostics](Compiler-Diagnostics), [Build Project and Model](Build-Project-and-Model)
- [Best Practice Checks](Best-Practice-Checks), [Upgrade Readiness](Upgrade-Readiness)
- [Code Intelligence Settings](Code-Intelligence-Settings), [X++ Code View](XPP-Code-View)
