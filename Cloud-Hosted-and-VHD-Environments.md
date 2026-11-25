# Cloud-Hosted and VHD Environments

On a cloud-hosted environment (a VM deployed from Lifecycle Services into your Azure subscription) or a VHD environment (the downloadable virtual machine), Finance and Operations runs on the same machine as VS Code: PackagesLocalDirectory, the AOS (IIS or IIS Express), the batch service and the AxDB database are all local. F&O Studio finds them on its own. There is no connection step, no download and no sign-in for the metadata. This is the setup Visual Studio has always used on these machines.

## When to use it

- You develop on a cloud-hosted or VHD environment and want to use VS Code (with or next to Visual Studio).
- You want to build into PackagesLocalDirectory, synchronize the local AxDB and debug the local AOS from VS Code.

For unified developer environments (UDE), use [Connect to Environment](Connect-to-Environment) instead.

## Before you start

| Requirement | Why |
|---|---|
| A machine with PackagesLocalDirectory and the AOS, as set up by Microsoft | F&O Studio finds them from Visual Studio's Dynamics 365 options, the batch service and the AOS `web.config`. |
| VS Code running as administrator | As with Visual Studio on these machines: building writes into PackagesLocalDirectory, and Synchronize Database and the AOS restart need administrator rights. |
| The C# extension (for debugging only) | The debugger attaches to the local AOS with its .NET debugger. F&O Studio offers to install it. |

No `xpp.environmentUrl` is needed. Leave it empty on these machines unless you also work with a UDE.

## How to use it

