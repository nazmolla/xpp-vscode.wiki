# Creating Elements and Wizards

## New Element

**New Element…** (`+` on the project view or one of its folders) is Visual Studio's *Add New Item*: classes, tables, EDTs, enums, forms, menu items, queries, views, data entities, security objects, reports and every extension type. The element is created in the project's model through the metadata API and added to the project.

![New Element](images/new-element.png)

For an existing standard element, use **Create Extension** or **Create Code Extension** (Chain of Command) from the Application Explorer. The extension is named `<Element>.<Suffix>` and opens in the designer, or as a `[ExtensionOf]` class in the code editor.

## Wizards

Wizards create complete standard patterns in your project's model. Each is all or nothing: if one element fails, nothing is kept. Every result compiles without warnings.

| Wizard | What it creates |
| --- | --- |
| **New Batch Job** | SysOperation data contract, service and controller, an action menu item and a privilege |
| **New Report** | TempDB table, optional date-range contract, report data provider, controller, report with a ready-to-run design, output menu item, privilege |
| **New Approval Workflow** | On one of your tables: status enum and field, workflow document (query), category, type, approval, event handlers, menu items, privileges and the form's workflow settings |
| **New Custom Service** | Request and response contracts, service class, service, service group, privilege |
| **New Business Event…** | Business event and contract classes, a trigger, and labels for the catalog |
| **Add Number Sequence…** | The module's number sequence reference, the parameters method, and the number fetched on insert |
| **New Feature (Feature Management)…** | The feature class and its labels |
| **New Data Entity…** | Data entity, staging table, privileges |
| **New Table with Form…** | Table, form using a standard pattern, menu item, privileges |

![Batch job wizard](images/batch-job-wizard.png)

## Quick generators in code

From the light bulb (`Ctrl+.`) or the command palette:

- Generate `find()` and `exist()` on a table.
- Implement missing interface methods.
- Create a Chain of Command wrapper for a method.
- Extract a string to a label.
- **Add to Privilege…** for a menu item.
- **Generate SysTest Class**, and **Generate SysTest Class with Test Data (ATL)** using the Acceptance Test Library.

Snippets cover Chain of Command, event handlers, SysOperation, find/exist, parm methods, transactions with retry and SysTest.

## Rules

- Writes go through Microsoft's metadata API, never by editing AOT XML.
- Only your own models (Customization = Allow) can be changed. Standard elements are read-only.
- An existing element is never overwritten.
