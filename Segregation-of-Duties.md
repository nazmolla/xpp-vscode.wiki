# Segregation of Duties

**Check Segregation of Duties** finds roles that hold two duties one person should not have together, such as
maintaining vendors and paying them. It checks your roles (or one role) against a set of rules: ten built-in rules for
classic financial controls, or your own rules in a JSON file you keep with your code. D365FO has segregation of duties
rules in the running application; F&O Studio checks the metadata on your machine, before the role is deployed. Visual
Studio has no equivalent.

![Segregation of duties check of the TradeSalesClerk role](images/segregation-of-duties.png)

## When to use it

- You extend a standard role with new duties and want to make sure you do not create a conflict.
- You design a new role from several standard duties.
- You prepare security for sign-off by auditors or the client's controllers (the
  [Security Report](Security-Report) includes the built-in checks).
- Your organization has its own conflict rules and you want every developer to check against them.

## Before you start

- An active D365FO configuration with its packages on disk (UDE, cloud-hosted or VHD). No sign-in or database.
- To check your own rules, a rules file (see below). Without one, the built-in rules are used.

## How to use it

### Run the check

| From | How |
| --- | --- |
| [Security View](Security-View) | Right-click a role > **Check Segregation of Duties**, or the law button in the view's title bar. |
| [Application Explorer](Application-Explorer) or the D365FO project view | Right-click a role (or a role extension) > **Check Segregation of Duties**. |
| [Element Designer](Element-Designer) | Title bar menu of a role > **Check Segregation of Duties**. |
| Dynamics 365 view | **Security** > **Segregation of Duties…** |
| Command Palette | **F&O Studio: Check Segregation of Duties** |

Run on a role, it checks that role. Run from the title bar, the Dynamics 365 view or the Command Palette, you choose:

- **Roles of your models**: every role in your models and every role your models extend with a role extension.
- **Pick a role…**: type part of a role name or label (empty lists the roles of your models), then pick one role.

### What is checked

For each role, F&O Studio collects every duty the role reaches: its own duties, duties added by role extensions, and the
duties of its sub-roles (recursively). A rule is a pair of duties (`First`, `Second`). The role conflicts with the rule
when it reaches both duties.

Rules whose duties do not exist in the installed application are skipped and listed, so a rules file written for one
version still runs on another.

### Read the result

The security panel opens, titled `Segregation of duties` (or `Segregation of duties: <role>`):

- **Summary:** `N role(s), N rule(s) checked, N conflict(s). Rules: <file path or built-in> (Edit rules)`. **Edit rules**
  runs **Edit Segregation of Duties Rules**.
- **Conflicts:**

| Column | Meaning |
| --- | --- |
| Role | The role; click it to run [Analyze License](Analyze-License) on it. |
| Rule | The rule's `Name`. |
| Severity | The rule's `Severity`. `High` rows have a red bar, any other severity a yellow bar. |
| Reason | The rule's `Reason`. |
| First, Second | The two duties; click one to open it in the designer. |

- When there is no conflict: "No conflicts."
- **Skipped rules:** each skipped rule with the duties that were not found.

**Copy as Markdown** and **Export…** copy or save the result (default file name `sod.md`, or `sod-<role>.md`).

## Built-in rules

| Name | First duty | Second duty | Severity | Reason |
| --- | --- | --- | --- | --- |
| Vendor master vs vendor payments | `VendVendorMasterMaintain` | `PaymVendorPaymentsMaintain` | High | Create or change a vendor (bank account) and pay it. |
| Vendor master vs vendor invoices | `VendVendorMasterMaintain` | `VendInvoiceVendorInvoicesMaintain` | High | Create a vendor and invoice it. |
| Purchase orders vs vendor invoices | `PurchOrderMaintain` | `VendInvoiceVendorInvoicesMaintain` | Medium | Order and invoice the same goods. |
| Vendor payments vs payment approval | `PaymVendorPaymentsMaintain` | `PaymVendorPaymentTransactionsApprove` | High | Enter and approve the same payment. |
| Bank accounts vs vendor payments | `BankBankAccountsMaintain` | `PaymVendorPaymentsMaintain` | High | Change bank accounts and pay. |
| Customer master vs customer payments | `CustCustomersMaintain` | `PaymCustomerPaymentsMaintain` | Medium | Create a customer and post its payments. |
| Customer payments vs payment approval | `PaymCustomerPaymentsMaintain` | `PaymCustPaymentTransactionsApprove` | Medium | Enter and approve the same payment. |
| Credit limits vs sales orders | `CredManCustCreditAdjustmentsMaintain` | `SalesOrderMaintain` | Medium | Raise a credit limit and sell against it. |
| Fixed assets vs fixed asset approval | `AssetFixedAssetsMaintain` | `AssetFixedAssetsApprove` | Medium | Create and approve the same asset. |
| Security administration vs journals | `SysSecSecurityMaintain` | `LedgerJournalsAndTransactionsMaintain` | High | Grant yourself access and post. |