1. Open VS Code as administrator on the VM.
2. Open a folder (for example the folder of your `.rnrproj` project), or just open the Dynamics 365 view.
3. F&O Studio finds the local AOS. The status bar shows the machine name as the environment name, and its tooltip says "Cloud-hosted or VHD environment (local AOS and PackagesLocalDirectory)".
4. Work as usual: [Application Explorer](Application-Explorer), [D365FO Projects](D365FO-Projects), designers and code, [Build Project and Model](Build-Project-and-Model).
5. After a successful build, the running AOS hosts are restarted so they load the new build (see [Restart after build](#restart-after-build)).
6. Synchronize the database with **F&O Studio: Synchronize Database** (or **Synchronize Table(s) with the Database** for your tables). See [Synchronize Database](Synchronize-Database).
7. Debug with **Launch Debugger**: it attaches to the local AOS. See [Debugging on Cloud-Hosted](Debugging-on-Cloud-Hosted).

### What differs from a unified developer environment

| Area | Cloud-hosted and VHD | Unified developer environment |
|---|---|---|
| Setup | None; found automatically | [Connect to Environment](Connect-to-Environment) |
| Custom metadata folder | PackagesLocalDirectory itself (your models sit next to Microsoft's) | A separate `C:\CustomXppMetadata...` folder |
| Build | Into PackagesLocalDirectory; running AOS hosts are restarted | Into the custom folder; then deploy |
| Deploy Models to Environment | Not needed: "your models run on the local AOS once they are built, so there is nothing to deploy." | Through Dataverse ([Deploy to Environment](Deploy-to-Environment)) |
| Synchronize Database | `SyncEngine.exe` full sync of the local AxDB | Through Dataverse |
| Run Tests | Not available ("Tests run through Dataverse, which only unified developer environments have. On a cloud-hosted or VHD environment, run them from Visual Studio on the VM.") | [Run Tests](Run-Tests) |
| Database access | Local AxDB with Windows authentication | Temporary credentials ([Database Access](Database-Access)) |
| Debugger | Attaches to the local AOS (preview, C# extension) | DebuggerProxy to the cloud AOS |
| Version Drift Guard, Clean Up Old Application Versions…, `(pac)` commands | Hidden | Available |

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.build.restartLocalAos` | `true` | After a successful build, restart the AOS hosts that are running (IIS Express or the AOS application pool in IIS, and the batch service) so they load the new build. Not used on UDEs. |
| `xpp.financeAndOperationsUrl` | empty | Web client URL for Open in Browser and Open Table Browser when the configuration has none. |
| `xpp.trace.manifestFolder` | empty | Folder with the trace event manifests for [Analyze Trace](Analyze-Trace); empty searches `PackagesLocalDirectory\bin\Monitoring`, `AosService\WebRoot\Monitoring` and the registered trace providers. |

## How it works

Discovery is in the core library: [core/src/environment/localAos.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/environment/localAos.ts) and [core/src/environment/discovery.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/environment/discovery.ts).

### When the local AOS is used

F&O Studio first looks for the selected UDE's configuration, then for the machine-wide configuration in the registry (`HKCU\Software\Microsoft\Dynamics\AX7\Development\Configurations`, value `CurrentMetadataConfig`). On cloud-hosted environments that value may name Visual Studio's `DefaultConfig.xml` rather than an `XPPConfig` JSON file; only an existing `.json` file is used. If neither gives a configuration, the local AOS is used.

### Finding PackagesLocalDirectory and the AOS

Nothing assumes a drive letter. F&O Studio reads, in this order:

1. Visual Studio's Dynamics 365 options: `Documents\Visual Studio Dynamics 365\DynamicsDevConfig.xml` (the Documents folder is read from the user's shell folders), then the machine default named in `HKLM\SOFTWARE\Microsoft\Dynamics\AX\Development`, value `DefaultConfig`. From these it takes `WebRoleDeploymentFolder`, `RuntimeHostType` (default `IIS`) and `AosWebsiteName` (default `AOSService`).
2. The AOS `web.config`: next to the web role folder, or the configuration the batch service runs with (the `-service` argument of `HKLM\SYSTEM\CurrentControlSet\Services\DynamicsAxBatch`, value `ImagePath`).
3. PackagesLocalDirectory: the first of the `web.config` settings `Aos.PackageDirectory` and `Common.BinDir`, or the folder two levels above `DefaultConfig`, that contains `bin\xppc.exe`.

If no folder with `bin\xppc.exe` is found, the machine has no local AOS (for example a workstation used with a UDE).

### The configuration F&O Studio writes

Cloud-hosted and VHD machines have no `XPPConfig` file, so F&O Studio writes one into its own extension storage, named `<machine name>.json`:

```json
{
    "FrameworkDirectory": "K:\\AosService\\PackagesLocalDirectory",
    "ModelStoreFolder": "K:\\AosService\\PackagesLocalDirectory",
    "ReferencePackagesPaths": [ "K:\\AosService\\PackagesLocalDirectory" ],
    "DatabaseServer": "<DataAccess.DbServer, else localhost>",
    "BusinessDatabaseName": "<DataAccess.Database, else AxDB>",
    "CrossReferencesDbServerName": "<same as DatabaseServer>",
    "CrossReferencesDatabaseName": "DYNAMICSXREFDB",
    "CloudInstanceURL": "<Infrastructure.HostUrl>"
}
```

The values in angle brackets come from the AOS `web.config`. The drive in the example is only an example. The file is rewritten only when its content changes. Because it has no `RuntimePackagesDirectory` and no `RuntimeHostType` 4, F&O Studio and its metadata server treat it as a local environment. This file is not registered in the registry, so Visual Studio's own configuration is not touched.

### Restart after build

After a successful build, F&O Studio does what Visual Studio does, so the AOS loads the new assemblies:

1. If the debugger is attached to the AOS, it detaches first (the build output says so; start debugging again when the AOS is back).
2. Each running `iisexpress.exe` is stopped and started again with its own command line.
3. The AOS site's application pool in IIS is recycled (found with `appcmd.exe`), when it has worker processes.
4. If the batch service `DynamicsAxBatch` is running, its process is ended and the service is started again. Batch tasks that were running are cut off.

Hosts that are not running are left alone. A failed step does not stop the others; the build output shows "Run VS Code as administrator, as Visual Studio must be on this environment." when access was denied, and "Warning: the AOS may still run the previous build until it is restarted." when a step failed. Turn this off with `xpp.build.restartLocalAos`.

### Synchronize Database

On a local environment, **Synchronize Database** runs a full synchronization as a visible task:

```text
SyncEngine.exe -syncmode=fullall -metadatabinaries=<PackagesLocalDirectory>
  -connect="Data Source=<server>;Initial Catalog=<AxDB>;Integrated Security=True;Enlist=True;Application Name=SyncEngine"
  -fallbacktonative=False
```

## Limitations

- Cloud-hosted environments use the same code path as VHD environments but have not been tested yet (see [FEATURES](https://github.com/nazmolla/xpp-vscode/blob/main/docs/FEATURES.md)).
- The debugger on these environments is a preview and needs the C# extension.
- Tests (SysTest) do not run from F&O Studio here; use Visual Studio on the VM.
- Your models are in PackagesLocalDirectory together with Microsoft's, as on any cloud-hosted or VHD environment.
- The `(pac)` commands, deploy, version drift and version clean-up are UDE features and are hidden.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "No active D365FO configuration found. Connect to a unified developer environment first, or work on a cloud-hosted or VHD environment (AosService\PackagesLocalDirectory)." | No PackagesLocalDirectory with `bin\xppc.exe` was found from Visual Studio's options, the batch service or the `web.config` | Check that the AOS is installed and that Visual Studio's Dynamics 365 options or the batch service point to it. |
| The status bar shows a UDE name instead of the machine | `xpp.environmentUrl` or the registry names a UDE configuration that exists on this VM | Clear `xpp.environmentUrl`; use **Select Environment…** > **Use the Default Environment**. |
| Build output: "...FAILED. ... Run VS Code as administrator..." | Restarting IIS or the batch service needs administrator rights | Start VS Code as administrator. |
| "SyncEngine failed (exit n). It needs VS Code running as administrator; see the terminal output." | Synchronization needs administrator rights, or a sync error | Run VS Code as administrator; read the task's terminal output. |
| "IIS is not installed on this machine (appcmd.exe not found)..." when debugging | The AOS runs in IIS Express but Visual Studio's option says IIS | Set **Runtime host type** to IISExpress in Visual Studio's Dynamics 365 options. |
| Tests are not offered | Tests need Dataverse, which only UDEs have | Run them from Visual Studio on the VM. |

## Related

- [Connect to Environment](Connect-to-Environment)
- [Select Environment](Select-Environment)
- [Build Project and Model](Build-Project-and-Model)
- [Synchronize Database](Synchronize-Database)
- [Debugging on Cloud-Hosted](Debugging-on-Cloud-Hosted)
- [Database Access](Database-Access)
- [Visual Studio Side by Side](Visual-Studio-Side-by-Side)
- [Compared with Visual Studio](Compared-with-Visual-Studio)
