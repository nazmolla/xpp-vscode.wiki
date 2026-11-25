# Troubleshooting

This page collects the messages F&O Studio shows most often when something is missing or goes wrong, what causes
them and how to fix them. The messages are quoted as the extension shows them; `...` stands for a name, path or value
that changes. For problems with one feature, also see the Troubleshooting section of that feature's page.

## First steps for any problem

1. **Read the log.** F&O Studio writes to four output channels (View > Output, then pick one):

   | Output channel | Contains |
   | --- | --- |
   | X++ | The metadata server, environment setup, connection checks, debugger messages and every failed command with its stack |
   | X++ Build | Compiler (xppc, LabelC) and C# project build output |
   | X++ Deploy | Deploy and database sync progress |
   | X++ Tests | Test runs |

2. **Use the buttons on the error.** An unexpected error shows **Show Log** (opens the X++ output) and **Report
   Problem** (see [Report-a-Problem](Report-a-Problem)).
3. **Check the environment.** Run **Show Active Environment** to write the active configuration to the X++ output, and
   **Check Environment Connection** for a unified developer environment.
4. **Restart the server.** **Restart X++ Server** reloads the metadata. Use it after you change models or
   configurations outside F&O Studio.

## Environment setup and connection

| Message or symptom | Cause | Fix |
| --- | --- | --- |
| Application Explorer says "No D365FO metadata found on this machine." | No D365FO configuration is active on this machine | On a UDE, run **Connect to Environment…**. On a cloud-hosted or VHD environment, check that `AosService\PackagesLocalDirectory` exists |
| "No active D365FO configuration found. Connect to a unified developer environment first, or work on a cloud-hosted or VHD environment (AosService\PackagesLocalDirectory)." | Same as above | Same as above. See [Connect-to-Environment](Connect-to-Environment) |
| "No environment selected. Run "F&O Studio: Connect to Environment" or "F&O Studio: Select Environment" first." | A command needs Dataverse (deploy, sync, tests, credentials) and the window has no environment | Run **Select Environment…** or **Connect to Environment…**. See [Select-Environment](Select-Environment) |
| "Enter a URL such as https://yourorg.crm.dynamics.com" (in the URL box) | The text is not a URL | Paste the environment URL |
| "That is a portal page. Copy the environment's "Environment URL" (https://yourorg.crm.dynamics.com) from the Power Platform admin center." | You pasted a `powerplatform.microsoft.com` or `powerapps.com` link | Open the environment in the Power Platform admin center and copy its **Environment URL** |
| "No Dataverse environment found for .... Enter the Dataverse URL (`https://<org>.crm.dynamics.com`) from the Power Platform admin center." | You pasted a web client URL (`*.operations.dynamics.com`) and no matching Dataverse host was found | Enter the Dataverse URL directly |
| "Not signed in to ...." | The Microsoft sign-in was cancelled or failed | Run the command again and complete the sign-in. If your tenant blocks VS Code's default sign-in for Dataverse, set `xpp.auth.clientId`. See [Sign-In-and-Authentication](Sign-In-and-Authentication) |
| "Not a unified developer environment (type ...)." | The URL points to an environment whose deployment type is not `OnlineDev` (for example a sandbox) | Connect to a unified developer environment. **Check Environment Connection** writes the type to the X++ output |
| "SQL Server Express LocalDB is not reachable with Windows authentication (...). Install it or run "sqllocaldb create MSSQLLocalDB -s"." | LocalDB is missing or its default instance does not exist | Install SQL Server Express LocalDB, or create and start the instance with the command in the message, then **Retry** |
| "At least 16 GB free disk space is needed on ...; ... GB is available." | Not enough space for the standard metadata | Free disk space, or run **Clean Up Old Application Versions…** to remove older downloads, then **Retry** |
| "Download of ... failed: ..." or "Download of ... was incomplete (... of ... bytes)." | The download was interrupted | **Retry**. A failed step is retried without starting over |
| "Cross-reference restore failed: ..." | SQL Server could not restore the cross-reference backup | Check the X++ output for the SQL error; check that LocalDB is running and that the disk has space, then **Retry** |
| "Cannot reach ...: the host name does not resolve; check the URL, DNS or proxy (ENOTFOUND)." | DNS cannot resolve the host | Check the URL, DNS and proxy settings |
| "Cannot reach ...: the connection was refused; check the proxy and firewall (ECONNREFUSED)." (or "was reset", "timed out") | A proxy or firewall blocks the connection | Allow the Dataverse, Power Platform and download hosts through the proxy and firewall |
| "Cannot reach ...: a proxy inspects TLS with a certificate this machine does not trust (...)." | A TLS-inspecting proxy uses a certificate Node.js does not trust | Ask your network team to exclude the hosts from TLS inspection, or trust the proxy's certificate |
| "Environment setup failed: ..." | One setup step failed | Read the message, fix the cause and select **Retry** (also in the Environment group of the Dynamics 365 view). **Show Log** shows each step |
| Warning: "The environment now runs application ...; this machine has the metadata of .... Builds compile against the old version and deploys can fail." | The UDE was updated after you connected | Select **Update Metadata**. See [Version-Drift-Guard](Version-Drift-Guard) |
| The environment status bar item shows a warning icon and the tooltip says the selected environment "has no metadata on this machine" | You selected an environment you have not connected on this machine, so the tools use the machine-wide configuration | Run **Connect to Environment…** for that environment |

