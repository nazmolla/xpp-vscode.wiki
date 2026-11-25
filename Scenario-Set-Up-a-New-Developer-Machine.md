# Scenario: Set Up a New Developer Machine

This walkthrough is for a D365FO developer who joins a project and gets a new Windows machine with VS Code. At the end
you have the environment's metadata and cross-reference database on the machine, the team's code linked and built,
a project open, database access, and Copilot ready to work on your models. No Visual Studio is needed.

## The situation

You join a team that builds the `ContosoExtensions` model. The team works on unified developer environments (UDE).
Your UDE is provisioned in the Power Platform admin center, and its Dataverse URL is
`https://yourorg.crm.dynamics.com`. The team's code is in an Azure DevOps Git repository that holds the
`ContosoExtensions` package and a project `ContosoExtensions.rnrproj`.

On your first day you want to:

1. get the metadata and the cross-reference database of your UDE on the machine;
2. get the team's package linked into your metadata folder and built;
3. open the team's project, build it, and look at real data;
4. let Copilot help, with the team's rules.

If you work on a cloud-hosted or VHD environment instead, skip phase 2: F&O Studio uses the local
PackagesLocalDirectory, AOS and AxDB without a connection step (see
[Cloud-Hosted-and-VHD-Environments](Cloud-Hosted-and-VHD-Environments)).

## What you need

| Need | Why |
| --- | --- |
| Windows, VS Code 1.101 or later | F&O Studio is Windows only. |
| F&O Studio from the VS Code Marketplace | The extension. |
| SQL Server LocalDB | The cross-reference database is restored into `(LocalDB)\MSSQLLocalDB`. |
| At least 16 GB free disk space on the drive of `%LOCALAPPDATA%` | Connect to Environment refuses to start with less. |
| A Microsoft account that can sign in to the UDE's Dataverse | Sign-in uses VS Code's Microsoft account. |
| Git and access to the team repository | Open Team Repository clones through VS Code's Git extension. |
| GitHub Copilot (agent mode) | For the F&O agents and the agent tools. Optional. |
| Power Platform CLI (`pac`) | Only for the `(pac)` commands. Deploy and database sync do not need it. |

On a cloud-hosted or VHD environment, run VS Code as administrator, as Visual Studio does, so the build can write
into PackagesLocalDirectory.

## Step by step

### Phase 1: Install and open F&O Studio

1. Install **F&O Studio** from the Extensions view and reload if VS Code asks.
2. Open the **F&O Studio** view in the activity bar. It has four views: **Application Explorer**, **D365FO Project**,
   **Security** and **Dynamics 365**.
3. Optional: open the **Get started with F&O Studio** walkthrough (Help > Welcome). Its steps are the same as this
   page: connect, open or create a project, find an element, build, look at the data, ask Copilot.

![Get started walkthrough](images/walkthrough.png)

See [Getting-Started](Getting-Started).

### Phase 2: Connect the machine to your UDE

1. In the **Dynamics 365** view, expand **Environment** and click **Connect to Environment…** (or run
   **F&O Studio: Connect to Environment…** from the command palette).
2. Enter the Dataverse URL, for example `https://yourorg.crm.dynamics.com`. The prompt accepts the URL of the
   environment's Dataverse, not the finance and operations URL.
3. Sign in with your Microsoft account when VS Code asks.
4. Watch the six steps in the **Environment** group of the Dynamics 365 view. Each shows its state and current
   detail:

   | Step | What happens |
   | --- | --- |
   | Sign in to Dataverse | Reads the environment's integration and application details. |
   | Check SQL Server LocalDB | Makes sure LocalDB can take the cross-reference database. |
   | Download metadata and tools | System metadata (PackagesLocalDirectory), the cross-reference backup and the FinOps tools. |
   | Extract PackagesLocalDirectory | Unzips the metadata under `%LOCALAPPDATA%\Microsoft\Dynamics365\<version>\`. |
   | Restore cross-reference database | Restores `XRef_<org><version>` into LocalDB. |
   | Configure this machine | Writes the XPPConfig configuration, the runtime links and the registry entry Visual Studio reads too. |

5. When it ends you see "Environment connected. The Application Explorer, designers and code views now use it."
   If a step fails, the error offers **Retry**, **Show Log** and **Report Problem**, and the Environment group shows
   **Retry** on the failed step. The full log is in the **X++** output.

The download is large and takes a while. You can cancel it from the progress notification.

See [Connect-to-Environment](Connect-to-Environment) and [Sign-In-and-Authentication](Sign-In-and-Authentication).

### Phase 3: Check the environment

1. Run **Show Active Environment** (the Environment group shows it as **Show Active Configuration**). It writes the
   active configuration as JSON to the **X++** output: check the configuration name, the folders and the URLs.
2. Run **Check Environment Connection** to test the sign-in and the Dataverse calls again without downloading
   anything. The result goes to the **X++** output.
3. Run **Check Environment Application Version**. It warns when the UDE runs a newer application version than the
   metadata on this machine. When the version drift guard finds a newer version, the Environment group offers
   **Update Metadata to <version>…**. See [Version-Drift-Guard](Version-Drift-Guard).
4. If you have more than one environment, **Select Environment…** (also from the status bar item) switches between
   them without a window reload. Each workspace remembers its own environment. See
   [Select-Environment](Select-Environment).
5. If Visual Studio with the FinOps tools is also installed, run **Check Visual Studio's FinOps Tools Version**. It
   offers to install the tools that match the environment's metadata, because Visual Studio's Application Explorer
   does not open when they differ. F&O Studio itself never needs Visual Studio. See
   [Visual-Studio-Side-by-Side](Visual-Studio-Side-by-Side).

### Phase 4: Get the team's code

1. In the Dynamics 365 view, expand **Model and project** and click **Open Team Repository…**.
2. Pick **Clone a Repository…** and paste the repository URL
   (`https://dev.azure.com/yourorg/yourproject/_git/yourrepo`), then pick the folder to clone into. VS Code's Git
   extension clones with its own sign-in. If the repository is already on the machine, pick
   **Use a Folder Already on This Machine…** instead.
