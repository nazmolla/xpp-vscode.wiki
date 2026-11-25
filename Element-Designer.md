# Element Designer

The element designer shows any D365FO element as a node tree with a Properties grid next to it, like the designer and Properties window of Visual Studio. You use it to read standard elements and to change the elements of your own models: add nodes, write and override methods, rename, duplicate, reorder, delete, drag elements in from the Application Explorer and set properties. Every change goes through Microsoft's metadata API and is saved at once.

![Table designer for CustGroup with the Properties grid](images/table-designer.png)

## When to use it

- You want to see how a standard element is built: its fields, field groups, indexes, relations, data sources, controls, methods and properties.
- You want to change a table, form, EDT, enum, menu item, query, security object or any other element of your own model without opening Visual Studio.
- You work on an extension (table extension, form extension and so on) and want to see the base element's nodes next to what your extension adds.
- You want to add a method, override a kernel or base class method, or copy an event handler for one of the element's events (see [Event Handlers](Event-Handlers)).

For forms the designer also draws a preview of the form as the web client shows it; see [Form Designer and Preview](Form-Designer-and-Preview). For the Properties grid and its pickers in detail, see [Properties Grid and Pickers](Properties-Grid-and-Pickers). Classes open in the [X++ Code View](XPP-Code-View) instead; label files open in the [Label Editor](Label-Editor).

## Before you start

- F&O Studio is connected to an environment with metadata (see [Connect to Environment](Connect-to-Environment)). This works on UDE, cloud-hosted and VHD environments, because the designer only reads and writes local metadata.
- To change an element, it must belong to one of your own (custom) models. Standard elements open read-only. To change a standard element, create an extension (see [Create Extension](Create-Extension)).
- A D365FO project is not needed to open a designer. It is needed for commands that add elements to the project, such as **Add to Project**.

## How to use it

### Opening the designer

| Place | How |
|---|---|
| Application Explorer or project view | Click an element (any type except classes and label files). Or right-click > **Open Designer**. |
| Application Explorer or project view | Right-click > **Open to the Side** opens the designer in the editor group beside the current one (classes open their code there). |
| X++ code view | Right-click in the editor > **Open Designer** (for tables, forms, views, entities, queries and maps). |
| Security view | Right-click a role, duty, privilege or access entry > **Open Designer**. |
| Diagrams, references, ERD, Copilot Activity | Click an element link. |

Each element has one designer tab, titled `<Name> [<Type>]`, for example `CustGroup [Table]`. Opening the same element again brings its tab to the front. Designer tabs come back after a window reload.

### What you see

- **Toolbar:** the element name with its element type in brackets, and a badge. The badge shows the model name for your own elements, or `<model> · read-only` (`standard · read-only` when the model is unknown) for everything else.
- **Node tree (left):** the element node (with its model in brackets), then its folders and items in Visual Studio's node order and with similar icons. Folders below the first level start collapsed, like Visual Studio. Form controls show their control type after the name, for example `ActionPane (Action Pane)`. Hovering a folder shows how many items it has. An **Events** folder appears after **Methods** on tables, data entities, forms, form data sources, data source fields and form controls.
- **Properties (right):** the properties of the selected node. Selecting a folder shows its item count, selecting a method or an event shows a short hint.
- **Preview (forms only):** a drawing of the form; see [Form Designer and Preview](Form-Designer-and-Preview).

Very large elements are cut off after 20,000 nodes. The tree then ends with "This element is very large; some nodes are not shown."

### Keyboard

| Key | Action |
|---|---|
| Up / Down arrow | Select the previous or next visible node |
| Right / Left arrow | Expand or collapse the selected node |
| Enter | Open the selected method in the code editor; open a report's precision design in the Report Designer |
| F12 | Open the first element the node refers to (for example the EDT of a field) |
| Ctrl+Z | Undo the last property change |
| Ctrl+Y or Ctrl+Shift+Z | Redo |
| Ctrl+F | Focus the property filter |
| Alt+Down (in a property value) | Open the property's picker |