## The X++ server

The metadata server (`XppVsCode.Server.exe`) loads the D365FO metadata for the Application Explorer, designers, code
views and agent tools.

| Message or symptom | Cause | Fix |
| --- | --- | --- |
| Status bar shows "X++ server" with a spinner | The metadata is loading | Wait until the item disappears |
| Status bar shows "X++ server stopped" (red) | The server process ended. The tooltip shows the exit code | Click the item (or run **Restart X++ Server**). Read the X++ output for the cause |
| "The X++ server stopped. Run "F&O Studio: Restart X++ Server" and see the X++ output for the cause." | Same as above, while a request was running | Same as above |
| "The X++ server is not running. Check the environment with "F&O Studio: Check Environment Connection", then restart the server." | The server could not start | Check the active configuration (**Show Active Environment**), then **Restart X++ Server** |
| "X++ server did not answer ... within ...s." | A request took too long, for example a very large search | Narrow the request; if the server hangs, restart it |
| "...: the X++ server returned no result. Update the extension if this action is new." | The extension and its server do not match | Update or reinstall the extension, then reload the window |
| New elements, models or packages made outside F&O Studio do not show | The metadata was loaded before they existed | Run **Refresh Application Explorer**; if they still do not show, run **Restart X++ Server** |

## Projects and models

| Message | Cause | Fix |
| --- | --- | --- |
| "Open a D365FO project first." (also with ": the new elements go to its model", ": tests run from the package of the project's model" and similar) | The command works on the active project's model | Run **Open D365FO Project…** or **Create D365FO Project…**. See [D365FO-Projects](D365FO-Projects) |
| "Select a D365FO project first (F&O Studio: Open D365FO Project)." | Same | Same |
| "No custom model found in the active configuration. Create a model first (Visual Studio: Dynamics 365 > Model Management)." | **Create D365FO Project…** needs a model of your own | Run **Create Model…** in the Dynamics 365 view. See [Models-and-Model-Dependencies](Models-and-Model-Dependencies) |
| "... already exists. Select it with "Select D365FO Project"." | A project with that name exists | Open it with **Open D365FO Project…**, or choose another name |
| "... is not one of your models." | Model commands only change models in your custom metadata folder | Pick one of your own models |
| "No D365FO packages found in ... (folders with a Descriptor folder holding model descriptors)." | **Open Team Repository…** found no package folders | Pick the folder that contains the package folders. See [Open-Team-Repository](Open-Team-Repository) |
| "Open a folder (your repository) first: the rules live in it, so the whole team shares them." | **Create Team Rules for Copilot** needs a workspace folder | Open your repository folder. See [Team-Rules](Team-Rules) |

