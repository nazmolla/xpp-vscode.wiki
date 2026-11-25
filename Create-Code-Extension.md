# Create Code Extension

**Create Code Extension** creates a Chain of Command (CoC) class for a class, table, form, data entity, view or map: a `final` class with the `[ExtensionOf(...)]` attribute, in your model, ready for wrapper methods. It matches Visual Studio's **Create code extension** command. A related quick fix, **Create Chain of Command wrapper for** *method*, creates the class and the wrapper method in one step from the code view.

![Application Explorer context menu on CustGroup with Create Code Extension](images/aot-context-menu.png)

## When to use it

- You need to run code before or after a standard method, for example `SalesFormLetter.run` or `CustTable.validateWrite`.
- You want to add new methods to a standard table or form (methods on an extension class are available on the base element).
- You want a single extension class per element and model, named by convention.

For metadata changes (fields, controls, enum values), use [Create Extension](Create-Extension). For event handlers, see [Event Handlers](Event-Handlers).

## Before you start

- F&O Studio is connected to an environment with metadata ([Connect to Environment](Connect-to-Environment)).
- A D365FO project is open ([D365FO Projects](D365FO-Projects)); otherwise you pick one of your custom models and the class is not added to a project.
- Your model references the package of the element you extend.

## Element types

| Element type | Attribute in the generated class |
|---|---|
| Class | `[ExtensionOf(classStr(<Name>))]` |
| Table | `[ExtensionOf(tableStr(<Name>))]` |
| Form | `[ExtensionOf(formStr(<Name>))]` |
| Data Entity | `[ExtensionOf(tableStr(<Name>))]` |
| View | `[ExtensionOf(tableStr(<Name>))]` |
| Map | `[ExtensionOf(mapStr(<Name>))]` |

For other types you get a message such as *Queries can't have a code extension.*

## How to use it

### Where to find it

| Place | How |
|---|---|
| Application Explorer | Right-click a class, table, form, data entity, view or map > **Create Code Extension** |
| Project view | Same context menu entry |
| Element Designer | Right-click the root node > **Create Code Extension** |
| New Element | Pick **Code extension (Chain of Command)** in the Code group |
| Command Palette | **F&O Studio: Create Code Extension** |
| X++ code view (quick fix) | On the header of a method of a read-only element: light bulb > **Create Chain of Command wrapper for** *method* |

### Steps

1. Right-click the element, for example class `SalesFormLetter`, and choose **Create Code Extension**. From the Command Palette, type at least three characters of the name and pick the element.
2. The **Create code extension** input box suggests `<Element>_<Model>_Extension`, for example `SalesFormLetter_ContosoExtensions_Extension`.
3. Keep or change the name. It must be a valid class name ending with `_Extension`; otherwise the box shows *Use a valid class name ending with _Extension.*
4. Press Enter. The class is created in your model, added to the project and opened in the [X++ code view](XPP-Code-View).

### The generated class

For table `CustTable` in model `ContosoExtensions`:

```xpp
[ExtensionOf(tableStr(CustTable))]
final class CustTable_ContosoExtensions_Extension
{
}
```

You then add wrapper methods. A wrapper has the same signature as the method it wraps and must call `next`:

```xpp
[ExtensionOf(tableStr(CustTable))]
final class CustTable_ContosoExtensions_Extension
{
    public boolean validateWrite()
    {
        boolean result = next validateWrite();

        if (result && !this.CustGroup)
        {
            result = checkFailed("Customer group is required.");
        }

        return result;
    }

}
```

Use [Implementations and Chain of Command](Implementations-and-Chain-of-Command) to see the wrappers other models already have on the same method.

## The Chain of Command wrapper quick fix

When you read the code of a standard element in the code view, you cannot edit it. The quick fix creates the wrapper for you:

1. Open the code of a standard class, table, form, data entity, view or map, for example `SalesFormLetter`.
2. Put the cursor on the header of a method that is not `private`, for example `run`.
3. Open the light bulb (Ctrl+. in VS Code's default keymap) and choose **Create Chain of Command wrapper for run**.
4. The input box (title **Chain of Command wrapper for SalesFormLetter.run**) suggests `SalesFormLetter_<Model>_Extension`. The class is created if it does not exist.
5. F&O Studio:
   - creates the class with the `[ExtensionOf(...)]` attribute and the wrapper method, or
   - adds the wrapper to the existing class when it is already an extension of the same element in your model, or
   - tells you *SalesFormLetter_ContosoExtensions_Extension already wraps run.* when the method is already there.
6. The class opens with the cursor on the wrapper.

The wrapper copies the method's modifiers (without `abstract`, `final`, `server` and `client`), its return type and its parameters (type and name; default values are not copied). For a `void` method it calls `next` and nothing else; otherwise it keeps the result and returns it:

```xpp
public void run()
{
    next run();
}
```

```xpp
public boolean validateWrite()
{
    boolean result = next validateWrite();

    return result;
}
```

The quick fix stops with an error when:

- the class name exists in a model that is not yours (*... exists in ..., which is not one of your models.*);
- the class exists but is not an extension of the element (*... exists but is not an extension of SalesFormLetter.*);
- F&O Studio cannot read the method header (*Could not read the header of run.*).

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.project` | (empty) | The D365FO project of the workspace. Its model receives the class; without a project you pick one of your custom models. |

## How it works

1. **Create Code Extension** is `createCodeExtension` in [src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts). The supported types and their intrinsic functions are the `CodeExtensionFunctions` table in [src/aot.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/aot.ts); tree nodes of those types get the `coc` context value that shows the menu entry.
2. The class is created by the `create_object` bridge action with the declaration above and `formatCode: false`, so the server stores the source as written. The server refuses names that already exist.
3. `add_to_project` adds the class to the `.rnrproj`, the trees refresh and the class opens in the code view.
4. The quick fix is in [src/productivity/quickFixes.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/productivity/quickFixes.ts). It parses the method header from the code view, checks whether the class exists with `find_object` and `read_object`, then calls `create_object` (new class with the method) or `update_object` (method added to the existing class).

## Limitations

- The command creates an empty class; you write the wrappers (or use the quick fix for one method at a time).
- The quick fix is offered on read-only elements (outside your models) and not on `private` methods, which cannot be wrapped.
- The quick fix copies parameters as type and name only. Check the wrapper before you build; the compiler reports signature mismatches ([Compiler Diagnostics](Compiler-Diagnostics)).
- Classes go only to your own models.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| **Create Code Extension** is not in the context menu | The element type does not support Chain of Command | Use a class, table, form, data entity, view or map |
| *Use a valid class name ending with _Extension.* | The name does not end with `_Extension` or has invalid characters | Fix the name |
| *... already exists (model ...). Nothing was changed* | A class with that name exists | Use another name, or open the existing class and add methods |
| The quick fix is missing on a method | The element is in your model (editable), the method is `private`, or the cursor is not on the method header | Put the cursor on the header of a non-private method of a standard element |
| Build error on the wrapper | Signature differs from the base method, or `next` is missing | Copy the exact signature; every wrapper must call `next` |

## Related

- [Create Extension](Create-Extension)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Quick Fixes](Quick-Fixes)
- [Event Handlers](Event-Handlers)
- [X++ Code View](XPP-Code-View)
- [Standard Code Drift](Standard-Code-Drift)
- [Scenario: Extend a Standard Form and Table](Scenario-Extend-a-Standard-Form-and-Table)
