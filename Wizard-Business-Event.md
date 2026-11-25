# Wizard: Business Event

**New Business Event…** creates a business event for a table: the contract class with one data member per field you pick, the event class registered in the business event catalog, and a Chain of Command extension of the table's `insert` or `update` that sends the event when it is enabled. It follows the standard pattern (precedent: `HireActionBusinessEvent`). Visual Studio has no wizard for this.

## When to use it

- An external system (Power Automate, Azure Service Bus, Event Grid, an HTTPS endpoint) must react when records of a table are created or changed.
- You want the event in the business event catalog with a name, description and category, ready to activate in the web client.

## Before you start

- A D365FO project is open ([D365FO Projects](D365FO-Projects)).
- The metadata server runs ([Connect to Environment](Connect-to-Environment)).
- The table can be a standard or a custom table: the wizard does not change the table itself, it adds a Chain of Command class in your model.
- Your model references the package of the table.
- Optional: an `en-US` label file in your model, for the catalog name and description.

## How to use it

### Where to find it

| Place | How |
|---|---|
| Dynamics 365 view | **Create > New Business Event…** |
| New Element | **Wizards > Business event** |
| Command Palette | **F&O Studio: New Business Event…** |

### Prompts

| # | Prompt (title) | What to enter | Example |
|---|---|---|---|
| 1 | **New business event: table** | The table whose records the event is about | `CustGroup` |
| 2 | **New business event: fields of CustGroup the event carries** | Pick one or more fields (multi-select); the description shows each field's EDT, enum or type | `CustGroup`, `Name` |
| 3 | **New business event: when is it sent?** | **When a record is created** or **When a record is changed** | When a record is created |
| 4 | **New business event: name** | Base name with your prefix; the classes get `BusinessEvent` and `BusinessEventContract` appended | `ContosoCustGroupCreated` |
| 5 | **New business event: name in the catalog** | What users see in the business event catalog | `Customer group created` |
| 6 | **New business event: description** | One sentence for the catalog | `Sent when a customer group is created.` |
| 7 | **New business event: catalog category (module)** | A value of the `ModuleAxapta` enum, listed from the metadata | `Customer` |

The grey text in the boxes is a placeholder, not a default. An empty box, no picked field or Escape cancels without creating anything. When the table does not exist, the wizard stops with *Table ... not found.*

### Result

The progress notification **Creating business event ContosoCustGroupCreated…** shows each element. The final message reminds you: *After deploying, rebuild the business event catalog (System administration > Business events > Manage > Rebuild business event catalog) and activate the event.* **Open Event** opens the event class.

## Elements created

For base name `ContosoCustGroupCreated` on table `CustGroup`:

| Element | Type | Content |
|---|---|---|
| `ContosoCustGroupCreatedBusinessEventContract` | Class | Extends `BusinessEventsContract`; one private variable and one `parm` method per field |
| `ContosoCustGroupCreatedBusinessEvent` | Class | Extends `BusinessEventsBase`; `[BusinessEvents(...)]` attribute; `buildContract` |
| `CustGroup_ContosoCustGroupCreated_Extension` | Class | `[ExtensionOf(tableStr(CustGroup))]`; wraps `insert` (or `update`) and sends the event |

## Generated code

The contract copies the fields of the record:

```xpp
/// <summary>
/// Data of the ContosoCustGroupCreatedBusinessEvent business event.
/// </summary>
[DataContract]
public final class ContosoCustGroupCreatedBusinessEventContract extends BusinessEventsContract
{
    private CustGroupId custGroup;
    private Description name;

    public static ContosoCustGroupCreatedBusinessEventContract newFromCustGroup(CustGroup _custGroupRecord)
    {
        ContosoCustGroupCreatedBusinessEventContract contract = new ContosoCustGroupCreatedBusinessEventContract();
        contract.initialize(_custGroupRecord);
        return contract;
    }

    private void new()
    {
    }

    private void initialize(CustGroup _custGroupRecord)
    {
        custGroup = _custGroupRecord.CustGroup;
        name = _custGroupRecord.Name;
    }

    [DataMember("CustGroup"), BusinessEventsDataMember("CustGroup")]
    public CustGroupId parmCustGroup(CustGroupId _custGroup = custGroup)
    {
        custGroup = _custGroup;
        return custGroup;
    }

    [DataMember("Name"), BusinessEventsDataMember("Name")]
    public Description parmName(Description _name = name)
    {
        name = _name;
        return name;
    }

}
```

The event class registers the event in the catalog. The attribute takes the label IDs without `@`:

