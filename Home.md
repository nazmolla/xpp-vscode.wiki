# F&O Studio for VS Code

F&O Studio brings Dynamics 365 Finance & Operations (X++) development to VS Code, without Visual Studio, with Copilot built in. It uses Microsoft's own metadata API, compiler (xppc, LabelC, reportsc), best-practice checker (xppbp), packaging script and debugger proxy, so projects and models move between F&O Studio and Visual Studio unchanged.

- Install: [Visual Studio Marketplace, MNazmi.xpp-vscode](https://marketplace.visualstudio.com/items?itemName=MNazmi.xpp-vscode)
- Source and issues: [nazmolla/xpp-vscode](https://github.com/nazmolla/xpp-vscode)
- What's new: [Changelog](https://github.com/nazmolla/xpp-vscode/blob/main/CHANGELOG.md)

![Application Explorer](images/aot.png)

## New here

1. [Getting Started](Getting-Started): install, connect an environment, open a project.
2. [Scenario: Set up a new developer machine](Scenario-Set-Up-a-New-Developer-Machine)
3. [Scenario: Onboard to an existing codebase](Scenario-Onboard-to-an-Existing-Codebase)
4. [Command Reference](Command-Reference), [Settings Reference](Settings-Reference), [Glossary](Glossary), [FAQ](FAQ)

## Scenarios (end to end)

| Goal | Page |
| --- | --- |
| Set up a machine | [Set up a new developer machine](Scenario-Set-Up-a-New-Developer-Machine) |
| Find out where an error comes from and fix it | [From error message to fix](Scenario-From-Error-Message-to-Fix) |
| Make a slow process fast | [Performance tuning a slow process](Scenario-Performance-Tuning-a-Slow-Process) |
| Add fields and controls to standard objects | [Extend a standard form and table](Scenario-Extend-a-Standard-Form-and-Table) |
| Deliver a new feature | [Build a feature end to end](Scenario-Build-a-Feature-End-to-End) |
| Create and run a batch job | [Batch job end to end](Scenario-Batch-Job-End-to-End) |
| Expose data to another system | [Expose data to an integration](Scenario-Expose-Data-to-an-Integration) |
| Step through standard code | [Debug standard code on a UDE](Scenario-Debug-Standard-Code-on-UDE) |
| Release | [Prepare and ship a release](Scenario-Prepare-and-Ship-a-Release) |
| Move to a new application version | [Upgrade to a new version](Scenario-Upgrade-to-a-New-Version) |
| Build a report from a paper form | [Report from a scanned document](Scenario-Report-from-a-Scanned-Document) |
| Design a role at the lowest license | [Design a security role and reduce license cost](Scenario-Design-a-Security-Role-and-Reduce-License-Cost) |
| Explain a record's values | [Investigate why a record looks wrong](Scenario-Investigate-Why-a-Record-Looks-Wrong) |
| Let Copilot change code without risk | [Work safely with Copilot](Scenario-Work-Safely-with-Copilot) |
| Review a colleague's change | [Review a pull request](Scenario-Review-a-Pull-Request) |
| Join a team | [Onboard to an existing codebase](Scenario-Onboard-to-an-Existing-Codebase) |
| Set up source control and pipelines | [Set up ALM for a team](Scenario-Set-Up-ALM-for-a-Team) |
| Take a work item to production | [From work item to deployed change](Scenario-From-Work-Item-to-Deployed-Change) |
| Trace a report value to F&O metadata and code | [Trace a BI measure to its F&O source](Scenario-Trace-a-BI-Measure-to-FnO-Source) |
| Plan external reporting tables | [Plan Fabric or Synapse Link](Scenario-Plan-Fabric-and-Synapse-Link) |
| Assess legacy BI feeds | [Assess BYOD and Entity Store migration](Scenario-Assess-BYOD-and-Entity-Store-Migration) |
| Compare measures and hand off security | [Reconcile a measure and review BI security](Scenario-Reconcile-a-Measure-and-Review-BI-Security) |

## Features

**Environments:** [Connect to Environment](Connect-to-Environment) · [Select Environment](Select-Environment) · [Cloud-hosted and VHD](Cloud-Hosted-and-VHD-Environments) · [Version drift guard](Version-Drift-Guard) · [Open Team Repository](Open-Team-Repository) · [Visual Studio side by side](Visual-Studio-Side-by-Side) · [Power Platform CLI](Power-Platform-CLI) · [Sign-in](Sign-In-and-Authentication)

**Application Explorer and projects:** [Application Explorer](Application-Explorer) · [Open Element](Open-Element) · [D365FO projects](D365FO-Projects) · [Solution view and C# references](Solution-View-and-CSharp-References) · [Models and dependencies](Models-and-Model-Dependencies) · [Export and import projects](Export-and-Import-Projects) · [Drag and drop](Drag-and-Drop) · [Element history](Element-History) · [Compare code and metadata](Compare-Code-and-Metadata) · [Copy name and open in browser](Copy-Name-and-Open-in-Browser)

**Designers:** [Element designer](Element-Designer) · [Properties grid and pickers](Properties-Grid-and-Pickers) · [Form designer and preview](Form-Designer-and-Preview) · [Form layout and extensions](Form-Layout-and-Form-Extensions) · [Event handlers](Event-Handlers) · [Label editor](Label-Editor) · [Label tools](Label-Tools) · [Entity relationship diagram](Entity-Relationship-Diagram) · [Hierarchy and reference diagrams](Hierarchy-and-Reference-Diagrams)

**Code:** [X++ code view](XPP-Code-View) · [Go to Definition](Go-to-Definition) · [Find All References](Find-All-References) · [Implementations and Chain of Command](Implementations-and-Chain-of-Command) · [Code lens](Code-Lens) · [Completion and signature help](Completion-and-Signature-Help) · [Hover](Hover) · [Syntax check and obsolete warnings](Syntax-Check-and-Obsolete-Warnings) · [Formatting and folding](Formatting-and-Folding) · [Call and type hierarchy](Call-and-Type-Hierarchy) · [Outline and workspace symbols](Outline-and-Workspace-Symbols) · [Code intelligence settings](Code-Intelligence-Settings) · [Rename and refactoring](Rename-and-Refactoring) · [Snippets](Snippets)

**Creating elements:** [New Element](New-Element) · [Create Extension](Create-Extension) · [Create Code Extension](Create-Code-Extension) · Wizards: [Batch job](Wizard-Batch-Job), [Report](Wizard-Report), [Approval workflow](Wizard-Approval-Workflow), [Custom service](Wizard-Custom-Service), [Business event](Wizard-Business-Event), [Number sequence](Wizard-Number-Sequence), [Feature management](Wizard-Feature-Management), [Data entity](Wizard-Data-Entity), [Table with form](Wizard-Table-with-Form), [Form from pattern](Wizard-Form-from-Pattern)

**Productivity:** [Search Code](Search-Code) · [Find Similar Implementations](Find-Similar-Implementations) · [Find Message Source](Find-Message-Source) · [Quick fixes](Quick-Fixes) · [Run Snippet](Run-Snippet) · [Generate SysTest class](Generate-SysTest-Class) · [Add to Privilege](Add-to-Privilege) · [Find Tag References](Find-Tag-References)

**Build, test, deploy:** [Build project and model](Build-Project-and-Model) · [Compiler diagnostics](Compiler-Diagnostics) · [Build tasks](Build-Tasks) · [Best-practice checks](Best-Practice-Checks) · [Run Tests](Run-Tests) · [Test Explorer](Test-Explorer) · [Deploy to environment](Deploy-to-Environment) · [Synchronize database](Synchronize-Database) · [Create deployment package](Create-Deployment-Package) · [Status bar](Status-Bar)

**Debugging:** [Debugger](Debugger) · [Breakpoints and source mapping](Breakpoints-and-Source-Mapping) · [Debugging standard code](Debugging-Standard-Code) · [Debugging C# code](Debugging-CSharp-Code) · [Debugging on cloud-hosted](Debugging-on-Cloud-Hosted) · [Infolog](Infolog) · [Debugger options](Debugger-Options)

**Data:** [Database access](Database-Access) · [Browse Table Data](Browse-Table-Data) · [SQL query panel](SQL-Query-Panel) · [Explain plan](Explain-Plan) · [Database performance insights](Database-Performance-Insights) · [Open in SSMS](Open-in-SSMS) · [Try Data Entity (OData)](Try-Data-Entity-OData) · [Try Service Operation](Try-Service-Operation)

**BI, analytics and Microsoft Fabric / Synapse Link (v0.19.0–0.19.1):** Start at [BI and Fabric Analytics](BI-and-Fabric-Analytics), or follow the [BI reporting scenarios](Scenario-Trace-a-BI-Measure-to-FnO-Source). The [F&O BI & Fabric Analyst](Agents-for-Functional-Consultants) traces tables, extensions, labels, relations and X++ writers. Use [Agent Tools: Analysis](Agent-Tools-Analysis) for the six BI MCP tools and [Agent Tools: Build and Data](Agent-Tools-Build-and-Data) for `xpp_reconcile_data`. The ERD adds **Copy SQL Join**, **Data Dictionary…** and **Trace Origin**; Browse Table Data adds **Trace Origin**. [Command Reference](Command-Reference) lists the BI planning, export and generation commands. BI RLS output is draft only; regenerate scripts created by 0.19.0 and review security before use.

**Forthcoming, unreleased:** [Custom controls, resources, native trees and XDS](Forthcoming-Custom-Controls-Resources-Native-Trees-and-XDS) describes manual authoring boundaries and the New Element UI's XDS defaults. These capabilities are not part of v0.19.1.

**Performance:** [Analyze Performance](Analyze-Performance) · [Performance rules reference](Performance-Rules-Reference) · [Analyze Trace](Analyze-Trace) · [Telemetry queries](Telemetry-Queries)

**Review and release:** [Review My Changes](Review-My-Changes) · [Show Changed Elements](Show-Changed-Elements) · [Pre-Deploy Checklist](Pre-Deploy-Checklist) · [Upgrade Readiness](Upgrade-Readiness) · [Standard code drift](Standard-Code-Drift) · [Results view](Results-View)

**Security and licensing:** [Security view](Security-View) · [Analyze License](Analyze-License) · [Who Can Access](Who-Can-Access) · [Find Security Gaps](Find-Security-Gaps) · [Segregation of duties](Segregation-of-Duties) · [Security report](Security-Report)

**Reports:** [Report element designer](Report-Element-Designer) · [Report datasets](Report-Datasets) · [Report Designer](Report-Designer) · [Report preview](Report-Preview) · [Scan overlay and measure](Scan-Overlay-and-Measure) · [Report build](Report-Build)

**AI:** [Copilot agents](Copilot-Agents) · [Agents for developers](Agents-for-Developers) · [Agents for functional consultants](Agents-for-Functional-Consultants) · [MCP agent tools](MCP-Agent-Tools) ([metadata](Agent-Tools-Metadata), [analysis](Agent-Tools-Analysis), [reports](Agent-Tools-Reports), [build and data](Agent-Tools-Build-and-Data)) · [Copilot Activity](Copilot-Activity) · [Checkpoints and scope](Copilot-Checkpoints-and-Scope) · [Team rules](Team-Rules) · [Verify changes in the running app](Verify-Changes-in-Running-App) · [MCP server outside VS Code](MCP-Server-Outside-VS-Code)

**ALM:** [ALM overview](ALM-Overview) · [Source control for X++](Source-Control-for-XPP) · [Git changes in the project view](Git-Changes-in-the-Project-View) · [Azure DevOps and GitHub](Azure-DevOps-and-GitHub-Integration) · [Work items and pipelines](Work-Items-and-Pipelines) · [Branching and team workflow](Branching-and-Team-Workflow) · [Build automation and pipelines](Build-Automation-and-Pipelines) · [Environments and promotion](Environments-and-Promotion) · [Models, packages and versioning](Models-Packages-and-Versioning)

**Support:** [Troubleshooting](Troubleshooting) · [Report a Problem](Report-a-Problem) · [Usage statistics](Usage-Statistics) · [Accessibility](Accessibility)

**Technical:** [Architecture](Architecture) · [Extension internals](Extension-Internals) · [Core library](Core-Library) · [Metadata server](Metadata-Server) · [Bridge protocol](Bridge-Protocol) · [Security model](Security-Model) · [Building from source](Building-from-Source) · [Testing the extension](Testing-the-Extension) · [Release process](Release-Process) · [Compared with Visual Studio](Compared-with-Visual-Studio)

## Supported environments

| Environment | Setup | Notes |
| --- | --- | --- |
| Unified developer environment (UDE, Power Platform hosted) | [Connect to Environment](Connect-to-Environment) downloads the metadata, compiler tools and cross-reference database | Deploy, database sync, tests and debugging go through Dataverse, as in Visual Studio |
| Cloud-hosted environment or VHD | None | Uses the local PackagesLocalDirectory, AOS and AxDB; run VS Code as administrator to build ([details](Cloud-Hosted-and-VHD-Environments)) |

Windows only. F&O Studio is a preview. Report problems with **F&O Studio: Report a Problem…** or [open an issue](https://github.com/nazmolla/xpp-vscode/issues/new/choose).

*F&O Studio is an independent project and is not affiliated with or endorsed by Microsoft. Dynamics 365 is a trademark of Microsoft Corporation.*
