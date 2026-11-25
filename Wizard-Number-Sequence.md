# Wizard: Number Sequence

**Add Number Sequence…** sets up a number sequence for a new ID: it creates the extended data type, adds the data type to a module's number sequence references (a Chain of Command extension of the module's `loadModule`), adds a `numRef...()` method to the module's parameters table, and can make a field of your table get the next number when a record is created. It follows the standard pattern of `NumberSeqModuleCustomer.loadModule`. Visual Studio has no wizard for this.

## When to use it

- Records of your table need an automatic ID (request number, contract number, batch number) from a number sequence.
- You want the reference listed in the module's parameters form (**Number sequences** tab) and created by the **Generate** wizard of Number sequences.

## Before you start

- A D365FO project is open ([D365FO Projects](D365FO-Projects)).
- The metadata server runs ([Connect to Environment](Connect-to-Environment)).
- Your model references the package of the module class and parameters table you extend (for the listed modules, Application Suite).
- Optional: the table that gets the number is in your project's model and has no `initValue` method yet (then the wizard adds it).
- Optional: an `en-US` label file in your model, for the EDT's label.

## How to use it

### Where to find it

| Place | How |
|---|---|
| Dynamics 365 view | **Create > Add Number Sequence…** |
| New Element | **Wizards > Number sequence** |
| Command Palette | **F&O Studio: Add Number Sequence…** |

### Prompts

| # | Prompt (title) | What to enter | Example |
|---|---|---|---|
| 1 | **Add number sequence: ID type (EDT)** | The new extended data type with your prefix | `ContosoRequestId` |
| 2 | **Add number sequence: label** | What the ID is called | `Request number` |
| 3 | **Add number sequence: module whose parameters hold the reference** | A module from the list, or **Other module…** | Accounts receivable |
| 3a | **Module class** (only for Other module) | The `NumberSeqModule` class | `NumberSeqModuleCustomer` |
| 3b | **Parameters table** (only for Other module) | The module's parameters table | `CustParameters` |
| 4 | **Add number sequence: your table (optional)** | A table of your model whose field gets the next number in `initValue`; leave empty for none | `ContosoServiceRequest` |
| 5 | **Add number sequence: field** (only with a table) | The field that gets the number; created with the new EDT when it does not exist | `RequestId` |

Modules in the list and what the wizard extends:

| Module | Module class | Parameters table |
|---|---|---|
| Accounts receivable | `NumberSeqModuleCustomer` | `CustParameters` |
| Accounts payable | `NumberSeqModuleVendor` | `VendParameters` |
| Inventory management | `NumberSeqModuleInventory` | `InventParameters` |
| Sales and marketing | `NumberSeqModuleSalesOrder` | `SalesParameters` |
| Procurement and sourcing | `NumberSeqModulePurchaseOrder` | `PurchParameters` |
| Project management | `NumberSeqModuleProject` | `ProjParameters` |
| General ledger | `NumberSeqModuleLedger` | `LedgerParameters` |

The wizard checks that the module class and the parameters table exist (*... was not found.* otherwise) before it asks for your table.

The grey text in the boxes is a placeholder, not a default. Leaving a required box empty or pressing Escape stops the wizard before anything is created.

### Result

The progress notification **Adding number sequence ContosoRequestId…** shows each element. The final message says what was done, for example:

*Added ContosoRequestId to NumberSeqModuleCustomer. ContosoServiceRequest.RequestId gets the next number in initValue. After deploying, run Number sequences > Generate (or set up the reference on the CustParameters form's Number sequences tab).*

## Elements created

The two extension classes are named `<Module class>_<Prefix>_Extension` and `<Parameters table>_<Prefix>_Extension`. The prefix is the run of capitals at the start of the EDT name without its last capital (for `ABCRequestId` it is `ABC`). When that is empty, as for `ContosoRequestId`, the prefix is the model name.

For EDT `ContosoRequestId` in model `ContosoExtensions` with Accounts receivable:

| Element | Type | Content |
|---|---|---|
| `ContosoRequestId` | Extended data type | String, extends `Num`, Label and Help text = the label |
| `NumberSeqModuleCustomer_ContosoExtensions_Extension` | Class | `[ExtensionOf(classStr(NumberSeqModuleCustomer))]`; wraps `loadModule` |
| `CustParameters_ContosoExtensions_Extension` | Class | `[ExtensionOf(tableStr(CustParameters))]`; `numRefContosoRequestId()` |

With a table and field, the wizard also changes your table (see below).

## Generated code

The module extension registers the data type as a company-specific reference:

```xpp
/// <summary>
/// Adds the ContosoRequestId number sequence reference to NumberSeqModuleCustomer.
/// </summary>
[ExtensionOf(classStr(NumberSeqModuleCustomer))]
final class NumberSeqModuleCustomer_ContosoExtensions_Extension
{
    /// <summary>
    /// Adds ContosoRequestId to the module's references (Number sequences > Generate).
    /// </summary>
    protected void loadModule()
    {
        next loadModule();

        NumberSeqDatatype datatype = NumberSeqDatatype::construct();
        datatype.parmDatatypeId(extendedTypeNum(ContosoRequestId));
        datatype.parmReferenceHelp(literalStr("@ContosoLabels:ContosoRequestId"));
        datatype.parmWizardIsContinuous(false);
        datatype.parmWizardIsManual(NoYes::No);
        datatype.parmWizardIsChangeDownAllowed(NoYes::No);
        datatype.parmWizardIsChangeUpAllowed(NoYes::No);
        datatype.parmWizardHighest(999999);
        datatype.parmSortField(1000);
        datatype.addParameterType(NumberSeqParameterType::DataArea, true, false);
        this.create(datatype);
    }

}
```

The parameters table extension gives code a way to find the reference:

```xpp
[ExtensionOf(tableStr(CustParameters))]
final class CustParameters_ContosoExtensions_Extension
{
    /// <summary>
    /// The number sequence reference of ContosoRequestId.
    /// </summary>
    /// <returns>The reference.</returns>
    public static NumberSequenceReference numRefContosoRequestId()
    {
        return NumberSeqReference::findReference(extendedTypeNum(ContosoRequestId));
    }

}
```

### Changes to your table

When you name a table of your model without an `initValue` method, the wizard adds this method (and the field, as a string field with the new EDT, when it does not exist):

```xpp
/// <summary>
/// Defaults the record; RequestId gets the next number of ContosoRequestId.
/// </summary>
public void initValue()
{
    super();
    this.RequestId = NumberSeq::newGetNum(CustParameters::numRefContosoRequestId()).num();
}
```

When the table is not in your model or already has `initValue`, the wizard changes nothing and the message tells you the line to add yourself:

```xpp
this.RequestId = NumberSeq::newGetNum(CustParameters::numRefContosoRequestId()).num();
```

## After the wizard

1. Build and deploy; synchronize the database if a field was added ([Build Project and Model](Build-Project-and-Model), [Deploy to Environment](Deploy-to-Environment), [Synchronize Database](Synchronize-Database)).
2. In the web client, run **Number sequences > Generate**, or open the module's parameters form (for Accounts receivable, **Accounts receivable parameters**), tab **Number sequences**, and assign a sequence to the new reference.
3. Create a record: the field gets the next number.
4. Make the field read-only on the form if users must not change it.

## Labels

The wizard creates one label (ID = the EDT name, text = the label) in the first `en-US` label file of your model. It is the EDT's label and help text and the reference help in `loadModule`. Without a label file the plain text is used.

## How it works

1. The prompts and the table change are in `addNumberSequence` in [src/scaffolding/lifecycleWizards.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/lifecycleWizards.ts). It checks the module class and parameters table with `find_object`, and reads your table with `read_object` and `get_table_fields`.
2. The EDT and the two classes are built by `numberSequenceElements` in [src/scaffolding/lifecycle.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/lifecycle.ts) and created with `create_object` through the metadata server.
3. **All or nothing** for the three elements: if one fails, the ones created before it are deleted again.
4. The table change (`update_object` with the `initValue` method and, if needed, the field) runs after the elements and is not rolled back. If it fails, the message says *... could not be changed (...)*.
5. `scripts/scaffold-test.js` creates a number sequence for `NumberSeqModuleCustomer` and `CustParameters`, builds the model and deletes the elements. The generated code is meant to compile without errors or warnings.

## Limitations

- The reference is company-specific (`NumberSeqParameterType::DataArea`). Shared or other scopes need a code change in `loadModule`.
- The wizard writes `initValue` only when your table has none; otherwise you add one line yourself.
- It does not create or assign the number sequence in the environment; run **Generate** or set it up on the parameters form.
- The extension class names follow the `<Element>_<Prefix>_Extension` convention. If your model already has a class with that name (for example from [Create Code Extension](Create-Code-Extension)), the wizard fails and removes what it created; add the methods to the existing class by hand.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *... was not found.* | The module class or parameters table name (Other module) is wrong | Check the names with [Open Element](Open-Element) |
| *Class NumberSeqModuleCustomer_..._Extension: ... already exists ...* | An extension class with that name exists in your model | Add the `loadModule` wrapper and `numRef` method to the existing classes by hand |
| *... is not a table of ...: set ... yourself.* | The table is standard or in another model | Set the field in your own code or a Chain of Command extension |
| *... already has initValue: add ... to it.* | The table has `initValue` | Add the shown line to the existing method |
| The reference is not on the parameters form | Not deployed, or `loadModule` not run | Deploy, then run **Number sequences > Generate** |
| `NumberSeq::newGetNum` fails at runtime | No sequence is assigned to the reference in this company | Assign one on the parameters form |

## Related

- [New Element](New-Element)
- [Create Code Extension](Create-Code-Extension)
- [Wizard Table with Form](Wizard-Table-with-Form)
- [Database Performance Insights](Database-Performance-Insights)
- [Build Project and Model](Build-Project-and-Model)
