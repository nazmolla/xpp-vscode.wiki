# Drag and Drop

F&O Studio supports the drag and drop moves Visual Studio developers use every day: drag elements from the Application Explorer into the project, onto a node of the element designer, onto a property, or into X++ code. Inside the designer you can drag nodes onto other nodes, for example a field onto a field group. Drops into the designer follow Visual Studio's drop rules (an EDT dropped on a table becomes a field of that type, a menu item dropped on a privilege becomes an entry point).

## When to use it

- Collect existing elements of your model into the project.
- Build a table quickly: drop EDTs and enums on it to create fields, another table to create a relation.
- Build a form: drop a table to add a data source, drop data source fields on the design to add bound controls, drop menu items to add buttons.
- Fill a privilege, duty or role: drop menu items, services, data entities, tables, privileges or duties on it.
- Insert an element name into X++ code without typing it.

## Before you start

- An environment with metadata ([Connect to Environment](Connect-to-Environment)).
- Dropping on the project view needs an open project ([D365FO Projects](D365FO-Projects)) and elements of the project's model.
- Dropping into a designer needs an element of one of your models open in the [Element Designer](Element-Designer); standard elements are read-only. In an extension's designer you can also drop on some of the base element's nodes (see below).

## What you can drag, and where

| Drag from | Drop on | Result |
|---|---|---|
| Application Explorer, project view (one or several elements) | **D365FO Project** view | Elements are added to the project |
| Application Explorer, project view | X++ code view or `.xpp` editor | The element names are inserted at the drop position, separated by commas |
| Application Explorer, project view | A node of the Element Designer tree (hold `Shift`) | The node gets the child that refers to the element (Visual Studio's drop rules) |
| Application Explorer, project view | A text property row of the designer's property grid (hold `Shift`) | The property is set to the element's name, if the property refers to that kind of element |
| A node of the designer tree | Another node of the same designer | Adds a reference (field to field group, index, key, range; data source field to form design) or moves the node |

Both trees support multi-select: select several elements with `Ctrl`+click or `Shift`+click and drag them together.

## How to use it

### Add elements to the project

1. Select one or more elements in the [Application Explorer](Application-Explorer), for example your class `ContosoOrderStatusService` and your enum `ContosoOrderStatus`.
2. Drag them onto the **D365FO Project** view and release.
3. The status bar shows *Added ContosoOrderStatusService, ContosoOrderStatus to the project.* and the project view refreshes.

Elements that cannot be added (wrong model, no project) are listed in a warning with the reason, for example *CustGroup: AxTable 'CustGroup' belongs to model 'ApplicationSuite', but the active project targets model 'ContosoExtensions'. …*

### Insert names into code

Drag elements from either tree into an open X++ code view. The names are inserted where you drop, for example `CustTable, CustGroup`.

To insert an intrinsic such as `tableStr(CustTable)` instead, right-click the element and use **Copy X++ Reference** ([Copy Name and Open in Browser](Copy-Name-and-Open-in-Browser)).

### Drop elements into the designer

VS Code's webviews only accept drops while you hold `Shift`. The designer's tree tooltip says so: *Drag nodes onto other nodes, or Application Explorer elements onto this tree (hold Shift to drop into the designer).*

1. Open an element of your model in the [Element Designer](Element-Designer), for example your table `ContosoOrderLine`.
2. Drag an element from the Application Explorer over the designer, then hold `Shift`.
3. A node that accepts the element is highlighted while the pointer is over it. Drop on it (the root or a folder such as **Fields**).
4. The designer refreshes and the status bar shows the result, for example *Added ItemId to Fields.*

If you prefer not to drag, right-click the node and choose **Add from Application Explorer…**: it asks for an element (at least 3 characters of the name), offers only the element types that node accepts, and applies the same rule.

### Drop rules for elements

These are the rules applied when an Application Explorer element is dropped on a designer node:

| Target node | Dropped element | Creates |
|---|---|---|
| Table, table extension | Extended data type | A field of that EDT (Fields) |
| Table, table extension | Base enum | An enum field of that type (Fields) |
| Table, table extension | Table | A relation to that table (Relations) |
| Table | Table | A delete action (DeleteActions) |
| Map | Table | A mapping (Mappings) |
| Form, form extension | Table, view, data entity, map, aggregate data entity | A data source |
| Form | Query | Data sources from the query |
| Form design, group, tab page, button group | Display, action or output menu item | A menu item button |
| Query, query data source | Table, view, data entity, aggregate data entity | A root or embedded data source |
| Menu, submenu | Menu item | A menu item element |
| Menu, submenu | Menu | A menu reference |
| Menu, submenu | Tile | A tile element |
| Security privilege | Menu item | An entry point (with the default grant) |
| Security privilege | Service | Entry points for the service's operations |
| Security privilege | Data entity | A data entity permission |
| Security privilege, role, role extension | Table | A direct access permission |
| Security privilege | Form | Form control overrides |
| Duty, duty extension, role, role extension | Privilege | A privilege reference |
| Role, role extension | Duty | A duty reference |
| Role | Role | A sub-role |
| Service | Class | Sets the service's **Class** |
| Service group | Service | A service reference |
| Configuration key group | Configuration key | A configuration key reference |
| Composite data entity | Data entity | A root data entity |
| Composite entity root or embedded entity | Data entity | An embedded data entity |
| Report | Query or class | A data set |
| Menu item | Form, class, report or query | Sets the menu item's object |
| Tile | KPI | Sets **KPI** |
| Tile | Menu item | Sets the menu item name and type |
| Workflow type | Workflow approval, task or automated task | A supported element |
| Aggregate measurement | Table, view, data entity, aggregate data entity | A measure group |

A drop that matches no rule fails with a message such as *Edt CustGroupId can't be dropped on Indexes.*

**Extensions.** In a form or menu extension's designer, the base element's nodes are shown too. Dropping a menu item on a base form container adds a control to the extension, placed at the end of that container. Dropping a menu item, menu or tile on a base submenu adds an element to the menu extension. Other drops on base nodes fail with *… can't be dropped here. Drop it on the extension's own nodes.*

### Drop elements on a property

Drag an element onto a text property row in the property grid (holding `Shift`). F&O Studio sets the property when it refers to that kind of element, for example:

- a menu item's **Object** to a form (the object type follows);
- a menu item button's **MenuItemName** to a menu item (the menu item type follows);
- a privilege entry point's **ObjectName** to a menu item (the object type follows).

Otherwise you get *<property> doesn't refer to a <type>.* The property is set on the node selected in the tree.

### Drag nodes inside the designer

Nodes of your own element (items and methods) can be dragged onto other nodes of the same element, without `Shift`:

| Drag | Onto | Result |
|---|---|---|
| A table field | A field group, index, full-text index | Adds the field to it |
| A data entity field | An entity key, or the entity's **Ranges** | Adds a key field or a range |
| A query data source field | Its own data source (Ranges, Order By, Group By, Having) | Adds a range, order by, group by or having field |
| A query data source field | The **Fields** of a data entity or view | Adds a field mapped to it |
| A form data source field | The form design, a group, grid, tab page or table control | Adds a control bound to the field |
| A node | Another node in the same folder | Moves it before that node |

See [Element Designer](Element-Designer) for the other editing commands (Move Up, Move Down, Duplicate…).

## Options and settings

Drag and drop has no settings.

## How it works

- The trees' drag and drop controller is `ElementDragAndDrop` in [src/dragAndDrop.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/dragAndDrop.ts). A drag from the Application Explorer or the project view carries the elements twice: as JSON in the MIME type `application/vnd.xpp.elements`, and as `xpp-element:/<AxType>/<Name>` URIs in `text/uri-list`.
- The project view accepts `application/vnd.xpp.elements` and calls the bridge action `add_to_project` once per element.
- X++ editors use a document drop edit provider (`ElementDropIntoCode`) that inserts the element names.
- The designer is a webview: it receives the `text/uri-list` of the operating system drag. When a drop arrives without data, the designer uses the last drag from the trees, if it started less than a minute ago.
- The designer ([media/element.js](https://github.com/nazmolla/xpp-vscode/blob/main/media/element.js), [src/elementDesigner.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/elementDesigner.ts)) sends `drop_on_node` (element dropped on a node, or a node dragged inside the designer) and `drop_on_property`. The server applies the rules in `MetaModelBridge.Drops.cs`, modelled on Visual Studio's merge rules, and saves the element through the metadata API. Each node reports which element types it accepts, which drives the highlighting and **Add from Application Explorer…**.
- Both write actions are checked by the server's write policy: only elements of your own models change ([Security Model](Security-Model)).

## Limitations

- Dropping into the designer and its property grid needs `Shift`, because VS Code only passes drops to webviews that way.
- The project view only accepts elements dragged from the F&O Studio trees, not files from the VS Code Explorer.
- Designer drops cover the rules listed above. Other Visual Studio drops are not implemented; use **New…** in the designer instead.
- Dragging in the [Report Designer](Report-Designer) (report data onto the page) is a separate feature.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Nothing happens when dropping on the designer | `Shift` was not held | Hold `Shift` while you drop |
| No node is highlighted under the pointer | The element is read-only, or no node accepts that element type | Open an element of your model; check the rules above |
| *… can't be dropped on …* | No drop rule for that pair | Drop on another node, or use **New…** |
| *… can't be dropped here. Drop it on the extension's own nodes.* | Drop on a base node of an extension that only accepts controls or menu elements | Drop on the extension's own nodes |
| Warning after dropping on the project view | An element is in another model, or no project is open | Open the right project; extend standard elements instead |

## Related

- [Application Explorer](Application-Explorer)
- [D365FO Projects](D365FO-Projects)
- [Element Designer](Element-Designer)
- [Properties Grid and Pickers](Properties-Grid-and-Pickers)
- [Form Designer and Preview](Form-Designer-and-Preview)
- [Add to Privilege](Add-to-Privilege)
- [Copy Name and Open in Browser](Copy-Name-and-Open-in-Browser)
