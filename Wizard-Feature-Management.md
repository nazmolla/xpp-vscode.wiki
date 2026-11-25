# Wizard: Feature Management

**New Feature (Feature Management)…** creates a feature class that appears in the **Feature management** workspace: a class implementing `IFeatureMetadata`, with its name, summary, module and default, and a static `isEnabled()` you use to guard new behaviour. **Show Feature Usage** then lists where a feature class is checked in code. The pattern follows standard features such as `QMSApprovedCustomerListFeature`. Visual Studio has no wizard for this.

## When to use it

- A change in behaviour must be switched on by an administrator per environment, instead of being active as soon as it is deployed.
- You want to ship code that stays off until a customer is ready, or that can be turned off again if it causes trouble.
- You want to find all places that check a feature before you remove the flag.

## Before you start

- A D365FO project is open ([D365FO Projects](D365FO-Projects)).
- The metadata server runs ([Connect to Environment](Connect-to-Environment)).
- Optional: an `en-US` label file in your model, for the feature name and summary.
- For **Show Feature Usage**: the cross-reference database is built for the code that checks the feature (see [Find All References](Find-All-References)).

## How to use it

### Where to find it

| Place | How |
|---|---|
| Dynamics 365 view | **Create > New Feature…** |
| New Element | **Wizards > Feature (Feature management)** |
| Command Palette | **F&O Studio: New Feature (Feature Management)…** |

### Prompts

| # | Prompt (title) | What to enter | Example |
|---|---|---|---|
| 1 | **New feature: class name** | Class name with your prefix, ending with `Feature` | `ContosoFastInvoicingFeature` |
| 2 | **New feature: name in Feature management** | What administrators see | `Fast invoicing` |
| 3 | **New feature: summary** | What turning it on changes | `Posts invoices in one step.` |
| 4 | **New feature: module** | A value of the `FeatureModuleV0` enum, listed from the metadata | `AccountsReceivable` |
| 5 | **New feature: default** | **Off by default** or **On by default** | Off by default |

The name check accepts any valid class name; ending it with `Feature` is the convention, not enforced. The grey text in the boxes is a placeholder, not a default. An empty box or Escape cancels without creating anything.

### Result

The progress notification **Creating feature ContosoFastInvoicingFeature…** runs, then the message says: *Created ContosoFastInvoicingFeature. Guard new behaviour with if (ContosoFastInvoicingFeature::isEnabled()) { ... }; after deploying, Feature management > Check for updates lists it.*

**Copy Check** copies this snippet to the clipboard:

```xpp
if (ContosoFastInvoicingFeature::isEnabled())
{
}
```

## Element created

One class, `<class name>`, added to the project.

```xpp
using System.ComponentModel.Composition;
using Microsoft.Dynamics.ApplicationPlatform.FeatureExposure;

/// <summary>
/// Feature management: ContosoFastInvoicingFeature. Check it with ContosoFastInvoicingFeature::isEnabled().
/// </summary>
[ExportAttribute(identifierStr(Microsoft.Dynamics.ApplicationPlatform.FeatureExposure.IFeatureMetadata))]
public final class ContosoFastInvoicingFeature implements IFeatureMetadata
{
    private static ContosoFastInvoicingFeature instance = new ContosoFastInvoicingFeature();

    private void new()
    {
    }

    [Hookable(false)]
    public static ContosoFastInvoicingFeature instance()
    {
        return ContosoFastInvoicingFeature::instance;
    }

    [Hookable(false)]
    public static boolean isEnabled()
    {
        return Microsoft.Dynamics.ApplicationPlatform.FeatureExposure.FeatureStateProvider::isFeatureEnabled(ContosoFastInvoicingFeature::instance());
    }

    [Hookable(false)]
    public FeatureLabelId label()
    {
        return literalStr("@ContosoLabels:ContosoFastInvoicingFeature");
    }

    [Hookable(false)]
    public int module()
    {
        return FeatureModuleV0::AccountsReceivable;
    }

    [Hookable(false)]
    public FeatureLabelId summary()
    {
        return literalStr("@ContosoLabels:ContosoFastInvoicingFeatureSummary");
    }

    [Hookable(false)]
    public WebSiteURL learnMoreUrl()
    {
        return '';
    }

    [Hookable(false)]
    public boolean isEnabledByDefault()
    {
        return false;
    }

    [Hookable(false)]
    public boolean canDisable()
    {
        return true;
    }

}
```

