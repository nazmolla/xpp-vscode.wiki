# Command reference

This page lists every command F&O Studio contributes to VS Code (169 commands), grouped by area. For each command you
get its title as VS Code shows it, its command ID (for your own keybindings and tasks), where you find it, and the wiki
page that explains it.

In the Command Palette (`Ctrl+Shift+P`) every command has the category **F&O Studio**, so you type for example
`F&O Studio: Build Project`. Some commands are not in the Command Palette because they need a clicked element, node or
row; they show "Context only" in the tables below.

## How to read the tables

| Term in the "Where" column | Meaning |
| --- | --- |
| Palette | The Command Palette (`Ctrl+Shift+P`) |
| Palette (UDE) | The Command Palette, only when the active environment is a unified developer environment (hidden on cloud-hosted and VHD environments) |
| Context only | Not in the Command Palette; only in the menus listed |
| AE menu | Right-click menu of an element in the **Application Explorer** view |
| Project menu | Right-click menu of an element or node in the **D365FO Project** view |
| Project title | The toolbar or the `...` menu at the top of the **D365FO Project** view |
| Project > Project / Project > Check | The **Project** and **Check** submenus in the `...` menu of the **D365FO Project** view (shown when a project is open) |
| AE title | The toolbar or the `...` menu at the top of the **Application Explorer** view |
| Designer menu | Right-click menu of a node in the element designer |
| Designer title | Buttons in the editor title bar of the element designer |
| D365 view | A node in the **Dynamics 365** view (the group name follows, for example *D365 view > Deploy*) |
| Status bar | An item in the status bar |

The menus only show a command when it fits the element: for example **Browse Table Data** only on tables, **Create
Code Extension** only on element types that support Chain of Command, **Delete** and **Rename…** only on elements of
your own models.

## Keyboard shortcuts

F&O Studio declares three keybindings. You can change them in **File > Preferences > Keyboard Shortcuts**.

| Key | Command | When |
| --- | --- | --- |
| `Ctrl+Alt+O` | Open Element… (`xpp.openObject`) | Always |
| `Ctrl+Shift+B` | Build Project (`xpp.buildProject`) | In an X++ code view (`xpp:` document) or a `.rnrproj` file |
| `Ctrl+Shift+Alt+F` | Search Code in All Packages (`xpp.searchCode`) | In an X++ editor, or when the Application Explorer, D365FO Project, Dynamics 365 or Infolog view has focus |

Other shortcuts you see in F&O Studio (`F12`, `Shift+F12`, `Ctrl+F12`, `Ctrl+T`, `F2`, `Ctrl+.`) are VS Code's own
editor commands, which F&O Studio provides the X++ results for. See [Go-to-Definition](Go-to-Definition),
[Find-All-References](Find-All-References), [Implementations-and-Chain-of-Command](Implementations-and-Chain-of-Command),
[Outline-and-Workspace-Symbols](Outline-and-Workspace-Symbols), [Rename-and-Refactoring](Rename-and-Refactoring) and
[Quick-Fixes](Quick-Fixes).

## Environment and sign-in

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Connect to Environment… | `xpp.connectEnvironment` | Palette; D365 view > Environment; Environment status bar menu; walkthrough | [Connect-to-Environment](Connect-to-Environment) |
| Select Environment… | `xpp.selectEnvironment` | Palette; D365 view > Environment; Environment status bar menu; walkthrough | [Select-Environment](Select-Environment) |
| Environment… | `xpp.environment.menu` | Palette; Status bar (environment name) | [Select-Environment](Select-Environment) |
| Check Environment Connection | `xpp.checkEnvironment` | Palette; D365 view > Environment; Environment status bar menu | [Connect-to-Environment](Connect-to-Environment) |
| Switch Account | `xpp.switchAccount` | Palette; D365 view > Environment (as "Switch Account…", UDE); Environment status bar menu (UDE); "Use Another Account" on sign-in errors | [Sign-In-and-Authentication](Sign-In-and-Authentication) |
| Show Active Environment | `xpp.showEnvironment` | Palette; D365 view > Environment (as "Show Active Configuration"); Environment status bar menu | [Select-Environment](Select-Environment) |
| Check Environment Application Version | `xpp.checkVersion` | Palette (UDE); Environment status bar menu (as "Check Application Version") | [Version-Drift-Guard](Version-Drift-Guard) |
| Clean Up Old Application Versions… | `xpp.cleanUpOldVersions` | Palette (UDE); D365 view > Environment (as "Clean Up Old Versions…"); Environment status bar menu | [Version-Drift-Guard](Version-Drift-Guard) |
| Check Visual Studio's FinOps Tools Version | `xpp.checkVisualStudioTools` | Palette | [Visual-Studio-Side-by-Side](Visual-Studio-Side-by-Side) |
| Open Team Repository… | `xpp.openTeamRepository` | Palette; D365 view > Model and project | [Open-Team-Repository](Open-Team-Repository) |
| Restart X++ Server | `xpp.restartServer` | Palette; Status bar ("X++ server stopped", click to restart) | [Troubleshooting](Troubleshooting) |
| Sign In to Environment (pac) | `xpp.pac.signIn` | Palette (UDE); D365 view > Environment (as "Sign In (pac)"); Environment status bar menu | [Power-Platform-CLI](Power-Platform-CLI) |
| Initialize Deployment Solution (pac) | `xpp.pac.init` | Palette (UDE); D365 view > Deploy | [Power-Platform-CLI](Power-Platform-CLI) |

