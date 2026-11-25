# Try Data Entity (OData)

**Try Data Entity (OData)…** queries a public data entity on the active environment over OData, with your own
Microsoft sign-in, and shows the JSON response in an editor. You choose a `$filter`, a `$top` and whether to read
across companies. You can save the request as an `.http` file to run again later, without the access token in it. It
replaces the usual detour through Postman or a browser when you build or debug an entity. Visual Studio has no
equivalent. This feature is a **preview**: it has not been verified end to end on a live environment.

## When to use it

- You created or extended a data entity and want to see what OData returns after deploying it.
- An integration reports wrong or missing values and you want to see the entity's output for one record.
- You want a ready `.http` request for a teammate or for the REST Client extension.

## Before you start

- The active environment has a web client URL: `CloudInstanceURL` in its configuration. Environments connected with
  [Connect to Environment](Connect-to-Environment) and cloud-hosted or VHD machines have one.
- The entity is in your metadata and **public**: `IsPublic` = Yes and a `PublicCollectionName` set. See
  [Wizard: Data Entity](Wizard-Data-Entity).
- The entity, with your latest changes, is deployed and the database synchronized on that environment
  ([Deploy to Environment](Deploy-to-Environment), [Synchronize Database](Synchronize-Database)). F&O Studio reads the
  entity's properties from your local metadata, but the environment answers with what is deployed.
- Your Microsoft account has access to the environment. VS Code asks you to sign in the first time.
- To save requests, a folder open in the workspace.

## How to use it

1. In **Application Explorer** or the project view, right-click a data entity and choose **Try Data Entity
   (OData)…**. The command is not in the Command Palette.
2. **`$filter` (optional).** The prompt title is `<PublicCollectionName>: $filter (optional)`. Enter an OData filter,
   for example `dataAreaId eq 'usmf'` or `CustomerGroupId eq '10'`, or leave it empty. Press Escape to cancel.
3. **`$top`.** Choose 10, 50 or 200.
4. **Companies.** Choose **All companies (cross-company=true)** or **Default company only** (your default company in
   the environment).
5. VS Code may ask you to sign in with your Microsoft account for the environment.
6. A progress notification `GET <Entity> (OData)…` shows while the request runs.
7. The response opens beside the current editor as a JSON document, pretty-printed, with two header comments:

   ```jsonc
   // GET /data/CustomersV3?$top=10&$filter=CustomerGroupId%20eq%20'10'&cross-company=true
   // 200 OK
   {
     "@odata.context": "https://yourenv.operations.dynamics.com/data/$metadata#CustomersV3",
     "value": [
       {
         "dataAreaId": "usmf",
         "CustomerAccount": "US-001",
         "CustomerGroupId": "10"
       }
     ]
   }
   ```

   (Shortened: the real response has all public fields of the entity.)

8. A notification shows the status, for example `CustCustomerV3Entity (OData): 200 OK`, with a **Save as .http**
   button.

### Save as .http

**Save as .http** writes `.xpp/requests/<Entity>_OData_.http` in the first workspace folder and opens it, for example
`.xpp/requests/CustCustomerV3Entity_OData_.http`:

```http
@baseUrl = https://yourenv.operations.dynamics.com
# @token: an access token for @baseUrl (for example from az account get-access-token --resource @baseUrl)

### CustCustomerV3Entity (OData)
GET {{baseUrl}}/data/CustomersV3?$top=10&$filter=CustomerGroupId%20eq%20'10'&cross-company=true
Authorization: Bearer {{token}}
Accept: application/json
```

The access token is never written. To run the file with an `.http` client (for example the REST Client extension),
define the `token` variable yourself, for example with a line `@token = <access token>` that you do not commit. The
comment shows one way to get a token with the Azure CLI. Running the same entity again overwrites the file.

Consider adding `.xpp/requests/` to `.gitignore` if the requests contain test data you do not want to share.

### Writing filters

The filter is sent as you type it (URL-encoded). OData uses the entity's public field names (data entity field
names), not table field names:

| Goal | `$filter` |
|---|---|
| One company | `dataAreaId eq 'usmf'` |
| One record | `CustomerAccount eq 'US-001'` |
| Starts with | `startswith(CustomerAccount, 'US-')` |
| Combine | `dataAreaId eq 'usmf' and CustomerGroupId eq '10'` |

Without **All companies**, OData returns rows of your default company only, and a `dataAreaId` filter on another
company returns nothing.

## Options and settings

There are no settings. The URL comes from the active environment's configuration (`CloudInstanceURL`); the
`xpp.financeAndOperationsUrl` setting is not used here.

## How it works

[src/integration.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/integration.ts):

1. Reads the entity with the bridge action `read_object` (`AxDataEntityView`) from the metadata server and checks
   `IsPublic` and `PublicCollectionName`.
2. Builds `GET /data/<PublicCollectionName>?$top=<n>[&$filter=<encoded>][&cross-company=true]`.
3. Reads the active environment's web client URL and keeps only its origin
   (`https://yourenv.operations.dynamics.com`). Only that origin is called.
4. Gets an access token from VS Code's Microsoft authentication provider for the scope `<origin>/.default` (it asks
   you to sign in when there is no session).
5. Sends the request with `Authorization: Bearer <token>` and `Accept: application/json`.
6. Shows the response: JSON is pretty-printed; anything else (an HTML error page, for example) is shown as it came.
7. On **Save as .http**, writes the request in REST Client format with `{{baseUrl}}` and `{{token}}` variables.

The token stays in memory for the request. The call runs from the extension host, not from the metadata server or an
agent.

## Limitations

- Preview, not verified end to end on a live environment.
- GET only: no create, update or delete through this command.
- Only `$filter`, `$top` and `cross-company`. For `$select`, `$expand`, `$orderby` or `$count`, edit the saved `.http`
  file and run it with an `.http` client.
- No paging: only the first page (`$top` rows).
- Entities that are not public (OData off) are refused.
- Only the active environment's own URL is called.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "<Entity> is not public (IsPublic = Yes and a PublicCollectionName are needed for OData)." | The entity is not exposed to OData | Set `IsPublic` to Yes and a `PublicCollectionName`, build, deploy and sync |
| "Data entity <Entity> not found." | Not in your metadata | Check the name |
| "The active environment has no web client URL (CloudInstanceURL)." | The configuration has no web client URL | Reconnect with [Connect to Environment](Connect-to-Environment) |
| `401 Unauthorized` | Your account has no access, or the token is for another tenant | Sign in with an account that is a user of the environment ([Sign-In and Authentication](Sign-In-and-Authentication)) |
| `404 Not Found` | The entity is not deployed on the environment, or the collection name changed | Deploy and synchronize; check `PublicCollectionName` |
| `200 OK` with an empty `value` | No rows match, or rows are in another company | Choose **All companies** or check the filter |
| `400 Bad Request` | The `$filter` syntax or a field name is wrong | Use public field names and OData syntax |
| "Open a workspace folder to save requests." | No folder open | Open the project folder, then save again |

## Related

- [Try Service Operation](Try-Service-Operation)
- [Wizard: Data Entity](Wizard-Data-Entity)
- [Deploy to Environment](Deploy-to-Environment)
- [Sign-In and Authentication](Sign-In-and-Authentication)
- [Scenario: Expose Data to an Integration](Scenario-Expose-Data-to-an-Integration)
- [Browse Table Data](Browse-Table-Data)
