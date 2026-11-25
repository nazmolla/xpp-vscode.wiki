# Application Explorer and Projects

## Application Explorer

The Application Explorer shows the metadata of every package, like Visual Studio's:

- **Classic view:** all models' elements grouped by category (Data Types, Data Model, Code, User Interface, Security, …) and type.
- **Model view:** each model by its display name (for example *Application Suite*, stored in folder `Foundation`).

Both views have a name filter.

![Application Explorer filtered on CustGroup](images/aot.png) ![Model view](images/aot-model-view.png)

**Clicking an element** opens:
- a class in the X++ code editor;
- a label file in the label editor;
- anything else in the [[Element Designer]].

**Open Element…** (`Ctrl+Alt+O`) finds any element by name across all packages.

![Open Element](images/open-element.png)

### Right-click actions

![Application Explorer context menu](images/aot-context-menu.png)

| Group | Actions |
| --- | --- |
| Open | Open Designer, View Code, Open Form Layout…, Open in Browser, Open Table Browser |
| Project | Add to Project (also by drag and drop) |
| Extend | Create Extension, Create Code Extension (Chain of Command) |
| Navigate | Find References, View References, View Hierarchy, View Entity Relationship Diagram |
| Data | Browse Table Data, Try Data Entity (OData)…, Try Service Operation… |
| Analyze | Analyze Performance, Show Feature Usage, Compare Code…, Compare Metadata… |
| Your models | Upgrade Readiness, Standard Code Drift of Wrapped Methods… |

**Find References** queries the cross-reference database and shows the referencing elements and members:

![Find References](images/find-references.png)

**View References** and **View Hierarchy** draw diagrams, exportable as Mermaid:

![View References](images/view-references.png)

![Class hierarchy](images/class-hierarchy.png)

**View Entity Relationship Diagram** shows a table's relations; choose depth, direction and the fields shown, then export as SVG or Mermaid.

![Entity relationship diagram](images/erd.png)

## Projects

Projects are optional. When you use one:

- **Open D365FO Project…**, **Open Recent D365FO Project…** and **Create D365FO Project…** (writes `.rnrproj` and `.slnx` like Visual Studio).
- Each project opens in its own workspace with the project folder, the model folder and the folders of its C# projects. The project is stored in the workspace setting `xpp.project`.
- The project view works like Solution Explorer: the X++ project with **References** and elements by folder, the other X++ projects of the solution, and the C# projects with their files. It follows the `.rnrproj` file, so elements added by Copilot or Visual Studio appear on their own. Git changes are marked.
- **Add Reference…**, **Remove Reference**, **New C# Project…** and **Build C# Project** manage references to C# projects and assemblies.
- **Exclude from Project** keeps the element in the model; **Delete** removes it from the model (your own models only).
- **Export Project…** and **Import Project…** use `.axpp`, the same format as Visual Studio.

The project view of a small demo project:

```text
D365FO Project   XvsDemo (testcust)
└─ XvsDemo  testcust
   ├─ References
   ├─ Action Menu Items      XvsDemoPost
   ├─ Base Enums             XvsDemoStatus
   ├─ Classes                XvsDemoPostContract, XvsDemoPostController, XvsDemoPostService
   ├─ Display Menu Items     XvsDemoGroup
   ├─ Extended Data Types    XvsDemoGroupId
   ├─ Forms                  XvsDemoGroup
   ├─ Label Files            XvsDemoLabels_en-US
   ├─ Security Privileges    XvsDemoGroupMaintain, XvsDemoGroupView, XvsDemoPostGenerate
   └─ Tables                 XvsDemoGroup
```

## Models

- **Create Model…** and **Update Model Parameters…** use the metadata API's model service, as Visual Studio does.
- **View Model Dependencies…** draws the model's package dependencies.

![Model dependencies](images/model-dependencies.png)

## Labels

- **Find Labels…** searches label text in every language.
- The **label editor** (click a label file) has search, languages side by side, New, Edit, Delete in every language, and Copy @reference.
- **Translate Missing Labels…** proposes translations; you review each before it is saved.
- **Find Unused Labels…** lists labels nothing references.

![Find Labels](images/find-labels.png)

![Label editor](images/label-editor.png)
