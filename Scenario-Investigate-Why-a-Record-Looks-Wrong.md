# Scenario: Investigate why a record looks wrong

This walkthrough is for functional consultants and developers who get the question "why does this record look like
this?": a sales order total that is too high, an invoice with an unexpected discount, a voucher on the wrong account.
At the end you know which data, setup or code produced the value, you have the evidence (records, fields, values) to
show the user, and you know whether the fix is setup, data or code.

F&O Studio gives you the database (read-only by default), the table relations from the metadata, and the standard code
that computes the values, side by side.

## The situation

A sales clerk in company USMF reports: "Sales order `001234` for customer `US-004` shows a total of 1,095.00 in
Totals, but the order has two lines of 500.00 each. Why is it 95.00 more?"

The total of a sales order is more than the line amounts: charges (on the header and on lines), sales tax, and the
discounts and prices that trade agreements set on each line all play a part. You need to find out which one it is
here.

Standard objects involved:

| Object | Role |
| --- | --- |
| `SalesTable` | order header: `CustAccount`, `CurrencyCode`, `InclTax`, `TaxGroup`, `PriceGroupId`, `LineDisc`, `MultiLineDisc`, `EndDisc`, `DiscPercent` |
| `SalesLine` | lines: `ItemId`, `SalesQty`, `SalesPrice`, `PriceUnit`, `LineDisc`, `LinePercent`, `MultiLnDisc`, `MultiLnPercent`, `SalesMarkup`, `LineAmount`, `TaxGroup`, `TaxItemGroup` |
| `MarkupTrans` | charges, linked to the header or a line by `TransTableId` and `TransRecId`: `MarkupCode`, `MarkupCategory`, `Value` |
| `MarkupAutoTable` | automatic charges setup |
| `PriceDiscTable` | trade agreements: `Relation`, `ItemRelation`, `AccountRelation`, `Amount`, `Percent1`, `FromDate`, `ToDate`, `QuantityAmountFrom` |
| `SalesTotals`, `SalesLine.calcLineAmount` | the code that adds it all up |

## What you need

- A development or sandbox environment where the problem can be seen, with the data. Never investigate by changing
  production data.
