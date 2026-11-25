# F&O Studio for VS Code

**F&O Studio** brings Dynamics 365 Finance & Operations (D365FO) X++ development to VS Code, without Visual Studio, with Copilot built in. It uses the same metadata API, compiler (xppc, LabelC), best-practice checker, packaging script and debugger proxy as Visual Studio's Dynamics 365 tools, so models and projects move between the two tools unchanged.

- Marketplace: [MNazmi.xpp-vscode](https://marketplace.visualstudio.com/items?itemName=MNazmi.xpp-vscode)
- Source: [nazmolla/xpp-vscode](https://github.com/nazmolla/xpp-vscode)
- Full feature list: [docs/FEATURES.md](https://github.com/nazmolla/xpp-vscode/blob/main/docs/FEATURES.md)

![Application Explorer](images/aot.png)

## Where to start

| If you want to… | Read |
| --- | --- |
| Install it and connect to an environment | [[Getting Started]] |
| Find and open elements, work with projects and models | [[Application Explorer and Projects]] |
| Create classes, tables, forms, or whole patterns with wizards | [[Creating Elements and Wizards]] |
| Edit element properties and nodes, preview forms | [[Element Designer]] |
| Write X++: navigation, completion, Chain of Command | [[Code Editing and Code Intelligence]] |
| Build reports and lay out precision designs | [[Reports and Report Designer]] |
| Build, run tests, deploy and sync | [Build, Test and Deploy](Build-Test-and-Deploy) |
| Debug on a UDE or the local AOS | [[Debugging]] |
| Browse table data and run SQL | [[Data and SQL]] |
| Find performance problems, read traces | [[Performance and Trace Analysis]] |
| Review changes, prepare a release, check an upgrade | [Review, Release and Upgrades](Review-Release-and-Upgrades) |
| Analyze roles, licenses and segregation of duties | [[Security and Licensing]] |
| Use the Copilot agents | [[Copilot Agents]] |
| Know what Copilot can do through the agent tools | [[MCP Agent Tools]] |
| Configure F&O Studio | [[Settings]] |
| Understand how it works inside | [[Architecture]] |
| Build it from source or contribute | [[Building from Source]] |
| Fix a problem | [[Troubleshooting]] |
| Compare with Visual Studio | [[Compared with Visual Studio]] |

## Supported environments

| Environment | Setup | Notes |
| --- | --- | --- |
| Unified developer environment (UDE, Power Platform hosted) | **Connect to Environment…** downloads the metadata and cross-reference database | Deploy, database sync, tests and debugging go through Dataverse, as in Visual Studio |
| Cloud-hosted environment (CHE) or VHD | Nothing to set up | Uses the local PackagesLocalDirectory, AOS and AxDB. Run VS Code as administrator to build |

Windows only.

## Status

Preview. Report problems with **F&O Studio: Report a Problem…** in VS Code, or [open an issue](https://github.com/nazmolla/xpp-vscode/issues/new/choose).

*F&O Studio is an independent project and is not affiliated with or endorsed by Microsoft. Dynamics 365 is a trademark of Microsoft Corporation.*
