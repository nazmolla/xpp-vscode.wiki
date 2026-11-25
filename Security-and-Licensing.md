# Security and Licensing

All analysis reads the metadata of every package; no environment needed.

## Security view

Your models' roles and the standard roles they extend, each with its user license. Expand a role down to duties, privileges, entry points and grants.

![Security view](images/security-view.png)

## Analyze License

Shows the license a role, duty or privilege needs, which entry points drive it, and where read-only access would lower it.

![Analyze License](images/analyze-license.png)

## Who Can Access

For a menu item, form, table or data entity: the privileges, duties and roles that reach it.

![Who Can Access](images/who-can-access.png)

## Security gaps

**Find Security Gaps** checks your models' security:

| Severity | Finding |
| --- | --- |
| Error | Menu item that no privilege grants (only System administrator can open it) |
| Error | Privilege entry point that points to a menu item that doesn't exist |
| Warning | Privilege in no duty or role (nobody gets it), or a privilege that grants nothing |
| Warning | A *View* privilege that grants more than Read, or that raises the license |
| Info | Action menu item granted more than Invoke |

Results can be copied as Markdown or exported.

## Segregation of duties

**Check Segregation of Duties** checks roles against rules (built in, or your own file in `xpp.security.sodRulesFile`). **Edit Segregation of Duties Rules** writes the rules to a JSON file you can change.

![Segregation of duties](images/segregation-of-duties.png)

## Security Report

**Security Report…** for sign-off, as Markdown or CSV.

## With Copilot

`xpp_analyze_security` gives agents the same analysis. The **F&O Security & License** and **F&O Role Designer** agents use it.
