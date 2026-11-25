# Wizard: Data Entity

**New Data Entity…** creates a data entity over one table, enabled for OData and for data management, with its staging table and View and Maintain privileges. You pick the table, the public names and the fields; the wizard finds the entity key from the table's natural key. The result is what Visual Studio's data entity wizard creates, plus the two privileges.

## When to use it

- An integration must read or write the records of a table over OData (`/data/<collection>`).
- Users must import or export the table with data management (Data management workspace, packages, recurring integrations).
- You built a setup table (for example with [Wizard Table with Form](Wizard-Table-with-Form)) and want it in configuration data packages.

For extending a standard entity with new fields, use a data entity extension instead ([Create Extension](Create-Extension)).

## Before you start

- A D365FO project is open ([D365FO Projects](D365FO-Projects)).
- The metadata server runs ([Connect to Environment](Connect-to-Environment)).
- The table exists. Ideally it has a natural key: an alternate key index set as its replacement key, or a primary index on business fields. Otherwise the wizard asks which fields form the key.
- Optional: an `en-US` label file in your model, for the entity label.

## How to use it

### Where to find it

| Place | How |
|---|---|
| Dynamics 365 view | **Create > New Data Entity…** |
| New Element | **Wizards > Data entity** |
| Command Palette | **F&O Studio: New Data Entity…** |

### Prompts

| # | Prompt (title) | What to enter | Example |
|---|---|---|---|
| 1 | **New data entity: table** | The table the entity reads and writes | `ContosoVehicleGroup` |
| 2 | **New data entity: name** | Entity name with your prefix | `ContosoVehicleGroupEntity` |
| 3 | **New data entity: label** | What users see in data management | `Vehicle groups` |
| 4 | **New data entity: public name (OData, singular)** | The OData entity name | `ContosoVehicleGroup` |
| 5 | **New data entity: public collection name (OData, plural)** | The OData collection name | `ContosoVehicleGroups` |
| 6 | **New data entity: fields of ContosoVehicleGroup** | The fields the entity exposes (multi-select; all are selected at first) | `ContosoVehicleGroupId`, `Description` |
| 7 | **New data entity: key fields (... has no natural key index)** | Only when the table has no replacement key or primary index: the key fields | |

Only fields of these types are offered: string, integer, real, date, date-time, enum, GUID and time. Int64 fields (such as RecId references) and containers are not offered, because they are not staged.

The grey text in the boxes is a placeholder, not a default. An empty box or Escape cancels without creating anything.

### The entity key

The wizard reads the table's `ReplacementKey` property, or else its `PrimaryIndex`, and uses that index's fields as the entity key. Every key field must be among the fields you picked; otherwise the wizard stops with *The entity must include the key field(s) ...*. When there is no key index and you pick no key field, it stops with *The entity needs at least one key field.*

### Result

The progress notification **Creating ContosoVehicleGroupEntity…** shows each element. The final message says: *Add the privileges to duties, build and synchronize the database; the entity is then at /data/ContosoVehicleGroups and in data management.* **Open Entity** opens the entity in the designer.

## Elements created

For entity `ContosoVehicleGroupEntity` over table `ContosoVehicleGroup`:

| Element | Type | Content |
|---|---|---|
| `ContosoVehicleGroupEntityStaging` | Table | Staging table: the data management fields plus one field per picked field |
| `ContosoVehicleGroupEntity` | Data entity | Public, data management enabled, root data source on the table, one mapped field per picked field, key `EntityKey` |
| `ContosoVehicleGroupEntityView` | Security privilege | Data entity permission `Read` |
| `ContosoVehicleGroupEntityMaintain` | Security privilege | Data entity permission `Read,Update,Create,Delete` |

### Entity properties

| Property | Value |
|---|---|
| `Label` | Your label |
| `PublicEntityName` / `PublicCollectionName` | Your OData names |
| `IsPublic` | Yes |
| `DataManagementEnabled` | Yes |
| `DataManagementStagingTable` | The staging table |
| `EntityCategory` | Reference |
| `PrimaryKey` | `EntityKey` (the key fields) |
| `PrimaryCompanyContext` | `DataAreaId`, only when the table saves data per company |
| Data source | The table as root data source, Dynamic Fields = Yes |
| Fields | Mapped fields with the same names as the table fields |