3. F&O Studio lists the packages it finds (folders with a `Descriptor` folder). Keep `ContosoExtensions` checked.
4. It links each package into your metadata folder with a junction, writes `.xpp/workspace.json` for the next
   developer, refreshes the Application Explorer and builds the packages in dependency order.
5. When the build ends, the message offers **Deploy** and **Synchronize Database** (on a UDE). Deploy now if you want
   the UDE to run the team's current code.
6. Pick the project to open, `ContosoExtensions.rnrproj`. It opens in its own workspace.

If a folder with the package name already exists in the metadata folder and is not a link to the repository, it is
left as it is and the summary says so.

Open Team Repository is a *preview* feature. See [Open-Team-Repository](Open-Team-Repository).

**No team repository yet?** Create the model and the project yourself:

1. **Create Model…** (Dynamics 365 view > Create). Answer the four prompts: model name (`ContosoExtensions`),
   publisher, layer (`USR`, `CUS`, `VAR` or `ISV`) and the referenced packages (ApplicationPlatform,
   ApplicationFoundation and ApplicationSuite are preselected).
2. **Create D365FO Project…**. Pick the model, accept the name `ContosoExtensionsProject` or type another, and pick
   the parent folder (by default your `source\repos` folder). It writes the `.rnrproj` and a `.slnx` the way Visual
   Studio does.

See [Models-and-Model-Dependencies](Models-and-Model-Dependencies) and [D365FO-Projects](D365FO-Projects).

### Phase 5: First look and first build

1. Press `Ctrl+Alt+O` (**Open Element…**) and type `CustGroup`. Use a type prefix to narrow it: `t:` for tables,
   `c:` for classes, `f:` for forms. See [Open-Element](Open-Element).
2. In the **Application Explorer**, use **Filter Application Explorer…** and switch between **Switch to Model View
   (Elements by Model)** and **Switch to Classic View (Elements by Type)**. See
   [Application-Explorer](Application-Explorer).
3. Open a class of `ContosoExtensions` in the X++ code view. Check that hover, `F12` and completion work. If you
   want fewer features (or semantic highlighting, which is off by default), run **Configure Code Intelligence…**.
   See [Code-Intelligence-Settings](Code-Intelligence-Settings).
4. Run **Build Project** (`Ctrl+Shift+B` in an X++ editor, or the status bar item). The build uses xppc and
   LabelC, writes to the **X++ Build** output and puts errors in Problems. The status bar shows the project and the
   last build result. See [Build-Project-and-Model](Build-Project-and-Model) and [Status-Bar](Status-Bar).
5. On a UDE, a build is not yet on the environment: the project's status bar item shows when the build is newer than
   the last deploy from this machine. Use **Deploy Models to Environment** when you need the environment to run it.
   See [Deploy-to-Environment](Deploy-to-Environment).

![Status bar after a build](images/build-status.png)

### Phase 6: Database access

1. In the Dynamics 365 view, expand **Data** and click **Database…**, then **Request Database Credentials…**.
   F&O Studio makes the same just-in-time request Visual Studio makes. Pick **Reader** (read data only, recommended)
   or **Writer** (changes in SQL skip X++ business logic).
2. The credentials are kept in VS Code's secret storage until they expire. The Data group shows the role and the
   time they expire.
3. Run **Test Database Connection**. It reports the database, server, user and SQL Server version.
4. Right-click table `CustGroup` in the Application Explorer and choose **Browse Table Data** to see rows with enum
   names, the company filter and the record inspector.

On a cloud-hosted or VHD environment the local AxDB is used with Windows authentication; there are no credentials to
request. See [Database-Access](Database-Access) and [Browse-Table-Data](Browse-Table-Data).