## Application Explorer and navigation

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Open Element… | `xpp.openObject` | Palette; `Ctrl+Alt+O`; AE title; Project title; D365 view > Find; walkthrough | [Open-Element](Open-Element) |
| Filter Application Explorer… | `xpp.aot.filter` | Palette; AE title | [Application-Explorer](Application-Explorer) |
| Clear Filter | `xpp.aot.clearFilter` | Context only: AE title while a filter is set | [Application-Explorer](Application-Explorer) |
| Switch to Model View (Elements by Model) | `xpp.aot.modelView` | Context only: AE title | [Application-Explorer](Application-Explorer) |
| Switch to Classic View (Elements by Type) | `xpp.aot.classicView` | Context only: AE title | [Application-Explorer](Application-Explorer) |
| Refresh Application Explorer | `xpp.refreshAot` | Palette; AE title; D365 view > Model and project (as "Refresh Models") | [Application-Explorer](Application-Explorer) |
| Locate in Application Explorer | `xpp.revealInAot` | Context only: Project menu; Designer menu (root); X++ editor right-click menu | [Application-Explorer](Application-Explorer) |
| Open Designer | `xpp.openDesigner` | Context only: AE menu; Project menu; Security view menu; X++ editor right-click menu | [Element-Designer](Element-Designer) |
| Open to the Side | `xpp.openDesignerToSide` | Context only: AE menu; Project menu | [Element-Designer](Element-Designer) |
| View Code | `xpp.viewCode` | Context only: AE menu and Project menu (also inline button); Designer menu (root) | [X++ code view](XPP-Code-View) |
| Go to Base Object | `xpp.goTo.BaseObject` | Context only: AE menu and Project menu on extensions | [Create-Extension](Create-Extension) |
| Go to Referenced Element… | `xpp.goTo.referenced` | Context only: Designer menu, on nodes whose properties point to other elements | [Properties-Grid-and-Pickers](Properties-Grid-and-Pickers) |
| Open Referenced Element | `xpp.openReference` | Not in any menu; used internally to open an element by name | [Go-to-Definition](Go-to-Definition) |
| Copy Name | `xpp.copyName` | Context only: AE menu; Project menu; Designer menu | [Copy-Name-and-Open-in-Browser](Copy-Name-and-Open-in-Browser) |
| Copy X++ Reference | `xpp.copyReference` | Context only: AE menu; Project menu; Designer menu | [Copy-Name-and-Open-in-Browser](Copy-Name-and-Open-in-Browser) |
| Open in Browser | `xpp.openInBrowser` | Palette; AE menu; Project menu; Designer menu; D365 view > View and run | [Copy-Name-and-Open-in-Browser](Copy-Name-and-Open-in-Browser) |
| Open Table Browser | `xpp.openTableBrowser` | Palette; AE menu and Project menu on tables; Designer menu; D365 view > View and run | [Copy-Name-and-Open-in-Browser](Copy-Name-and-Open-in-Browser) |
| View History | `xpp.viewHistory` | Palette; AE menu and Project menu on elements of your models; Designer menu; X++ editor right-click menu | [Element-History](Element-History) |
| Compare Code… | `xpp.compare` | Palette; AE menu; Project menu; Designer menu; D365 view > View and run | [Compare-Code-and-Metadata](Compare-Code-and-Metadata) |
| Compare Metadata… | `xpp.compareMetadata` | Palette; AE menu; Project menu; Designer menu; D365 view > View and run | [Compare-Code-and-Metadata](Compare-Code-and-Metadata) |
| View Hierarchy | `xpp.viewHierarchy` | Palette; AE menu; Project menu; Designer menu; D365 view > View and run | [Hierarchy-and-Reference-Diagrams](Hierarchy-and-Reference-Diagrams) |
| View References | `xpp.viewReferences` | Palette; AE menu; Project menu; Designer menu; D365 view > View and run | [Hierarchy-and-Reference-Diagrams](Hierarchy-and-Reference-Diagrams) |
| View Dependencies | `xpp.viewDependencies` | Palette; AE menu; Project menu; Designer menu; D365 view > View and run | [Hierarchy-and-Reference-Diagrams](Hierarchy-and-Reference-Diagrams) |
| View Entity Relationship Diagram (ERD) | `xpp.viewErd` | Palette; AE menu and Project menu on tables; Designer menu | [Entity-Relationship-Diagram](Entity-Relationship-Diagram) |
| Find References | `xpp.findReferences` | Palette; AE menu; Project menu; Designer menu; D365 view > Find | [Find-All-References](Find-All-References) |
| Find Tag References… | `xpp.tools.findTagReferences` | Palette; D365 view > Find | [Find-Tag-References](Find-Tag-References) |

