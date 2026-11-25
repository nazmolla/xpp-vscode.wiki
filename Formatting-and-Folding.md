# Formatting and Folding

**Format Document** lays out X++ code the way Visual Studio's X++ editor does: four-space indentation and Allman
braces (each `{` and `}` on its own line). **Format Selection** fixes the indentation of the selected lines. **Folding**
collapses methods, statement blocks, `case` sections, comments and `// region` blocks. Syntax colouring comes from a
TextMate grammar, and optional semantic highlighting colours names by what they are.

## When to use it

- Clean up code pasted from elsewhere, or code written by an agent, before you commit it.
- Re-indent a block after you moved it into an `if` or a `while select`.
- Hide the methods you are not working on in a long class such as `SalesFormLetter`.
- Group related methods with `// region` comments and fold them.

## Before you start

- An X++ document: a [code view](XPP-Code-View), an `.xpp` file or an untitled X++ editor.
- Formatting changes the text only; to keep it in a standard element you need the element to be in your model (the
  code view of a standard element is read-only).
- `xpp.codeIntelligence.formatting` on (the default) for formatting. Folding is always on.

## How to use it

### Format Document

1. Open the code.
2. Run **Format Document** (right-click in the editor, or the command palette).
3. The whole document is reformatted as one edit; undo it with `Ctrl+Z`.

What changes:

- an opening brace at the end of a line moves to its own line:

  ```xpp
  // before
  if (custGroup.RecId) {
      info("Found");
  } else {
      warning("Not found");
  }

  // after
  if (custGroup.RecId)
  {
      info("Found");
  }
  else
  {
      warning("Not found");
  }
  ```

- `} else`, `} catch` and `} finally` are split so the brace stands alone;
- every line is re-indented with four spaces per level; tab characters in a re-indented line become four spaces;
- `case` and `default:` labels sit one level inside `switch`, and their statements one level below the label;
- a statement that continues on the next line (for example a `where` clause of a `select`, or a condition without
  braces) is indented one extra level;
- trailing whitespace is removed and blank lines are kept (empty).

What does not change:

- text inside strings (including multi-line `@"..."` and `@'...'` verbatim strings) and comments, apart from tab
  characters as noted above;
- lines that start inside a multi-line string or a block comment;
- the order of the code, spaces inside a line, line breaks other than around braces, and blank lines.

If the document is already formatted, nothing happens.

You can also use VS Code's **Format on Save** (`editor.formatOnSave`) for X++.

### Format Selection

1. Select lines.
2. Run **Format Selection**.
3. Only the indentation of the selected lines changes. Braces are not moved.

The indentation of a line depends on the lines above it, so F&O Studio indents the whole document and keeps only the
selected lines.

### Folding

Fold with the arrows in the gutter, or with VS Code's **Fold**, **Unfold**, **Fold All** and **Fold All Regions**
commands. Foldable ranges:

| Range | Folded from | Notes |
|---|---|---|
| Brace block (method, `if`, `while`, `switch`, `try`...) | The header line | An Allman block collapses to `if (x) …`; a brace alone on its line belongs to the statement above |
| `if ... } else` | The `if` header to the line before `}` | `} else` stays visible when the `if` block is folded |
| `case` and `default:` section | The label line | Ends before the next label or the end of the `switch`; trailing blank lines are left out |
| Block comment `/* ... */` | The first line | Folded as a comment (**Fold All Block Comments**) |
| Two or more `//` lines in a row | The first line | Doc comments (`///`) too |
| `// region Name` ... `// endregion` | The region line | Also `// #region` and `// #endregion`; regions can nest |

Example:

```xpp
// region Validation
public boolean validateWrite()
{
    boolean ret = super();
    return ret;
}
// endregion
```

### Syntax colouring

