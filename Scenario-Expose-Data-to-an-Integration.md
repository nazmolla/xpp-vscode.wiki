# Scenario: Expose Data to an Integration

This walkthrough is for developers and integration consultants who need to give an external system access to
D365FO data: read and write over OData, bulk import and export with data management, or call an action through a
custom service. It goes from picking the right entity to calling it on your UDE and saving the request for the
integration team.

## The situation

An external CRM needs three things from D365FO:

1. **Customer groups**, including the credit category you added to `CustGroup` in
   [Scenario-Extend-a-Standard-Form-and-Table](Scenario-Extend-a-Standard-Form-and-Table) (field
   `ContosoCreditCategory`). Read over OData, nightly.
2. **Delivery priorities**, your own setup table `ContosoDeliveryPriority` from
   [Scenario-Build-a-Feature-End-to-End](Scenario-Build-a-Feature-End-to-End). Read over OData and loaded once with data
   management.
3. An **action**: the CRM asks D365FO to put a customer on credit review. That is a request with logic, not a row to
   write, so it fits a custom service.

| Need | Choice | F&O Studio |
| --- | --- | --- |
| Customer groups with the new field | Standard entity `CustCustomerGroupEntity` (public collection `CustomerGroups`, staging `CustCustomerGroupEntityStaging`), extended | **Create Extension** on the entity, **Try Data Entity (OData)…** |
| Delivery priorities | New entity over `ContosoDeliveryPriority` | **New Data Entity…** |
| Put a customer on credit review | Custom service | **New Custom Service…**, **Try Service Operation…** |

## What you need

| Need | Why |
| --- | --- |
| A connected UDE ([Connect-to-Environment](Connect-to-Environment)) | Try Data Entity and Try Service Operation call the active environment's web client URL with your Microsoft sign-in. |
| The `ContosoExtensions` project open | New elements go to the project's model. |
| A label file with an en-US language in the model | The wizards' labels. |
| A workspace folder | Saved requests go to `.xpp/requests/` in it. |
| Rights on the environment to read the entity and call the service | Calls run with your account. |

Try Data Entity (OData)… and Try Service Operation… are *preview* features. Both appear on the context menu of an
entity or service in the Application Explorer or project view, not in the command palette.

## Step by step

### Phase 1: Find the standard entity

1. Press `Ctrl+Alt+O` and type `CustCustomerGroupEntity`. The element designer shows its data sources, fields, keys
   and properties. Check **IsPublic** (Yes), **PublicEntityName** (`CustomerGroup`), **PublicCollectionName**
   (`CustomerGroups`), **DataManagementEnabled** and **DataManagementStagingTable**
   (`CustCustomerGroupEntityStaging`).
2. Check which fields it maps: `CustomerGroupId`, `Description`, `PaymentTermId` and others. The new
   `ContosoCreditCategory` field is not there; you add it in phase 3.
3. Right-click the entity > **Who Can Access**: the privileges, duties and roles that reach it. The integration's app
   user needs one of them. See [Who-Can-Access](Who-Can-Access).
4. Right-click > **Analyze Performance**: for a data entity it also checks readiness: public names, keys, staging
   fields, mandatory fields and set-based processing. See [Analyze-Performance](Analyze-Performance).

Prefer a standard entity, then an extension of one, then a new entity.

### Phase 2: Try the standard entity

1. Right-click `CustCustomerGroupEntity` > **Try Data Entity (OData)…**. If the entity is not public (IsPublic = Yes and
   a PublicCollectionName are needed), it says so.
2. Enter an optional `$filter` (for example `dataAreaId eq 'usmf'`), pick `$top` (10, 50 or 200) and the companies:
   **All companies (cross-company=true)** or **Default company only**.
3. F&O Studio sends `GET /data/CustomerGroups?...` to the active environment with your sign-in and shows the response
   beside the editor, with the status line on top.
4. Click **Save as .http** to keep the request in `.xpp/requests/` (REST Client format). The access token is never
   written to the file: it is a `{{token}}` variable.

See [Try-Data-Entity-OData](Try-Data-Entity-OData).

### Phase 3: Extend the standard entity with the new field