## Build and best practice

| Message | Cause | Fix |
| --- | --- | --- |
| "Build failed: ... error(s), ... warning(s) in ...." | The compiler reported errors | Select **Show Problems** (errors are on the right line of the code view) or **Show Output** (the full log). See [Compiler-Diagnostics](Compiler-Diagnostics) |
| "Model '...' is not in your custom metadata folder (...). Only your own models can be built." | You tried to build a standard model, or a model outside the configuration's custom metadata folder | Build one of your own models. Packages linked into the metadata folder with a junction or symbolic link are supported |
| "MSBuild not found at ... (setting xpp.build.msbuildPath)." | The configured MSBuild path does not exist | Fix or clear `xpp.build.msbuildPath`. See [Solution-View-and-CSharp-References](Solution-View-and-CSharp-References) |
| "... did not build. See the X++ Build output." | A referenced C# project failed to build | Read the X++ Build output and fix the C# project |
| The compiler cannot write into PackagesLocalDirectory (cloud-hosted or VHD) | VS Code is not running as administrator | Run VS Code as administrator, as Visual Studio does |
| Find References does not include your newest code | The cross references were not updated | Keep `xpp.build.crossReference` on and build again |
| Code view: "Unbalanced braces: the class is not closed." or "Code after the last closing brace (line ...) is not inside a method." | The code view text cannot be split back into methods | Fix the braces at the line named in the message, then save again. See [X++ code view](XPP-Code-View) |

## Deploy, sync and tests (unified developer environments)

| Message | Cause | Fix |
| --- | --- | --- |
| "Nothing to deploy: no package in ... has been built. Build your model first." | No built package found | Build the model, then deploy. See [Deploy-to-Environment](Deploy-to-Environment) |
| "The package of ... has not been built." | The project's model was never built on this machine | Build it first |
| "Deploy stopped: building or copying the projects and assemblies the X++ project references failed. See the X++ deploy output." | A referenced C# project failed | Read the X++ Deploy output and fix the C# project |
| "... has no Finance and Operations deployment support (solution msprov_fnouploadersolution). Is it a unified developer environment?" | The environment is not a UDE | Deploy to a unified developer environment |
| "The ... ended with status ...: ..." | The deploy or sync job failed on the environment | Read the message; it comes from the environment's system job |
| "Stopped waiting. The ... keeps running on the environment (system job ...)." | You cancelled while the job was running | Nothing to fix: the job continues on the environment |
| Warning: "... uses the deployed code." with **Deploy First** / **Continue** | Your last build is newer than your last deploy, so tests or the debugger would run older code | Select **Deploy First**, or **Continue** on purpose |
| "Tests run through Dataverse, which only unified developer environments have. On a cloud-hosted or VHD environment, run them from Visual Studio on the VM." | Run Tests on a cloud-hosted or VHD environment | Run tests from Visual Studio there. See [Run-Tests](Run-Tests) |
| "Timed out after ... minutes waiting for test results (suite ...)." | The test run did not finish in time | Check the test run on the environment and the X++ Tests output |

## Debugging