(Doc comments are generated on every method; they are left out above.) When the model has no label file, `label()` and `summary()` return the plain texts and the class comment shows the name text instead of the class name.

| Method | Returns |
|---|---|
| `instance()` | The single instance Feature management knows |
| `isEnabled()` | Whether the feature is on in this environment |
| `label()` | The name in Feature management |
| `module()` | The module it is listed under |
| `summary()` | What the feature does |
| `learnMoreUrl()` | Documentation link; empty |
| `isEnabledByDefault()` | `true` for **On by default**, else `false` |
| `canDisable()` | `true`: administrators can turn it off again |

## Using the feature in code

Guard the new behaviour, for example in a Chain of Command wrapper:

```xpp
[ExtensionOf(classStr(SalesFormLetter))]
final class SalesFormLetter_ContosoExtensions_Extension
{
    public void run()
    {
        if (ContosoFastInvoicingFeature::isEnabled())
        {
            // new behaviour
        }
        next run();
    }

}
```

## Show Feature Usage

**Show Feature Usage** lists every place that references a feature class, so you can review the gated code or remove the flag cleanly.

1. Right-click a class in [Application Explorer](Application-Explorer) or the project view and choose **Show Feature Usage**, or run **F&O Studio: Show Feature Usage** and pick the class.
2. The [Results view](Results-View) opens **Feature usage: ContosoFastInvoicingFeature** with the summary *N place(s) check or use ContosoFastInvoicingFeature* and the section **Code gated by the feature**.
3. Each finding is `Element.method` with the line and module. Click it to open the code at that line.
4. When nothing is found, the section says *not used: the feature gates nothing (or the cross references are not built)*.

The command queries the cross-reference database (`where_used`, up to 1000 references) and leaves out references inside the feature class itself. **Run Again** in the Results view runs it again after a build.

## After the wizard

1. Guard the new code with `isEnabled()`.
2. Build and deploy ([Build Project and Model](Build-Project-and-Model), [Deploy to Environment](Deploy-to-Environment)).
3. In the web client, open **Feature management**, select **Check for updates**, find the feature and enable it.
4. Test with the feature off and on.

## Labels

The wizard creates two labels in the first `en-US` label file of your model: ID = the class name (feature name) and `<class name>Summary` (summary). Without a label file the plain texts are used.

## How it works

1. The prompts are in `newFeature` in [src/scaffolding/lifecycleWizards.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/lifecycleWizards.ts); it reads the `FeatureModuleV0` values with `read_object`.
2. The class is built by `featureElements` in [src/scaffolding/lifecycle.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/lifecycle.ts) and created with `create_object`; on failure nothing is left.
3. **Show Feature Usage** is registered in [src/extension.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/extension.ts) and uses the `where_used` bridge action on the cross-reference database.
4. `scripts/scaffold-test.js` creates a feature class with these builders, builds the model and deletes it. The generated code is meant to compile without errors or warnings.

## Limitations

- `learnMoreUrl()` returns an empty string; fill it if you have documentation.
- `canDisable()` returns `true`; change it if the feature must not be turned off once on.
- The wizard does not enable the feature in an environment.
- Show Feature Usage finds only references in the cross-reference database; code not yet built with cross references is missing.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The feature is not in Feature management after deploy | The list was not refreshed | Select **Check for updates** in Feature management |
| *Class ...: ... already exists ...* | The class name is taken | Choose another name |
| Show Feature Usage finds nothing | No code checks the feature yet, or cross references are not built | Build with cross references, then **Run Again** |
| `isEnabled()` stays false | The feature is not enabled in this environment | Enable it in Feature management |

## Related

- [New Element](New-Element)
- [Create Code Extension](Create-Code-Extension)
- [Find All References](Find-All-References)
- [Results View](Results-View)
- [Build Project and Model](Build-Project-and-Model)