1. Right-click `CustCustomerGroupEntity` > **Create Extension** > accept `CustCustomerGroupEntity.ContosoExtensions`.
   The designer opens with the entity's nodes; your own are in bold.
2. Add a mapped field `ContosoCreditCategory` on the `CustGroup` data source's field of the same name.
3. The staging table needs the same field, or data management can't import it: extend
   `CustCustomerGroupEntityStaging` with **Create Extension** and add the field there too. The agent tools do both in
   one step (entity extensions include their staging tables), so this is a good part to hand to Copilot.
4. Run **Analyze Performance** on the entity again: readiness findings point at missing staging fields.
5. Run **Build Project** and fix Problems.

See [Create-Extension](Create-Extension).

### Phase 4: Create a new entity for your own table

1. Run **New Data Entity…** (Dynamics 365 view > Create, or **New Element…** > Wizards > Data entity).
2. Answer the prompts:
   - table: `ContosoDeliveryPriority`;
   - entity name: `ContosoDeliveryPriorityEntity` (proposed);
   - label: what users see in data management;
   - public name (OData, singular): proposed from the table name, without a short all-capitals prefix such as `ABC`
     (`ContosoDeliveryPriority` stays as it is); type `DeliveryPriority`;
   - public collection name (OData, plural): proposed as the public name plus `s`; type `DeliveryPriorities`;
   - fields: all supported fields are preselected; RecId references and containers are not offered.
3. The entity key comes from the table's replacement key (else its primary index). If the table has none, the wizard
   asks for the key fields. The key fields must be among the picked fields.
4. The wizard creates, all or nothing:
   - the staging table `ContosoDeliveryPriorityEntityStaging` with the data management fields (`DefinitionGroup`,
     `ExecutionId`, `IsSelected`, `TransferStatus`) and the picked fields;
   - the entity: public, data management enabled, category Reference, the key, and the company context when the table
     saves data per company;
   - the privileges `ContosoDeliveryPriorityEntityView` (Read) and `ContosoDeliveryPriorityEntityMaintain` (Read,
     Update, Create, Delete).
5. The message says: add the privileges to duties, build and synchronize the database; the entity is then at
   `/data/DeliveryPriorities` and in data management.

See [Wizard-Data-Entity](Wizard-Data-Entity).

### Phase 5: Create the custom service

1. Run **New Custom Service…** (Dynamics 365 view > Create).
2. Answer: name `ContosoCreditReviewRequest` and a description.
3. It creates the request and response contracts (`ContosoCreditReviewRequestRequest`, `...Response`), the service class
   with a `process` operation that runs in the request's company inside a transaction and returns success and a
   message, the service `ContosoCreditReviewRequestService`, the service group `ContosoCreditReviewRequestServiceGroup`
   and the privilege `ContosoCreditReviewRequestInvoke`.
4. The message gives the endpoint after deployment:
   `/api/services/ContosoCreditReviewRequestServiceGroup/ContosoCreditReviewRequestService/process`.
5. Click **Open Service Class**. Replace the request's sample `Description` member with your fields (for example the
   customer account) and write the logic where the comment says.

Pick a short base name: the wizard appends `Request`, `Response`, `Service` and `ServiceGroup`. See
[Wizard-Custom-Service](Wizard-Custom-Service).

If the CRM should *be told* when something happens rather than call D365FO, use **New Business Event…** instead. See
[Wizard-Business-Event](Wizard-Business-Event).

### Phase 6: Security

1. Add the entity privileges and `ContosoCreditReviewRequestInvoke` to a duty, and the duty to the role of the
   integration's app user. Use **New Element…** > **Security duty** / **Security role**, or extensions of standard
   ones.
2. Run **Find Security Gaps**: services and entities no privilege covers show here. See
   [Find-Security-Gaps](Find-Security-Gaps).
3. **Analyze License** on the role shows the license it needs. See [Analyze-License](Analyze-License).

### Phase 7: Build, deploy, call

1. **Build Project**, then **Run Best Practice Checks on Project**.
2. **Deploy Models to Environment** with database sync **Module**: the entities and staging tables need it. See
   [Deploy-to-Environment](Deploy-to-Environment).