## Projects and solution

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Open D365FO Project… | `xpp.selectProject` | Palette; Project title; Project > Project; D365 view > Model and project; status bar ("No D365FO project"); walkthrough | [D365FO-Projects](D365FO-Projects) |
| Open Recent D365FO Project… | `xpp.openRecentProject` | Palette; Project > Project; D365 view > Model and project | [D365FO-Projects](D365FO-Projects) |
| Open D365FO Project | `xpp.openProject` | Not in any menu; used internally to open a given project file | [D365FO-Projects](D365FO-Projects) |
| Close D365FO Project | `xpp.closeProject` | Palette; Project > Project | [D365FO-Projects](D365FO-Projects) |
| Create D365FO Project… | `xpp.createProject` | Palette; Project title; Project > Project; walkthrough | [D365FO-Projects](D365FO-Projects) |
| Refresh Project | `xpp.refreshProject` | Palette; Project title | [D365FO-Projects](D365FO-Projects) |
| Add to Project | `xpp.addToProject` | Palette; AE menu (inline button on elements of your models); Designer menu | [D365FO-Projects](D365FO-Projects) |
| Exclude from Project | `xpp.excludeFromProject` | Context only: Project menu | [D365FO-Projects](D365FO-Projects) |
| Delete | `xpp.deleteObject` | Context only: AE menu and Project menu on elements of your models; Designer menu (root) | [D365FO-Projects](D365FO-Projects) |
| Duplicate… | `xpp.duplicateObject` | Context only: AE menu; Project menu; Designer menu (root) | [New-Element](New-Element) |
| Rename… | `xpp.renameElement` | Palette; AE menu and Project menu on elements of your models (not extensions) | [Rename-and-Refactoring](Rename-and-Refactoring) |
| New Element… | `xpp.newElement` | Palette; Project title (`+`); Project menu on folders (also inline); D365 view > Create | [New-Element](New-Element) |
| Add Reference… | `xpp.addReference` | Palette; Project > Project; Project menu on the References node and the active X++ project | [Solution-View-and-CSharp-References](Solution-View-and-CSharp-References) |
| Remove Reference | `xpp.removeReference` | Palette; Project menu on a reference | [Solution-View-and-CSharp-References](Solution-View-and-CSharp-References) |
| New C# Project… | `xpp.newCSharpProject` | Palette; Project > Project; Project menu on the References node and the active X++ project | [Solution-View-and-CSharp-References](Solution-View-and-CSharp-References) |
| Build C# Project | `xpp.buildCSharpProject` | Context only: Project menu on a C# project | [Solution-View-and-CSharp-References](Solution-View-and-CSharp-References) |
| Open This Project | `xpp.openThisProject` | Context only: Project menu on another X++ project of the solution | [Solution-View-and-CSharp-References](Solution-View-and-CSharp-References) |
| Open Project File | `xpp.openProjectFile` | Context only: Project menu on a C# project (also inline) | [Solution-View-and-CSharp-References](Solution-View-and-CSharp-References) |
| Export Project… | `xpp.tools.exportProject` | Palette; D365 view > Model and project | [Export-and-Import-Projects](Export-and-Import-Projects) |
| Import Project… | `xpp.tools.importProject` | Palette; D365 view > Model and project | [Export-and-Import-Projects](Export-and-Import-Projects) |
| Show Changed Elements | `xpp.showChangedElements` | Palette; D365 view > Model and project | [Show-Changed-Elements](Show-Changed-Elements) |

## Models

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Create Model… | `xpp.tools.createModel` | Palette; D365 view > Create | [Models-and-Model-Dependencies](Models-and-Model-Dependencies) |
| Update Model Parameters… | `xpp.tools.updateModel` | Palette; AE menu on a model node of yours; D365 view > Model and project | [Models-and-Model-Dependencies](Models-and-Model-Dependencies) |
| View Model Dependencies… | `xpp.tools.modelDependencies` | Palette; AE menu on a model node; D365 view > Model and project | [Models-and-Model-Dependencies](Models-and-Model-Dependencies) |

## Element designer

