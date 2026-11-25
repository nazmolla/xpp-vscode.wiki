# Debugging C# Code

When your X++ project references a C# library (a C# project in the solution or an assembly), you can set breakpoints
in its `.cs` files and the debugger stops there next to your X++ breakpoints. F&O Studio loads the symbols of the
assemblies your projects reference, the way Visual Studio's debugger does for referenced assemblies, so you can follow
a call from X++ into C# in one session.

## When to use it

- X++ code calls a .NET helper (for example a parser, a file format library or an HTTP client wrapper you wrote in C#)
  and you want to step into it.
- A C# class calls back into X++ (`Dynamics.AX.Application`) and you want to stop on both sides.

## Before you start

- **A C# reference in your X++ project.** Add it in the project view with **Add Reference…**, or create one with
  **New C# Project…**. See [Solution View and C# References](Solution-View-and-CSharp-References).
- **A build.** **Build** builds the referenced C# projects first with MSBuild and copies their assemblies, PDB files
  and dependencies into your package's `bin` folder before X++ is compiled. Finance and Operations' own assemblies are
  never copied. See [Build Project and Model](Build-Project-and-Model).
- **On a UDE: a deploy.** **Deploy Models to Environment** refreshes the referenced assemblies first, so the deployed
  package carries them. See [Deploy to Environment](Deploy-to-Environment).
- **On cloud-hosted and VHD environments:** the build restarts the AOS so it loads the new assemblies
  ([Debugging on Cloud-Hosted](Debugging-on-Cloud-Hosted)).
- **Breakpoints in `.cs` files.** VS Code lets you set breakpoints in C# files when an extension that debugs C# is
  installed, such as the C# extension (`ms-dotnettools.csharp`). That extension also gives you IntelliSense in the C#
  projects of your solution.

## How to use it

1. Build your project (and on a UDE, deploy it).
2. Open the `.cs` file from the project view (the C# projects of the solution are listed with their files) and set a
   breakpoint.
3. Set X++ breakpoints where you want them too, for example on the X++ line that calls the C# method.
4. Start the debugger: **F&O Studio: Launch Debugger**.
5. Run the code in the environment. The debugger stops on the X++ breakpoint; **Step Into** (F11) on the call to the
   C# method, or let it run to the C# breakpoint.

Example X++ calling a C# library:

```xpp
using Contoso.Integration;

internal final class ContosoOrderExport
{
    public static void main(Args _args)
    {
        OrderSerializer serializer = new OrderSerializer();
        str json = serializer.Serialize(SalesTable::find('000123').SalesId);
        info(json);
    }
}
```

With a breakpoint on the `serializer.Serialize(...)` line and one in `OrderSerializer.Serialize` in the C# project,
the debugger stops on both.

## Options and settings

| Where | Key | Effect |
| --- | --- | --- |
| `launch.json` | `additionalModules` | Add assemblies whose symbols should load that F&O Studio does not pick up (for example an assembly without a PDB in your package's `bin`) |
| `launch.json` | `symbolOptions` | UDE only: replaces the module filter entirely; referenced assemblies are then only loaded if you list them |
| Setting | `xpp.build.msbuildPath` | The MSBuild that builds the referenced C# projects |

## How it works

The code is in [src/debug.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/debug.ts) (`referencedAssemblies`,
`includedModules`) and [src/dotnetReferences.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/dotnetReferences.ts)
(`referencedModules`).

1. **Which assemblies.** When a session starts, F&O Studio looks in the `bin` folder of the package of each of your
   custom models and takes every `.dll` that has a `.pdb` with the same name next to it and whose name does not start
   with `Dynamics.AX.`. These are the assemblies the build copied there from your C# references.
2. **Module filter.** Those assembly names are added to the debugger's module filter (`loadOnlyIncluded`), next to
   your X++ packages' modules (`Dynamics.AX.<package>.*.netmodule` and `.*.dll`) and the modules of standard elements
   with breakpoints. Without them, the debugger would not load the C# symbols and the C# breakpoints would stay
   hollow.
3. **Portable PDBs.** The VS Code .NET debugger reads only portable PDBs. A successful build converts every Windows PDB
   in the package's `bin` folder that has a matching `.dll` or `.netmodule` to a portable PDB with Microsoft's Pdb2Pdb
   (shipped with F&O Studio). That includes the PDBs of referenced assemblies built with Windows PDBs. See [Debugging on Cloud-Hosted](Debugging-on-Cloud-Hosted).
4. **Source files.** The C# breakpoints are sent to the debugger on the `.cs` paths as they are; the PDB records the
   path the project was built from. `requireExactSource` is off, so a source that changed slightly since the build is
   still shown.

The same assemblies are included on a UDE (through the debugger proxy) and on the local AOS (through the C#
extension's debugger).

### Going to definition across X++ and C#

Not part of the debugger, but useful while debugging: **Go to Definition** in X++ code on a .NET type of the solution's
C# projects opens the C# source, and in C# code on an X++ type (`Dynamics.AX.Application.CustTable`) opens the X++ code
view. Hover and completion also show .NET types in X++. The code is in
[src/clrNavigation.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/clrNavigation.ts). See
[Go to Definition](Go-to-Definition).

## Limitations

- **Not tested yet:** stopping at a C# breakpoint on a UDE or a VHD has not been verified end to end. X++ calling C#
  and C# calling X++ build and run together; the debugging part is untested.
- Only assemblies in your packages' `bin` folders with a PDB next to them are included. Any other assembly needs
  `additionalModules` and its symbols.
- If you set `symbolOptions` in `launch.json` (UDE), F&O Studio's module list, including the referenced assemblies, is
  replaced by yours.
- On a UDE, the C# code runs as deployed: rebuild and deploy after changing it.
- Source paths are the ones recorded at build time. If you build on another machine or move the project, VS Code may
  not find the `.cs` file; add a `sourceFileMap` entry.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| C# breakpoint hollow | The assembly's PDB is not in your package's `bin`, or was not converted | Build again; check the **X++ Build** output for "was not converted to a portable PDB" |
| C# breakpoint hollow on a UDE after a code change | The environment runs the previously deployed assembly | Build and deploy, then restart the debugger |
| You cannot set a breakpoint in a `.cs` file | No installed extension declares C# breakpoints | Install the C# extension |
| Stops show "source not found" | The PDB records a path that does not exist on this machine | Add a `sourceFileMap` entry from the recorded folder to your project folder |

## Related

- [Debugger](Debugger)
- [Solution View and C# References](Solution-View-and-CSharp-References)
- [Build Project and Model](Build-Project-and-Model)
- [Deploy to Environment](Deploy-to-Environment)
- [Debugger Options](Debugger-Options)
- [Go to Definition](Go-to-Definition)
