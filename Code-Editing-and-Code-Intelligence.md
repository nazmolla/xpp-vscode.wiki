# Code Editing and Code Intelligence

## Code view

A class opens the way Visual Studio shows it: the declaration, then the methods inside its braces. Tables, forms, views, data entities, queries and maps open their methods the same way; methods of data sources, fields and controls open in their own editor. Saving writes each method back through the metadata API.

![Code view](images/code-view.png)

Code folding covers methods, statements, `case` blocks, block and doc comments, and `// region` blocks. **Format Document** uses a 4-space Allman layout.

## Navigation

| Feature | Key | Notes |
| --- | --- | --- |
| Go to / Peek Definition | `F12` / `Alt+F12` | Element names, `Type::method`, `this.`, `super.`, `variable.method()` |
| Find All References | `Shift+F12` | Cross-reference database |
| Go to Implementations | `Ctrl+F12` | Overrides, Chain of Command classes and methods, pre/post and event handlers |
| Go to Symbol in Workspace | `Ctrl+T` | Elements and `Class.method` |
| Outline and breadcrumbs | | |
| Call hierarchy | `Shift+Alt+H` | |
| Type hierarchy | | |
| Hover | | Element, label text or method signature |

![Peek Implementations on SalesFormLetter.run](images/implementations.png)

![Hover](images/hover.png)

![Call hierarchy](images/call-hierarchy.png)

![Type hierarchy](images/type-hierarchy.png)

**Show Extensions and Handlers…** lists everything that extends an element:

![Extensions and handlers](images/extensions-and-handlers.png)

## Code lens

Above classes and methods: references, overrides, Chain of Command classes and handlers, and what a CoC or handler method wraps.

![Code lens](images/code-lens.png)

## Completion

Completion after `.` and `::` (including methods added by Chain of Command), for `@` labels in strings, and for keywords, plus signature help.

![Completion](images/completion.png)

## Checks

- Syntax errors while you type, from the X++ compiler's own parser.
- Warnings on `[SysObsolete]` APIs, with the replacement.
- Optional: compile on save (`xpp.codeIntelligence.diagnosticsOnSave`, about 10 s per save) and semantic highlighting. Both are off by default.
- The event handler index includes form and data event handlers, which the cross-reference database doesn't record. The first scan takes about a minute and is cached. **Rebuild Extension Index** refreshes it.

Turn each feature on or off with **Configure Code Intelligence…** or the `xpp.codeIntelligence.*` settings:

![Code intelligence settings](images/code-intelligence-settings.png)

## Search and precedents

- **Search Code in All Packages** (`Ctrl+Shift+Alt+F`): text or regex over every package's X++ source.
- **Find Similar Standard Implementations:** standard elements like the selected one, or matching a description such as "batch job with contract".
- **Find Message Source:** paste a message as the user saw it, values included, to find its labels and the code that raises it. For *"Field '…' must be filled in."* it first lists mandatory table fields with that label. Also available on every Infolog message.

![Search code](images/search-code.png)

![Find examples](images/find-examples.png)

![Find message source](images/find-message-source.png)

## Refactoring

- **Rename…** (`F2`) on a method of your models updates its calls after a preview.
- **Rename…** on one of your elements updates the code and metadata of your other elements that use it.
- Quick fixes (`Ctrl+.`): extract to label, generate `find()`/`exist()`, implement interface methods, create a Chain of Command wrapper.

## Run a snippet

**Run Snippet in Environment** runs a `main` method through a scratch class in your model. The Pre-Deploy Checklist warns if the scratch class is left behind.

## How it maps to the compiler

Compiler errors use paths like `dynamics://Class/<name>/Method/<m>` with line numbers counted over the whole object. F&O Studio maps them to the line in the code view, so errors in Problems open at the right place.