These commands work in the element designer (a webview). Most of them act on the node you right-click.

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Create Extension | `xpp.designer.createExtension` | Designer title (on elements that can be extended); Palette while the designer is active | [Create-Extension](Create-Extension) |
| View Code | `xpp.designer.viewCode` | Designer title (elements with code); Palette while the designer is active | [X++ code view](XPP-Code-View) |
| Form Layout | `xpp.designer.formLayout` | Designer title (forms); Palette while the designer is active | [Form-Layout-and-Form-Extensions](Form-Layout-and-Form-Extensions) |
| Refresh Designer | `xpp.designer.refresh` | Designer title; Palette while the designer is active | [Element-Designer](Element-Designer) |
| New… | `xpp.designer.new` | Context only: Designer menu on nodes that accept children (your models) | [Element-Designer](Element-Designer) |
| New Method… | `xpp.designer.newMethod` | Context only: Designer menu on nodes with methods | [Element-Designer](Element-Designer) |
| Override Method… | `xpp.designer.override` | Context only: Designer menu on nodes with methods | [Element-Designer](Element-Designer) |
| View Code | `xpp.designer.openMethod` | Context only: Designer menu on a method | [X++ code view](XPP-Code-View) |
| Delete | `xpp.designer.delete` | Context only: Designer menu on nodes you can delete | [Element-Designer](Element-Designer) |
| Rename… | `xpp.designer.rename` | Context only: Designer menu on nodes you can rename | [Rename-and-Refactoring](Rename-and-Refactoring) |
| Duplicate… | `xpp.designer.duplicate` | Context only: Designer menu on nodes you can rename | [Element-Designer](Element-Designer) |
| Move Up | `xpp.designer.moveUp` | Context only: Designer menu | [Element-Designer](Element-Designer) |
| Move Down | `xpp.designer.moveDown` | Context only: Designer menu | [Element-Designer](Element-Designer) |
| Add from Application Explorer… | `xpp.designer.addElement` | Context only: Designer menu on nodes that accept elements | [Drag-and-Drop](Drag-and-Drop) |
| Copy Event Handler Method | `xpp.designer.copyEventHandler` | Context only: Designer menu on events and methods | [Event-Handlers](Event-Handlers) |
| Find Event Handlers | `xpp.designer.findEventHandlers` | Context only: Designer menu on nodes with events | [Event-Handlers](Event-Handlers) |
| Open Form Layout… | `xpp.openFormDesigner` | Palette; AE menu and Project menu on forms; Designer menu | [Form-Layout-and-Form-Extensions](Form-Layout-and-Form-Extensions) |

## Reports

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Open Report Designer | `xpp.reports.openDesigner` | Palette; AE menu and Project menu on reports; Designer menu (report root and precision designs) | [Report-Designer](Report-Designer) |
| Create Precision Design… | `xpp.reports.createPrecisionDesign` | Context only: Designer menu on an auto design | [Report-Designer](Report-Designer) |
| Add Data Region from Data Set… | `xpp.reports.addDataRegion` | Context only: Designer menu on Designs or an auto design | [Report-Datasets](Report-Datasets) |
| Install Report Preview Runtime | `xpp.reports.installRuntime` | Palette | [Report-Preview](Report-Preview) |

## Creating elements and wizards

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Create Extension | `xpp.createExtension` | Palette; AE menu; Project menu; Designer menu (root) | [Create-Extension](Create-Extension) |
| Create Code Extension | `xpp.createCodeExtension` | Palette; AE menu; Project menu; Designer menu (root) | [Create-Code-Extension](Create-Code-Extension) |
| New Batch Job (SysOperation)… | `xpp.newSysOperationJob` | Palette; D365 view > Create (as "New Batch Job…") | [Wizard-Batch-Job](Wizard-Batch-Job) |
| New Report… | `xpp.newReport` | Palette; D365 view > Create | [Wizard-Report](Wizard-Report) |
| New Approval Workflow… | `xpp.newWorkflow` | Palette; D365 view > Create | [Wizard-Approval-Workflow](Wizard-Approval-Workflow) |
| New Custom Service… | `xpp.newService` | Palette; D365 view > Create | [Wizard-Custom-Service](Wizard-Custom-Service) |
| New Table with Form… | `xpp.newTableWithForm` | Palette; D365 view > Create | [Wizard-Table-with-Form](Wizard-Table-with-Form) |
| New Form from Pattern… | `xpp.newFormFromPattern` | Palette; D365 view > Create; New Element | [Wizard-Form-from-Pattern](Wizard-Form-from-Pattern) |
| Apply Form Pattern… | `xpp.applyFormPattern` | Palette; form context menu; element designer `…` menu | [Wizard-Form-from-Pattern](Wizard-Form-from-Pattern) |
| New Data Entity… | `xpp.newDataEntity` | Palette; D365 view > Create | [Wizard-Data-Entity](Wizard-Data-Entity) |
| New Business Event… | `xpp.newBusinessEvent` | Palette; D365 view > Create | [Wizard-Business-Event](Wizard-Business-Event) |
| Add Number Sequence… | `xpp.addNumberSequence` | Palette; D365 view > Create | [Wizard-Number-Sequence](Wizard-Number-Sequence) |
| New Feature (Feature Management)… | `xpp.newFeature` | Palette; D365 view > Create (as "New Feature…") | [Wizard-Feature-Management](Wizard-Feature-Management) |
| Show Feature Usage | `xpp.showFeatureUsage` | Palette; AE menu and Project menu on classes | [Wizard-Feature-Management](Wizard-Feature-Management) |

