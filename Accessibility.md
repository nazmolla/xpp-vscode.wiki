# Accessibility

F&O Studio is built on VS Code's own user interface wherever it can: tree views, quick picks, notifications, the
Problems view, Test Explorer, the debugger and text editors. These parts work with the keyboard, screen readers, high
contrast themes and zoom the way the rest of VS Code does. Where F&O Studio draws its own panels (webviews such as the
element designer, the data panel and the trace analyzer), it follows VS Code's theme, shows a visible keyboard focus,
draws borders in high contrast themes, stops animations when you ask for reduced motion, and labels its controls for
screen readers. This page describes what you can expect, panel by panel, and how to report a barrier.

## What uses VS Code's own UI

These parts of F&O Studio are standard VS Code components, so VS Code's accessibility features apply to them unchanged
(screen reader announcements, keyboard navigation, accessible view, high contrast, zoom):

| Part of F&O Studio | VS Code component |
| --- | --- |
| Application Explorer, D365FO Project, Security, Dynamics 365, Results, Infolog and Copilot Activity views | Tree views |
| Open Element…, Select Environment…, New Element…, the Database and Environment menus, every picker | Quick picks |
| Prompts for names, URLs and filters | Input boxes |
| Messages, progress and confirmations | Notifications and modal dialogs |
| X++ code views, the debug source, compare views, usage statistics and reports in Markdown | Text editors and diff editors |
| Build errors, best practice and performance findings | Problems view |
| SysTest classes | Test Explorer |
| Breakpoints, stepping, variables | Run and Debug |
| Status bar items (environment, database, project, X++ server, Copilot checkpoint) | Status bar items, each with a name |

Every F&O Studio command is in the Command Palette unless it needs a clicked element (see
[Command-Reference](Command-Reference)), so you can reach the features without a mouse. Three commands have
keybindings: **Open Element…** (`Ctrl+Alt+O`), **Build Project** (`Ctrl+Shift+B` in an X++ code view or `.rnrproj`
file) and **Search Code in All Packages** (`Ctrl+Shift+Alt+F`). You can bind any other command ID yourself.

The images in the **Get started with F&O Studio** walkthrough have alternative text.

## Panels F&O Studio draws itself

### Shared behaviour

