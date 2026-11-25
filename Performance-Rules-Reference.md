# Performance Rules Reference

This page lists every rule of [Analyze Performance](Analyze-Performance) and of the agent tool
`xpp_analyze_performance`: what each rule detects, why it matters, the fix, and an example of slow code next to the
faster version. The rule id is what you see in the Problems view after **X++ performance**, for example
`X++ performance(QueryInLoop)`.

The rules are heuristics over source text and metadata. They do not know row counts. A finding on a loop over a few
setup rows can be harmless; the same finding on a loop over transactions is often the main cost of a process. Confirm
with a trace ([Analyze Trace](Analyze-Trace)) or the data ([Database Performance Insights](Database-Performance-Insights))
before large changes.

## Summary

| Rule id | Severity | Applies to | In short |
|---|---|---|---|
| [QueryInLoop](#queryinloop) | Warning | Methods | A `select`, `while select` or set-based statement inside a loop. |
| [RowOperationInLoop](#rowoperationinloop) | Info | Methods | `insert()`, `update()`, `delete()`, `doInsert()`, `doUpdate()`, `doDelete()` or `write()` on a table buffer inside a loop. |
| [UnbalancedTransaction](#unbalancedtransaction) | Warning | Methods | `ttsbegin` and `ttscommit`/`ttsabort` counts differ in the method. |
| [CrossCompany](#crosscompany) | Info | Methods | `crossCompany` without a company list. |
| [AllFields](#allfields) | Info | Methods | `while select` without a field list. |
| [ForUpdateWithoutWrite](#forupdatewithoutwrite) | Warning | Methods | `select forUpdate` on a buffer the method never updates or deletes. |
| [RowByRowFallback](#rowbyrowfallback) | Warning | Methods | `insert_recordset`, `update_recordset` or `delete_from` that the table forces to run row by row. |
| [NoMatchingIndex](#nomatchingindex) | Info | Methods | A `where` clause with `==` on fields that no index of the table starts with. |
| [TableCache](#tablecache) | Warning or Info | Tables | **CacheLookup** that does not fit the **TableGroup**. |
| [UncachedDisplayMethod](#uncacheddisplaymethod) | Info | Forms | A display method in a grid without `cacheAddMethod`. |
| [OnlyFetchActive](#onlyfetchactive) | Warning (lookup forms) or Info | Forms | A data source that reads every field but shows a few, only in grids. |
| [FormLinkType](#formlinktype) | Warning or Info | Forms | A joined data source with LinkType Delayed or Active where a join would do. |
| [EntityPublicNames](#entitypublicnames) | Warning | Data entities | Public entity without PublicEntityName or PublicCollectionName. |
| [EntityKey](#entitykey) | Warning | Data entities | No entity key. |
| [EntityStaging](#entitystaging) | Warning | Data entities | Data management enabled without a staging table, or the staging table does not exist. |
| [EntityStagingFields](#entitystagingfields) | Warning | Data entities | Entity fields missing from the staging table. |
| [EntityMandatoryFields](#entitymandatoryfields) | Warning | Data entities | Mandatory fields of the root table that the entity does not map. |
| [EntitySetBased](#entitysetbased) | Warning or Info | Data entities | Set-based processing that cannot work, or code that set-based imports skip. |

Method rules run on the methods of every analyzed element (class, table, form and data entity). Findings of the
element-level rules show the method as `(table)`, `(form)` or `(entity)` and point to the first line of the code view.

### How loops are recognized

A loop is the `{ }` body after `while`, `for`, `do` or `while select`. Nested loops count. A loop body without braces
is not tracked. Comments, strings and labels are ignored.

### How table buffers are recognized

A variable is a table buffer when it is declared with a table type in the method or in the class declaration, for
example `SalesLine salesLine;` or a parameter `CustTable _custTable`. Buffers declared with `var` are not recognized.

---

## QueryInLoop

**Severity:** Warning. **Applies to:** every method.

**Detects** one of these inside a loop body:

- a `select` statement (the message says `select firstonly inside a loop` when the select has `firstOnly`);
- a `while select` (a nested loop of queries);
- an `insert_recordset`, `update_recordset` or `delete_from`.

**Why it matters.** Each query is a round trip to SQL Server. A query inside a loop runs once per row of the loop, so a
loop over 50,000 rows sends 50,000 queries. The round trips, not the queries themselves, are usually the cost.

**Fix.**

- For `select` and `while select`: join the tables in one `while select` (`join`, `exists join`, `notexists join`),
  or move the query out of the loop.
- For a lookup with `firstOnly`: join the looked-up table into the outer `while select`, or use `exists join` /
  `notexists join` when only its existence matters.
- For set-based statements: widen the `where` clause (or join) so one statement covers every row.

**Slow:**

```xpp
SalesLine salesLine;
InventTable inventTable;

while select salesLine
    where salesLine.SalesId == _salesId
{
    select firstonly inventTable
        where inventTable.ItemId == salesLine.ItemId;

    if (inventTable.ItemType == ItemType::Service)
    {
        // ...
    }
}
```

**Faster:**

```xpp
SalesLine salesLine;
InventTable inventTable;

while select salesLine
    where salesLine.SalesId == _salesId
    join ItemType from inventTable
        where inventTable.ItemId == salesLine.ItemId
           && inventTable.ItemType == ItemType::Service
{
    // ...
}
```

**Set-based statement in a loop, and the fix:**

```xpp
// Slow: one update_recordset per customer group
while select custGroup
{
    update_recordset custTable
        setting Blocked = CustVendorBlocked::All
        where custTable.CustGroup == custGroup.CustGroup;
}

// Faster: one statement for every row
update_recordset custTable
    setting Blocked = CustVendorBlocked::All
    exists join custGroup
        where custGroup.CustGroup == custTable.CustGroup;
```

---

## RowOperationInLoop

**Severity:** Info. **Applies to:** every method.

**Detects** a call to `insert()`, `update()`, `delete()`, `doInsert()`, `doUpdate()`, `doDelete()` or `write()` on a
table buffer, inside a loop.

**Why it matters.** Each call is one database round trip and, for `insert()`/`update()`/`delete()`, runs the table's
own logic for each row. When every row gets the same change, one set-based statement does the work in a single
round trip.

**Fix.**

- Inserts: use `insert_recordset`, or collect the rows in a `RecordInsertList` (or `RecordSortedList`) and insert them
  at once.
- Updates: use `update_recordset` when every row gets the same change.
- Deletes: use `delete_from` when every row is deleted.

It is Info, not Warning, because the row-by-row loop is often needed: different values per row, logic in `update()`
that must run, or validation per record.

**Slow:**

```xpp
ContosoOrderLog log;

while select salesTable
    where salesTable.SalesStatus == SalesStatus::Backorder
{
    log.clear();
    log.SalesId     = salesTable.SalesId;
    log.CustAccount = salesTable.CustAccount;
    log.insert();
}
```

**Faster:**

```xpp
ContosoOrderLog log;

insert_recordset log (SalesId, CustAccount)
    select SalesId, CustAccount from salesTable
        where salesTable.SalesStatus == SalesStatus::Backorder;
```

Or, when the values differ per row:

```xpp
ContosoOrderLog log;
RecordInsertList list = new RecordInsertList(tableNum(ContosoOrderLog));

while select SalesId, CustAccount from salesTable
    where salesTable.SalesStatus == SalesStatus::Backorder
{
    log.clear();
    log.SalesId     = salesTable.SalesId;
    log.CustAccount = salesTable.CustAccount;
    list.add(log);
}
list.insertDatabase();
```

---

## UnbalancedTransaction

**Severity:** Warning. **Applies to:** every method that contains at least one `ttsbegin`.

**Detects** a method where the number of `ttsbegin` differs from the number of `ttscommit` plus `ttsabort`. The finding
points to the first `ttsbegin`.

**Why it matters.** A transaction opened in one method and closed in another is easy to leave open on an error path.
Long transactions hold locks, block other sessions and make the transaction log grow.

**Fix.** Open and close the transaction in the same method, around the smallest unit of work.

**Slow:**

```xpp
public void post()
{
    ttsbegin;
    this.createJournal();
    this.postLines();
    // ttscommit is in postLines()
}
```

**Faster:**

```xpp
public void post()
{
    ttsbegin;
    this.createJournal();
    this.postLines();
    ttscommit;
}
```

---

## CrossCompany

**Severity:** Info. **Applies to:** every method.

**Detects** a `select` or `while select` with the `crossCompany` keyword and no company list (`crossCompany : container`).

**Why it matters.** Without a list, the query reads the rows of every company (legal entity) in the database. In a
system with many companies that is many times more data than needed.

**Fix.** Limit it to the companies needed:

```xpp
// Slow: every company
while select crossCompany custTable
    where custTable.CustGroup == _custGroup
{
    // ...
}

// Faster: only the companies you need
container companies = ['USMF', 'USRT'];

while select crossCompany : companies custTable
    where custTable.CustGroup == _custGroup
{
    // ...
}
```

---

## AllFields

**Severity:** Info. **Applies to:** every method.

**Detects** a `while select` without a field list (no `from` keyword), which reads every field of every row.

**Why it matters.** Wide tables such as `CustTable`, `SalesTable` or `InventTable` have many fields. Reading all of
them for every row moves far more data from SQL Server to the AOS than the loop uses, and prevents covering indexes.

**Fix.** List the fields the loop uses:

```xpp
// Slow
while select custTable
    where custTable.CustGroup == _custGroup
{
    total += custTable.CreditMax;
}

// Faster
while select CreditMax from custTable
    where custTable.CustGroup == _custGroup
{
    total += custTable.CreditMax;
}
```

Do not use a field list when the loop calls methods that read other fields of the buffer, or updates the record: a
buffer read with a field list has empty values in the other fields.

---

## ForUpdateWithoutWrite

**Severity:** Warning. **Applies to:** every method.

**Detects** `select forUpdate buffer` (without a field list) on a buffer declared in the method or class, when the method
never calls `buffer.update()`, `buffer.delete()`, `buffer.write()`, `buffer.doUpdate()` or `buffer.doDelete()` and does
not `return buffer;`. Methods that return the buffer (the `find(..., _forUpdate)` pattern) are not reported.

**Why it matters.** `forUpdate` takes update locks inside a transaction. Locks that are never used block other sessions
for nothing.

**Fix.** Drop `forUpdate`. If the write happens in another method, select `forUpdate` there.

```xpp
// Slow: locks the record but only reads it
ttsbegin;
select forupdate salesTable
    where salesTable.SalesId == _salesId;
info(salesTable.SalesName);
ttscommit;

// Faster
select firstonly SalesName from salesTable
    where salesTable.SalesId == _salesId;
info(salesTable.SalesName);
```

---

## RowByRowFallback

**Severity:** Warning. **Applies to:** every method.

**Detects** an `insert_recordset`, `update_recordset` or `delete_from` whose target table makes the statement run one
row at a time. The causes it checks:

| Statement | Cause | Can it be skipped? |
|---|---|---|
| `insert_recordset` | The table overrides `insert()`. | `buffer.skipDataMethods(true)` |
| `update_recordset` | The table overrides `update()`. | `buffer.skipDataMethods(true)` |
| `delete_from` | The table overrides `delete()`. | `buffer.skipDataMethods(true)` |
| `delete_from` | The table has delete actions. | `buffer.skipDeleteActions(true)` |
| any | The table is date-effective (ValidTimeState). | No |

A cause is not reported when the method calls the matching `skip...` method on the target buffer.

**Why it matters.** The statement looks set-based but the platform turns it into a loop with one round trip per row,
plus the table's logic per row. The code reads as fast and runs as slow.

**Fix.** Remove the cause where its logic may be skipped. Database log and alerts on the table also force row by row;
they are environment setup and are not checked here (`skipDatabaseLog`, `skipEvents`).

```xpp
// Runs row by row when ContosoOrderLine overrides update()
update_recordset orderLine
    setting Processed = NoYes::Yes
    where orderLine.BatchId == _batchId;

// Set-based, when the logic in update() may be skipped for this change
orderLine.skipDataMethods(true);
update_recordset orderLine
    setting Processed = NoYes::Yes
    where orderLine.BatchId == _batchId;
```

Skipping `update()`, `insert()`, `delete()` or delete actions also skips their business logic. Check what they do
before you skip them.

---

## NoMatchingIndex

**Severity:** Info. **Applies to:** every method.

**Detects** a `select` or `while select` whose `where` clause compares fields of a table buffer with `==`, when no index
of that table (including indexes added by table extensions) starts with one of those fields. Comparisons on `RecId`
are always considered indexed. Tables without any index are not reported.

**Why it matters.** SQL Server can only seek on an index whose leading column is filtered. Without one, the query may
scan the table or a large part of it. On a large table that is the difference between milliseconds and seconds.

**Fix.** Filter on the leading field of an existing index, or add an index that starts with these fields. Weigh how
often the table is written: every index slows inserts and updates.

```xpp
// No index of ContosoOrderLog starts with CustAccount
select firstonly contosoOrderLog
    where contosoOrderLog.CustAccount == _custAccount;
```

Add an index on `CustAccount` (in the table or a table extension), or filter on the leading field of an existing
index. Check the plan with [Explain Plan](Explain-Plan) and missing indexes with
[Database Performance Insights](Database-Performance-Insights).

---

## TableCache

**Severity:** Warning or Info. **Applies to:** tables with TableType Regular.

**Detects** a **CacheLookup** that does not fit the table's **TableGroup**:

| TableGroup | CacheLookup | Severity | Message and fix |
|---|---|---|---|
| Transaction..., Worksheet..., Main | EntireTable | Warning | Every insert, update or delete flushes the whole cache on every server. Use Found (or NotInTTS) for tables written during normal work. |
| Parameter | None or NotInTTS | Info | Setup data is read far more than written. Use EntireTable for parameter tables. |
| Group, Reference, Framework | None or NotInTTS | Info | Setup data is read far more than written. Use Found, or EntireTable when the table is small. |
| Main | None | Info | `find()` lookups by key go to the database every time. Use Found so lookups by a unique index are cached. |

**Why it matters.** Record caching saves a round trip for every lookup by a unique key. A table cached entirely is
flushed on every write, on every AOS, which hurts tables that are written all day.

**Fix.** Change **CacheLookup** in the table's properties ([Element Designer](Element-Designer)). 

---

## UncachedDisplayMethod

**Severity:** Info. **Applies to:** forms.

**Detects** a grid control (at any depth inside an `AxFormGridControl`) bound to a display method of a data source
(`DataMethod`, not a static `Class::method`), when no form or data source method calls `cacheAddMethod` for that
method.

**Why it matters.** A display method in a grid runs for every row shown, every time the grid refreshes. If it queries the
database, a grid of 100 rows is 100 queries. `cacheAddMethod` makes the form compute the values together with the rows
and cache them.

**Fix.** In the data source's `init()`, after `super()`:

```xpp
[DataSource]
class ContosoOrderStatus
{
    public void init()
    {
        super();
        ContosoOrderStatus_ds.cacheAddMethod(tableMethodStr(ContosoOrderStatus, customerName));
    }
}
```

The finding gives the exact line, with the data source and table names of your form.

---

## OnlyFetchActive

**Severity:** Warning on lookup forms, Info on other forms. **Applies to:** forms.

**Detects** a form data source without **OnlyFetchActive** = Yes when all of its visible bound controls are inside grids,
and either:

- the form is a lookup form (its design pattern contains "Lookup", or its name ends with "Lookup"); or
- the table has 30 fields or more and the form shows 10 or fewer of them.

Hidden controls (Visible = No) are not counted.

**Why it matters.** Without OnlyFetchActive the form reads every field of the table for every row, even when the grid
shows three columns. Lookups open often and must be fast.

**Fix.** Set **OnlyFetchActive** = Yes on the data source, unless code reads fields of the record that no control shows
(those fields would be empty).

---

## FormLinkType

**Severity:** Warning or Info. **Applies to:** forms.

**Detects** a data source with a **JoinSource**:

- **Warning** when its fields are shown in the same grid as its join source and its **LinkType** is Delayed or Active.
  The data source is queried separately for the current parent record instead of with the grid's rows.
- **Info** when its LinkType is Active (and it is not in the parent's grid): it queries again on every move in the parent,
  even while the user scrolls.

Data sources with LinkType Passive are not reported: they are refreshed by code on purpose.

**Why it matters.** A Delayed or Active link is a second query per selected record. In the parent's grid it also shows
wrong or empty values for the rows that are not selected.

**Fix.**

- In the parent's grid: join it with LinkType InnerJoin (or OuterJoin when the record may be missing), so the grid reads
  both tables in one query.
- Elsewhere: use LinkType Delayed, which waits until the user stops on a record.

---

## EntityPublicNames

**Severity:** Warning. **Applies to:** data entities.

**Detects** an entity with **IsPublic** = Yes and an empty **PublicEntityName** or **PublicCollectionName**.

**Why it matters.** OData exposes public entities by these names. Without them the entity cannot be exposed.

**Fix.** Set PublicEntityName (singular, for example `ContosoOrderStatus`) and PublicCollectionName (plural, for example
`ContosoOrderStatuses`).

---

## EntityKey

**Severity:** Warning. **Applies to:** data entities.

**Detects** an entity with no entity key (empty **Keys** node).

**Why it matters.** OData updates and data management imports find existing records by the entity key. Without one,
updates and imports fail.

**Fix.** Add a key on the natural key fields of the root data source (for a customer entity, the customer account).

---

## EntityStaging

**Severity:** Warning. **Applies to:** data entities.

**Detects** either:

- **DataManagementEnabled** = Yes but no **DataManagementStagingTable**; or
- a staging table name that does not exist in the metadata.

**Why it matters.** Data management imports and exports go through the staging table.

**Fix.** Generate the staging table (right-click the entity > **Regenerate staging table**), or regenerate it when it is
missing.

---

## EntityStagingFields

**Severity:** Warning. **Applies to:** data entities with a staging table.

**Detects** entity fields that are mapped to a table field of one of the entity's data sources but are missing from the
staging table (fields added by staging table extensions count as present). Up to 15 names are listed. Unmapped and
computed fields, `Int64` RecId reference fields and system fields are not staged and are not reported.

**Why it matters.** Imports and exports of the missing fields fail.

**Fix.** Add the fields to the staging table, or to a staging table extension, with the same names and types.

---

## EntityMandatoryFields

**Severity:** Warning. **Applies to:** data entities.

**Detects** fields of the root data source's table with **Mandatory** = Yes that no entity field maps. Up to 10 names
are listed.

**Why it matters.** Inserts through the entity (OData, data management, dual-write) fail with a mandatory field error unless code sets these fields.

**Fix.** Map the fields, or default them in the entity's `initValue` or `mapEntityToDataSource`.

```xpp
public void mapEntityToDataSource(DataEntityRuntimeContext _entityCtx, DataEntityDataSourceRuntimeContext _dataSourceCtx)
{
    super(_entityCtx, _dataSourceCtx);

    if (_dataSourceCtx.name() == dataEntityDataSourceStr(ContosoOrderStatusEntity, ContosoOrderStatus))
    {
        ContosoOrderStatus status = _dataSourceCtx.getBuffer();
        if (!status.StatusGroup)
        {
            status.StatusGroup = 'Default';
        }
    }
}
```

---

## EntitySetBased

**Severity:** Warning or Info. **Applies to:** data entities with **EnableSetBasedSqlOperations** = Yes.

**Detects:**

- **Warning** when a data source of the entity is a view, another data entity or a table that is not Regular (a
  temporary table). Imports then fall back to row by row or fail.
- **Info** when the entity overrides `insertEntityDataSource`, `updateEntityDataSource`, `insert` or `update`. Set-based
  imports skip this code.

**Why it matters.** Set-based processing moves staging rows to the target tables with SQL statements, without running
X++ per row. It only works on regular tables, and it ignores per-row X++ logic.

**Fix.**

- For the Warning: turn off EnableSetBasedSqlOperations, or use regular tables only.
- For the Info: move the logic to the staging-to-target step, or turn off set-based processing.

---

## Related

- [Analyze Performance](Analyze-Performance)
- [Analyze Trace](Analyze-Trace)
- [Database Performance Insights](Database-Performance-Insights)
- [Explain Plan](Explain-Plan)
- [Wizard: Data Entity](Wizard-Data-Entity)
- [Try Data Entity (OData)](Try-Data-Entity-OData)
- [Agent Tools: Analysis](Agent-Tools-Analysis)
- [Scenario: Performance Tuning a Slow Process](Scenario-Performance-Tuning-a-Slow-Process)