## Code intelligence

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Configure Code Intelligence… | `xpp.codeIntel.configure` | Palette; D365 view > Code Intelligence | [Code-Intelligence-Settings](Code-Intelligence-Settings) |
| Rebuild Extension Index | `xpp.codeIntel.rebuildIndex` | Palette; D365 view > Code Intelligence | [Implementations-and-Chain-of-Command](Implementations-and-Chain-of-Command) |
| Show Extensions and Handlers… | `xpp.codeIntel.showExtensions` | Palette; AE menu; Project menu; Designer menu (root); D365 view > Code Intelligence | [Implementations-and-Chain-of-Command](Implementations-and-Chain-of-Command) |
| Toggle Code Intelligence Feature | `xpp.codeIntel.toggle` | Not in any menu; switches one `xpp.codeIntelligence.*` setting | [Code-Intelligence-Settings](Code-Intelligence-Settings) |

## Productivity

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Search Code in All Packages | `xpp.searchCode` | Palette; `Ctrl+Shift+Alt+F`; AE title; D365 view > Find (as "Search Code…") | [Search-Code](Search-Code) |
| Find Similar Standard Implementations | `xpp.findExamples` | Palette; AE menu; Project menu; Designer menu; D365 view > Find | [Find-Similar-Implementations](Find-Similar-Implementations) |
| Find Message Source | `xpp.findMessageSource` | Palette; Infolog message (inline and right-click); D365 view > Find | [Find-Message-Source](Find-Message-Source) |
| Add to Privilege… | `xpp.addToPrivilege` | Palette; AE menu and Project menu on menu items; Designer menu | [Add-to-Privilege](Add-to-Privilege) |
| Generate SysTest Class | `xpp.generateTests` | Palette; AE menu and Project menu on classes; Designer menu | [Generate-SysTest-Class](Generate-SysTest-Class) |
| Generate SysTest Class with Test Data (ATL) | `xpp.generateAtlTests` | Palette; AE menu and Project menu on classes | [Generate-SysTest-Class](Generate-SysTest-Class) |
| Run Snippet in Environment | `xpp.runSnippet` | Palette; editor title of an untitled X++ document | [Run-Snippet](Run-Snippet) |

## Labels

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Find Labels… | `xpp.tools.findLabels` | Palette; D365 view > Labels | [Label-Tools](Label-Tools) |
| Translate Missing Labels… | `xpp.translateMissingLabels` | Palette; D365 view > Labels | [Label-Tools](Label-Tools) |
| Find Unused Labels… | `xpp.findUnusedLabels` | Palette; D365 view > Labels | [Label-Tools](Label-Tools) |
| Export Labels… | `xpp.exportLabels` | Palette; D365 view > Labels | [Label-Tools](Label-Tools) |
| Import Labels… | `xpp.importLabels` | Palette; D365 view > Labels | [Label-Tools](Label-Tools) |

The label editor itself opens when you click a label file in the Application Explorer or the project. See
[Label-Editor](Label-Editor).

## Build, test and deploy

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Build Project | `xpp.buildProject` | Palette; `Ctrl+Shift+B`; Project title; D365 view > Build and check; status bar (project name); walkthrough | [Build-Project-and-Model](Build-Project-and-Model) |
| Build Model | `xpp.build` | Palette; AE title; Project title; D365 view > Build and check (as "Build Models…") | [Build-Project-and-Model](Build-Project-and-Model) |
| Run Best Practice Checks on Project | `xpp.bestPractice` | Palette; Project > Check; D365 view > Build and check (as "Best Practice Checks") | [Best-Practice-Checks](Best-Practice-Checks) |
| Run Tests | `xpp.runTests` | Palette (UDE); Project > Check; AE menu, Project menu and Designer menu on classes (UDE); D365 view > Build and check (UDE) | [Run-Tests](Run-Tests) |
| Create Deployment Package… | `xpp.tools.createPackage` | Palette; D365 view > Deploy | [Create-Deployment-Package](Create-Deployment-Package) |
| Deploy Models to Environment | `xpp.pac.deploy` | Palette (UDE); D365 view > Deploy (as "Deploy Models to Online Environment…"); project status bar tooltip link | [Deploy-to-Environment](Deploy-to-Environment) |
| Synchronize Database | `xpp.pac.dbSync` | Palette; D365 view > Deploy (UDE) | [Synchronize-Database](Synchronize-Database) |
| Synchronize Table(s) with the Database | `xpp.syncTables` | Palette; AE menu and Project menu on tables (cloud-hosted and VHD); D365 view > Deploy (as "Synchronize Tables…") | [Synchronize-Database](Synchronize-Database) |