- Database access from F&O Studio (see [Database Access](Database-Access)):
  - on a UDE or sandbox: **Request Database Credentials**. It asks for a reason ("Why do you need access to the
    database? The reason is recorded with the request."), the allowed IPv4 addresses and the access: **Reader** ("Read
    data only (recommended)") or **Writer**. Choose **Reader**. The credentials stay in VS Code's secret storage until
    they expire;
  - on cloud-hosted and VHD environments: the local AxDB with Windows authentication, nothing to request.
- Optional: the Dynamics 365 ERP MCP server, so Copilot agents can read the record as users see it in the client.

## Step by step

### Phase 1: Get the exact facts

1. Write down the record and the context: company (`USMF`), order (`001234`), what the user sees (Totals shows
   1,095.00), what they expected (1,000.00), and when it started.
2. If the user saw a message (for example a warning when confirming), copy it exactly. You use it in Phase 6.
3. Run **Test Database Connection** to make sure F&O Studio can reach the database. See [Database Access](Database-Access).

### Phase 2: Look at the header

1. In the [Application Explorer](Application-Explorer), right-click the table `SalesTable` and choose **Browse Table
   Data** (also in the table's designer). See [Browse Table Data](Browse-Table-Data).
2. In the data panel:
   - set **Company** to `USMF`;
   - add a column filter `SalesId` = `001234`;
   - keep the row limit low; **Refresh**.
3. Select the row. The record inspector on the right shows every field with its label, enum values with their names,
   and links to related rows (from the table relations in the metadata). Type in **Field** to filter the fields.
4. Note `CurrencyCode`, `InclTax` (are prices including tax?), `TaxGroup`, `PriceGroupId`, `EndDisc` and
   `DiscPercent`. A total discount or a price group can explain a lot.
5. Click the relation link to `CustTable` (the order customer) in the inspector to open the customer row: check its
   price group and discount groups against what the order has. The header also links to the charges group
   (`MarkupGroup`), which Phase 4 needs.

### Phase 3: Look at the lines

1. Browse `SalesLine` with the company `USMF` and the filter `SalesId` = `001234`. (The inspector's relation links
   follow the relations the browsed table defines, so they lead from a line to its order, not the other way.)
2. For each line compare:
   - `SalesQty` × `SalesPrice` ÷ `PriceUnit` (a price unit of 100 where the user assumed 1 is a classic);
   - `LineDisc` and `LinePercent` (line discount), `MultiLnDisc` and `MultiLnPercent` (multiline discount);
   - `SalesMarkup` (line charges included in the line);
   - `LineAmount`, the result.
3. Click **Open as SQL** to turn the view into an editable query, and narrow it to the columns you compare:

   ```sql
   SELECT SALESID, LINENUM, ITEMID, SALESQTY, SALESPRICE, PRICEUNIT,
          LINEDISC, LINEPERCENT, MULTILNDISC, MULTILNPERCENT, SALESMARKUP, LINEAMOUNT
   FROM SALESLINE
   WHERE DATAAREAID = 'usmf' AND SALESID = '001234'
   ```

   Run it with **Run (Ctrl+Enter)**. The query is read-only by default: one SELECT, always rolled back. See
   [SQL Query Panel](SQL-Query-Panel).
4. If the line amounts add up to 1,000.00, the difference is outside the lines: charges or tax.

### Phase 4: Find the charges

1. Run **New SQL Query** and look for charges on the header and on the lines. `MarkupTrans` points to its parent by
   table ID and record ID:

   ```sql
   SELECT m.MARKUPCODE, m.MARKUPCATEGORY, m.VALUE, m.CURRENCYCODE, m.TRANSTABLEID, m.TRANSRECID
   FROM MARKUPTRANS m
   WHERE m.DATAAREAID = 'usmf'
     AND (m.TRANSRECID = (SELECT RECID FROM SALESTABLE WHERE DATAAREAID = 'usmf' AND SALESID = '001234')
          OR m.TRANSRECID IN (SELECT RECID FROM SALESLINE WHERE DATAAREAID = 'usmf' AND SALESID = '001234'))
   ```

   Check that `TRANSTABLEID` belongs to `SalesTable` or `SalesLine` (record IDs are unique per table, not across
   tables).
2. In the example the result is one header charge `FREIGHT` with value 95.00. That is the difference.
3. Find where it came from. Browse `MarkupAutoTable` (automatic charges) for the customer, its charges group, or "all";
   enum fields show their names next to the values, so you can read the account and item codes.
4. If you need the query plan of a slow investigation query, use **Explain Plan**. See [Explain Plan](Explain-Plan).

### Phase 5: Check prices and discounts when the lines are off

If Phase 3 showed a line amount you didn't expect, look at trade agreements:

1. Browse `PriceDiscTable` with filters on `ItemRelation` (the item, or its item group), `AccountRelation` (the customer,
   or its price or discount group) and the date window `FromDate` / `ToDate`. `Relation` shows its enum name (price,
   line discount, multiline discount, total discount).
2. Check `QuantityAmountFrom`: a quantity break can switch the price.
3. Compare the order's date with `FromDate` and `ToDate`: an agreement that started or ended recently is a common
   cause.

### Phase 6: Read the code that computes the value

1. **Open Element…** (`Ctrl+Alt+O`), type `t:SalesLine`, open it, and find `calcLineAmount` in the code view (Outline or
   `Ctrl+Shift+O`). See [Open Element](Open-Element) and [X++ Code View](XPP-Code-View).
2. `F12` on calls follows the logic; hover shows labels and signatures. See [Go to Definition](Go-to-Definition) and
   [Hover](Hover).
3. For totals, open the class `SalesTotals` (charges through `calcMarkupForTable`, tax through `getTax`).
4. **Go to Implementations** (`Ctrl+F12`) on a standard method shows Chain of Command classes and handlers from your
   own and ISV models that run too. A custom wrapper can be the reason a value differs from standard. See
   [Implementations and Chain of Command](Implementations-and-Chain-of-Command).
5. If the user saw a message, run **Find Message Source** (Dynamics 365 view > Find) and paste it as shown, values
   included. It lists the labels and the code that raises it. For "Field '…' must be filled in." it lists the
   mandatory table fields with that label first. See [Find Message Source](Find-Message-Source).
6. If reading isn't enough, reproduce the order on the environment and debug: a breakpoint in
   `SalesLine.calcLineAmount` or in your wrapper. See
   [Scenario: Debug Standard Code on UDE](Scenario-Debug-Standard-Code-on-UDE).

### Phase 7: Conclude and fix

1. Write the answer in the user's terms: "The order total includes an automatic freight charge of 95.00 from the
   automatic charges setup for all customers. It is added when the order is created."
2. Show the evidence: the `MarkupTrans` row, the `MarkupAutoTable` row, the menu path of the setup.
3. Decide the fix:
   - **setup**: change or limit the automatic charge (functional);
   - **data**: correct this order in the client (remove the charge), never in SQL: SQL changes skip X++ business logic;
   - **code**: a custom wrapper computes it wrong; hand it to a developer with the method and the condition.
4. Use **Copy Database Connection Detail** or **Open Database in SQL Server Management Studio** if a colleague needs to
   look too. See [Open in SSMS](Open-in-SSMS).
5. When done, run **Forget Database Credentials** on a shared machine.

## Doing it with Copilot

Pick **F&O Data Investigator** in the agent picker. It is read-only, answers in business terms, and investigates one
record at a time.

> Sales order 001234 in USMF shows a total of 1,095.00 in Totals, but its two lines are 500.00 each. Find out where the
> extra 95.00 comes from and which setup caused it.

What it does:

| Step | Tool |
| --- | --- |
| Reads the order, lines and charges as users see them, when connected | Dynamics 365 ERP MCP server (`data_*`, `form_*`) |
| Otherwise reads the database on a development environment: one read-only SELECT per call, after your confirmation | `xppQueryData` |
| Reads the table relations to join correctly | `xpp_read_object` |
| Finds the setup and code that produced the values | `xpp_find_object`, `xpp_read_object`, `xpp_find_references` |

Checkpoints:

- Every database query shows a confirmation, **Run a read-only query on the environment database**, with the SQL. Read
  it before you allow it. The query runs read-only (SELECT only, rolled back), filters by company
  (`DATAAREAID = 'usmf'`, lower case), returns 50 rows by default and at most 500. The agent never sees the
  credentials. If it answers that there is no database access, run **Request Database Credentials** yourself.
- The agent keeps queries narrow: specific records, few columns, row limits.
- Its answer: what happened to the record, step by step, with the evidence and the setup or action that caused it, and
  how to correct it.

Then:

- Handoff **Check the setup** switches to **F&O Setup Advisor**: "Check the automatic charges setup for USMF and tell
  me which rule adds freight to every order." It reads the setup and gives a checklist: setting, current value,
  expected value, impact, fix. It changes setup only with your permission and never in production.
- If the user had an error message, start with **F&O Functional Triage** instead: "A user gets 'Field 'Customer
  group' must be filled in.' when creating a customer in USMF." It finds the cause and hands code causes to
  **F&O Support**.
- If the cause is code, **F&O Support** finds the condition in the code: "SalesLine.LineAmount on order 001234 line 2
  is 10 percent lower than the trade agreement price. Which code sets it?"

See [Agents for Functional Consultants](Agents-for-Functional-Consultants).

## Checklist

- [ ] Exact facts: company, record, what the user sees, what they expected, the message text.
- [ ] Database access with Reader credentials (UDE, sandbox) or local AxDB.
- [ ] Header checked: currency, tax inclusion, price group, discounts.
- [ ] Lines checked: quantity, price, price unit, discounts, charges, line amount.
- [ ] Charges found (`MarkupTrans`) and traced to their setup.
- [ ] Trade agreements checked when line prices or discounts are off.
- [ ] Code read (and custom wrappers found) when data and setup don't explain it.
- [ ] Answer written in business terms with the evidence; fix classified as setup, data or code.
- [ ] No data changed in SQL; corrections made in the client.

## Related

- [Database Access](Database-Access), [Browse Table Data](Browse-Table-Data), [SQL Query Panel](SQL-Query-Panel),
  [Explain Plan](Explain-Plan), [Open in SSMS](Open-in-SSMS)
- [Find Message Source](Find-Message-Source), [Go to Definition](Go-to-Definition),
  [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Agents for Functional Consultants](Agents-for-Functional-Consultants),
  [Agent Tools: Build and Data](Agent-Tools-Build-and-Data)
- [Scenario: From Error Message to Fix](Scenario-From-Error-Message-to-Fix),
  [Scenario: Debug Standard Code on UDE](Scenario-Debug-Standard-Code-on-UDE)