The grammar colours comments (line, block and `///` doc comments), strings (double-quoted, single-quoted and verbatim),
attributes, label references (`@SYS7149`, `@File:Id`), numbers, keywords (control flow, SQL keywords such as `select`,
`firstonly`, `where`, modifiers and operators) and primitive types.

### Semantic highlighting

Turn on `xpp.codeIntelligence.semanticHighlighting` to colour names by what they are: classes, tables (and views,
data entities, maps), enums, EDTs, methods, fields and enum values. Your colour theme decides the colours.

It is off by default because it looks up every capitalized name of three or more letters in the open document (up to
200 distinct names per document) in the metadata.

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.codeIntelligence.formatting` | `true` | Format Document and Format Selection for X++ |
| `xpp.codeIntelligence.semanticHighlighting` | `false` | Semantic highlighting (slow) |
| `editor.formatOnSave` (VS Code) | `false` | Format on save; scope it to X++ with `"[xpp]": { "editor.formatOnSave": true }` |

## How it works

- [src/codeIntel/formatter.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/codeIntel/formatter.ts):
  `formatXpp` first splits braces (`splitBraces`), then `reindent` walks the lines once. A small scanner (`codeOf`)
  blanks strings and drops comments so braces inside them don't count, and tracks multi-line block comments and
  verbatim strings. A stack of open blocks (`block` or `switch`) gives the depth; a line that doesn't end with `;`,
  `{`, `}`, `:` or `]` (and is not a `#` preprocessor line or a case label) makes the next line a continuation.
- [src/codeIntel/folding.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/codeIntel/folding.ts):
  `foldingRanges` uses the same scanner, a stack of brace starts, open `case` sections per depth, block comments, runs
  of line comments and region markers. When two ranges start on the same line, the outer one is kept.
- The providers are registered in [src/codeIntel/providers.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/codeIntel/providers.ts)
  for the `xpp` language in `xpp:` code views, files and untitled editors.
- The grammar is [syntaxes/xpp.tmLanguage.json](https://github.com/nazmolla/xpp-vscode/blob/main/syntaxes/xpp.tmLanguage.json)
  (scope `source.xpp`).
- [language-configuration.json](https://github.com/nazmolla/xpp-vscode/blob/main/language-configuration.json) sets `//`
  and `/* */` comments (so **Toggle Line Comment** works), bracket pairs, auto-closing of brackets, quotes and `/* */`,
  region markers, and the indentation rules for typing (indent after `{`, outdent on `}`).
- Semantic highlighting runs in the extension: it classifies names by their position (after `::`, after `.`, before
  `(`), then looks up candidate type names with the bridge action `find_object` (cached).

The formatter and the folding are plain text functions with no server call. `node scripts/source-test.js` in the
repository tests the source parsing and the formatter (see [Testing the Extension](Testing-the-Extension)).

## Limitations

- The formatter changes indentation and brace placement only. It does not align declarations, wrap long lines, change
  spacing around operators or sort methods.
- Saving a code view doesn't format it unless you turn on `editor.formatOnSave`: the code view saves with
  `formatCode: false`, so your layout is kept.
- Formatting a standard element's code view can't be saved (read-only).
- Semantic highlighting looks up at most 200 distinct names per document.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Format Document does nothing | `xpp.codeIntelligence.formatting` is off, or the code is already formatted | Turn the setting on |
| "There is no formatter for 'xpp' files installed" or another formatter runs | Another extension is the default formatter | Set `"[xpp]": { "editor.defaultFormatter": "MNazmi.xpp-vscode" }` |
| A region doesn't fold | The end marker is missing or misspelled | Use `// endregion` (or `// #endregion`) |
| Names are not coloured as classes or tables | Semantic highlighting is off (default) | Turn on `xpp.codeIntelligence.semanticHighlighting` |

## Related

- [X++ Code View](XPP-Code-View), [Outline and Workspace Symbols](Outline-and-Workspace-Symbols)
- [Code Intelligence Settings](Code-Intelligence-Settings), [Snippets](Snippets)
