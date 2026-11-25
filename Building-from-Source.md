# Building from Source

## Prerequisites

- Windows, Node.js 20+, .NET Framework 4.8 developer pack, MSBuild (Visual Studio Build Tools or the .NET SDK).
- A D365FO installation on the machine (a connected UDE or a cloud-hosted/VHD environment). The server compiles against the D365FO assemblies in `PackagesLocalDirectory\bin`; they are never committed or redistributed.

## Build

```powershell
npm install
npm run build        # build:server + compile (core/ first, then the extension)
```

`scripts/build-server.ps1` finds `PackagesLocalDirectory\bin` from the active configuration and passes it to MSBuild as `D365BinPath`.

Press `F5` in VS Code to run the extension in an Extension Development Host.

## Tests

| Command | What it checks |
| --- | --- |
| `npm run test:core` | Core has no `vscode` import; core unit tests with recorded HTTP responses |
| `scripts/smoke-test.ps1` | Starts the server with a test project and runs read-only tool calls; all must pass after every server change |
| `node scripts/security-probes.js` | Ownership, path traversal, SQL, regex, URL allow-list and protocol probes |
| `node scripts/check-bridge-actions.js` | `src/bridgeContract.ts` matches the registered bridge actions |
| `node scripts/build-agents.js --check` | Generated agent files are up to date |
| `node scripts/golden-master.js <out> [--compare <base>]` | Refactorings: every bridge action, tool, MCP method and element type gives the same result |
| `node scripts/run-smoke.js [suite]` | Extension-host smoke tests |
| `node scripts/source-test.js`, `scripts/roundtrip.js` | Code view parsing and round-trip |
| `node scripts/scaffold-test.js <exe> <config> <model>` | Every wizard's output compiles without warnings |

## Conventions

- Metadata changes go through the metadata API, never AOT XML by hand.
- No Visual Studio assemblies in `server/`; no Microsoft DLLs in `server/bin` or the VSIX.
- Keep agent tool output bounded.
- New bridge actions: register once in `RegisterActions` with the right write kind, and add to `src/bridgeContract.ts`.
- New agent tools: register in `ToolRouter.RegisterTools` and describe in `server/Resources/Tools.json`.
- Agents: edit `scripts/agent-definitions.js`, then `npm run agents`.
- `CHANGELOG.md` is generated from the *What's new* sections of `docs/FEATURES.md` (`npm run changelog`).

## Releases

Releases are tags `vX.Y.Z` matching `package.json`. `.github/workflows/release.yml` restores Microsoft's compiler package from a private feed, builds and tests the server, checks that no Microsoft DLL is shipped, packages the VSIX and the standalone server zip, and creates the GitHub release with notes from *What's new*.

## Contributing

Open an issue first for anything large. Pull requests are reviewed before merging. Use the [issue templates](https://github.com/nazmolla/xpp-vscode/issues/new/choose).