3. Right-click `ContosoDeliveryPriorityEntity` > **Try Data Entity (OData)…**: the new collection answers.
4. Right-click the service `ContosoCreditReviewRequestService` > **Try Service Operation…**:
   - pick the operation (`process`);
   - confirm the service group (proposed from the service name);
   - a JSON request body opens, filled from the operation's data contract (members of `[DataMember]` parm methods,
     with sample values);
   - edit it, then click **Send** or **Save as .http**. **Send** asks first ("The service runs its code with your
     account and may change data.").
5. Hand the saved `.http` files to the integration team. They set their own token.

See [Try-Service-Operation](Try-Service-Operation).

### Phase 8: Data management and errors

1. In the web client, data management lists the new entity. Export a template, fill it, and import into a test
   company. This is standard D365FO, not F&O Studio.
2. When an import fails with a message such as "Field 'Delivery priority' must be filled in.", paste it into
   **Find Message Source**. For "must be filled in" it lists the mandatory fields with that label first. See
   [Find-Message-Source](Find-Message-Source).
3. Check the staging rows with **Browse Table Data** on `ContosoDeliveryPriorityEntityStaging`.

## Doing it with Copilot

**F&O Integration** designs, builds and troubleshoots integrations. It may change elements after you allow it, in a
development environment.

> The CRM needs customer groups with our new ContosoCreditCategory field over OData, delivery priorities over OData
> and data management, and a way to put a customer on credit review. Pick standard entities where possible, extend
> CustCustomerGroupEntity with the field (and its staging table), create an entity for ContosoDeliveryPriority, and
> propose a custom service for the action. Tell me keys, direction and error handling per flow.

What it does: `xpp_find_object` and `xpp_list_objects` on data entities to find standard ones, `xpp_read_object` for
fields, keys and public names, then entity extensions (with their staging tables) or new entities through
`xpp_create_object`. It builds with `xpp_build`. Run **Start Copilot Checkpoint** first.

To check the result on the environment, ask it to call the entity through the Dynamics 365 ERP MCP server if you
have it, or use **Try Data Entity (OData)…** yourself.

**F&O Data Migration** (handoff **Plan the data migration**) plans the load:

> Plan the initial load of delivery priorities and the customer group credit categories for three companies: which
> entities, keys, required fields, order and validation steps.

It reads the entities' mandatory fields and keys (`xpp_read_object`) and, for import errors, uses
`xpp_find_message_source` and the staging records.

**F&O Security & License** (read-only) checks the app user's access:

> What's the minimum role for the CRM's app user to read CustomerGroups and DeliveryPriorities and call
> ContosoCreditReviewRequestService, and what license does it need?

Checkpoints:
- Standard entities were considered before new ones.
- Entity extensions include the staging table field.
- Every entity and service is covered by a privilege; no security gaps.
- Calls work on the UDE; saved `.http` files contain no token.

## Checklist

- [ ] Standard entity found and its public names, keys and staging checked.
- [ ] Standard entity tried with Try Data Entity (OData)….
- [ ] Entity extension and staging table extension with the new field.
- [ ] New entity for the custom table, with staging table and privileges.
- [ ] Custom service created; logic written; endpoint noted.
- [ ] Privileges in duties and a role for the app user; Find Security Gaps clean.
- [ ] Built, deployed with Module sync.
- [ ] OData calls and the service call work; `.http` files saved for the integration team.
- [ ] Data management import tested; errors traced with Find Message Source.

## Related

- [Try-Data-Entity-OData](Try-Data-Entity-OData)
- [Try-Service-Operation](Try-Service-Operation)
- [Wizard-Data-Entity](Wizard-Data-Entity)
- [Wizard-Custom-Service](Wizard-Custom-Service)
- [Wizard-Business-Event](Wizard-Business-Event)
- [Create-Extension](Create-Extension)
- [Who-Can-Access](Who-Can-Access)
- [Find-Message-Source](Find-Message-Source)
- [Agents-for-Developers](Agents-for-Developers)
- [Scenario-Extend-a-Standard-Form-and-Table](Scenario-Extend-a-Standard-Form-and-Table)