Double-click opens a method in the code editor, copies the handler of an event (see [Event Handlers](Event-Handlers)), opens a precision design, or expands and collapses a folder.

### Editor title buttons

The buttons in the editor title act on the active designer tab:

| Button | Shown when | What it does |
|---|---|---|
| **Create Extension** | The element is not in your model and its type can be extended (table, form, enum, EDT, data entity, security duty, security role) | Runs [Create Extension](Create-Extension) for the element |
| **View Code** | The element type has X++ code (table, form, view, data entity, query, map) | Opens the [X++ Code View](XPP-Code-View) |
| **Form Layout** | The element is a form or form extension | Opens the form layout view of the base form (see [Form Layout and Form Extensions](Form-Layout-and-Form-Extensions)) |
| **Refresh Designer** | Always | Reloads the tree from the metadata |

### Right-click menu on nodes

What the menu offers depends on the node and on whether you can change the element. All editing commands only appear on elements of your own models.

| Command | Where | What it does |
|---|---|---|
| **New…** | A folder, or a node with folders | Adds a node. When the folder accepts several types (for example the Fields folder of a table: String, Integer, Enum, ...), you pick the type first. Then you enter a name; the default is the type name plus `1`. |
| **New Method…** | A Methods folder, or a node that has one | Asks for a name (default `method1`), adds `private void <name>()` with an empty body and opens it in the code editor |
| **Override Method…** | Same | Lists the methods you can still override (base class methods for classes; kernel methods for tables, views, data entities, maps, forms, form data sources, data source fields, buttons and other controls) with their signatures. The picked one is added with its `super()` call and opened in the code editor. "There are no more methods to override here." when all are already there. |
| **Add from Application Explorer…** | A node that accepts dropped elements | Picks an element of the accepted types and adds it as if you dropped it (see Drag and drop below) |
| **View Code** | A method | Opens the method in the code editor |
| **Copy Event Handler Method** | An event or a method | See [Event Handlers](Event-Handlers) |
| **Find Event Handlers** | Events folder, an event, a method, the element | See [Event Handlers](Event-Handlers) |
| **Rename…** | An item inside a folder (not a method) | Renames the item and updates what refers to it inside the same element |
| **Duplicate…** | An item inside a folder (not a method) | Copies the item under a new name (default `<name>Copy`) right after the original |
| **Move Up** / **Move Down** | An item or method inside a folder | Moves it one place. The order is what forms, field groups and enums show. |
| **Delete** | An item or method inside a folder | Asks for confirmation, then removes it |
| **Go to Referenced Element…** | A node that refers to other elements | Opens the referenced element; with several references you pick one |
| **Find References** | A field or method of a table, class, form and other cross-referenced types | Runs [Find All References](Find-All-References) for that member (for extension members, under the base element) |
| **Copy Name** | Any item | Copies the node name |
| **Copy X++ Reference** | The element, a field, index, enum value, form data source, data source field or control | Copies the X++ that names it, for example `tableStr(CustGroup)`, `fieldStr(CustGroup, CustGroup)`, `indexStr(CustGroup, <index>)`, `formControlStr(CustGroup, <control>)`, `NoYes::Yes` |

The element node (the root) has the same element actions as the Application Explorer: **View Code**, **Open Form Layout…**, **Locate in Application Explorer**, **Add to Project**, **Duplicate…**, **Create Extension**, **Create Code Extension**, **Find References**, **View References**, **View Dependencies**, **View Hierarchy**, **View Entity Relationship Diagram (ERD)**, **Compare Code…**, **Compare Metadata…**, **View History**, **Open Table Browser**, **Open in Browser**, **Find Similar Standard Implementations**, **Show Extensions and Handlers…**, and the security and test commands that fit the element type. **Delete** on the element node removes one of your own elements from its model.

### Editing nodes in detail

**Rename.** Names must start with a letter or underscore and contain only letters, digits and underscores. Inside the same element, F&O Studio updates the properties that name the item:

- a field: field group fields, index fields, key fields, relation constraints, map field mappings, and the table's `TitleField1`, `TitleField2` and `CountryRegionContextField`;
- an index: the table's `PrimaryIndex`, `ClusteredIndex` and `ReplacementKey`;
- a relation: delete actions that use it;
- a form, query or entity data source: `DataSource`, `JoinSource`, `TitleDataSource` and the other data source properties of the element;
- a control of a form extension: `Parent` and `PreviousSibling` of the extension's controls.

X++ code is not changed by this rename. Before renaming a field, F&O Studio asks the cross-reference database how many references the field has and warns you: "They are not renamed." Exception: renaming a field of a **table of your model** (not a table extension) runs the full refactoring. It shows the code changes in the refactor preview and also updates the metadata of your other elements that use the field. See [Rename and Refactoring](Rename-and-Refactoring).

Methods are renamed in their code, not with **Rename…** ("Rename a method by changing its name in the code.").

**Duplicate.** The copy is a deep copy of the node. Form control names are unique in the whole form, so when you duplicate a container its controls get new names too (a number is added).

**Move.** In an extension's designer you only move the extension's own items; the base element's items keep their place ("... is already first of this extension's items").

### Drag and drop

You can change your elements by dragging:

- **Inside the tree:** drag an item or method onto another node. For example, drag a field onto a field group to add it there, or a data source field onto the form design to create a bound control, or move items.
- **From the Application Explorer or the project view:** drag elements onto a node that accepts them. VS Code needs you to hold **Shift** while dropping into a webview. Use **Add from Application Explorer…** when you prefer a picker.
- **Onto a property row:** drop an element on a string property to set it (for example a menu item on `MenuItemName`).

F&O Studio follows Visual Studio's drop rules. Examples:

| Target | Dropped element | Result |
|---|---|---|
| Table or table extension | EDT | A field of that type in Fields |
| Table or table extension | Enum | An enum field |
| Table or table extension | Table | A relation to that table |
| Table | Table | A delete action |
| Form or form extension | Table, view, data entity, map | A data source |
| Form | Query | Data sources from the query |
| Form design, group, tab page, button group | Menu item | A menu item button |
| Menu or submenu | Menu item, menu, tile | A menu entry |
| Security privilege | Menu item, service, data entity, table, form | An entry point, data entity permission, direct access permission or form control override |
| Duty or role | Privilege, duty, role | A privilege, duty or sub-role reference |
| Service | Class | Sets the service class |
| Service group | Service | Adds the service |
| Configuration key group | Configuration key | Adds the key |
| Report | Query or class | A dataset |
| Menu item | Form, class, report, query | Sets the menu item's object |
| Workflow type | Workflow approval, task or automated task | A supported element |

On the base nodes of an extension (see below), dropped elements become extension items.

### Extensions

An extension's designer (for example `CustTable.ContosoExtensions`) shows the base element's nodes and the extension's own nodes merged into the same folders, as Visual Studio does:

- The extension's own nodes are shown in bold.
- Base element nodes are read-only. Their properties are read from the base element. Folders that only extensions have (field modifications, property modifications and so on) are at the end.
- **Go to Referenced Element…** on the root offers the base object.

### Undo and redo

Property changes are saved immediately. **Ctrl+Z** sets the previous value again (and saves it), **Ctrl+Y** or **Ctrl+Shift+Z** sets it back. The status bar shows "Undid <property>" or "Nothing to undo". Undo works while the focus is not in a text box or drop-down. It only covers property changes made in this designer tab since it was opened; node operations (New, Rename, Duplicate, Move, Delete, drops, methods) are not undone. Use source control (see [Source Control for X++](Source-Control-for-XPP)) or [Element History](Element-History) to go back further.

## Options and settings

The element designer has no settings of its own. **Find Event Handlers** depends on `xpp.codeIntelligence.eventHandlerIndex` (see [Event Handlers](Event-Handlers)).

## How it works