Six panels load a shared stylesheet,
[media/a11y.css](https://github.com/nazmolla/xpp-vscode/blob/main/media/a11y.css):

- the element designer,
- the form designer (Form Layout),
- the label editor,
- the data panel (Browse Table Data and New SQL Query),
- the trace analyzer (Analyze Trace),
- the report designer.

The stylesheet gives them:

| Feature | What it does |
| --- | --- |
| Visible keyboard focus | Buttons, inputs, selects, text areas and every focusable element show an outline in VS Code's focus border colour when you reach them with the keyboard |
| High contrast | In the High Contrast and High Contrast Light themes, buttons and inputs get a border in the theme's contrast border colour, and the selected item gets a dashed outline |
| Reduced motion | When Windows (or VS Code) asks for reduced motion, all animations and transitions in the panel stop |

These panels take their colours from VS Code's theme (`--vscode-*` theme variables), so they follow your light, dark or
high contrast theme. Two parts keep fixed colours on purpose: the form preview, which is drawn with the web client's
colours and sizes so it looks like the form your users see, and parts of the report designer and trace analyzer that
draw the report page and the timeline.

### Element designer

- The node tree is an ARIA tree: nodes are tree items with their level, expanded state and selection announced.
- Keyboard in the tree: `Up` and `Down` move between visible nodes; `Right` expands and `Left` collapses; `Enter` on a
  method opens its code, and on a precision design opens the Report Designer; `F12` goes to the element the node
  refers to.
- The Properties grid is an ARIA grid. In a property that has a picker, `Alt+Down` opens the picker.
- Buttons that switch on and off (for example categories or "modified only") announce their pressed state.
- Status messages at the bottom are announced politely (live region).
- `Ctrl+Z` and `Ctrl+Y` (or `Ctrl+Shift+Z`) undo and redo property changes, except while you type in a field.

See [Element-Designer](Element-Designer) and [Properties-Grid-and-Pickers](Properties-Grid-and-Pickers).

### Form designer and form preview

- The page has three labelled regions: **Controls** (the outline), **Form preview** and **Properties**.
- In the preview, menu buttons are marked as having a popup and announce whether they are open; their lists are ARIA
  menus with menu items.

See [Form-Designer-and-Preview](Form-Designer-and-Preview).

### Label editor

- The search box is labelled "Search labels".
- When you edit a row, every input is labelled: "Label ID", "Text" plus the language, and "Comment".
- `Enter` saves the row; `Escape` cancels the edit.

See [Label-Editor](Label-Editor).

### Data panel (Browse Table Data, New SQL Query)

- The toolbar is an ARIA toolbar. Its controls are labelled: "Maximum rows", "Company (DataAreaId)", "As-of date",
  "Filter column", "Filter operator", "Filter value", and "Remove filter" plus the column name.
- Column headers announce their sort order. `Enter` or `Space` on a header sorts by that column.
- In the result grid, `Up` and `Down` move between rows and `Enter` opens the selected row in the inspector.
- The record inspector is labelled "Selected row", with "Filter fields", "Previous row" and "Next row".
- The SQL text area is labelled "SQL query"; `Ctrl+Enter` runs the query.
- Status messages are announced politely (status region), and errors are announced right away (alert).

See [Browse-Table-Data](Browse-Table-Data) and [SQL-Query-Panel](SQL-Query-Panel).

### Trace analyzer (Analyze Trace)

- The views are ARIA tabs; `Left` and `Right` switch between them, `Home` and `End` go to the first and last.
- The request list is an ARIA list box labelled "Requests"; `Up`, `Down`, `Home`, `End`, `Page Up` and `Page Down` move through it, and
  `Enter` or `Right` moves into the call tree.
- The call tree is an ARIA tree grid with levels, position in set, expanded state and column headers; `Up`, `Down`,
  `Home`, `End`, `Page Up`, `Page Down`, `Right` (expand), `Left` (collapse), `Enter` and `Space` work in it.
- The tables (for example hot methods and SQL) move by row with the same keys, and `Enter` runs the row's action where
  it has one.
- The summary and the timeline are labelled regions. The filter box is labelled "Filter methods and SQL"; `Escape`
  clears it.

See [Analyze-Trace](Analyze-Trace).

### Report designer

- The design surface is labelled: "Design surface. Arrow keys move the selection, Shift+arrows resize, Ctrl+arrows move
  by 0.1 mm."
- Keyboard: arrow keys move the selected items by the grid, `Ctrl`+arrows by 0.1 mm, `Shift`+arrows resize; `Delete`
  removes; `Escape` clears the selection; `Ctrl+Z` / `Ctrl+Y` undo and redo; `Ctrl+A` selects all items in the body;
  `Ctrl+C`, `Ctrl+X`, `Ctrl+V` copy, cut and paste; `Ctrl+D` duplicates; `Ctrl+S` saves.
- The toolbars are ARIA toolbars; toggle buttons announce their pressed state; the warnings list is a log region.

The report designer is a visual layout tool: placing items to the millimetre on a page is easiest with a mouse. The
keyboard commands above let you move, resize and edit items without one, and the report's structure (datasets, designs,
parameters) is also available in the element designer's tree. See [Report-Designer](Report-Designer).

## Other panels

The hierarchy, references and dependencies diagrams, the entity relationship diagram and the Security panel are drawn
as webviews too. They use VS Code's theme colours but do not load the shared stylesheet. Their content is also
available in text form: diagrams export as Mermaid text, the [Security-Report](Security-Report) writes Markdown or CSV,
and [Find-All-References](Find-All-References) and [Call-and-Type-Hierarchy](Call-and-Type-Hierarchy) give the same
relations in VS Code's standard views.

## Copilot

Copilot Chat is VS Code's own chat view, with its accessibility features. F&O Studio's agents answer in text; the
Copilot Activity view lists every tool call as a tree. See [Copilot-Agents](Copilot-Agents) and
[Copilot-Activity](Copilot-Activity).

## Tips

- Use **Open Element…** (`Ctrl+Alt+O`) and Go to Symbol in Workspace (`Ctrl+T`) instead of browsing the Application
  Explorer tree; both are quick picks you can type into.
- For results of checks (Review My Changes, Pre-Deploy Checklist, Upgrade Readiness), **Copy Report as Markdown** or
  **Export Report…** in the Results view gives you the whole report as text. See [Results-View](Results-View).
- `F8` and `Shift+F8` step through the problems of a build in the editor.
- To go from a code view to the element's designer, use **Open Designer** on the editor's right-click menu.

## Known gaps

- The diagrams, the entity relationship diagram and the Security panel do not load the shared accessibility stylesheet.
- The form preview uses the web client's fixed colours, not your theme's.
- Not every panel has been tested with a screen reader end to end.

## Reporting an accessibility problem

Use **Report a Problem…** (see [Report-a-Problem](Report-a-Problem)) or open an issue on
[GitHub](https://github.com/nazmolla/xpp-vscode/issues). Say which panel or view, which assistive technology and
theme you use, and what you expected to happen.

## Related

- [Command-Reference](Command-Reference)
- [Settings-Reference](Settings-Reference)
- [Element-Designer](Element-Designer)
- [Status-Bar](Status-Bar)
- [Report-a-Problem](Report-a-Problem)