### Phase 7: Copilot ready for the team

1. Open Copilot Chat in agent mode. The F&O Studio agent tools (`xpp_*`) are registered automatically; there is
   nothing to configure. See [MCP-Agent-Tools](MCP-Agent-Tools).
2. Pick an F&O agent in the agent picker, for example **F&O Code Archaeologist** to learn the model or
   **F&O Developer** to build. See [Copilot-Agents](Copilot-Agents).
3. If the repository has no team rules yet, run **Create Team Rules for Copilot**. It creates `.xpp/agent-rules.md`,
   which is added to the agent instructions of everyone working in the repository. Write your naming prefix, label
   file and review rules there and commit it. See [Team-Rules](Team-Rules).
4. Before letting an agent change elements, run **Start Copilot Checkpoint** and, if you want, **Set Copilot Scope…**.
   See [Copilot-Checkpoints-and-Scope](Copilot-Checkpoints-and-Scope).
5. If functional colleagues use the consultant agents, set up the Dynamics 365 ERP MCP server separately; those agents
   use it to read the live environment.

### Phase 8: Optional settings

Open **Options…** (Dynamics 365 view) for the F&O Studio settings. Common ones on a new machine:

| Setting | Default | When to change it |
| --- | --- | --- |
| `xpp.environmentUrl` | empty | Your default UDE's Dataverse URL, used when a workspace has no environment of its own. |
| `xpp.financeAndOperationsUrl` | empty | Web client URL for Open in Browser when the configuration has none. |
| `xpp.build.saveBeforeBuild` | `true` | Saves unsaved code views before a build. |
| `xpp.build.crossReference` | `true` | Updates cross references while building. |
| `xpp.git.baseBranch` | empty | The branch Review My Changes compares with, for example `main`. |
| `xpp.debuggerProxyPath` | empty | Only if DebuggerProxy is not in the default location. |
| `xpp.pacPath` | empty | Only for the `(pac)` commands. |

See [Settings-Reference](Settings-Reference).

## Doing it with Copilot

Connecting the environment, cloning and building are commands you run yourself; agents do not run Connect to
Environment or Open Team Repository. Once the machine is set up, agents help you understand what you inherited.

**F&O Code Archaeologist** (read-only) maps the model and its hooks into standard:

> Map the ContosoExtensions model for me: what it adds, which standard tables, forms and classes it extends, the
> Chain of Command wrappers and event handlers, and any batch jobs. Draw the main flow as a Mermaid diagram.

It uses `xpp_list_model_objects` and `xpp_get_model_info` to map the model, `xpp_read_object` to read the entry
points, `xpp_find_references` to trace callers and `xpp_find_deprecations` for obsolete calls.

**F&O Architect** (read-only) explains the landscape:

> We have ContosoExtensions and a second model for integrations. Look at both models' dependencies and tell me whether
> the split and the package references make sense, and what you'd change.

**F&O Developer** confirms the toolchain works end to end:

> Build the ContosoExtensions project and run the best practice checks. List the errors and warnings by element. Don't
> change anything yet.

The agent calls `xpp_build` (scope project) and `xpp_check_best_practice`. Check the result in the **Copilot Activity**
view, which lists every tool call with its arguments, duration and result. See [Copilot-Activity](Copilot-Activity).

Checkpoints:
- The agent reports BUILD SUCCEEDED, or the errors with element, method and line.
- No element changed (Copilot Activity shows only read tools).

## Checklist

- [ ] Connect to Environment finished all six steps (or: cloud-hosted/VHD, nothing to connect).
- [ ] Show Active Environment shows the right configuration and version.
- [ ] Check Environment Application Version reports no drift.
- [ ] The team's packages are linked and built (Open Team Repository), or your model and project are created.
- [ ] Build Project succeeds; the status bar shows the result.
- [ ] Database credentials requested (UDE) and Test Database Connection succeeds.
- [ ] Browse Table Data shows rows of `CustGroup`.
- [ ] Copilot agent mode lists the F&O agents; `.xpp/agent-rules.md` exists.
- [ ] Visual Studio (if installed) has matching FinOps tools.

## Related

- [Getting-Started](Getting-Started)
- [Connect-to-Environment](Connect-to-Environment)
- [Select-Environment](Select-Environment)
- [Cloud-Hosted-and-VHD-Environments](Cloud-Hosted-and-VHD-Environments)
- [Open-Team-Repository](Open-Team-Repository)
- [Visual-Studio-Side-by-Side](Visual-Studio-Side-by-Side)
- [Database-Access](Database-Access)
- [Team-Rules](Team-Rules)
- [Scenario-Onboard-to-an-Existing-Codebase](Scenario-Onboard-to-an-Existing-Codebase)
- [Scenario-Set-Up-ALM-for-a-Team](Scenario-Set-Up-ALM-for-a-Team)
