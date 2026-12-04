# Forthcoming: Custom Controls, Resources, Native Trees and XDS

> **Unreleased. Not part of v0.19.1.** This page describes forthcoming metadata and editor support. Check the release notes for availability. It does not document a wizard, claim a runtime-tested JavaScript control, or promise that locally authored metadata has been deployed.

## Start with a standard control

Use a standard/native D365FO control first. A custom JavaScript-backed form control is a last resort: establish that a standard control or an existing extensible control cannot meet the requirement, and have the platform owner confirm the supported runtime contract.

F&O Studio already writes `Type: Custom` control metadata with an extension name and extension properties. The forthcoming release adds typed extension properties (`extensionPropertyTypes`, a `CompilerBaseType` per property) and extension components (`extensionComponents`), and `xpp_get_form_layout` reports them.

## Building a JavaScript-backed control

The chain is built manually; there is no wizard. A typical extensible control has:

1. **X++ build class** (design-time properties) and **runtime class** (server-side behaviour). Create these as ordinary classes with `xpp_create_object` or the editor.
2. **HTML, JavaScript and CSS resources** (`AxResource`). **The developer creates these manually**, for example in Visual Studio (add a Resource to the project and pick the file). F&O Studio does not create resources or write their content, and agents only describe what each file must contain.
3. **The form control.** Add a `Custom` control that names the control extension, with its properties and components. For an `AxFormExtension`, inspect the target form with `xpp_get_form_layout` first, then place it:

   ```json
   {
     "objectType": "AxFormExtension",
     "objectName": "<BaseForm>.<Suffix>",
     "modelName": "MyModel",
     "controls": [{
       "name": "MyCustomControl",
       "controlType": "Custom",
       "parent": "<container from xpp_get_form_layout>",
       "position": "end",
       "extension": "<ControlExtensionClass>",
       "extensionProperties": { "<property>": "<value>" },
       "extensionPropertyTypes": { "<property>": "Int32" },
       "extensionComponents": ["<component name>"]
     }]
   }
   ```

   Replace the placeholders with what the control extension actually defines. The metadata does not link a resource to the control by itself; the build class declares which resources the control loads.
4. **Build and test.** Build the model, then test the control in a non-production environment. The F&O Studio preview shows the control as a placeholder and never runs its scripts, so it can't confirm runtime behaviour.

## Native tree preview

The form preview can show a **sample hierarchy** for a native tree control. It is placeholder presentation only, not live business data and not a test of the control's data-source behavior.

## XDS policy metadata

Forthcoming New Element support is expected to expose `AxSecurityPolicy` metadata. The shape includes a `PrimaryTable`, `Query` and `ContextType`, plus the applicable context value (`RoleName` for a role-name context, otherwise `ContextString`). The query and primary table must exist and the simple query must contain the primary table. Constrained entities are typed as `AxSecurityPolicyConstrainedTable` (with a table relation) or `AxSecurityPolicyConstrainedExpression` (with an expression value).

The forthcoming New Element UI defaults a new policy to `Enabled=No`. This is a **UI default only**, not a universal constraint on policy creation: `xpp_create_object` can receive `Enabled=Yes`. Creating or editing policy metadata does not establish safe or effective access. Review the query, context and constrained entities with a security specialist, then test effective access in a non-production environment before considering deployment.

XDS policies are listed for review by the BI security draft generator; they are **not translated** into BI row predicates. See [Security Model](Security-Model) and [Agent Tools: Analysis](Agent-Tools-Analysis).

## Related

- [New Element](New-Element)
- [Agent Tools: Metadata](Agent-Tools-Metadata)
- [Form Designer and Preview](Form-Designer-and-Preview)
- [Security Model](Security-Model)