The same build, deploy and sync actions are also available as VS Code tasks of type `xpp`. See
[Build-Tasks](Build-Tasks).

## Debugging

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Launch Debugger | `xpp.debug.start` | Palette; Infolog view title; D365 view title and D365 view > Debug | [Debugger](Debugger) |
| Clear Infolog | `xpp.infolog.clear` | Palette; Infolog view title | [Infolog](Infolog) |
| Filter Infolog | `xpp.infolog.filter` | Palette; Infolog view title | [Infolog](Infolog) |
| Copy Infolog | `xpp.infolog.copy` | Palette; Infolog view title | [Infolog](Infolog) |

## Data

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Browse Table Data | `xpp.database.browseTable` | Palette; AE menu and Project menu on tables; Designer menu; D365 view > Data; Database menu; walkthrough | [Browse-Table-Data](Browse-Table-Data) |
| Export Data Dictionary… | `xpp.exportDataDictionary` | Palette; Dynamics 365 > Data; table/data-entity context | [Agent-Tools-Analysis](Agent-Tools-Analysis) |
| Plan Fabric / Synapse Link… | `xpp.planFabricLink` | Palette; Dynamics 365 > Data; table, data entity, form or model context | [Agent-Tools-Analysis](Agent-Tools-Analysis) |
| Assess BYOD & Entity Store Migration… | `xpp.assessBiMigration` | Palette; Dynamics 365 > Data; model context | [Agent-Tools-Analysis](Agent-Tools-Analysis) |
| Generate Semantic Model (TMDL)… | `xpp.generateSemanticModel` | Palette; Dynamics 365 > Data; table or data entity context | [Agent-Tools-Analysis](Agent-Tools-Analysis) |
| Draft BI Row-Level Security… | `xpp.draftBiSecurity` | Palette; Dynamics 365 > Data; table or security-role context | [Agent-Tools-Analysis](Agent-Tools-Analysis) |
| Run Reconciliation Suite… | `xpp.database.reconcileSuite` | Palette; Dynamics 365 > Data | [Agent-Tools-Build-and-Data](Agent-Tools-Build-and-Data) |
| New SQL Query | `xpp.database.newQuery` | Palette; D365 view > Data; Database menu; walkthrough | [SQL-Query-Panel](SQL-Query-Panel) |
| Database Performance Insights | `xpp.database.insights` | Palette; D365 view > Data (as "Performance Insights…"); Database menu | [Database-Performance-Insights](Database-Performance-Insights) |
| Request Database Credentials | `xpp.database.requestCredentials` | Palette; Database menu (UDE and sandbox) | [Database-Access](Database-Access) |
| Forget Database Credentials | `xpp.database.forgetCredentials` | Palette; Database menu (when credentials are stored) | [Database-Access](Database-Access) |
| Test Database Connection | `xpp.database.testConnection` | Palette; Database menu | [Database-Access](Database-Access) |
| Copy Database Connection Detail | `xpp.database.copyConnection` | Palette; Database menu | [Database-Access](Database-Access) |
| Open Database in SQL Server Management Studio | `xpp.database.openSsms` | Palette; Database menu | [Open-in-SSMS](Open-in-SSMS) |
| Database | `xpp.database.menu` | Context only: D365 view > Data (as "Database…"); Environment status bar menu; database status bar item | [Database-Access](Database-Access) |
| Try Data Entity (OData)… | `xpp.tryEntity` | Context only: AE menu and Project menu on data entities | [Try-Data-Entity-OData](Try-Data-Entity-OData) |
| Try Service Operation… | `xpp.tryService` | Context only: AE menu and Project menu on services | [Try-Service-Operation](Try-Service-Operation) |

"Database menu" is the quick pick that **Database** opens: Browse Table Data…, New SQL Query, Performance Insights…,
Test Connection, Open in SQL Server Management Studio, Copy Connection Detail…, and, on unified developer and sandbox
environments, Request Database Credentials… and Forget Credentials.

### BI command workflows

- **Export Data Dictionary…** asks whether to document tables, data entities or a model, then asks for Markdown or
  CSV and a label language. The generated content opens in an editor.
