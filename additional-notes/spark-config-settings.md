# Spark Confiugraiton Settings for Performance Optimization

Apache Spark has hundreds of configuration keys, so in practice (and for **DP-700**) it helps to group the performance-tuning settings by what they actually optimize—starting with the ones shown in your current lecture (**99. 48. Optimize Spark performance**) and screenshot, then covering the broader Spark/Fabric knobs.

### 1. Fabric Autotune & Workload Profiles

* **`spark.ms.autotune.enabled`** (`true` / `false`, default `false` — preview): Iteratively tunes query-level shuffle/read/broadcast settings using historical workload runs. Note that Fabric docs restrict it to Runtime 1.2 and note it doesn't run under high concurrency mode or private endpoints.
* **`spark.fabric.resourceProfile`** (`writeHeavy`, `readHeavyForSpark`, `readHeavyForPBI`, `custom`): Applies predefined Fabric tuning bundles for ingestion vs. Spark reads vs. Power BI/Direct Lake reads.

### 2. Partitioning & File-Read Tuning

* **`spark.sql.shuffle.partitions`** (default `200`): Partition count used during shuffles (joins, aggregations, group-bys).
* **`spark.sql.files.maxPartitionBytes`** (default `134217728` = 128 MB): Max bytes packed into a single read partition for file sources (Parquet, JSON, ORC).
* **`spark.sql.files.openCostInBytes`** (default `4194304` = 4 MB): Estimated cost to open a file when bin-packing small files into partitions.
* **`spark.sql.files.minPartitionNum`** / **`spark.sql.files.maxPartitionNum`**: Suggested lower/upper bounds on split file partitions.
* **`spark.sql.sources.parallelPartitionDiscovery.threshold`** & **`.parallelism`**: Controls distributed vs. sequential directory listing across many input paths.

### 3. Joins & Adaptive Query Execution (AQE)

* **`spark.sql.autoBroadcastJoinThreshold`** (default 10 MB in docs; your screenshot shows `26214400` = 25 MB on that runtime): Max table size in bytes eligible to broadcast to executors for broadcast hash joins.
* **`spark.sql.adaptive.enabled`** (default `true` in modern Spark): Enables runtime plan adaptation based on actual shuffle stats.
* **`spark.sql.adaptive.coalescePartitions.enabled`** / **`.minPartitionSize`** / **`.parallelismFirst`**: Merges overly small post-shuffle partitions to reduce task overhead.
* **`spark.sql.adaptive.advisoryPartitionSizeInBytes`** (default 64 MB): Target shuffle partition size for coalescing and skew splitting.
* **`spark.sql.adaptive.skewJoin.enabled`**: Splits skewed partitions during joins so one slow task doesn't stall a stage.

### 4. Delta Lake Writes & V-Order

* **Optimized write (runtime-dependent)**: Controls pre-write coalescing/binning to reduce small files on partitioned or streaming writes (note: Fabric docs/guides highlight runtime differences between older Microsoft/Runtime 1.2 properties and newer OSS Delta properties).
* **`spark.databricks.delta.optimizeWrite.binSize`** / **`.partitioned.enabled`**: Tunes target output bin sizing and whether bin-packing applies to partitioned writes.
* **`spark.sql.parquet.vorder.default`**: Enables/disables V-Order sorting/compression optimizations on Parquet/Delta writes (often off by default on `writeHeavy` profiles to favor ingest speed).
* **`spark.microsoft.delta. Parquet` / compaction & vacuum policies** (table properties or session configs depending on workload): Manage file layout for downstream SQL endpoint and Direct Lake scans.

### 5. Memory, Serialization & Execution

* **`spark.serializer`** (e.g., `org.apache.spark.serializer.KryoSerializer`): Faster, more compact serialization than Java serialization for shuffles/caching.
* **`spark.memory.fraction`** & **`spark.memory.storageFraction`**: Split of JVM heap between execution (joins/sorts/shuffles) and storage (cached DataFrames/blocks).
* **`spark.sql.inMemoryColumnarStorage.compressed`** & **`.batchSize`**: Controls in-memory caching compression and batching when using `CACHE TABLE` / `.cache()`.
* **`spark.sql.execution.arrow.pyspark.enabled`**: Accelerates conversions between Spark DataFrames and pandas DataFrames.

### Where to set them (precedence order)

1. **Session / notebook runtime** (`spark.conf.set(...)` or Spark SQL `SET`) — highest precedence for ad-hoc overrides.
2. **Environment / Spark Job Definition** — reusable across notebooks/jobs in that environment.
3. **Workspace Spark settings** — workspace-wide defaults (note: high concurrency session sharing can restrict some per-query/autotune behaviors).