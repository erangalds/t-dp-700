# Database Mirroring in Fabric

In Microsoft Fabric, a mirrored database uses **Delta Parquet** (Apache Parquet data files + a JSON transaction log) to reflect live relational database changes inside OneLake.

Because Parquet files are **immutable** (once written, a single row inside a `.parquet` file is never edited in place), Fabric uses a **Copy-on-Write (CoW)** / **transaction log** approach—combined with an internal **Landing Zone**—to capture `INSERT`, `UPDATE`, and `DELETE` operations cleanly.

---

### 1. The Sample Source Database

Suppose you have an operational Azure SQL Database (`SalesDB`) with two simple tables:

* **`Customers`** (`CustomerID`, `Name`, `City`)
* `1 | Alice | Colombo`
* `2 | Bob   | Kandy`


* **`Orders`** (`OrderID`, `CustomerID`, `Amount`, `Status`)
* `101 | 1 | 500 | Pending`
* `102 | 2 | 300 | Shipped`



---

### 2. Physical Folder Layout in OneLake

When you mirror `SalesDB`, Fabric creates a **Mirrored Database** item in your workspace. Inside OneLake, the physical structure looks like this:

```text
/YourWorkspace/SalesDB_Mirrored.MirroredDatabase/
  ├── Tables/
  │   └── dbo/
  │       ├── Customers/
  │       │   ├── _delta_log/
  │       │   │   ├── 00000000000000000000.json   <-- Initial snapshot
  │       │   │   └── 00000000000000000001.json   <-- Subsequent updates
  │       │   └── part-00000-init.parquet         <-- Initial rows (Alice, Bob)
  │       │
  │       └── Orders/
  │           ├── _delta_log/
  │           │   ├── 00000000000000000000.json
  │           │   └── 00000000000000000001.json
  │           └── part-00000-init.parquet         <-- Initial rows (101, 102)
  │
  └── Files/ (Internal Landing Zone - managed by Fabric)
      └── ... (temporary micro-batch CDC staging files before merging)

```

---

### 3. Step-by-Step: How Transaction Updates Happen

#### Step A: Initial Snapshot (Commit `000...000.json`)

When mirroring starts, Fabric takes a consistent snapshot of the source tables and writes them into initial `.parquet` files:

* `Orders/part-00000-init.parquet` contains rows `101` and `102`.
* `Orders/_delta_log/00000000000000000000.json` records:
* **`ADD`**: `part-00000-init.parquet`



#### Step B: Live Transactions Happen in Azure SQL

Now your application runs three transactions on `Orders`:

1. **`INSERT`** Order `103` (`CustomerID: 1, Amount: 200, Status: Pending`)
2. **`UPDATE`** Order `101` (`Status` changed from `'Pending'` → `'Shipped'`)
3. **`DELETE`** Order `102`

#### Step C: Fabric Captures CDC & Stages in the Landing Zone

Using built-in change capture (Change Data Capture / Transaction Log reading), Fabric's mirroring engine continuously streams those row-level changes—with metadata flags (`INSERT`, `UPDATE`, `DELETE` and primary keys)—into an internal **landing zone** in OneLake as small micro-batch files.

#### Step D: Reconciling into Delta Parquet (Commit `000...001.json`)

Fabric's background engine reads the landing zone, matches changes using the table's **primary key** (`OrderID`), and applies them to the Delta table without mutating existing files:

1. **Writes a new Parquet file** (`part-00001-updated.parquet`) containing the current valid state of the affected rows:
* `101 | 1 | 500 | Shipped` *(updated version)*
* `103 | 1 | 200 | Pending` *(new row)*
*(Row `102` is simply omitted because it was deleted.)*


2. **Writes a new JSON log entry** (`00000000000000000001.json`) in `_delta_log/`:
* **`REMOVE`**: `part-00000-init.parquet` *(marks the old file logically invalid for current reads)*
* **`ADD`**: `part-00001-updated.parquet` *(marks the new file active)*



```text
Orders/
├── _delta_log/
│   ├── 000...000.json   [ADD part-00000-init.parquet]
│   └── 000...001.json   [REMOVE part-00000-init.parquet, ADD part-00001-updated.parquet]
├── part-00000-init.parquet     <-- Still physically on disk temporarily (stale)
└── part-00001-updated.parquet  <-- Active file containing rows 101 (Shipped) & 103

```

---

### 4. What Happens When You Query It?

When you run `SELECT * FROM Orders` from the SQL analytics endpoint, Spark, or Power BI Direct Lake:

1. The query engine **first reads `_delta_log/`** in order (`000...000.json` → `000...001.json`).
2. It sees `part-00000-init.parquet` was **`REMOVE`d** and `part-00001-updated.parquet` is the only active **`ADD`ed** file.
3. It reads **only `part-00001-updated.parquet`**, immediately returning the accurate live state (`101 Shipped` and `103 Pending`).

