# Fabric Pipelines

A **Data Pipeline** in Microsoft Fabric (part of Fabric Data Factory) is your **orchestration engine**—think of it as the conductor of your data platform. Rather than being a place where you store data or write complex transformations directly, a pipeline connects your ingestion, transformation, maintenance, and notification steps into one automated workflow with dependencies, loops, conditions, retries, and schedules.

---

### 1. Is Fabric Pipeline = Azure Data Factory (ADF)?

**Conceptually, yes—it is the next-generation evolution of ADF built directly into Fabric.** About 90% of ADF's activities are available in Fabric pipelines, and the expression syntax (`@pipeline()`, `@activity()`, `@item()`) is nearly identical. However, Microsoft simplified the authoring experience and removed a lot of Azure boilerplate.

| Feature | Azure Data Factory (ADF) | Microsoft Fabric Data Pipeline |
| --- | --- | --- |
| **Linked Services** | Required to store connection credentials | Replaced by **Connections** (shared across Fabric) |
| **Datasets** | Required separate objects defining table/file schemas | **Eliminated**—table/file properties are defined inline inside the activity |
| **Saving & Publishing** | Must click **Publish** to push changes live | **Save & Run**—no separate Publish step required |
| **Integration Runtimes (IR)** | Azure IR / Managed VNet / Self-Hosted IR | Cloud runs automatically (no Azure IR needed); on-prem uses **On-premises Data Gateways** and private networks use **VNet Data Gateways** |
| **Visual Transforms** | Mapping Data Flows (Spark-based) | **Dataflow Gen2** |
| **Sub-pipeline Call** | Execute Pipeline activity | **Invoke pipeline** activity (can even invoke ADF/Synapse pipelines) |
| **Billing** | Pay-as-you-go per activity/DIU | Consumes **Fabric Capacity Units (CUs)** from your workspace's F SKU |
| **SaaS Notifications** | Usually required Logic Apps / Webhooks | Native **Office 365 Outlook** and **Teams** activities built in |
| **CI/CD** | ARM templates + Azure DevOps/GitHub | Built-in **Deployment Pipelines** + Git integration + Variable Libraries |

---

### 2. The Three Categories of Pipeline Activities

Microsoft groups all Fabric pipeline activities into three buckets:

#### A. Data Movement Activities

Used to move raw data from point A to point B without complex shaping:

* **Copy data:** The workhorse activity for bulk, high-throughput movement between external sources (SQL, Oracle, S3, ADLS Gen2, REST, etc.) and Fabric destinations (Lakehouse, Warehouse, KQL Database).
* **Copy job:** Runs a simplified, guided bulk, incremental, or CDC copy job as a pipeline step.
* **Delete data:** Removes files or folders from storage (e.g., cleaning up staging/landing zones after processing).

#### B. Data Transformation Activities

Activities that call a compute engine to clean, reshape, or aggregate data:

* **Dataflow (Dataflow Gen2):** Runs a low-code Power Query Dataflow Gen2.
* **Notebook:** Runs a Fabric PySpark/Scala/SQL/R notebook on Spark compute.
* **Spark job definition:** Executes batch Spark jobs defined via code artifacts.
* **Stored procedure:** Runs an existing T-SQL stored procedure in a Fabric Warehouse, Azure SQL, or SQL Server.
* **Script:** Executes ad-hoc SQL scripts directly (DDL/DML statements).
* **KQL activity:** Runs a KQL script against an Eventhouse / KQL Database.
* **External compute:** Also supports **Azure Databricks**, **Azure Machine Learning**, **HDInsight**, and **Azure Batch** activities if you have existing Azure compute.

#### C. Control Flow & Fabric-Specific Activities

Manage *how*, *when*, and *in what order* the pipeline runs—plus Fabric ecosystem tasks:

* **Branching & Looping:**
* **ForEach:** Loops over an array of items (e.g., list of tables or files) with configurable parallelism (default 20, max 50).
* **If Condition / Switch:** Branches execution based on expressions (`true`/`false` or multiple cases).
* **Until:** Runs a `do-until` loop until a condition is met.


* **Metadata & Variables:**
* **Get Metadata:** Checks file existence, file size, folder contents, or column structure *without* reading the data.
* **Lookup:** Reads a small dataset (up to 5,000 rows)—such as a watermark table or config table—to drive metadata-driven pipelines.
* **Set variable / Append variable / Filter:** Manages pipeline variables and filters arrays in memory.


* **Execution & Error Control:**
* **Invoke pipeline:** Calls another child pipeline.
* **Wait / Fail / Deactivate:** Pauses execution, forces a custom error message, or temporarily disables an activity.
* **Web / Webhook / Functions:** Calls REST APIs, webhooks with callbacks, or Azure Functions.
* **Approval:** Pauses pipeline execution for human-in-the-loop sign-off.


