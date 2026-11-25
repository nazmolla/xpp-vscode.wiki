# Scenario: Design a security role and reduce license cost

This walkthrough is for functional consultants and developers who design security together. The goal: a new role
that gives a job exactly what it needs, at the cheapest user license that still works, without segregation-of-duties
conflicts, with a sign-off document for the customer. F&O Studio reads the security metadata of all packages, so you
can analyze standard and custom roles without an environment; you only need one to deploy and test the role.

## The situation

The finance team wants a role **Accounts receivable clerk – view only** for auditors and new team members. They must
look up customers, customer invoices and payment status, but never create or change anything. Today they get the
standard role **Accounts receivable clerk** (`CustInvoiceAccountsReceivableClerk`), which can also maintain
transactions, so its license follows its maintain grants.

You want to:

- reuse the standard inquiry duties of the clerk role (for example `CustCustomerMasterInquire`,
  `CustCustomerReferenceDataInquire`, `CustInvoiceCustomerInvoiceStatusInquire`,
  `CustInvoiceInvoiceAndCashPoliciesInquir`, `PaymCustomerPaymentsStatusInquire`);
- leave out every Maintain duty;
- see which license the new role needs, and what drives it;
- build the role as `ContosoARClerkViewOnly` in the model `ContosoExtensions`.

## What you need

- F&O Studio with an active environment configuration (the analysis reads metadata; no database access needed).
- To build and deploy the role: a project in `ContosoExtensions` and a development environment (UDE, cloud-hosted or
  VHD).
- To test with users: access to the environment's client as a system administrator, or the Dynamics 365 ERP MCP
  server for the agents.

## Step by step

### Phase 1: Understand the standard role

1. Open the **Security** view (F&O Studio activity bar). It has two groups: **Your roles** (roles of your models and
   the standard roles they extend, with their license) and **All roles**. Nothing loads until you expand a group;
   the first load reads the security metadata of all packages and takes up to a minute. See
   [Security View](Security-View).

   ![Security view](images/security-view.png)

2. Use **Filter Roles…** in the view's title bar and type `receivable`. All roles opens with the matching roles. Clear it
   later with **Clear Role Filter**.
3. Expand **CustInvoiceAccountsReceivableClerk**: its duties, their privileges, and down to the entry points (menu
   items) and their grants.
4. Right-click the role and choose **Analyze License**. The panel shows:
   - the license the role needs, with the number of entry points, duties and privileges;
   - **Entry points by license**: how many entry points need each license;
   - **What drives the license**: the menu items with their grant, their View and Maintain license, and the duty and
     privilege they come through;
   - **Read-only alternatives**: the menu items where granting only Read would lower the license;
   - **Missing objects**: references that don't exist in the metadata.

   The license is the highest View or Maintain user license of the menu items the role grants, depending on the
   access. See [Analyze License](Analyze-License).

   ![License analysis of a role](images/analyze-license.png)

5. Use **Copy as Markdown** in the panel to keep the result for later comparison.

### Phase 2: Check what the job needs

1. List the forms the job opens: All customers, customer details, open invoices, payment status. Find the menu items
   behind them in the [Application Explorer](Application-Explorer), for example the display menu item `CustTable`.
2. Right-click the menu item and choose **Who Can Access**. The panel lists the menu items with their View and
   Maintain license, the privileges that grant access with their grant, and the duties and roles each privilege is in.
   Select a role to analyze its license. See [Who Can Access](Who-Can-Access).

   ![Who Can Access](images/who-can-access.png)

3. From the privileges list, note the inquiry privileges and duties that grant Read. Those are the building blocks of
   the new role. Prefer standard duties over new privileges: they follow Microsoft's updates.
4. If a form the job needs is reachable only through a Maintain privilege, note it. You need a Read-only privilege for
   it (Phase 4).

### Phase 3: Create the role

1. In the project view, click `+` (**New Element…**) and pick **Security Role**. Name it `ContosoARClerkViewOnly`. See
   [New Element](New-Element).
2. In the [Element Designer](Element-Designer), set the **Label** with the label picker (find or create the label
   "Accounts receivable clerk – view only") and a **Description**. See
   [Properties Grid and Pickers](Properties-Grid-and-Pickers).
