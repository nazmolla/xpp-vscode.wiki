# Testing the Extension

F&O Studio is tested at several levels: unit tests without an environment, checks that keep generated files and contracts in step, end-to-end scripts that drive the real server against a D365FO installation, security probes, and smoke tests inside a real VS Code. This page lists them, what each covers, and when to run it.

It is for contributors. If you only use F&O Studio and something fails, see [Troubleshooting](Troubleshooting) and [Report-a-Problem](Report-a-Problem).

## Before you start

- Build first: `npm run build` (see [Building-from-Source](Building-from-Source)).
- Most server tests need a D365FO installation with an active configuration (registry `CurrentMetadataConfig`) and a cross-reference database in SQL Server LocalDB.
- Write tests need a **custom model of your own**. Tests write only throw-away objects with an `Xvs` prefix (`XvsDast*`, `XvsGm*`, `XvsTest*`) and delete them again. Never point a write test at a standard object or a production environment.
- Some end-to-end scripts have the maintainer's demo project and model as defaults. Pass your own (`-Project`, `--project`, `--model`, `<model>` arguments) or edit the constants at the top of the script before you run it.
- Always run the server with a timeout. The scripts do; if you write your own, use `Process.WaitForExit(ms)` or a timer and never leave a stdio session waiting.

## Which tests to run

| You changed | Run |
| --- | --- |
| `core/` | `npm run test:core` |
| Server code | `npm run test:server`, `scripts/smoke-test.ps1`, `node scripts/security-probes.js` |
| A server refactoring that must not change behaviour | golden master before and after |
| A bridge action | `node scripts/check-bridge-actions.js` (part of `test:server`) |
| An agent tool | `node scripts/check-tools.js`, `node scripts/tool-regression.js` |
| Code view or formatter | `node scripts/source-test.js`, `node scripts/roundtrip.js` |
| Form preview | `node scripts/form-preview-test.js` |
| Report designer | `node scripts/report-designer-test.js`, `node scripts/report-test.js` |
| Wizards | `node scripts/scaffold-test.js` |
| Build with C# references | `node scripts/references-test.js`, `node scripts/dotnet-xpp-test.js` |
| Agents | `node scripts/build-agents.js --check` |
| Release notes | `node scripts/changelog.js --check` |
| UI wiring | `node scripts/run-smoke.js [suite ...]` |

## Unit tests (no environment)

### Core

```powershell
npm run test:core
```

Runs `node scripts/check-core.js` (no VS Code in `core/`; see [Core-Library](Core-Library)) and then `node --test` in `core/`. The tests use a fake `TokenProvider` and recorded HTTP responses in `core/test/fixtures` for deploy, a failed database sync, a test run, SQL credentials and the UDE check. No network.

### Server

```powershell
npm run test:server
```

Builds the server with `-Test`, runs the xUnit project in `test/server` (`dotnet test`), then `node scripts/check-bridge-actions.js`. The unit tests cover JSON escaping, the Microsoft Learn URL allow-list, label file IDs and languages, the write policy through the dispatcher (standard objects refused, reads never consult the policy, agent writes follow the scope and the checkpoint), the bridge registry against the contract, and typed form metadata. They compile against the D365FO assemblies, so the build needs `PackagesLocalDirectory\bin`.

### Offline checks the release runs

