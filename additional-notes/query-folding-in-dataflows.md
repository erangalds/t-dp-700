# Query Folding in Dataflow Gen2

**Query folding** is the ability of a Power Query query (in **Dataflows Gen2**) to generate a single native query statement—such as a T-SQL `SELECT ... WHERE ... JOIN ... GROUP BY`—that retrieves and transforms data directly at the source system rather than pulling raw rows across the network and processing them in memory inside the Power Query Mashup Engine.

In Microsoft Fabric, maximizing query folding is generally essential for:

* **Performance:** Source databases and the Fabric SQL engine are typically much faster at filtering, joining, and aggregating large datasets than the Mashup Engine.
* **Reduced network & CU overhead:** Only the final, filtered rows travel over the network.
* **Incremental refresh:** Dataflows Gen2 **requires** query folding on the `RangeStart`/`RangeEnd` date filter steps to push partition filters down to the source.

---

### 1. Supported vs. Unsupported Data Sources

Whether a query can fold depends first on whether the underlying connector understands a native query language.

| Category | Examples | Folding Behavior |
| --- | --- | --- |
| **Fully Supported (Relational & Cloud Data)** | SQL Server, Azure SQL Database, Azure Synapse, Fabric Warehouse, Fabric Lakehouse (SQL analytics endpoint), Oracle, PostgreSQL, MySQL, Snowflake, BigQuery | Broad folding support for filtering, column selection, joins, aggregations, and sorting. |
| **Partially Supported** | OData feeds, SharePoint lists, Dataverse, Active Directory, Exchange | Support limited operations (typically basic filtering, column selection, and sorting), while complex joins or aggregations break folding. |
| **Unsupported (Flat Files & Semi-Structured)** | CSV, Excel (`.xlsx`), JSON, XML, PDF, Text files, Web scraping, Folder connectors | No query folding back to the source. Every transformation runs in the Mashup Engine—unless you enable **staging** in Fabric so downstream steps can fold to the internal Staging Warehouse. |

*(Note: Using a custom SQL statement inside `Value.NativeQuery()` can break folding for subsequent steps unless you pass `[EnableFolding=true]`—and even then, not all connectors support it, such as certain Databricks configurations.)*

---

### 2. Supported vs. Unsupported Transformations

Even with a foldable source like Azure SQL Database, **what you do** determines whether folding continues.

#### Transformations that typically **FOLD**

* **Filtering rows:** `Table.SelectRows` (`WHERE` clause) on standard equality, range, or `IN` comparisons.
* **Removing / keeping columns:** `Table.SelectColumns` / `Table.RemoveColumns` (`SELECT` column list).
* **Renaming columns & basic type changes:** Simple casts like text-to-integer or datetime-to-date (though some locale-specific conversions can break folding).
* **Sorting & Top N:** `Table.Sort` (`ORDER BY`) and `Table.FirstN` (`TOP`).
* **Grouping & Aggregations:** `Table.Group` (`GROUP BY` with `SUM`, `COUNT`, `MIN`, `MAX`, `AVG`).
* **Merges & Appends (same source):** `Table.NestedJoin` (`JOIN`) and `Table.Combine` (`UNION ALL`) when both tables come from the exact same database/instance.
* **Simple calculated columns:** Basic arithmetic (`[Price] * [Qty]`) and standard SQL-translatable functions (e.g., `UPPER`, `LOWER`, `YEAR`, simple `if ... then ... else`).

#### Transformations that typically **BREAK** folding

* **Merging across different sources:** Joining a SQL Server table with an Excel file or a second SQL Server instance.
* **Adding an Index column:** `Table.AddIndexColumn` (unless mapped to a specific SQL window pattern, standard Power Query indexing usually breaks folding).
* **Custom M functions & complex conditional logic:** Calling custom M code or nested logic that has no direct SQL equivalent.
* **Complex text parsing:** Splitting by delimiter into rows, regex-like patterns, or multi-step text extraction.
* **Pivot & Unpivot operations:** Frequently break folding on non-relational or complex schemas.
* **Removing duplicates after non-foldable steps:** Or using `Table.Buffer` (which intentionally forces all prior rows into local memory and stops folding).
* **Changing data types with specific cultures/locales** or converting incompatible types (e.g., converting a complex text string to a `Date` using custom parsing).

---

### 3. How to Verify Query Folding in Dataflows Gen2

Power Query Online (used by Dataflows Gen2) gives you three built-in ways to inspect folding:

1. **Step Indicators (Applied Steps icons):**
* **Green (Folding):** The step folds to the source or staging compute.
* **Red / Gray (Not Folding):** The step runs locally in the Mashup Engine.
* **Yellow (Might Fold):** Evaluated at runtime.
* **Opaque / Unknown:** The editor cannot determine folding status (e.g., non-table step or custom function).


2. **View Query Plan:** Right-click any table-valued step in **Applied steps** and select **View Query plan**. Look for remote nodes (like `Sql.Database` or `Value.NativeQuery`) and click **View details** to see the exact SQL generated and sent to the source.
3. **View Native Query:** On foldable SQL sources, right-clicking a step and clicking **View Native Query** (when enabled) displays the generated SQL query directly. If it is grayed out, that step is no longer folding.

---

### 4. Best Practices for Organizing Steps

Think of query folding like a funnel: **push heavy reduction work to the top, and push non-foldable shaping work to the bottom.**

1. **Filter early and remove unnecessary columns first:** Always apply row filters (`WHERE`) and drop unused columns (`SELECT`) immediately after the `Source` step. Even if a later step breaks folding, you minimize the amount of data pulled into memory.
2. **Group foldable steps together before non-foldable steps:** If you need to both filter by `OrderDate >= 2026-01-01` (foldable) and add a custom text-parsing column (non-foldable), put the date filter **first** and the text parsing **last**. Putting the text-parsing step first breaks folding for the date filter too.
3. **Use "Extract Previous" + Staging at the folding boundary:** When a step turns red/gray because it breaks folding, right-click the step and select **Extract Previous**. Enable **staging** on the extracted query so Fabric lands the cleanly folded data into the Staging Lakehouse/Warehouse, letting heavy downstream joins/transformations execute on the Fabric SQL engine rather than in Mashup memory.
4. **Use parameters for design-time previews:** Create a date/row-limit parameter (e.g., `DesignDateFilter`) in your filter step so the Power Query editor stays responsive while you develop, and expand the range for production refreshes.
5. **Turn on the Modern Evaluator:** Under **Options → Scale → Modern query evaluation engine**, enable the modern engine for better execution speed on non-foldable transformations in supported connectors (like ADLS Gen2, Lakehouse, Warehouse, SharePoint, and OData).
6. **Avoid breaking folding with custom SQL unnecessarily:** Prefer connecting directly to tables/views using the connector UI over pasting raw SQL queries—unless you know the query folds cleanly or you explicitly handle parameters and incremental refresh policies.