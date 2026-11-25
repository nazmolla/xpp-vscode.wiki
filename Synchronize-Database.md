# Synchronize Database

Database synchronization creates and changes the SQL tables, views and indexes of the business database so that they
match your tables, views and data entities. F&O Studio synchronizes the database the way each environment type needs:
on a unified developer environment (UDE) through the environment's Dataverse (alone or as part of a deploy), on
cloud-hosted and VHD environments with Microsoft's SyncEngine against the local AxDB. This replaces Visual Studio's
**Dynamics 365 > Synchronize database** and the sync option of a deploy.

## When to use it

- After you added or changed tables, fields, indexes, views or data entities, and deployed (UDE) or built
  (cloud-hosted/VHD) them.
- When the web client shows errors about missing tables or fields after a change.
- On cloud-hosted and VHD environments, to synchronize only a few tables quickly with **Synchronize Table(s) with the Database**.

## Before you start

| Environment | What you need |
|---|---|
| Unified developer environment | The environment selected in this window and signed in ([Connect to Environment](Connect-to-Environment), [Sign In and Authentication](Sign-In-and-Authentication)). The code you want synchronized must be deployed: the environment synchronizes from its deployed metadata. |
| Cloud-hosted or VHD | VS Code running as administrator (SyncEngine needs it). The configuration names the database server and business database (the full sync falls back to `localhost` and `AxDB`; **Synchronize Table(s) with the Database** needs both in the configuration). The model must be built. |

## How to use it

### On a unified developer environment

#### Sync together with a deploy

When you run [Deploy to Environment](Deploy-to-Environment), pick the **Database sync after deploy**:

- **None**: no sync;
- **Module**: synchronizes the tables of the deployed packages;
- **Full**: synchronizes the whole database (slow).

This is the usual way: one system job deploys and synchronizes.

#### Sync without a deploy

1. Run **F&O Studio: Synchronize Database** from the command palette, or click **Deploy > Synchronize Database** in the
   **Dynamics 365** view.
2. Pick the kind in **Database synchronization**:
   - **Full**: the whole database;
   - **Module**: only the modules you name.
3. For **Module**, enter the modules in **Modules to synchronize** as a comma-separated list. The project's model is
   filled in.
4. The **X++ Deploy** output opens:

   ```text
   Synchronizing the database (Module: ContosoExtensions)…
   Database sync started (system job <id>).
     database sync: <status>
     database sync: <status>
   Database synchronized.
   ```

5. Click **Cancel** on the notification to stop waiting; the sync keeps running on the environment.

### On a cloud-hosted or VHD environment

#### Full sync

Run **F&O Studio: Synchronize Database** from the command palette. There are no questions: F&O Studio runs SyncEngine
for a full synchronization of the local business database in a task terminal named **Synchronize database**, where you
see SyncEngine's output. (In the **Dynamics 365** view the **Synchronize Database** entry is shown on UDEs only; use the
command palette or the task on a VM.)

#### Synchronize Tables

To synchronize only some tables, which is much faster:

1. In the **Application Explorer** or the **D365FO Project** view, select one or more tables, right-click and choose
   **Synchronize Table(s) with the Database**. Or click **Deploy > Synchronize Tables…** in the **Dynamics 365** view and
   pick a table.