```xpp
/// <summary>
/// Business event sent when a CustGroup record is created.
/// </summary>
[BusinessEvents(classStr(ContosoCustGroupCreatedBusinessEventContract), "ContosoLabels:ContosoCustGroupCreatedName", "ContosoLabels:ContosoCustGroupCreatedDescription", ModuleAxapta::Customer)]
public final class ContosoCustGroupCreatedBusinessEvent extends BusinessEventsBase
{
    private CustGroup custGroupRecord;

    public static ContosoCustGroupCreatedBusinessEvent newFromCustGroup(CustGroup _custGroupRecord)
    {
        return new ContosoCustGroupCreatedBusinessEvent(_custGroupRecord);
    }

    private void new(CustGroup _custGroupRecord)
    {
        custGroupRecord = _custGroupRecord;
    }

    [Hookable(false)]
    public BusinessEventsContract buildContract()
    {
        return ContosoCustGroupCreatedBusinessEventContract::newFromCustGroup(custGroupRecord);
    }

}
```

The table extension sends the event after the record is written, only when the event is enabled:

```xpp
/// <summary>
/// Sends ContosoCustGroupCreatedBusinessEvent after a CustGroup record is inserted.
/// </summary>
[ExtensionOf(tableStr(CustGroup))]
final class CustGroup_ContosoCustGroupCreated_Extension
{
    public void insert()
    {
        next insert();
        if (BusinessEventsConfigurationReader::isBusinessEventEnabled(classStr(ContosoCustGroupCreatedBusinessEvent)))
        {
            ContosoCustGroupCreatedBusinessEvent::newFromCustGroup(this).send();
        }
    }

}
```

With **When a record is changed**, the extension wraps `update` instead. (Doc comments are generated on every method; some are left out above.)

### Field types

Each member's type is the field's EDT; without an EDT, the enum for enum fields; otherwise the primitive type (`str`, `int`, `int64`, `real`, `date`, `utcdatetime`, `guid`, `TimeOfDay`). A field whose type has no mapping (for example a container without an EDT) gets `str`; leave such fields out.

## After the wizard

1. Build and deploy ([Build Project and Model](Build-Project-and-Model), [Deploy to Environment](Deploy-to-Environment)).
2. In the web client, open **System administration > Business events**, then **Manage > Rebuild business event catalog**. The event appears in the catalog under the category you picked.
3. Set up an endpoint and activate the event for it.
4. Create a record (or change one, for an update event) and check that the endpoint receives the payload with your fields.

## Labels

The wizard creates two labels in the first `en-US` label file of your model: `<Base>Name` with the catalog name and `<Base>Description` with the description. Without a label file, the attribute gets the plain texts instead of label IDs.

## How it works

1. The prompts are in `newBusinessEvent` in [src/scaffolding/lifecycleWizards.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/lifecycleWizards.ts). It reads the table's fields with `get_table_fields` and the `ModuleAxapta` values with `read_object`.
2. The three classes are built by `businessEventElements` in [src/scaffolding/lifecycle.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/lifecycle.ts) and created with `create_object` through the metadata server.
3. **All or nothing:** if one class fails, the classes created before it are deleted again.
4. `scripts/scaffold-test.js` creates a business event on a scratch table, builds the model, and deletes everything. The generated code is meant to compile without errors or warnings.

## Limitations

- One trigger: insert or update. Events for deletes, or sent from business logic (for example after posting), must be written by hand: call `<Base>BusinessEvent::newFrom<Table>(record).send()` where the event should fire.
- The event is sent from the table's `insert` or `update`. Code that bypasses those methods (for example set-based operations with `skipDataMethods`) does not send it.
- The wizard does not rebuild the catalog or activate the event in the environment.
- Labels created before a failure stay in the label file.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *Table ... not found.* | Wrong table name | Check it with [Open Element](Open-Element) |
| *Class ...: ... already exists ...* | A generated class name is taken, for example the table already has an extension with that name | Choose another base name |
| The event is not in the catalog | The catalog was not rebuilt after deployment | **Manage > Rebuild business event catalog** |
| The event never fires | It is not activated, or records are written set-based | Activate it; check how the records are created |
| Build error on a contract member | A field type has no X++ mapping | Remove that member, or give it a suitable type |

## Related

- [New Element](New-Element)
- [Create Code Extension](Create-Code-Extension)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Scenario: Expose Data to an Integration](Scenario-Expose-Data-to-an-Integration)
- [Build Project and Model](Build-Project-and-Model)