- **Plan Fabric / Synapse Link…** starts from a table, entity, form, model or names you enter; choose Fabric or
  Synapse Link. The report opens in an editor.
- **Assess BYOD & Entity Store Migration…** selects custom models, a model or specific entities/measurements, then
  Markdown or CSV. The two legacy paths are reported separately.
- **Generate Semantic Model (TMDL)…** asks for a model name, table/entity inputs, storage mode and label language.
  Preview the summary, or choose a folder to save the generated TMDL files.
- **Draft BI Row-Level Security…** asks for F&O roles, optional tables and an output target. For TMDL roles, use the
  same language and storage mode as the semantic model; you can save the TMDL files into that model folder. Review
  the SQL/TMDL summary; this is a draft, not effective security.
- **Run Reconciliation Suite…** opens a `.json` suite, checks database access and opens a Markdown result. Review
  the suite file and queries before starting it; the separate chat tool `xpp_reconcile_data` shows one confirmation
  listing all suite queries before running any of them.

## Performance

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Analyze Performance | `xpp.analyzePerformance` | Palette; AE menu and Project menu on classes, tables, forms and data entities; X++ editor right-click menu; D365 view > Analyze | [Analyze-Performance](Analyze-Performance) |
| Analyze Trace… | `xpp.analyzeTrace` | Palette; Explorer right-click menu on `.etl` files; D365 view > Analyze | [Analyze-Trace](Analyze-Trace) |
| Telemetry Queries (Application Insights KQL) | `xpp.telemetryQueries` | Palette; AE menu and Project menu on forms; D365 view > Analyze (as "Telemetry Queries…") | [Telemetry-Queries](Telemetry-Queries) |

## Review and release

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Review My Changes | `xpp.reviewChanges` | Palette; Project > Check; D365 view > Build and check; Results view welcome | [Review-My-Changes](Review-My-Changes) |
| Pre-Deploy Checklist | `xpp.preDeployChecklist` | Palette; Project > Check; D365 view > Build and check; Results view welcome | [Pre-Deploy-Checklist](Pre-Deploy-Checklist) |
| Upgrade Readiness | `xpp.upgradeReadiness` | Palette; AE menu on a model node of yours; D365 view > Build and check (as "Upgrade Readiness…"); Results view welcome | [Upgrade-Readiness](Upgrade-Readiness) |
| Standard Code Drift of Wrapped Methods… | `xpp.standardCodeDrift` | Palette; AE menu on a model node of yours; D365 view > Build and check (as "Standard Code Drift…") | [Standard-Code-Drift](Standard-Code-Drift) |
| Run Again | `xpp.results.rerun` | Results view title; Palette when the last report can run again | [Results-View](Results-View) |
| Copy Report as Markdown | `xpp.results.copy` | Results view title; Palette when a report is shown | [Results-View](Results-View) |
| Export Report… | `xpp.results.export` | Results view title; Palette when a report is shown | [Results-View](Results-View) |
| Clear Results | `xpp.results.clear` | Results view title; Palette when a report is shown | [Results-View](Results-View) |

## Security

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Refresh Security | `xpp.security.refresh` | Palette; Security view title | [Security-View](Security-View) |
| Filter Roles… | `xpp.security.filter` | Palette; Security view title | [Security-View](Security-View) |
| Clear Role Filter | `xpp.security.clearFilter` | Security view title while filtered; Palette while filtered | [Security-View](Security-View) |
| Analyze License | `xpp.security.analyzeLicense` | Palette; Security view menu on roles, duties and privileges (also inline); AE menu, Project menu and Designer menu on roles, duties and privileges; D365 view > Security | [Analyze-License](Analyze-License) |
| Who Can Access | `xpp.security.whoCanAccess` | Palette; Security view menu on entry points (also inline); AE menu, Project menu and Designer menu on menu items, forms, tables and data entities; D365 view > Security | [Who-Can-Access](Who-Can-Access) |
| Find Security Gaps | `xpp.security.findGaps` | Palette; Security view title; D365 view > Security | [Find-Security-Gaps](Find-Security-Gaps) |
| Check Segregation of Duties | `xpp.security.checkSod` | Palette; Security view title; Security view menu on roles; AE menu, Project menu and Designer menu on roles; D365 view > Security (as "Segregation of Duties…") | [Segregation-of-Duties](Segregation-of-Duties) |
| Security Report… | `xpp.security.report` | Palette; Security view title; Security view menu on roles; D365 view > Security | [Security-Report](Security-Report) |
| Edit Segregation of Duties Rules | `xpp.security.editSodRules` | Palette; Security view `...` menu; D365 view > Security | [Segregation-of-Duties](Segregation-of-Duties) |

