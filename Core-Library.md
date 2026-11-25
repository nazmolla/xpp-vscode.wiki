# Core Library

`@fno-studio/core` is F&O Studio's library for cloud operations on Dynamics 365 Finance and Operations unified developer environments (UDE), without VS Code. It holds the Dataverse client, deploy and database sync, SysTest runs, just-in-time SQL credentials, the data client, environment discovery, the UDE connection check and setup, and deployed-versus-built staleness. The F&O Studio extension uses it, and so can other hosts such as a command-line plugin.

It lives in the `core/` folder of the repository and builds to `core/dist` (JavaScript and `.d.ts`). It runs on Windows with Node 20 or later.

## When to use it

- You work on F&O Studio and change deploy, sync, tests, database credentials or environment setup. That code belongs in core, not in `src/`.
- You build another host (a CLI, an agent plugin) that needs the same cloud operations and wants to reuse them.

If you only use the extension, you do not need this page. See [Deploy-to-Environment](Deploy-to-Environment), [Run-Tests](Run-Tests) and [Database-Access](Database-Access) instead.

## Design: the host supplies everything interactive

The core never signs in, shows UI or reads settings. The host passes these in ([core/src/host.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/host.ts)):

| Interface | Shape | VS Code host implementation |
| --- | --- | --- |
| `TokenProvider` | `getToken(resource, { interactive }): Promise<string \| undefined>`; scope `<resource>/.default` | `dataverseTokens` in [src/ude.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/ude.ts): VS Code's Microsoft account, interactive or silent |
| `Log` | `line(text)` | an output channel |
| `Progress` | `report(message)` | a progress notification |
| `AbortSignal` | standard | `abortSignalOf` / `withAbortSignal` in [src/coreHost.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/coreHost.ts) turn a `CancellationToken` into one |
| settings | plain option objects | read by the extension from `xpp.*` settings and passed in |

`OperationOptions` (`log`, `progress`, `signal`) is the common option bag of long-running operations. `onAbort(signal, listener)` runs a listener when a signal aborts (on the next tick when it already has, as a VS Code cancellation token does).

The no-VS Code rule is enforced by `node scripts/check-core.js`. It fails when a file in `core/src`, `core/dist` or `core/test` imports `vscode` or `@vscode/*`, when a relative import reaches outside `core/`, when `core/package.json` has a VS Code dependency or `engines.vscode`, and when `core/tsconfig.json` does not limit `compilerOptions.types` to `["node"]`. The compiler alone cannot catch it, because `vscode` resolves through the root `node_modules/@types`.

## Modules

`core/src/index.ts` re-exports every module:

| Module | Main exports | What it does |
| --- | --- | --- |
| `host.ts` | `TokenProvider`, `Log`, `Progress`, `OperationOptions`, `onAbort` | Host contract |
| `http.ts` | `httpFetch` | `fetch` wrapper used by every request |
| `dataverse.ts` | `Dataverse`, `normalizeDataverseUrl`, `validateDataverseUrl`, `resolveDataverseUrl` | Dataverse Web API client (`/api/data/v9.2`) of one org |
| `packages.ts` | `packageFolders` | Package folders of a metadata store |
| `deploy.ts` | `deployPackages`, `syncDatabase`, `builtPackages`, `ensureErpLinked`, `waitForJob`, `zipPackage`, `moduleDefinition` | Deploy and database sync |
| `tests.ts` | `runTests`, `discoverTests`, `buildTestSuite`, `parseTrx`, `summarizeTests` | SysTest runs on the cloud runtime |
| `data/credentials.ts` | `requestSqlCredentials`, `isExpired`, `publicAddress`, `validateAddressRange` | Just-in-time SQL credentials |
| `data/client.ts` | `DataClient`, `readOnlyQuery`, `formatResultSet`, `connectionOf` | Business data through F&O Studio's server |
| `data/insights.ts` | `Insights` | Queries behind [Database-Performance-Insights](Database-Performance-Insights) |
| `environment/discovery.ts` | `loadEnvironment`, `listEnvironments`, `findEnvironment`, `dynamics365Folder`, `orgName` | XPPConfig and registry discovery |
| `environment/config.ts` | `templateConfiguration`, `completeConfiguration`, `repairGeneratedConfiguration(s)` | Writing configurations Visual Studio can read |
| `environment/ude.ts` | `checkUdeConnection`, `readUdeEnvironment`, `getAssetDownloadUrl`, `ClientAssets` | UDE details and download URLs |
| `environment/setup.ts` | `runUdeSetup`, `SetupPhases` | Full **Connect to Environment** setup |
| `environment/localAos.ts` | `discoverLocalAos`, `restartLocalAos`, `aosHostProcesses` | The local AOS on cloud-hosted and VHD environments |
| `environment/deployState.ts` | `deployStaleness`, `staleDeployMessage`, `deployStateKey` | Built versus deployed |

