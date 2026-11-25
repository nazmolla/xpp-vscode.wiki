# Hierarchy and Reference Diagrams

F&O Studio draws three element diagrams that replace Visual Studio's DGML diagrams: **View Hierarchy** (the base classes or tables of an element and what derives from it), **View References** (everything that uses an element, grouped by type) and **View Dependencies** (everything an element uses). Each diagram is a clickable tree: click a node to open the element or the line of code. You can copy or export every diagram as a Mermaid flowchart.

![Class hierarchy of SalesFormLetter](images/class-hierarchy.png)

## When to use it

- **View Hierarchy:** see where a class sits in its inheritance chain, for example the base classes of `SalesFormLetter_Invoice` and the classes that derive from `SalesFormLetter`, before you choose which class to extend with Chain of Command.
- **View References:** see at a glance who uses an element, grouped by element type, for example every class, form and table that references `CustGroup`, and jump to each place.
- **View Dependencies:** see what an element needs, for example which tables, EDTs and classes a class uses, before you move it to another model or assess an upgrade.
- Export a diagram to Mermaid for a design document, a pull request or a wiki page.

For call graphs inside code (callers and callees of a method, subtypes and supertypes in the editor), see [Call and Type Hierarchy](Call-and-Type-Hierarchy). For tables and their relations, see [Entity Relationship Diagram](Entity-Relationship-Diagram).

## Before you start

- F&O Studio is connected to an environment with metadata.
- **View References**, **View Dependencies** and the derived part of **View Hierarchy** read the cross-reference database. It knows what was built with cross references; build your models with cross references to see your own code (see [Build Project and Model](Build-Project-and-Model)). Standard code is in the cross-reference database that comes with the environment (on a UDE it is restored during setup; see [Connect to Environment](Connect-to-Environment)).

## How to use it

### Where to find the commands

| Command | Application Explorer, project view, element designer (right-click the element) | Dynamics 365 view | Command Palette |
|---|---|---|---|
| **View Hierarchy** | Classes and tables | **View and run > View Hierarchy…** | **F&O Studio: View Hierarchy** |
| **View References** | Element types the cross-reference database indexes (classes, tables, forms, enums, EDTs, views, queries, data entities, maps, menus, menu items, table and enum extensions, reports, security roles, duties and privileges, tiles, configuration keys) | **View and run > View References…** | **F&O Studio: View References** |
| **View Dependencies** | Same types as View References | **View and run > View Dependencies…** | **F&O Studio: View Dependencies** |

From the Dynamics 365 view and the Command Palette, F&O Studio asks for the element first (classes and tables for View Hierarchy).

### View Hierarchy

The diagram opens in a tab titled `<Type> hierarchy: <name>`, for example `Class hierarchy: SalesFormLetter`. It shows:

1. the chain of base elements, from the top base down, following each element's `Extends` property;
2. the element itself, marked "this element";
3. the elements that derive from it, two levels deep (children and grandchildren), sorted by name.

For tables, `Extends` is table inheritance (for example `DirPartyTable` and the tables derived from it).

### View References

![References to CustGroup](images/view-references.png)

The diagram opens in a tab titled `References to <name>` (with "(first 1000)" when there are more). Under the element:

- one node per referencing element type (Classes, Forms, Tables, ...) with the number of elements;
- under it, one node per referencing element with its number of references;
- under that, one node per reference: the member (for example the method) with the line number, and the reference kind.

Click an element node to open the element. Click a reference node to open the code at that line, as [Find All References](Find-All-References) does.

### View Dependencies

The diagram opens in a tab titled `Dependencies of <name>` (with "(first 200)" when there are more). Under the element (with the number of elements it depends on):

- one node per element type of the dependencies, with their number;
- under it, each element the selected element uses, with the number of references and their kinds.

Labels and tags are left out. When the cross-reference database records nothing, F&O Studio says: "The cross-reference database records no dependencies of <name>. Build its model with cross references to fill it."

### Model dependencies

**View Model Dependencies…** in the Dynamics 365 view (**Model and project**) uses the same diagram for models: the packages a model references, and the models that reference its package. See [Models and Model Dependencies](Models-and-Model-Dependencies).

### Opening nodes

In all diagrams, nodes shown as links open what they stand for: a class in the [X++ Code View](XPP-Code-View), any other element in its designer (a label file in the [Label Editor](Label-Editor)), a reference at its line. Group nodes (element types) are not links.

### Exporting

Every diagram has two buttons:

- **Copy Mermaid** copies a Mermaid flowchart of the tree to the clipboard.
- **Export Mermaid…** saves it as `.mmd`, or as `.md` wrapped in a ```` ```mermaid ```` block. The default file name is the root node's name.

The flowchart has one box per node (with its description in small text) and an arrow from each node to its children, left to right. For a class `ContosoOrderService` that extends `ContosoDocumentService` and has one derived class:

```mermaid
flowchart LR
  n0["ContosoDocumentService"]
  n1["ContosoOrderService<br/><small>this element</small>"]
  n2["ContosoOrderServiceExport"]
  n1 --> n2
  n0 --> n1
```

For hierarchies the root of the export is the top base class.

## Options and settings

The diagrams have no settings.

## How it works

- The diagrams are built in [src/diagrams.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/diagrams.ts) and shown by its `DiagramPanel`, a webview with a nested list. The commands are registered in [src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts).
- **View Hierarchy** reads the `Extends` property of the element and of each base with bridge action `get_element_properties` until there is no base (or a loop). Derived elements come from bridge action `where_used` with reference kind `ClassExtended` (up to 200 per level) on the cross-reference database.
- **View References** uses `where_used` (up to 1,000 references), the same structured cross-reference query as Find References ([XRefQuery.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/XRefQuery.cs)).
- **View Dependencies** uses bridge action `element_dependencies` (up to 200 elements). The server lists every element the element's code and metadata reference in the cross-reference database, with the number of references and their kinds, and leaves labels and tags out.
- The Mermaid text is generated from the same tree that is shown.

## Limitations

- The tree is a list, not a graph layout. Elements that appear in several places are repeated.
- Derived elements are shown two levels deep; open a derived element's hierarchy to go further.
- References and dependencies reflect the cross-reference database as of the last build with cross references. Code that was not built on this machine is missing.
- View References stops at 1,000 references, View Dependencies at 200 elements.
- Diagrams are not refreshed automatically; run the command again after a build.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The hierarchy shows no derived classes | The cross-reference database has no `ClassExtended` references for it, or is unavailable | Build with cross references; check the cross-reference database in the environment setup |
| "The cross-reference database records no dependencies of <name>. ..." | The element's model was not built with cross references | Build the model with cross references |
| "Dependencies are not available for <type>." | The element type is not indexed by the cross-reference database | Use View References on a related element, or Find References |
| References to your new code are missing | The last build with cross references is older than the code | Build again |

## Related

- [Find All References](Find-All-References)
- [Call and Type Hierarchy](Call-and-Type-Hierarchy)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Entity Relationship Diagram](Entity-Relationship-Diagram)
- [Models and Model Dependencies](Models-and-Model-Dependencies)
- [Element Designer](Element-Designer)
- [Compared with Visual Studio](Compared-with-Visual-Studio)