### Staging table

| Part | Value |
|---|---|
| Fields | `DefinitionGroup` (EDT `DMFDefinitionGroupName`), `ExecutionId` (`DMFExecutionId`), `IsSelected` (`DMFIsSelected`), `TransferStatus` (enum `DMFTransferStatus`), then the picked fields with their EDT or enum |
| Index | `StagingIdx`: unique alternate key on `DefinitionGroup`, `ExecutionId` and the key fields; primary, cluster and replacement key |
| Properties | `TableGroup` = Staging, `TableType` = Regular, `SaveDataPerCompany` = No, `TitleField1` = the first key field, Developer documentation `@DMF:StagingDeveloperDocumentation` |

The staging table has the same field names as the entity, which data management needs for its default mapping.

## Using the entity

After build, database synchronization and deployment:

```
GET https://yourenv.operations.dynamics.com/data/ContosoVehicleGroups?cross-company=true
```

returns the records as OData JSON. Use [Try Data Entity (OData)](Try-Data-Entity-OData) to run such queries from VS Code and save them as `.http` files.

In data management, the entity is listed under its label; it can be added to import and export projects.

## After the wizard

1. Add the View and Maintain privileges to duties (for example a duty for the integration's application user).
2. Build ([Build Project and Model](Build-Project-and-Model)), synchronize the database ([Synchronize Database](Synchronize-Database)) and deploy ([Deploy to Environment](Deploy-to-Environment)).
3. In data management, refresh the entity list so the new entity is known.
4. Test a read with [Try Data Entity (OData)](Try-Data-Entity-OData), and an import with a small file.
5. Run [Analyze Performance](Analyze-Performance), [Review My Changes](Review-My-Changes) or the [Pre-Deploy Checklist](Pre-Deploy-Checklist): they check data entity readiness (public names, keys, staging fields, mandatory fields).

## Labels

The wizard creates one label (ID = the entity name, text = your label) in the first `en-US` label file of your model. It is the entity's, the staging table's and the privileges' label. Without a label file the plain text is used.

## How it works

1. The prompts are in `newDataEntity` in [src/scaffolding/wizards.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/wizards.ts). It reads the table with `read_object` (properties, indexes) and `get_table_fields`.
2. The elements are built by `dataEntityElements` in [src/scaffolding/dataEntity.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/dataEntity.ts). The entity is sent as typed metadata (view metadata, fields, keys) to `create_object` and saved by the metadata server through Microsoft's metadata API.
3. **All or nothing:** if one element fails, the ones created before it are deleted again.
4. `scripts/scaffold-test.js` creates an entity over a table built by the table-with-form builder, builds the model and deletes everything. The generated code is meant to compile without errors or warnings.

## Limitations

- One table, no joined data sources, no computed or virtual fields. Add them in the [Element Designer](Element-Designer).
- RecId references (Int64) and containers are not offered; entities usually expose the referenced record's natural key instead, which needs a joined data source.
- The entity category is always Reference.
- The wizard does not add the privileges to duties, synchronize the database or refresh the data management entity list.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *Table ... not found.* | Wrong table name | Check it with [Open Element](Open-Element) |
| *The entity must include the key field(s) ...* | You unselected a key field | Run again and keep the key fields selected |
| *The entity needs at least one key field.* | The table has no key index and you picked none | Pick key fields, or add an alternate key to the table first |
| *Table ...Staging: ... already exists ...* | The entity or staging name is taken | Choose another entity name |
| `/data/...` returns 404 after deploy | Not synchronized or not deployed, or the collection name differs | Synchronize and deploy; use the public collection name |
| The entity is not in data management | The entity list was not refreshed | Refresh the entity list in the Data management workspace |

## Related

- [New Element](New-Element)
- [Wizard Table with Form](Wizard-Table-with-Form)
- [Try Data Entity (OData)](Try-Data-Entity-OData)
- [Wizard Custom Service](Wizard-Custom-Service)
- [Scenario: Expose Data to an Integration](Scenario-Expose-Data-to-an-Integration)
- [Synchronize Database](Synchronize-Database)