| Message | Cause | Fix |
| --- | --- | --- |
| "Select the environment first: F&O Studio: Select Environment." | The debugger needs the UDE's Dataverse URL | Run **Select Environment…** |
| "Microsoft.Dynamics.AX.DebuggerProxy.exe was not found. Run F&O Studio: Connect to Environment, or set xpp.debuggerProxyPath." | The FinOps tools with the debugger proxy are missing | Run **Connect to Environment…**, or set `xpp.debuggerProxyPath`. See [Debugger](Debugger) |
| "X++ debugging stopped: ... See the X++ output for details." | The debugger proxy or the debugger ended | Read the X++ output; the debugger's own messages are there |
| "Start X++ debugging from the Run and Debug view or F&O Studio: Launch Debugger." | An `xpp` debug session was started another way | Use **Launch Debugger** or Run and Debug |
| "Debugging the local AOS uses the C# extension's .NET debugger. Install the C# extension (ms-dotnettools.csharp)?" | Cloud-hosted or VHD debugging needs the C# extension | Select **Install**. See [Debugging-on-Cloud-Hosted](Debugging-on-Cloud-Hosted) |
| "The C# extension (ms-dotnettools.csharp) is installed but disabled. ..." | The C# extension is disabled | Select **Show C# Extension**, enable it, then start debugging again |
| "The C# extension's debugger is not installed yet. Check the C# output, then start debugging again." | The C# extension has not finished downloading its debugger | Wait for the download (C# output), then start again |
| "The local AOS was not found: neither Visual Studio's Dynamics 365 options nor the batch service name its web.config and PackagesLocalDirectory." | F&O Studio cannot find the local AOS | Check the AOS installation and Visual Studio's Dynamics 365 options on the VM |
| "No ... process is running. Open the web client once to start the AOS, then try again. ..." | The AOS host process is not started | Open the web client once, then start debugging |
| "IIS is not installed on this machine (appcmd.exe not found). If the AOS runs in IIS Express, set Runtime host type to IISExpress in Visual Studio's Dynamics 365 options." | The runtime host type says IIS but IIS is missing | Change the runtime host type as the message says |
| A breakpoint in standard code stays hollow | The code has not run yet, so its module is not loaded | Open the form or run the code once before you start the debugger. See [Debugging-Standard-Code](Debugging-Standard-Code) |
| The environment stops responding while the debugger is stopped | While the debugger is stopped, the environment's server is paused for every user | Continue or disconnect promptly. Keep `justMyCode` on. See [Debugger-Options](Debugger-Options) |

## Database access

| Message | Cause | Fix |
| --- | --- | --- |
| Dialog: "The database of a unified environment needs temporary credentials." | No credentials are stored for this UDE | Select **Request Credentials**. See [Database-Access](Database-Access) |
| "No database access. Request credentials with F&O Studio: Request Database Credentials, then run again." | Same | Run **Request Database Credentials** |
| "The environment did not return database credentials. Database access needs the System administrator role in a unified developer or sandbox environment." | Your account lacks the role | Ask for the System administrator role in that environment |
| "The new database credentials are not active yet: Azure SQL takes a few minutes to apply the firewall rule and the password. Try again in a minute." | Credentials were just issued | Wait a minute and run again |
| "... The credentials expired, were replaced, or this address is not allowed. Request new database credentials." | The credentials are no longer valid, or your IP address changed | Run **Request Database Credentials** again |
| "This environment's database is on this machine and uses Windows authentication; it needs no credentials." | You requested credentials on a cloud-hosted or VHD environment | Nothing to do; the local AxDB is used |
| "... is a temporary table (...); its rows exist only while code runs." | You tried to browse a TempDB or InMemory table | Browse a regular table |
| "SQL Server Management Studio was not found. Install it, or use New SQL Query here." | SSMS is not installed | Install SSMS, or use **New SQL Query**. See [Open-in-SSMS](Open-in-SSMS) |

## Editing, labels and refactoring

| Message | Cause | Fix |
| --- | --- | --- |
| "... is in your own model; edit it directly. The designer only writes extensions for now." | Form Layout writes form extensions only | Edit your own form in the element designer. See [Form-Layout-and-Form-Extensions](Form-Layout-and-Form-Extensions) |
| "... can't be extended this way." / "... can't have a code extension." | The element type does not support that kind of extension | Use the other kind of extension, or an event handler. See [Create-Extension](Create-Extension) |
| "... Rename needs the cross-reference database: build the model with cross references first." | Rename finds usages through the cross references | Build with `xpp.build.crossReference` on, then rename. See [Rename-and-Refactoring](Rename-and-Refactoring) |
| "... has more than 1000 references; rename it in smaller steps." | Too many usages for one rename | Rename in steps |
| "... is not in one of your models; only your own elements can be renamed." | Standard elements are never changed | Extend instead |
| "None of your models has a label file. Create one (Label File) in your model first." | Extract to label needs a label file | Create a label file with **New Element…**. See [Quick-Fixes](Quick-Fixes) |
| "No chat model is available. Sign in to GitHub Copilot." | **Translate Missing Labels…** uses the chat model | Sign in to GitHub Copilot. See [Label-Tools](Label-Tools) |
| "The CSV needs an "Id" column and one column per language, as Export Labels writes it." | The CSV for **Import Labels…** has another layout | Start from a file written by **Export Labels…** |
| "The snippet needs a method public static void main(Args _args)." | **Run Snippet in Environment** runs a `main` method | Add the method. See [Run-Snippet](Run-Snippet) |