## Dataverse client

`Dataverse.connect(environmentUrl, tokens)` accepts a Dataverse URL or a UDE's Finance and Operations URL. For an `*.operations.dynamics.com` host, `resolveDataverseUrl` looks up the same org name in the regional Dataverse hosts (`crm`, `crm2` and so on) with DNS. It then asks the `TokenProvider` for a token for the org URL, interactively.

`validateDataverseUrl` refuses portal URLs (`powerplatform.microsoft.com`, `powerapps.com`) with a message telling you to copy the environment URL from the Power Platform admin center.

The client has `send`, `json` and `action(name, parameters)` (an unbound Dataverse action). Errors carry the Dataverse error message.

```js
const { Dataverse } = require('@fno-studio/core');
const dv = await Dataverse.connect('https://yourorg.crm.dynamics.com', tokens);
const details = await dv.action('RetrieveFinanceAndOperationsIntegrationDetails', {});
```

## Deploy and database sync

[core/src/deploy.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/deploy.ts) deploys locally built packages the way Visual Studio does. Nothing is recompiled: the package folder from your custom metadata store goes up as built, with the PDBs the build converted to portable ones.

```mermaid
sequenceDiagram
    participant H as Host
    participant C as core deploy.ts
    participant D as Dataverse
    H->>C: deployPackages(dv, builtPackages(store), 'Module')
    C->>D: ensureErpLinked
    loop each package
        C->>C: zip <package>/... + fnomoduledefinition.json
        C->>D: POST msprov_fnopackages
        C->>D: PATCH msprov_packagepayload (zip)
    end
    C->>D: msprov_deploypackagetofinopsasync
    C->>D: poll asyncoperations (waitForJob)
    D-->>H: done or failure message
```

- `DbSync` is `None`, `Module` or `Full`. Module sync passes the deployed modules in `msprov_dbsyncvalue`.
- `syncDatabase(dv, 'Full' | 'Module', modules)` runs `msprov_dbsynctofinopsasync` without a deploy.
- `waitForJob` polls the system job (15 seconds by default, `pollIntervalMs`) and throws with the server's message when the job fails.
- `ensureErpLinked` fails early when the org cannot take Finance and Operations packages (not a UDE).

The extension never uses `pac package compile` for deploy, because it recompiles a scaffolded copy with pac's own SDK; your local build and its portable PDBs would never reach the environment.

## SysTest runs

`runTests(request, options)` in [core/src/tests.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/tests.ts) works like Visual Studio's Test Explorer on a UDE:

1. `discoverTests` reads the test classes through an `ObjectReader` (anything that answers the bridge action `read_object`, normally F&O Studio's server). Test classes must extend `SysTestCase` and test methods must be public and start with `test` or carry `[SysTestMethod]`.
2. `buildTestSuite` writes a test suite (`.tsx`) pointing at `<runtime root>\<model>\bin\Dynamics.AX.<model>.dll`.
3. The suite goes to Dataverse (`msprov_unittestsuites`, config uploaded with `PATCH`) and runs with `msprov_unittestexecutiononfinopsasync`.
4. The `.trx` result is downloaded, unzipped and parsed (`parseTrx`); `summarizeTests` writes a summary with one line per test and, for failures, its Infolog.

Tests run the code last deployed to the environment, not your local build. The host can use `deployStaleness` to warn when the build is newer.

## Database credentials and queries

`requestSqlCredentials(dataverse, { addresses, reason, role })` calls the Dataverse action `msprov_getfinopssqljitaccessasync` with `sqljitclientipaddress`, `sqljitreason` and `sqljitrole`. The role is `Reader` unless `Writer` is asked for explicitly. The result has user, password, role and expiration; `isExpired` checks it. `publicAddress` finds this machine's public address and `validateAddressRange` checks what you type.

The core never stores credentials. The VS Code host keeps them in secret storage per environment.

`DataClient` sends business data requests through a `DataTransport` (`data(action, body, timeoutMs)`), which in VS Code is the extension's server process (`xpp/data`). `connectionOf(target)` builds the connection that travels with each request: SQL credentials for a UDE, Windows authentication for a local AxDB. The server never stores or logs it.

`readOnlyQuery(client, target, { sql, maxRows }, { noAccessMessage })` is the agent's query path: 50 rows by default, 500 at most, output capped at 20,000 characters, tab-separated rows (RecIds arrive as text, so they stay exact).

Never start the server used as an MCP server with `--allow-data`. Business data is only for the host's own server process.

## Environment discovery and setup

`loadEnvironment(dataverseUrl?, options)` returns an `XppEnvironment`: the configuration file, `frameworkDirectory`, `binDirectory`, `referencePackagesPaths`, `modelStoreFolder`, runtime packages folder, cross-reference database, business database, application version, web client URL and Dataverse URL. Without a URL it reads the registry's `CurrentMetadataConfig`. Cloud-hosted and VHD environments have no XPPConfig; pass `localConfigFolder` to find them.

`listEnvironments()` returns the newest configuration of each environment in `%LOCALAPPDATA%\Microsoft\Dynamics365\XPPConfig` (an application update leaves the old one).

`checkUdeConnection(dataverseUrl, tokens, log)` checks the connection and logs what it finds.

`runUdeSetup(dataverseUrl, options)` is **Connect to Environment**. Its phases (`SetupPhases`):

| Phase | Label |
| --- | --- |
| `signIn` | Sign in to Dataverse |
| `sql` | Check SQL Server LocalDB |
| `download` | Download metadata and tools |
| `extract` | Extract PackagesLocalDirectory |
| `restore` | Restore cross-reference database |
| `configure` | Configure this machine |

It needs `tokens`, `serverExe` (F&O Studio's server, which checks LocalDB and restores the cross-reference database with `--sql-check` and `--restore-xref`), a `SetupProgress` that receives the phase with each message, an optional `signal`, and optionally the active environment so the new configuration keeps the same custom metadata folder. It returns the new configuration file. See [Connect-to-Environment](Connect-to-Environment).

`config.ts` writes every member of Power Platform Tools' configuration template. Visual Studio reads configurations with a strict serializer and silently drops a file that lacks a required member; `repairGeneratedConfigurations` fixes files written by older versions.

## Build, test and pack

From `core/`:

```
npm run build        # tsc: dist/*.js and dist/*.d.ts
npm test             # node --test: fake TokenProvider, recorded HTTP responses (test/fixtures)
npm pack             # fno-studio-core-<version>.tgz, for a consumer outside this repository
```

From the repository root, `npm run compile` builds core before the extension, and `npm run test:core` runs `check-core.js` and then core's tests. The release build runs `npm run test:core`.

The tests in `core/test` use a fake `TokenProvider` (`helpers.js`) and recorded HTTP responses in `core/test/fixtures` (deploy, failed database sync, test run, SQL credentials, UDE check). They make no network calls.

## Using it from another host

```js
const { Dataverse, builtPackages, deployPackages } = require('@fno-studio/core');

const tokens = {
    async getToken(resource, { interactive }) {
        // Return an access token for `${resource}/.default`, from your own sign-in.
    },
};
const dv = await Dataverse.connect('https://yourorg.crm.dynamics.com', tokens);
await deployPackages(dv, await builtPackages(modelStoreFolder), 'Module', { log: { line: console.log } });
```

Database queries need F&O Studio's server (`XppVsCode.Server.exe`), started by your host with `--allow-data`. The release publishes the server on its own as `fno-studio-server-X.Y.Z.zip` for this purpose (see [Release-Process](Release-Process) and [MCP-Server-Outside-VS-Code](MCP-Server-Outside-VS-Code)).

## Limitations

- Windows only (`"os": ["win32"]` in `core/package.json`).
- The UDE setup service is undocumented by Microsoft; F&O Studio ships it as experimental, with the manual steps as fallback.
- The debugger's source mapping is still in the extension (`src/debug.ts`), not in core.

## Related

- [Architecture](Architecture)
- [Extension-Internals](Extension-Internals)
- [Sign-In-and-Authentication](Sign-In-and-Authentication)
- [Deploy-to-Environment](Deploy-to-Environment)
- [Synchronize-Database](Synchronize-Database)
- [Run-Tests](Run-Tests)
- [Database-Access](Database-Access)
- [Connect-to-Environment](Connect-to-Environment)
