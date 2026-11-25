# Compared with Visual Studio

**Same** means the same compiler, script, file format or metadata API. **Different** means another way to get the same result.

| Visual Studio | F&O Studio | |
| --- | --- | --- |
| Application Explorer (classic and model view) | Application Explorer | Same |
| Solution Explorer: X++ and C# projects, references | Project view with References, the solution's C# projects; Add Reference…, New C# Project… | Same `.rnrproj` items and `AxReference` elements |
| Add > New Item | New Element… and wizards | Same element types, plus batch job, report, workflow, service, business event, number sequence, feature, data entity and table-with-form wizards |
| Element designers and Properties window | Element designer with a filterable Properties grid and pickers | Same metadata classes |
| Form designer | Form preview, form extensions, node designer | Same nodes; preview drawn like the web client |
| Code editor | X++ code view with completion, definitions, references, CoC implementations, code lens, folding, formatting | Same code layout |
| Build models, build project | Build Model, Build Project; errors in Problems | Same (xppc, LabelC, reportsc) |
| Best practice checks | Run Best Practice Checks on Project | Same (xppbp) |
| Synchronize database | Synchronize Database, Synchronize Tables | Same |
| Create deployment package, deploy | Create Deployment Package…, Deploy Models to Environment | Same: locally built packages through Dataverse |
| Model management | Create Model…, Update Model Parameters…, View Model Dependencies… | Same |
| Import/Export project (.axpp) | Import Project…, Export Project… | Same format |
| Find references, metadata search, labels, tags | Find References, Open Element…, Find Labels…, Find Tag References… | Same cross-reference database |
| Compare | Compare Code…, Compare Metadata… | VS Code's diff editor |
| Launch debugger | Launch Debugger | Same debugger proxy on UDE |
| Infolog | Infolog panel | Same messages |
| Test Explorer (SysTest) | Test Explorer and Run Tests | Same runner |
| DGML diagrams | Hierarchy, references, dependencies, ERD (Mermaid export) | Different |
| Trace Parser | Analyze Trace… | Own `.etl` reader, no import database |
| Open in browser, table browser | Plus Browse Table Data and SQL queries | More |
| Report designer | Report Designer with local preview and scan overlay | Same RDL; VS has no local preview |
| — | Security and license analysis, performance analysis, upgrade readiness, Copilot agents and tools | F&O Studio only |

F&O Studio never depends on Visual Studio, and the two can be used side by side on the same configuration.
