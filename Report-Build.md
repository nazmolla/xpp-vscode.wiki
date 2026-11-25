# Report Build

When you build a model, F&O Studio compiles its SSRS reports with Microsoft's report compiler (`reportsc.exe`) right
after X++, as Visual Studio's build does. The compiled RDL files land in the package's `Reports` folder, which the AOS
reads at run time, so **Deploy Models to Environment** puts working reports on the environment. Without this step a
deployed report has no compiled design and doesn't run.

## When to use it

- After you change a report's datasets, designs or parameters.
- After you change the data provider, contract or labels a report uses.
- Before you deploy or create a deployment package with reports.

You don't start it separately: it is part of **Build Model** and **Build Project**.

## Before you start

- The model builds without X++ errors: reports compile only after a successful X++ compile.
- The package's models and the standard packages are on this machine (the active configuration's metadata).

## How to use it

1. Run **Build Model** or **Build Project** (see [Build-Project-and-Model](Build-Project-and-Model)), from the status
   bar, the command palette or `Ctrl+Shift+B` in an X++ editor.
2. Watch the **X++ Build** output. After xppc, when the package has reports, `reportsc` runs; its warnings and errors
   are printed as `WARNING …` and `ERROR …` lines.
3. The last line counts report errors with the X++ errors, for example
   `=== ContosoExtensions: BUILD FAILED (report compilation) - 1 error(s), 0 warning(s) ===`.
4. Deploy with **Deploy Models to Environment** (see [Deploy-to-Environment](Deploy-to-Environment)) or package with
   **Create Deployment Package…** (see [Create-Deployment-Package](Create-Deployment-Package)).

Copilot's `xpp_build` tool does the same: its result says "Reports compiled to …\Reports." or shows the end of the
`reportsc` log when it failed (see [Agent-Tools-Build-and-Data](Agent-Tools-Build-and-Data)).

### Which reports are compiled

- Every report (`AxReport`) of every model in the package, by name, whether you built the project or the whole model:
  xppc and reportsc always work on the whole package.
- Compiled designs (`<Report>.<Design>.rdl` in `<package>\Reports`) of reports that are no longer in the package are
  deleted, with a line in the output ("Removed …: its report is no longer in the package."), so they aren't deployed.
- A package without reports skips the step.

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.build.crossReference` | `true` | Updates the cross-reference database during the X++ compile; the report data provider picker reads it (see [Report-Datasets](Report-Datasets)). It doesn't change report compilation. |

There is no setting to turn report compilation off.

## How it works

### The command line

F&O Studio runs `reportsc.exe` from the platform `bin` folder with:

```text
reportsc.exe
  -metadata=<metadata root>
  -modelmodule=<package>
  -name=<Report1>,<Report2>,...
  -output=<package folder>\Reports
  -LabelsPath=<metadata root>
  -log=<log folder>\Dynamics.AX.<package>.reportsc.log
  -xmllog=<log folder>\Dynamics.AX.<package>.reportsc.xml
```

- `-name` is always passed: without it reportsc first deletes every `.rdl` in the output folder.
- Diagnostics come from the XML log; informational messages are left out, and errors and fatal errors fail the build.

### The metadata root

reportsc reads one metadata folder, so your packages and the standard packages must sit side by side.

- **Cloud-hosted and VHD environments**: the custom and standard packages already share `PackagesLocalDirectory`; that
  folder is used.
- **Unified developer environments (UDE)**: your packages live in the custom metadata folder and the standard ones in
  the downloaded `PackagesLocalDirectory`. F&O Studio keeps a folder of junctions to every package under
  `%LOCALAPPDATA%\FOStudio\ReportMetadata\<configuration name>`. A package in the custom folder wins over a standard
  package of the same name. The links are recorded in `links.txt`; links whose target changed or whose package is gone
  are removed (only the junction, never what it points to) and missing ones are created on the next build.

### Where the code is

- Extension build: `compileReports` in [src/build.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/build.ts) and
  the arguments, metadata root and stale-file clean-up in
  [src/reports/reportCompiler.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/reports/reportCompiler.ts).
- Agent build (`xpp_build`): `ReportCompiler` in
  [server/Host/ReportCompiler.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Host/ReportCompiler.cs), called
  from
  [server/Ported/MetaModel/BuildService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/BuildService.cs).
  The two follow the same rules.

### Deploy

Deploy zips the built package folder, including `Reports`, and sends it to the environment the way Visual Studio does
(see [Deploy-to-Environment](Deploy-to-Environment)). The AOS then reads the compiled designs from it.

## Limitations

- Reports compile only when the X++ compile succeeded.
- Report diagnostics appear in the **X++ Build** output and in the error count, not as entries in the Problems view.
- reportsc checks the report definition; it doesn't run the report. Use the [Report-Preview](Report-Preview) locally,
  then run the report on the environment.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `BUILD FAILED (report compilation)` | reportsc reported an error. | Read the `ERROR` lines in the **X++ Build** output, or `Dynamics.AX.<package>.reportsc.log`; fix the report and build again. |
| `Could not link … into …` | A junction under `%LOCALAPPDATA%\FOStudio\ReportMetadata` couldn't be created. | Check that the folder is writable and the package folder exists; build again. |
| A deleted report still runs on the environment | Its compiled design was deployed before. | Build again (stale `.rdl` files are removed), then deploy. |
| reportsc doesn't run after a build | The X++ compile failed, or the package has no reports. | Fix the X++ errors first; check that the report is in a model of this package. |

## Related

- [Build-Project-and-Model](Build-Project-and-Model)
- [Compiler-Diagnostics](Compiler-Diagnostics)
- [Deploy-to-Environment](Deploy-to-Environment)
- [Create-Deployment-Package](Create-Deployment-Package)
- [Report-Designer](Report-Designer)
- [Report-Element-Designer](Report-Element-Designer)
- [Cloud-Hosted-and-VHD-Environments](Cloud-Hosted-and-VHD-Environments)