Any of these duties that does not exist in your application version makes its rule show under **Skipped rules**.

## Your own rules

### The rules file format

The rules file is a JSON array. Each rule is an object with five properties:

| Property | Meaning |
| --- | --- |
| `Name` | A short name shown in the Rule column. |
| `First` | The name of the first duty (`AxSecurityDuty`). |
| `Second` | The name of the second duty. |
| `Severity` | Free text. `High` is shown in red; anything else (for example `Medium`, `Low`) in yellow. |
| `Reason` | Why the pair is a conflict, shown in the Reason column. |

Example with one built-in rule and one rule on a custom duty:

```json
[
    {
        "Name": "Vendor master vs vendor payments",
        "First": "VendVendorMasterMaintain",
        "Second": "PaymVendorPaymentsMaintain",
        "Severity": "High",
        "Reason": "Create or change a vendor (bank account) and pay it."
    },
    {
        "Name": "Order status override vs sales orders",
        "First": "ContosoOrderStatusOverrideMaintain",
        "Second": "SalesOrderMaintain",
        "Severity": "Medium",
        "Reason": "Change an order's status and enter orders."
    }
]
```

Write the property names exactly as above. The file replaces the built-in rules: copy the built-in rules you want to keep
into it.

### Create and edit the file

Run **Edit Segregation of Duties Rules** (Security view `...` menu, Dynamics 365 view **Security** group, the **Edit
rules** link in a result, or the Command Palette):

1. If `xpp.security.sodRulesFile` is set, it opens that file.
2. If it is empty and a folder is open, it uses `.xpp\sod-rules.json` in the first workspace folder. With no folder
   open, it asks where to save the file.
3. If the file does not exist, it is created with the ten built-in rules.
4. If the setting was empty, it is set to the file's full path: in the workspace settings when a folder is open, in the
   user settings otherwise.
5. The file opens in the editor. Save it; the next check uses it.

Commit `.xpp\sod-rules.json` with your code so the whole team checks against the same rules.

## Options and settings

| Setting | Default | Effect |
| --- | --- | --- |
| `xpp.security.sodRulesFile` | empty | Path of the rules file. Empty uses the built-in rules. A relative path is under the first workspace folder; `${workspaceFolder}` is replaced by the first workspace folder. |

See [Settings Reference](Settings-Reference).

## How it works

- Commands `xpp.security.checkSod` and `xpp.security.editSodRules` in
  [src/security/index.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/security/index.ts). Before calling the
  server, the extension reads the rules file and checks that it is valid JSON.
- It calls the server's `security` language action with `op: 'sod'`, the role (if any) and the file's text as
  `rulesJson`.
- [server/Ported/Tools/SecurityAnalysis.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/SecurityAnalysis.cs)
  (`SegregationOfDuties`) parses the rules, falls back to `DefaultSodRules` when there are none, skips rules with a
  missing duty, expands each role with the same expansion as [Analyze License](Analyze-License) and reports every rule
  whose two duties the role reaches.
- Copilot uses `xpp_analyze_security` with `op=sod`; agents can pass their own rules in `rulesJson` with the same format
  (see [Agent Tools: Analysis](Agent-Tools-Analysis)).

## Limitations

- Rules are duty pairs only. Conflicts between privileges, or between duties held through two different roles of the
  same user, are not checked: the check works per role and does not know user role assignments.
- The [Security Report](Security-Report) always uses the built-in rules, not your rules file.
- Metadata only: segregation of duties rules configured in the environment are not read.
- Recent security edits may need **Refresh Security** in the [Security View](Security-View).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| "The segregation of duties rules file ... was not found. Fix xpp.security.sodRulesFile or clear it to use the built-in rules." | The setting points to a missing file. | Correct the path, clear the setting, or run **Edit Segregation of Duties Rules** after clearing it. |
| "sod-rules.json is not valid JSON: ..." | Syntax error in the file. | Fix the JSON at the position the message gives. |
| The summary names your file but the built-in rules seem to run | The file is valid JSON but not an array of rule objects, or the array is empty; the server then uses the built-in rules. | Make the file a JSON array of objects with `Name`, `First`, `Second`, `Severity`, `Reason`. |
| A rule is under **Skipped rules** | One of its duties does not exist in this application version (or is misspelt). | Check the duty name with [Open Element](Open-Element). |
| "Role '<name>' not found." | The role is not in the metadata or the index is stale. | Check the name; click **Refresh Security**. |

## Related

- [Security View](Security-View)
- [Analyze License](Analyze-License)
- [Security Report](Security-Report)
- [Find Security Gaps](Find-Security-Gaps)
- [Settings Reference](Settings-Reference)
- [Scenario: Design a security role and reduce license cost](Scenario-Design-a-Security-Role-and-Reduce-License-Cost)