* **Fabric Maintenance & Notifications (Native SaaS):**
* **Office 365 Outlook / Teams:** Sends emails or channel alerts dynamically on success or failure.
* **Semantic model refresh:** Triggers a Power BI semantic model refresh right after Gold tables finish loading.
* **Lakehouse maintenance / Refresh SQL analytics endpoint / Refresh materialized lake view:** Keeps Delta tables optimized and SQL metadata synced.



---

### 3. How Dependency Paths Work

When you drag activities onto the canvas, you connect them using four outcome handles:

* **On Success (Green):** Runs only if the previous activity succeeded.
* **On Failure (Red):** Runs only if the previous activity failed (commonly connected to an **Outlook/Teams** alert or **Fail** activity).
* **On Completion (Blue):** Runs regardless of whether the previous activity succeeded or failed (useful for cleanup).
* **On Skip (Gray):** Runs if the previous activity was skipped due to an earlier branch not executing.

---

### 4. Typical Real-World Pattern (DP-700 Classic)

A classic metadata-driven ingestion pipeline looks like this:

```text
[Lookup: Control Table] ──► [ForEach: Each Table]
                                ├──► [Copy data: Source → Lakehouse Bronze]
                                └──► [Stored Proc / Notebook: Transform → Silver/Gold]
                                        │
                        ┌───────────────┴───────────────┐
                   (On Success)                    (On Failure)
                        ▼                               ▼
           [Semantic Model Refresh]             [Teams / Outlook Alert]

```

*(Note on DP-700 triggers: pipelines can be run **on demand**, on a **schedule**, or via **event-based triggers** through Fabric Activator when files arrive/are deleted in OneLake or Azure Blob Storage.)*

There is **no hard maximum row count or fixed file-size limit** built into Microsoft Fabric **Dataflows Gen2**. Technically, a Dataflow Gen2 can ingest hundreds of millions—or even billions—of rows if the architecture is optimized.

However, **just because it *can* handle large datasets doesn't mean it is the right tool for them.** In practice, your ceiling is dictated by **refresh duration, compute efficiency (CU consumption), and memory** rather than a strict row cap.

---

### 1. Where Dataflows Gen2 Shines vs. Where It Hits a Wall

| Scenario | Recommended? | Why |
| --- | --- | --- |
| **Small to medium datasets** (KBs to a few GBs / millions of rows) | **Yes** | Fast to build, visual low-code UI, great for 200+ connectors (SharePoint, Excel, REST APIs, Dataverse, SQL). |
| **Large datasets *with* Fast Copy / Query Folding** | **Generally yes** | Offloads data movement to **Fast Copy** and transformations to the source database or the internal Fabric SQL Staging engine. |
| **Large multi-file datasets** (hundreds of Parquet/CSV files) | **With Partitioned Compute** | Fabric's **Partitioned Compute** distributes execution across parallel partitions instead of processing sequentially. |
| **Very large datasets (terabytes / billions of rows) with complex transforms** | **No** | Performance degrades sharply, CU consumption spikes, and failure risk increases. Use a **Pipeline Copy activity** + **Spark Notebook** (or Warehouse T-SQL) instead. |

---

### 2. Three Built-in Features That Expand Dataflow Gen2's Scale

If you *do* use Dataflows Gen2 on larger datasets, Microsoft built three key capabilities to push past traditional Power Query bottlenecks:

1. **Fast Copy:** Bypasses the standard Power Query Mashup Engine during raw data movement (Extract & Load) for supported sources (such as `.csv`/`.parquet` in ADLS Gen2 or Azure SQL Database—note that Azure SQL Fast Copy has a threshold requirement of up to 1M+ rows per table depending on configuration). It runs significantly faster while using fewer CUs than Standard Compute.
2. **Modern Evaluator:** An optimized evaluation engine for **non-foldable or semi-foldable** queries (especially on ADLS Gen2 and SharePoint) that substantially speeds up shaping workloads involving millions of rows while reducing capacity usage.
3. **Partitioned Compute:** Splits large, multi-file partitioned datasets so transformations like grouping and enrichment execute in parallel across partitions rather than sequentially.

---

### 3. The Real Practical Limits to Watch (and DP-700 Rules)

* **Capacity Unit (CU) Cost:** Standard Mashup Engine compute is billed heavily compared to Spark or Copy activities (e.g., 12 CU/sec for the first 10 minutes per query, then 1.5 CU/sec after). For heavy, recurring enterprise ETL, Dataflows Gen2 is typically far more expensive in CU consumption than a **Pipeline + Notebook**.
* **Query Count Limit:** A single Dataflow Gen2 is designed for up to **50 queries** with staging or a data destination enabled.
* **Best Practice Architecture for Large Scale:**
* **Dataflow Gen2** → Small/medium ingestion, citizen data wrangling, or light schema-level transforms.
* **Data Pipeline (Copy activity) / Mirroring** → Bulk high-volume raw ingestion into OneLake (Bronze).
* **Spark Notebooks (PySpark / Spark SQL) or Warehouse Stored Procedures** → Heavy transformations, joins, SCD Type 2, and aggregations on large/terabyte-scale datasets (Silver & Gold).