- The panel is [src/elementDesigner.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/elementDesigner.ts) with the webview [media/element.js](https://github.com/nazmolla/xpp-vscode/blob/main/media/element.js). Forms add [media/formPreview.js](https://github.com/nazmolla/xpp-vscode/blob/main/media/formPreview.js).
- The tree comes from the metadata server's bridge action `get_element_tree`, implemented in [MetaModelBridge.ElementDesigner.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.ElementDesigner.cs). It is generated by reflection over Microsoft's metadata classes: members marked `[AxCollectionProperty]` become child nodes, members marked `[AxProperty]` are what the Properties window shows. A table of Visual Studio's node order per element type orders the folders; some collections are hidden or inlined as in Visual Studio. The element read is cached for 30 seconds.
- For extensions, the server merges the base element's tree into the extension's tree and marks nodes as inherited or own.
- The extension adds the **Events** folders (from [src/events.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/events.ts)) and, per node, the X++ reference and the cross-reference member used by **Copy X++ Reference** and **Find References**.
- Properties: `get_element_properties` and `set_element_property`. Node edits: `get_node_types`, `add_element_node`, `delete_element_node`, `rename_element_node`, `duplicate_element_node`, `move_element_node` ([MetaModelBridge.DesignerActions.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.DesignerActions.cs), [MetaModelBridge.NodeEdits.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.NodeEdits.cs)). Methods: `set_element_method`, `get_overrides`. Drops: `drop_on_node`, `drop_on_property` ([MetaModelBridge.Drops.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.Drops.cs)).
- Every write reads the element fresh through the metadata provider, refuses elements outside your custom models, changes the object and saves it with the provider's `Update` method for the element's model. The server then reloads the metadata and clears its caches. All write actions are registered with write kind `Edit`, so the central write policy applies to them (see [Security Model](Security-Model)).
- After a change the designer reloads its tree, keeps the selection, and tells open code views of the element to reload.

## Limitations

- Classes open in the code view, not in a designer. Label files open in the label editor; its **Properties** button opens the label file's designer.
- Undo and redo cover property changes only, and only in the current designer tab.
- Rename and Duplicate are not available for methods.
- Renaming an item updates only the same element (except table fields of your tables, see above).
- Elements in standard models cannot be changed, not even temporarily. Create an extension.
- Report designs are edited in the Report Designer (see [Report Element Designer](Report-Element-Designer) and [Report Designer](Report-Designer)).

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "... belongs to <model>, which you can't change. Create an extension in your model instead." | The element is in a standard or other non-custom model | Use **Create Extension** in the editor title, or work in an element of your model |
| No editing commands in the right-click menu | The element is read-only, or the node is a base element node of an extension | Open the element of your own model or edit through the extension's own nodes |
| "Nothing can be added here." | The node has no collection that takes new items | Select a folder |
| "'<name>' already exists." | A node with that name is already in the folder (for controls: anywhere in the form) | Choose another name |
| "Rename a method by changing its name in the code." | **Rename…** does not rename methods | Rename the method in the code editor, or use [Rename and Refactoring](Rename-and-Refactoring) |
| "<name> is already first" / "... last" | The item cannot move further | None |
| "'<value>' is not a valid <Type> value." | The typed value does not convert to the property's type | Enter a valid number, enum value or True/False |
| The tree ends with "This element is very large; some nodes are not shown." | More than 20,000 nodes | Open the element in the code view or compare metadata to see the rest |
| A dropped element does nothing | The node does not accept that type, or Shift was not held while dropping | Hold Shift, or use **Add from Application Explorer…** |

## Related

- [Properties Grid and Pickers](Properties-Grid-and-Pickers)
- [Form Designer and Preview](Form-Designer-and-Preview)
- [Form Layout and Form Extensions](Form-Layout-and-Form-Extensions)
- [Event Handlers](Event-Handlers)
- [Label Editor](Label-Editor)
- [Application Explorer](Application-Explorer)
- [Create Extension](Create-Extension)
- [Drag and Drop](Drag-and-Drop)
- [Rename and Refactoring](Rename-and-Refactoring)
- [Report Element Designer](Report-Element-Designer)
- [Compared with Visual Studio](Compared-with-Visual-Studio)
