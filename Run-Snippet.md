# Run Snippet

Run Snippet in Environment runs a piece of X++ code (a `main` method) in your environment without creating a runnable
class by hand. F&O Studio copies the code into a scratch class in your model, builds the project, offers to deploy
when the environment needs it, and opens the class in the web client through `SysClassRunner`. It replaces the
"Job" of older AX versions and the usual Visual Studio routine of creating a runnable class, setting it as startup
object and pressing F5.

## When to use it

- Try an API call or a query and look at the result in the infolog.
- Fix or inspect data with a one-off script in a development environment.
- Check how a standard method behaves with certain parameters before you build on it.

Do not use it in production. The scratch class becomes part of your model until you delete it.

## Before you start

- An open D365FO project, or at least one model of your own: the scratch class is created in the project's model (or
  a model you pick).
- A working build: the snippet is compiled with the project ([Build Project and Model](Build-Project-and-Model)).
- The web client URL of the environment. F&O Studio takes it from the active environment's configuration; when that
  has none, it uses the setting `xpp.financeAndOperationsUrl`, and asks for it once if that is empty.
- On a UDE (online environment), the code only runs after a deploy, see
  [Deploy to Environment](Deploy-to-Environment). On a cloud-hosted or VHD environment the build on the machine is
  enough.

## How to use it

### 1. Write the snippet

1. Run **F&O Studio: Run Snippet in Environment** from the Command Palette when no X++ snippet is open. F&O Studio
   opens a new untitled X++ document from a template, named after your project's model (`MyScratch` without a
   project):

```xpp
internal final class ContosoExtensionsScratch
{
    public static void main(Args _args)
    {
        info("Hello");
    }
}
```

   A message tells you to write the code in `main` and run the command again.
2. Write your code in `main`. You can add class variables and other methods; they are kept.

```xpp
internal final class ContosoExtensionsScratch
{
    public static void main(Args _args)
    {
        CustGroup custGroup;

        while select custGroup
        {
            info(strFmt("%1: %2", custGroup.CustGroup, custGroup.Name));
        }
    }
}
```

You can also use an `.xpp` file on disk instead of an untitled document.

### 2. Run it

1. With the snippet as the active editor, run **F&O Studio: Run Snippet in Environment** again, or click the play
   button in the editor title bar (shown for untitled X++ documents).
2. A notification shows `Saving the snippet to <Model>ScratchRunner…`. F&O Studio:
   - creates the class `<Model>ScratchRunner` in your model, for example `ContosoExtensionsScratchRunner`, or
     updates it when it exists;
   - adds it to the active project.
3. F&O Studio builds the project with **Build Project**. If the build fails or is cancelled you see
   `The build of <model> failed or was cancelled; <runner> was not run. See Problems and the X++ Build output.`
   Fix the errors in your snippet and run again.
4. On an online environment, a dialog asks `<runner> is built. Deploy <model> to the online environment before running
   it?`:
   - **Deploy and Run** runs **Deploy Models to Environment** and then opens the class;
   - **Run Without Deploying** opens the class right away (use it when the model is already deployed with the same
     runner code);
   - closing the dialog stops here.
5. The web client opens at `https://yourenv.operations.dynamics.com/?mi=SysClassRunner&cls=<runner>`, which runs
   `main`. Infolog messages appear in the browser.
6. A message reminds you: `Delete it (project view > Delete) before packaging: the Pre-Deploy Checklist reports it.`

### 3. Clean up

The scratch runner is a real class in your model. Delete it from the D365FO Project view before you create a
deployable package or commit. The [Pre-Deploy Checklist](Pre-Deploy-Checklist) has a **Scratch code** step that
fails while `<Model>ScratchRunner` is in the model.

## What happens to your code

F&O Studio does not run your class as you wrote it. It builds the scratch runner from it:

| Your snippet | Scratch runner |
|---|---|
| Class name (any) | `<Model>ScratchRunner`, declared `internal final class` |
| Class variables in the declaration | Kept |
| `main` and other methods | Copied, indented to fit the class body |
| Methods of an earlier run that are not in the snippet | Removed from the runner |

The snippet must contain `static void main(Args <name>)`; without it the command opens the template instead (and a
snippet whose methods lose `main` fails with `The snippet needs a method public static void main(Args _args).`).

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.financeAndOperationsUrl` | empty | Web client URL used when the active environment's configuration has none. Filled in when you answer the prompt. |

The model is the active project's model. Without a project you pick one of your models each time.

## How it works

1. [src/productivity/runSnippet.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/productivity/runSnippet.ts)
   checks the active editor: an X++ document, untitled or a file, that contains a `main(Args ...)` method. Otherwise
   it opens the template.
2. It splits the snippet into declaration and methods with the code view's parser
   ([src/xppSource.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/xppSource.ts)) and builds the runner's
   declaration and methods.
3. Through the metadata server it looks up the runner (`find_object`). If it exists in a standard model it stops; if
   it exists in your model it reads it (`read_object`) and updates it (`update_object`, removing old methods);
   otherwise it creates it (`create_object`). Then `add_to_project`.
4. It runs the `xpp.buildProject` command and continues only when the build reports success.
5. It decides whether a deploy is needed: the workspace has a deployment solution (`.erp\xpp.json`) or an online
   environment URL is selected. Then it asks and, if you choose, runs `xpp.pac.deploy`.
6. It opens the class with Open in Browser
   ([src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts)), which builds the
   `mi=SysClassRunner&cls=<class>` URL.

## Limitations

- The code runs in the environment through the web client, not in VS Code. Output is the browser's infolog.
- On a UDE, each change needs a deploy of the model before it runs.
- The runner is a real class: it is part of your model, builds and source control until you delete it.
- One runner per model: a second snippet replaces the first one's code.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A template opens instead of running | The active editor is not an X++ document with `static void main(Args ...)`. | Make the snippet the active editor and check the `main` signature. |
| `<runner> exists in <model>, which is not one of your models.` | A class with the runner's name exists in a model that is not yours. | Run the snippet from a project of another model, or remove the conflicting class. |
| `The build of <model> failed or was cancelled ...` | Compile errors in the snippet or elsewhere in the model. | See Problems and the X++ Build output ([Compiler Diagnostics](Compiler-Diagnostics)). |
| The browser runs old code | The model was not deployed after the change on a UDE. | Choose **Deploy and Run**. |
| The browser asks for a URL | No web client URL in the configuration or settings. | Enter the URL; it is saved in `xpp.financeAndOperationsUrl`. |
| Pre-Deploy Checklist fails on **Scratch code** | The runner is still in the model. | Delete `<Model>ScratchRunner` from the project. |

## Related

- [Build Project and Model](Build-Project-and-Model)
- [Deploy to Environment](Deploy-to-Environment)
- [Copy Name and Open in Browser](Copy-Name-and-Open-in-Browser)
- [Pre-Deploy Checklist](Pre-Deploy-Checklist)
- [Debugger](Debugger)
- [Infolog](Infolog)
- [Generate SysTest Class](Generate-SysTest-Class)