## Security analysis

| Message | Cause | Fix |
| --- | --- | --- |
| "... have no license of their own. Analyze a role, duty or privilege." | Analyze License works on security objects | Pick a role, duty or privilege. See [Analyze-License](Analyze-License) |
| "Who Can Access works on menu items, forms, tables and data entities." | Wrong element type | Pick one of those types. See [Who-Can-Access](Who-Can-Access) |
| "The segregation of duties rules file ... was not found. Fix xpp.security.sodRulesFile or clear it to use the built-in rules." | The setting points to a missing file | Fix the path, clear the setting, or run **Edit Segregation of Duties Rules**. See [Segregation-of-Duties](Segregation-of-Duties) |
| "... is not valid JSON: ..." | The rules file has a syntax error | Fix the JSON |

## Reports

| Message | Cause | Fix |
| --- | --- | --- |
| "... The report data provider list comes from it." | The cross-reference database is not available | Check the environment connection and the cross-reference database. See [Report-Datasets](Report-Datasets) |
| "... has no datasets yet: add one under Data Sets first (data provider class, query or enum provider)." | A data region needs a dataset | Add a dataset. See [Report-Datasets](Report-Datasets) |
| "Downloading ... from nuget.org failed: HTTP ...." | The report preview runtime could not be downloaded | Check access to nuget.org, then run **Install Report Preview Runtime** again. See [Report-Preview](Report-Preview) |
| "... from nuget.org is not the package F&O Studio expects (hash mismatch); nothing was installed." | The downloaded package was not the expected one | Run **Install Report Preview Runtime** again |

## Visual Studio on the same machine

| Message | Cause | Fix |
| --- | --- | --- |
| "... has FinOps tools ..., but the active configuration's metadata needs .... Visual Studio's Application Explorer will not load until they match. F&O Studio is not affected." | Visual Studio's FinOps tools are older or newer than the metadata | Select **Update Visual Studio**, close Visual Studio and confirm the VSIX Installer. See [Visual-Studio-Side-by-Side](Visual-Studio-Side-by-Side) |
| "VSIXInstaller.exe was not found in ...." | The Visual Studio installation is incomplete | Repair Visual Studio |

## Source control

| Message | Cause | Fix |
| --- | --- | --- |
| "No changed elements in your models (they must be in a Git repository)." | Your models are not in Git, or nothing changed | Put your models in a Git repository. Set `xpp.git.baseBranch` to compare with a branch. See [Show-Changed-Elements](Show-Changed-Elements) |
| "The workspace is not in a Git repository with an Azure DevOps or GitHub origin." | **Link Work Item…** and **Open Pipelines** need such a remote | Open the repository folder. See [Work-Items-and-Pipelines](Work-Items-and-Pipelines) |

## Still stuck?

Run **Report a Problem…**. It shows you a redacted report first and lets you file it as a GitHub issue, open it in the
browser or copy it. See [Report-a-Problem](Report-a-Problem).

## Related

- [FAQ](FAQ)
- [Getting-Started](Getting-Started)
- [Settings-Reference](Settings-Reference)
- [Command-Reference](Command-Reference)
- [Status-Bar](Status-Bar)
- [Scenario-From-Error-Message-to-Fix](Scenario-From-Error-Message-to-Fix)