### 5. Why Old Files Stay Briefly (and Get Cleaned Up)

* **Safe concurrent reads:** If a report query was already reading `part-00000-init.parquet` when the update happened, it won't crash or return corrupted half-updated data.
* **Automatic Compaction & `VACUUM`:** Because mirroring is a fully managed Fabric service, Fabric automatically runs background maintenance:
* **Compaction:** Periodically merges many small micro-batch `.parquet` files into fewer, larger Parquet files for fast read performance.
* **Vacuuming:** Permanently deletes old `REMOVE`d `.parquet` files after the retention window expires so storage doesn't grow indefinitely.

In [Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/mirroring/overview), the video transcript mentions the core external database mirroring sources (Azure Cosmos DB, Azure SQL Database, Azure SQL Managed Instance, Snowflake, Azure Database for PostgreSQL, Azure Databricks catalog, Google BigQuery, Oracle, and SQL Server).

Across Microsoft Fabric's mirroring capabilities, supported platforms are grouped by **mirroring type**:

### 1. Database Mirroring (continuous replication to OneLake)

* **SQL Server** (on-premises, VMs, or other clouds—typically via gateway / Arc depending on version)
* **Azure SQL Database**
* **Azure SQL Managed Instance**
* **Fabric SQL database** (automatically configured)
* **Azure Cosmos DB**
* **Azure Database for PostgreSQL**
* **Azure Database for MySQL** *(Preview)*
* **Oracle**
* **Google BigQuery**
* **Snowflake** (also supports metadata mirroring)
* **SAP** (e.g., SAP Datasphere)
* **SharePoint List** *(Preview; also supports metadata mirroring)*

### 2. Metadata Mirroring (catalog/shortcut-based)

* **Azure Databricks**
* **Dremio catalog**
* **Snowflake** *(also supports database mirroring)*

### 3. Open Mirroring (partner & custom CDC writers)

* **Open mirrored databases** let you push change data into Delta tables in OneLake via public APIs/partners (e.g., MongoDB Atlas via partner integration, SAP/ERP connectors, CData, Informatica).

### Quick DP-700 exam gotchas

* **Storage allowance:** Free mirroring storage scales with capacity (e.g., 1 TB per CU, subject to Fabric's current terms when paused/exceeded).
* **Read-only targets:** Mirrored tables expose a read-only SQL analytics endpoint and OneLake Delta files—not a write-back OLTP target.
* **Source constraints:** Expect prerequisites like primary keys/CDC or change feeds, table limits (commonly up to 1,000 tables per mirrored database depending on source), and reseeding on certain schema/config changes.


**Partially—neither has a 1-to-1 twin of Microsoft Fabric’s Database Mirroring across the same broad list of external OLTP databases**, though both have built-in equivalents for specific scenarios.

Fabric’s mirroring is specifically built to take external OLTP/analytical databases (SQL Server, Cosmos DB, Oracle, PostgreSQL, etc.) and continuously replicate CDC snapshots into open Delta tables in OneLake. Databricks and Snowflake split that functionality across ingestion, replication, and federation features:

### 1. Databricks

Databricks does **not** brand a single universal feature as "Database Mirroring" for every external OLTP engine, instead offering:

* **Lakeflow Connect (managed ingestion):** Continuous/scheduled CDC ingestion from external databases into Delta tables—closest in *outcome* to Fabric mirroring, though it behaves more like managed pipeline ingestion than a zero-config OneLake shortcut-style mirror.
* **Lakehouse Federation:** Mounts external databases as foreign catalogs in Unity Catalog for live, read-only querying without copying data (trade-off: query latency/pushdown depends on the source, not local mirrored storage).
* **Delta Sharing:** Live sharing of Delta tables across workspaces/clouds/orgs without duplicating data.

### 2. Snowflake

Snowflake has a few built-in mechanisms depending on direction and engine:

* **Data mirroring (Postgres focus):** Snowflake offers built-in mirroring for **Postgres** into Snowflake (including Iceberg targets via `CREATE_MIRROR`, schema evolution, and serverless apply tasks).
* **Database Replication / Failover Groups:** Built-in near-real-time replication between **Snowflake accounts/regions/clouds**, not a broad multi-vendor external DB CDC mirror.
* **Open Table Formats / Catalogs & Connectors:** For other external databases, teams typically rely on Snowpipe Streaming / CDC connectors or Iceberg/catalog interoperability rather than native Fabric-style one-click mirroring across Oracle, Cosmos DB, and SQL Server.

### DP-700 takeaway

If an exam or architecture question asks why Fabric mirroring stands out, the main differentiator is **breadth of native external CDC-to-open-table replication** (plus the SQL analytics endpoint), whereas Databricks and Snowflake emphasize **federation, open sharing, warehouse-to-warehouse replication, or targeted connectors**.