## Source control and work items

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Link Work Item… | `xpp.devops.linkWorkItem` | Palette; D365 view > Deploy | [Work-Items-and-Pipelines](Work-Items-and-Pipelines) |
| Open Work Item… | `xpp.devops.openWorkItem` | Palette | [Work-Items-and-Pipelines](Work-Items-and-Pipelines) |
| Open Pipelines | `xpp.devops.openPipelines` | Palette; D365 view > Deploy | [Work-Items-and-Pipelines](Work-Items-and-Pipelines) |

## Copilot

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Start Copilot Checkpoint | `xpp.agent.startCheckpoint` | Palette; D365 view > Copilot (as "Start Checkpoint") | [Copilot-Checkpoints-and-Scope](Copilot-Checkpoints-and-Scope) |
| Revert Copilot Changes Since the Checkpoint… | `xpp.agent.revertCheckpoint` | Palette; D365 view > Copilot (as "Revert Copilot Changes…"); checkpoint menu | [Copilot-Checkpoints-and-Scope](Copilot-Checkpoints-and-Scope) |
| End Copilot Checkpoint (Keep Changes) | `xpp.agent.endCheckpoint` | Palette; checkpoint menu | [Copilot-Checkpoints-and-Scope](Copilot-Checkpoints-and-Scope) |
| Copilot Checkpoint… | `xpp.agent.checkpointMenu` | Context only: status bar ("Copilot checkpoint" item) | [Copilot-Checkpoints-and-Scope](Copilot-Checkpoints-and-Scope) |
| Set Copilot Scope… | `xpp.agent.setScope` | Palette; D365 view > Copilot | [Copilot-Checkpoints-and-Scope](Copilot-Checkpoints-and-Scope) |
| Create Team Rules for Copilot | `xpp.createTeamRules` | Palette; D365 view > Copilot | [Team-Rules](Team-Rules) |
| Verify Changes in the Running App (Copilot) | `xpp.verifyInRunningApp` | Palette; D365 view > Build and check (as "Verify in the Running App") | [Verify-Changes-in-Running-App](Verify-Changes-in-Running-App) |
| View Changes | `xpp.activity.showChanges` | Context only: Copilot Activity view, on an entry that changed an element (inline) | [Copilot-Activity](Copilot-Activity) |
| Clear Copilot Activity | `xpp.activity.clear` | Palette; Copilot Activity view title | [Copilot-Activity](Copilot-Activity) |

## Support

| Command | ID | Where | Page |
| --- | --- | --- | --- |
| Report a Problem… | `xpp.reportProblem` | Palette; D365 view (bottom); **Report Problem** button on error notifications | [Report-a-Problem](Report-a-Problem) |
| Show Usage Statistics | `xpp.showUsageStatistics` | Palette | [Usage-Statistics](Usage-Statistics) |
| Options… | `xpp.tools.options` | Palette; D365 view (bottom) | [Settings-Reference](Settings-Reference) |

## Where the views are

F&O Studio adds an **F&O Studio** container to the activity bar with four views, and an **F&O Studio** panel with
three more:

| Container | View | View ID |
| --- | --- | --- |
| Activity bar | Application Explorer | `xpp.aot` |
| Activity bar | D365FO Project | `xpp.project` |
| Activity bar | Security (collapsed at first) | `xpp.security` |
| Activity bar | Dynamics 365 | `xpp.tools` |
| Panel | Results | `xpp.results` |
| Panel | Infolog | `xpp.infolog` |
| Panel | Copilot Activity | `xpp.activity` |

The **Dynamics 365** view mirrors Visual Studio's Dynamics 365 menu. Its groups are Environment, Create, Build and
check, Deploy, Data, Analyze, Find, Security, Labels, Model and project, Copilot, Debug and View and run, then
**Report a Problem…**, the Code Intelligence group and **Options…**. On a cloud-hosted or VHD environment the
UDE-only entries (Run Tests, Deploy Models to Online Environment…, Synchronize Database, Initialize Deployment
Solution…, Clean Up Old Versions…, Sign In (pac)) are hidden.

## Binding your own keys

Every command ID above can be bound to a key. Example for `keybindings.json`:

```json
[
  { "key": "ctrl+alt+r", "command": "xpp.reviewChanges" },
  { "key": "ctrl+alt+d", "command": "xpp.pac.deploy" }
]
```

Commands marked "Context only" expect the clicked element or node as their argument, so they are not useful in a
keybinding.

## Related

- [Getting-Started](Getting-Started)
- [Settings-Reference](Settings-Reference)
- [Status-Bar](Status-Bar)
- [Build-Tasks](Build-Tasks)
- [Compared-with-Visual-Studio](Compared-with-Visual-Studio)
- [Troubleshooting](Troubleshooting)