| Script | Checks |
| --- | --- |
| `node scripts/source-test.js` | code view splitting and the formatter on tricky X++: `@'...'` and `@"..."` verbatim strings, interfaces, tab-indented methods |
| `node scripts/form-preview-test.js` | form preview behaviour in headless Edge with a synthetic form (no server) |
| `node scripts/xpp-config-test.js` | configurations F&O Studio writes are readable by Visual Studio (offline checks; with a real configuration and FinOps tools, Visual Studio's own parser via `scripts/vs-config-probe.ps1`) |
| `node scripts/vs-tools-test.js` | detection of Visual Studio's FinOps tools |
| `node scripts/solution-test.js` | the solution helpers behind the project view |
| `node scripts/report-designer-test.js` | the report designer in headless Edge: edits by mouse and keyboard, save, resulting RDL |

## Contract and generated-file checks

| Script | Fails when |
| --- | --- |
| `node scripts/check-bridge-actions.js` | `src/bridgeContract.ts` and the server's registered actions differ, or the extension calls an action the server does not serve |
| `node scripts/check-tools.js <exe> <config>` | `tools/list` is not valid JSON or a tool lacks an object input schema |
| `node scripts/build-agents.js --check` | `agents/*` or the agent contributions in `package.json` are out of date |
| `node scripts/changelog.js --check` | `CHANGELOG.md` is out of date with `docs/FEATURES.md` |

The server also checks itself at start: it refuses to start when `server/Resources/Tools.json` and the registered tools differ.

## Server end-to-end tests

These start `server\bin\XppVsCode.Server.exe` over stdio with your configuration.

### Smoke test

```powershell
powershell -ExecutionPolicy Bypass -File scripts\smoke-test.ps1 -Project <your .rnrproj> -TimeoutSeconds 300
```

Sends `initialize`, `tools/list` and 16 read-only tool calls (environment, models, `CustTable`, `SalesFormLetter.construct`, `SalesStatus`, `CustVendTable`, the `CustParameters` form layout, references, labels, project items, validation, a type schema) and checks each result for expected text. All must PASS. Run it after every server change. Some expected texts name the maintainer's demo model and project items; adjust them for your own project.

### Security probes (DAST)

```powershell
node scripts/security-probes.js --model <your custom model>
```

Every probe must PASS after a server change. See [Security-Model](Security-Model) for what they cover. Probes against standard objects carry a payload the handler rejects before saving, so even a missing ownership check cannot change standard metadata.

### Golden master

For refactorings that must not change behaviour:

```powershell
node scripts\golden-master.js %TEMP%\gm-base.json
# ... make the change, rebuild ...
node scripts\golden-master.js %TEMP%\gm-after.json --compare %TEMP%\gm-base.json
```

It runs a fixed set of MCP methods, every bridge action, every listed tool (it fails when one is not exercised) and every element type, normalizes the responses and compares them. It must report IDENTICAL. Results that depend on the network, Git or the clock are compared by shape only. Writes go only to `XvsGm*` objects and a test label that is removed again.

### Feature scripts

| Script | Usage | Covers |
| --- | --- | --- |
| `tool-regression.js` | `node scripts/tool-regression.js [--project <rnrproj>] [--cases <json>] [--issue <regex>]` | agent tool cases from `scripts/tool-regression.json`, each with an expected regex |
| `cold-start-test.js` | `<exe> <config> [form] [runs]` | opening a form as the first request of fresh servers never races the metadata warm-up |
| `checkpoint-test.js` | `<exe> <config> <model>` | Copilot checkpoint and scope end to end: the MCP server changes one class inside a checkpoint and is refused another outside the scope; the extension's server lists and reverts |
| `scaffold-test.js` | `<exe> <config> <model>` | every wizard's elements are created, the model builds without errors or warnings in them, and everything is deleted |
| `write-test.js` | | code view save path and form extension calls (`XvsTest*` objects) |
| `roundtrip.js` | `<exe> <config> Type:Name ...` | real objects round-trip through `composeSource` and `splitSource` |
| `diag-test.js` | | compiler errors map to the right code view lines |
| `data-test.js` | `<config> <sqlServer> <database> [table]` | `xpp/data` and `table_data_shape`, with the cross-reference database standing in for AxDB |
| `trace-test.js` | `<exe> <config> <file.etl>` | `xpp/trace` and `xpp_analyze_trace` on a real trace |
| `report-test.js` | `<exe> <config> [report] [design] [outDir] [customModel]` | report metadata, rendering to PNG and PDF (needs the Report Viewer runtime) |
| `references-test.js` | | C# references are built and copied into the package `bin` like Visual Studio (needs MSBuild) |
| `dotnet-xpp-test.js` | `<exe> <config> <rnrproj>` | X++ calling C# and C# calling X++, built and cleaned up |

Helpers for debugging: `bridge-call.js`, `tool-call.js`, `source-shape.js`, `split-debug.js` (see [Bridge-Protocol](Bridge-Protocol)).

## Extension-host smoke tests

These run the extension in a VS Code downloaded by `@vscode/test-electron` (under `.vscode-test`), with other extensions disabled and a separate user data folder, so they do not touch your installed VS Code.

```powershell
$env:XPP_TEST_WORKSPACE = '<folder or .code-workspace of a test project>'   # optional
node scripts\run-smoke.js                 # every suite
node scripts\run-smoke.js goToSmoke reportSmoke
```

Suites in `test/`: `workflowSmoke`, `databaseSmoke`, `securitySmoke`, `productivitySmoke`, `projectSmoke`, `solutionSmoke`, `definitionSmoke`, `goToSmoke`, `codeIntelSmoke`, `historySmoke`, `dragDropSmoke`, `debugAdapterSmoke`, `reportSmoke`. Each writes its checks to a JSON file; `run-smoke.js` prints `PASS` or `FAIL` per check and exits with 1 when any fail. A single suite can also run with `node test/runInDownloadedCode.js test/<suite>.js`.

`test/commandSweep.js` runs every contributed command in a real extension host: without arguments as from the Command Palette, with tree items as from context menus, and with a designer open. Prompts are cancelled by default (`XPP_SWEEP_ANSWER=cancel`, or `first` for safe commands). It records errors, messages, opened panels, URLs, files written in the custom model, time and timeouts. Run it with `node scripts/run-smoke.js commandSweep`.

## Review records

Findings from architecture reviews, static analysis, the security probes and end-to-end trials, with their status, are kept in [docs/review-findings.md](https://github.com/nazmolla/xpp-vscode/blob/main/docs/review-findings.md).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Smoke test prints `TIMEOUT` | The server did not answer within `-TimeoutSeconds` (first metadata load is slow) | Raise the timeout; check stderr in the output |
| A smoke check fails on expected text | The default project or model is not yours | Pass `-Project` and adjust the expected texts |
| Golden master reports differences you did not intend | Your change altered behaviour | Fix the change, or confirm and record the intended difference |
| `run-smoke.js` says "no results" for a suite | VS Code could not start or the suite crashed | Run that suite alone with `test/runInDownloadedCode.js` and read its output |
| `test:server` fails to build | `PackagesLocalDirectory\bin` not found | See [Building-from-Source](Building-from-Source) |

## Related

- [Building-from-Source](Building-from-Source)
- [Release-Process](Release-Process)
- [Security-Model](Security-Model)
- [Bridge-Protocol](Bridge-Protocol)
- [Metadata-Server](Metadata-Server)