2. A notification "Synchronizing <tables>…" runs SyncEngine for those tables only.
3. The first line of the result shows as a message ("Synchronized <tables>." or "Synchronization FAILED (exit N) for
   <tables>."); the full SyncEngine output is in the **X++** output.

The context menu entry is shown on cloud-hosted and VHD environments only. On a UDE the command answers "Unified
developer environments synchronize the database when the package is deployed; there is no local database to
synchronize."

### As a task

```json
{ "label": "X++: sync module", "type": "xpp", "action": "syncDatabase", "mode": "Module", "modules": "ContosoExtensions" }
```

On a UDE `mode` defaults to `Full` and `modules` to the project's model; on cloud-hosted and VHD environments the task
always runs a full SyncEngine sync. See [Build Tasks](Build-Tasks).

### With Copilot

The agent tool `xpp_build` accepts `syncDatabase: true`: after a successful build it runs a full SyncEngine sync where a
local database exists. On a UDE it does not sync and says that the database is synchronized when the package is
deployed. A failed build skips the sync. See [Agent Tools: Build and Data](Agent-Tools-Build-and-Data).

## Options and settings

There are no sync settings. The database server and business database come from the active configuration.

## How it works

### Unified developer environment

[src/pac.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/pac.ts) (`PacCommands.syncDatabase`) asks for the
kind and modules and calls `syncDatabase` in
[core/src/deploy.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/deploy.ts):

1. Checks that the org has the solution `msprov_fnouploadersolution` (a Finance and Operations environment).
2. Calls the Dataverse action `msprov_dbsynctofinopsasync` with `dbsynckind` (Full 1, Module 2) and `dbsyncargument`
   (`{"Modules":["ContosoExtensions"]}` for Module, empty for Full).
3. Polls the returned system job (`asyncoperations`) every 15 seconds, for at most 4 hours, and writes each new status.
   The sync succeeds when the job completes with status Succeeded; otherwise it fails with the environment's message.

During a deploy, the same sync kind is set on each package record (`msprov_dbsyncoptions`, `msprov_dbsyncvalue`) and in
`fnomoduledefinition.json`, and the environment synchronizes as part of the deploy job. See
[Deploy to Environment](Deploy-to-Environment).

### Cloud-hosted and VHD

Full sync (command, task, and `xpp_build` with `syncDatabase`):

```text
SyncEngine.exe -syncmode=fullall
               -metadatabinaries=<PackagesLocalDirectory>
               -connect="Data Source=<server>;Initial Catalog=<AxDB>;Integrated Security=True;Enlist=True;Application Name=SyncEngine"
               -fallbacktonative=False
```

The command runs it as a VS Code task without a shell, so the connection string reaches SyncEngine as one argument.

Synchronize Tables runs in the metadata server (bridge action `sync_tables`, `BuildService.SyncTablesJson` in
[server/Ported/MetaModel/BuildService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/BuildService.cs)).
The table names are checked against the metadata first, then:

```text
SyncEngine.exe -syncmode=partiallist -synclist=<Table1,Table2> -metadatabinaries=<PackagesLocalDirectory>
               -connect="<same connection string>" -fallbacktonative=False
```

## Limitations

- UDE: the environment synchronizes its deployed metadata. A build that is not deployed is not synchronized.
- UDE: there is no table-level sync; the smallest unit is a module.
- Cloud-hosted and VHD: the command always runs a full sync; the `mode` and `modules` of the task are not used there.
  Use **Synchronize Table(s) with the Database** for a partial sync.
- Cancelling a UDE sync only stops waiting.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "SyncEngine failed (exit N). It needs VS Code running as administrator; see the terminal output." | Full sync on a VM without administrator rights, or a sync error. | Run VS Code as administrator; read the terminal output. |
| "Synchronization FAILED (exit N) for ..." | SyncEngine failed for the tables. | Read the **X++** output. |
| "Pass existing table names." | A table name was not found in the metadata. | Pick existing tables. |
| "The configuration names no database server/business database." | The configuration lacks the database. | Check the configuration ([Select Environment](Select-Environment)). |
| "Unified developer environments synchronize the database when the package is deployed; ..." | **Synchronize Table(s) with the Database** on a UDE. | Deploy with a Module sync, or run **Synchronize Database**. |
| "The database sync ended with status <status>: <message>" | The environment's sync failed. | Read the message; fix the table or entity and deploy again. |
| "The database sync did not start: Dataverse returned no system job." | The action returned no job. | Try again; check the environment in the Power Platform admin center. |

## Related

- [Deploy to Environment](Deploy-to-Environment)
- [Build Tasks](Build-Tasks)
- [Build Project and Model](Build-Project-and-Model)
- [Cloud-Hosted and VHD Environments](Cloud-Hosted-and-VHD-Environments)
- [Database Access](Database-Access)
- [Scenario: Extend a Standard Form and Table](Scenario-Extend-a-Standard-Form-and-Table)