3. Add the duties: right-click **Duties** and choose **Add from Application Explorer…**, or drag the duties from the
   Application Explorer onto the node (Visual Studio's drop rules apply). Add the inquiry duties from Phase 2. See
   [Drag and Drop](Drag-and-Drop).
4. Save. Run **Build Project**.

### Phase 4: Bring the license down

1. Right-click `ContosoARClerkViewOnly` in the Security view (under **Your roles**, after **Refresh Security**) or in the
   project view, and choose **Analyze License**.
2. Read **What drives the license**. Each row is a menu item that sets the license, with its grant and the path (duty,
   privilege) it comes through. Typical causes in a "view only" role:
   - a duty that looks like an inquiry but contains a privilege with Update or Create on a menu item;
   - an action menu item (grant Invoke), whose license applies whatever you do with it;
   - a menu item whose View license is already high.
3. Read **Read-only alternatives**. These menu items would lower the license with Read only.
4. Fix them one by one:
   - remove the duty that brings the expensive grant;
   - give the menu item through your own privilege with Read only: right-click the menu item and choose **Add to
     Privilege…** > **New privilege…**, kind **View**. The suggested name is the menu item's name plus `View`; use your
     prefix instead (for example `ContosoCustTableView`) so it doesn't clash with a standard privilege. Keep only
     **Read** in the grants (the default for a View privilege on a display menu item). Then put the privilege in the
     role (or in a duty of yours). See [Add to Privilege](Add-to-Privilege).
5. Run **Analyze License** again. Repeat until the license matches what you expect for a view-only job, or until the
   remaining drivers are things the job really needs. Write down the drivers you accept, for the sign-off.

### Phase 5: Check segregation of duties

1. Right-click the role and choose **Check Segregation of Duties**. Without a selection it asks for **Roles of your
   models** or **Pick a role…**. See [Segregation of Duties](Segregation-of-Duties).

   ![Segregation of duties check](images/segregation-of-duties.png)

2. The panel lists the roles and rules checked and each conflict: role, rule, severity, reason, and the two
   conflicting duties. High severity conflicts show as errors.
3. A view-only role should have none. If your company has its own rules, run **Edit Segregation of Duties Rules**. With
   no rules file set, it writes the built-in rules to `.xpp/sod-rules.json` in the workspace and sets
   `xpp.security.sodRulesFile` to it. Change the file, then check again. Rules that name duties that don't exist are
   listed under **Skipped rules**.

### Phase 6: Check for gaps

1. Run **Find Security Gaps** and pick `ContosoExtensions`. It reports, by severity, menu items no privilege grants,
   privileges in no duty, duties in no role, over-granting, missing objects and data entities without permissions.
   See [Find Security Gaps](Find-Security-Gaps).
2. A privilege you created in Phase 4 that is in no duty is fine if the role holds it directly; the panel tells you
   what it found, and you decide.

### Phase 7: Write the sign-off document

1. Run **Security Report…**. Choose **Pick roles…** and pick `ContosoARClerkViewOnly` (and the standard clerk role, to
   compare), then **Markdown** ("sign-off document") or **CSV** ("for Excel"). Markdown opens with a preview next to
   it; CSV goes through a save dialog. See [Security Report](Security-Report).
2. Add the license analysis from Phase 4 and the accepted license drivers.

### Phase 8: Deploy and test with a user

1. Deploy the model (**Deploy Models to Environment** on a UDE; no database sync is needed for security elements). See
   [Deploy to Environment](Deploy-to-Environment).
2. In the client, assign the role to a test user (System administration > Users > Users > Assign roles). Sign in as
   the user and open every form of the job. Check that edit buttons are disabled and that forms outside the job are
   not in the menu.
3. Use the client's own security tools to confirm, for example the security configuration and the license reports
   your tenant uses. F&O Studio analyzes metadata; actual license counts come from the environment.

## Doing it with Copilot

Three agents share this work:

- **F&O Role Designer** (functional consultants) designs roles from a job description. It is read-only and hands
  building to the developer.
- **F&O Security & License** (developers and consultants) verifies a design: access chains, license impact,
  conflicts. Read-only.
- **F&O Developer** creates the privileges, duties and role.

Start with the Role Designer:

> Design a role "Accounts receivable clerk – view only". The user looks up customers, customer invoices and payment
> status. They must not create, change or post anything. Reuse standard duties where possible and keep the license as
> low as possible. Compare it with the standard Accounts receivable clerk role.

What it does:

| Step | Tool |
| --- | --- |
| Finds which privileges, duties and roles reach each menu item of the job | `xpp_analyze_security` with `op=access` |
| Ranks standard roles for a new duty by what they already reach and by name | `xpp_analyze_security` with `op=placement` |
| License of the candidate role and what drives it | `xpp_analyze_security` with `op=license` |
| Segregation-of-duties conflicts | `xpp_analyze_security` with `op=sod` |
| Reads users' role assignments in the live environment, when connected | Dynamics 365 ERP MCP server tools |

Its answer is a role design: roles and duties to assign, duties or privileges to add or remove, license per role,
conflicts and mitigations.

Then use the handoffs:

- **Verify** switches to **F&O Security & License**: "Verify the role design above for access, license and
  conflicts." It answers with the chain role > duty > privilege > entry point > access level and the cheapest license
  that still works.
- **Build the role** switches to **F&O Developer**: "Create the roles, duties and privileges designed above in
  ContosoExtensions." Before it writes, run **Start Copilot Checkpoint**; limit what it may change with **Set Copilot
  Scope…** if the project holds other work. The developer creates the elements through the metadata API, builds and
  runs best practice. See [Copilot Checkpoints and Scope](Copilot-Checkpoints-and-Scope).

More prompts:

- "Which menu items make ContosoARClerkViewOnly need more than the lowest license, and would Read-only fix them?"
- "Who can open the CustTable menu item today, and with which grant?"
- "Write a security report for ContosoARClerkViewOnly as Markdown for client sign-off." (`op=report`)

Agents change security only after you allow it, and never in production. See
[Agents for Functional Consultants](Agents-for-Functional-Consultants).

## Checklist

- [ ] The job's forms and actions are listed (what it must do and must not do).
- [ ] Standard inquiry duties reused; no Maintain duty in the role.
- [ ] Analyze License run on the new role; every license driver understood or removed.
- [ ] Read-only alternatives applied where the job only looks.
- [ ] Check Segregation of Duties: no conflicts (with your company's rules if you have them).
- [ ] Find Security Gaps: no errors in the model.
- [ ] Security Report exported for sign-off, with the license analysis.
- [ ] Role deployed and tested with a user in the client.

## Related

- [Security View](Security-View), [Analyze License](Analyze-License), [Who Can Access](Who-Can-Access)
- [Segregation of Duties](Segregation-of-Duties), [Find Security Gaps](Find-Security-Gaps),
  [Security Report](Security-Report)
- [Add to Privilege](Add-to-Privilege), [New Element](New-Element), [Element Designer](Element-Designer)
- [Agents for Functional Consultants](Agents-for-Functional-Consultants),
  [Agent Tools: Analysis](Agent-Tools-Analysis)
- [Scenario: Prepare and Ship a Release](Scenario-Prepare-and-Ship-a-Release)
