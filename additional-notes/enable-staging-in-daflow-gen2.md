# Enabling Staging in Dataflow Gen 2

When you enable **staging** on a query in a Microsoft Fabric **Dataflow Gen2**, you are telling Fabric to temporarily save the output of that query into an internal, system-managed **Staging Lakehouse** and **Staging Warehouse** inside your workspace before running downstream transformations or writing to the final destination.

This serves two main purposes:

1. **Engine Hand-off (Mashup Engine → Fabric SQL Engine):** Standard Power Query transformations run on the Power Query Mashup Engine. By staging data into a Lakehouse/Warehouse first, downstream queries (like merges, appends, and groupings) can be executed by the much faster **Fabric SQL engine** instead.
2. **Preventing Redundant Source Reads:** If multiple downstream queries reference a single base query, staging ensures the external source database is read **only once**.

---

### 1. The Sample Scenario

Suppose you are building a Dataflow Gen2 that connects to an external SQL Server (`SalesDB`) with two tables:

* **`Orders`** (`OrderID`, `CustomerID`, `Amount`, `OrderDate`)
* `101 | 1 | 500 | 2026-12-01`
* `102 | 2 | 300 | 2026-12-02`


* **`Customers`** (`CustomerID`, `Name`, `Region`)
* `1 | Alice | Colombo`
* `2 | Bob   | Kandy`



You want to create a **Merged** table (`Orders_With_Region`) and send it to **two different destinations** (or merge it with another table):

* **Destination 1:** A Fabric **Lakehouse** (`Sales_LH`)
* **Destination 2:** A Fabric **Warehouse** (`Sales_WH`)

---

### 2. What Happens *Without* Staging

If staging is **disabled** on `Orders` and `Customers`, the Power Query Mashup Engine handles everything in memory and re-queries the source database for each final output:

```text

   │
   ├──► Query 1 (Orders) ──► Merge with Customers ──► Write to Lakehouse
   │         ▲
   │    (Re-reads source!)
   │         ▼
   └──► Query 2 (Ref Orders) ──► Merge with Customers ──► Write to Warehouse

```

* **Problem:** Heavy load on your source database, slower refreshes, and potential memory bottlenecks if the tables are large.

---

### 3. What Happens *With* Staging Enabled

When you right-click `Orders` and `Customers` and select **Enable staging** (their icons turn slightly lighter/staged), Fabric creates a hidden **Staging Lakehouse** and **Staging Warehouse** in the background (visible in your workspace lineage/items):

```text
Step 1: Extract (Mashup Engine)      Step 2: Stage (OneLake)          Step 3: Transform (SQL Engine) & Load
──────────────────────────────       ───────────────────────          ─────────────────────────────────────
[Source: Azure SQL]                  [Staging Lakehouse / WH]         [Referenced Queries]
   ├── Orders      (Read 1x)  ────►  Staging.Orders (Delta)   ────┬──► Orders_With_Region (LH)  ──► Sales_LH
   └── Customers   (Read 1x)  ────►  Staging.Customers (Delta) ───┴──► Orders_With_Region (WH)  ──► Sales_WH

```

#### Step-by-Step Execution

1. **Extract Once:** The Mashup Engine connects to Azure SQL and extracts `Orders` and `Customers` **once**.
2. **Write to Staging:** Fabric lands both tables into the internal **Staging Lakehouse** (as Delta Parquet files) and loads/surfaces them via the **Staging Warehouse**.
3. **Downstream Merge via SQL Engine:** When your referenced query merges `Orders` with `Customers`, it reads directly from the **staged tables inside OneLake**, not from Azure SQL. Because both are staged, the merge executes using the high-throughput **Fabric SQL engine** (similar to query folding).
4. **Load to Destinations:** Each final referenced query writes its output to its assigned destination (`Sales_LH` and `Sales_WH`).

---

### 4. Key Trade-offs & DP-700 Rules to Remember

| Aspect | Staging Enabled | Staging Disabled |
| --- | --- | --- |
| **Source DB Hits** | Reads the source **once** per refresh, even if referenced by 5 downstream queries. | Can hit the source repeatedly for every branch/reference. |
| **Transformation Speed** | **Faster** for heavy operations (Joins, Group By, Appends) on large datasets via the Fabric SQL engine. | **Faster** for very small datasets or simple pass-throughs (no overhead of writing to staging). |
| **Compute / Storage Cost** | Uses extra OneLake storage and compute time to write to the staging tables. | Lower overhead when you have a single source → single destination with minimal transforms. |
| **Automatic Naming** | Fabric auto-creates `DataflowsStagingLakehouse` and `DataflowsStagingWarehouse` in your workspace. | Not created (unless another staged Dataflow exists in the workspace). |

### Practical Rule of Thumb

* **Disable staging** on the **final output query** that loads directly to a destination—staging it right before writing to a Lakehouse/Warehouse adds an unnecessary extra copy (double-writing).
* **Enable staging** on **base/intermediate queries** that are referenced by multiple downstream queries, or before performing heavy multi-table merges/aggregations that cannot fold back to the source.