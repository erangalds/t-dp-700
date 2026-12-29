# Litware

## Case Study

This is a case study. Case studies are not timed separately. You can use as much exam time as you would like to complete each case. However, there may be additional case studies and sections on this exam. You must manage your time to ensure that you are able to complete all questions included on this exam in the time provided.

To answer the questions included in a case study, you will need to reference information that is provided in the case study. Case studies might contain exhibits and other resources that provide more information about the scenario that is described in the case study. Each question is independent of the other questions in this case study.

At the end of this case study, a review screen will appear. This screen allows you to review your answers and to make changes before you move to the next section of the exam. After you begin a new section, you cannot return to this section.

### To start the case study

To display the first question in this case study, click the **Next** button. Use the buttons in the left pane to explore the content of the case study before you answer the questions. Clicking these buttons displays information such as business requirements, existing environment, and problem statements. If the case study has an **All Information** tab, note that the information displayed is identical to the information displayed on the subsequent tabs. When you are ready to answer a question, click the **Question** button to return to the question.

---

## Overview

Litware, Inc. is a publishing company that has an online bookstore and several retail bookstores worldwide. Litware also manages an online advertising business for the authors it represents.

---

## Existing Environment

### Fabric Environment

Litware has a Fabric workspace named Workspace1. High concurrency is enabled for Workspace1.

The company has a data engineering team that uses Python for data processing.

### Data Processing

The retail bookstores send sales data at the end of each business day, while the online bookstore constantly provides logs and sales data to a central enterprise resource planning (ERP) system.

Litware implements a medallion architecture by using the following three layers: bronze, silver, and gold. The sales data is ingested from the ERP system as Parquet files that land in the Files folder in a lakehouse. Notebooks are used to transform the files in a Delta table for the bronze and silver layers. The gold layer is in a warehouse that has V-Order disabled.

Litware has image files of book covers in Azure Blob Storage. The files are loaded into the Files folder.

### Sales Data

Month-end sales data is processed on the first calendar day of each month. Data that is older than one month never changes.

In the source system, the sales data refreshes every six hours starting at midnight each day.

The sales data is captured in a Dataflow Gen1 dataflow. When the dataflow runs, new and historical data is captured. The dataflow captures the following fields of the source:

- Sales Date
- Author
- Price
- Units
- SKU

A table named AuthorSales stores the sales data that relates to each author. The table contains a column named AuthorEmail. Authors authenticate to a guest Fabric tenant by using their email address.

### Security Groups

Litware has the following security groups:

- Sales
- Fabric Admins
- Streaming Admins

### Performance Issues

Business users perform ad-hoc queries against the warehouse. The business users indicate that reports against the warehouse sometimes run for two hours and fail to load as expected. Upon further investigation, the data engineering team receives the following error message when the reports fail to load: "The SQL query failed while running."

The data engineering team wants to debug the issue and find queries that cause more than one failure.

When the authors have new book releases, there is often an increase in sales activity. This increase slows the data ingestion process.

The company's sales team reports that during the last month, the sales data has NOT been up-to-date when they arrive at work in the morning.

---

## Requirements

### Planned Changes

Litware recently signed a contract to receive book reviews. The provider of the reviews exposes the data in Amazon Simple Storage Service (Amazon S3) buckets.

Litware plans to manage Search Engine Optimization (SEO) for the authors. The SEO data will be streamed from a REST API.

### Version Control

Litware plans to implement a version control solution in Fabric that will use GitHub integration and follow the principle of least privilege.

### Governance Requirements

To control data platform costs, the data platform must use only Fabric services and items. Additional Azure resources must NOT be provisioned.

### Data Requirements

Litware identifies the following data requirements:

- Process the SEO data in near-real-time (NRT).
- Make the book reviews available in the lakehouse without making a copy of the data.
- When a new book cover image arrives in the Files folder, process the image as soon as possible.

---

## Question 37

![Q37](/question-images/1-50/37.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Litware, Inc. Case Study)
* **Requirement:** *"You need to ensure that processes for the bronze and silver layers **run in isolation**. How should you configure the Apache Spark settings?"*
* **Options:**
* A. **Disable high concurrency.** (Red box)
* B. **Create a custom pool.** (`Answer: B`)
* C. Modify the number of executors.
* D. Set the default environment.


* **Visible Discrepancy:** The screenshot shows **A** boxed in red, while the bottom answer key shows **`Answer: B`**.

---

### 2. Correct Answer

**A. Disable high concurrency.**

---

### 3. Verification of Visible Selection / Community Key

The **red box (`A. Disable high concurrency.`)** is **Correct**, and the bottom answer key (**`Answer: B`**) is **Incorrect**.

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Implement and manage an analytics solution** (configuring Apache Spark workspace settings in Microsoft Fabric):

* **Why `Disable high concurrency` is right:** In Microsoft Fabric, **high concurrency mode** allows multiple notebooks or Spark jobs run by the same user within a workspace to **share a single underlying Spark session** (to cut down session startup time and improve compute utilization). When processes share a session, they also share the Spark driver memory, JVM, and session state—meaning they are **not** isolated. **Disabling high concurrency** forces each notebook or Spark job to run in its own **dedicated, isolated Spark session**, directly ensuring that the bronze and silver layer processes run in isolation.
* **Why `Create a custom pool` (Answer B) is wrong for this goal:** A custom Spark pool lets you define compute node sizes (Small, Medium, Large, etc.) and auto-scaling limits (min/max nodes) for workloads. However, **even if you assign workloads to a custom pool, if high concurrency is enabled, multiple jobs can still share the same Spark session inside that pool**. A custom pool controls *hardware sizing*, not *session-level isolation*.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **B. Create a custom pool:** Configures compute sizing and node autoscaling ranges, not Spark session isolation between concurrent notebook/job runs.
* **C. Modify the number of executors:** Adjusts parallelism and compute capacity within a Spark application, not whether two separate processes share a session.
* **D. Set the default environment:** Defines default libraries, runtime version, and Spark configuration properties applied to new notebooks/jobs in the workspace—it does not enforce runtime session isolation.

---

### 6. Exam Keyword / Trap Alert

In Fabric DP-700 Spark settings questions, keep these two concepts cleanly separated:

* **"Run in isolation" / "separate Spark sessions" / "prevent sharing driver memory or state"** → **Disable high concurrency**.
* **"Specific node size / autoscaling / separate compute sizing"** → **Create a custom pool**.

## Question 38

![Q38](/question-images/1-50/38.png)

### 1. Extracted Question Summary

* **Question Type:** Drag-and-Drop (Litware, Inc. Case Study)
* **Relevant Case Study Facts:**
* A table named **`AuthorSales`** stores sales data relating to each author and contains a column named **`AuthorEmail`**.
* Authors authenticate to a guest Fabric tenant using their email address.


* **Requirement:** Ensure that **authors can see only their respective sales data** using Row-Level Security (RLS) in T-SQL.
* **Target Blanks:**
1. `WITH [blank 1]` in `CREATE FUNCTION dbo.tvf_rlspredicate(@Author AS varchar(50)) RETURNS TABLE`
2. `WHERE @Author = [blank 2]`
3. `ON [blank 3]` in `CREATE SECURITY POLICY RLSFilter ADD FILTER PREDICATE Security.tvf_rlspredicate(AuthorEmail)`



---

### 2. Correct Answer

```sql
CREATE FUNCTION dbo.tvf_rlspredicate(@Author AS varchar(50))
    RETURNS TABLE
WITH SCHEMABINDING
AS
    RETURN SELECT 1 AS tvf_rlspredicate_result
    WHERE @Author = USER_NAME()
GO

CREATE SECURITY POLICY RLSFilter
ADD FILTER PREDICATE Security.tvf_rlspredicate(AuthorEmail)
ON AuthorSales
WITH (STATE = ON)

```

* **Blank 1:** **`SCHEMABINDING`**
* **Blank 2:** **`USER_NAME()`**
* **Blank 3:** **`AuthorSales`**

---

### 3. Official Microsoft Justification

Under the DP-700 domain **Implement and manage an analytics solution** (implementing Row-Level Security in a Fabric Data Warehouse / SQL analytics endpoint):

* **`WITH SCHEMABINDING`:** Required for inline table-valued predicate functions used in a SQL security policy so that underlying schema objects referenced by the function cannot be modified or dropped in a way that breaks the security policy.
* **`WHERE @Author = USER_NAME()`:** `USER_NAME()` returns the database username of the currently connected user (in Fabric, their Microsoft Entra email/UPN). Matching it against the passed-in `@Author` parameter (which receives `AuthorEmail`) filters rows so each author sees only their own sales.
* **`ON AuthorSales`:** Specifies the target table to which the `FILTER PREDICATE` security policy is bound.

*(Note: There is a minor schema naming typo in the exam screenshot itself—the function is created under `dbo.tvf_rlspredicate` and referenced as `Security.tvf_rlspredicate` in the policy. In real T-SQL, both would use the same schema name, usually `Security`.)*

---

### 4. Distractor Analysis (Why Others Are Wrong)

* **`AuthorEmail` / `AuthorSales.AuthorEmail`:** `AuthorEmail` is already passed into the predicate function as `@Author`; inside the `WHERE` clause you compare `@Author` to the logged-in user (`USER_NAME()`), not to the column name directly.
* **`BLOCK` / `FILTER`:** Used in `ADD BLOCK PREDICATE` or `ADD FILTER PREDICATE` syntax—neither fits the `WITH [ ]`, `WHERE @Author = [ ]`, or `ON [ ]` slots here.
* **`INLINE`:** Not a valid option for the `WITH` clause of a predicate table-valued function in RLS.


## Q79
![Q79](/question-images/51-100/79.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Litware, Inc. Case Study)
* **Relevant Case Study Facts:**
* Litware recently signed a contract to receive **book reviews** exposed in **Amazon Simple Storage Service (Amazon S3) buckets**.
* Requirement: *"Make the book reviews available in the lakehouse **without making a copy of the data**."*


* **Goal:** Implement the solution for the **book reviews**.
* **Options:**
* A. Create a Dataflow Gen2 dataflow.
* B. Create a shortcut.
* C. Enable external data sharing.
* D. Create a data pipeline.


* **Visible Answer:** `Answer: B`

---

### 2. Correct Answer

**B. Create a shortcut.**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**B**) is **Correct**. OneLake shortcuts natively support connecting directly to **Amazon S3** (as well as S3-compatible storage, ADLS Gen2, GCS, and Dataverse) so the data appears inside the lakehouse without copying or moving the underlying files.

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** (choosing between data ingestion methods and shortcuts in Microsoft Fabric):

* **Zero-copy access via OneLake shortcuts:** Creating an **Amazon S3 shortcut** inside the lakehouse (`Files/` or `Tables/` depending on format) creates a virtual pointer to the external S3 bucket. Fabric engines (Spark, SQL analytics endpoint, Power BI Direct Lake) can query the book reviews directly in place without duplicating storage or building an ETL copy job.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **A. Create a Dataflow Gen2 dataflow:** Dataflows Gen2 ingest, transform, and **load a copy** of the data into a destination (such as a Lakehouse or Warehouse), which violates the zero-copy requirement.
* **C. Enable external data sharing:** External data sharing in Fabric is used to share data *outbound* from your OneLake tenant to **other external Fabric tenants** (B2B sharing), not to pull in data from an Amazon S3 bucket.
* **D. Create a data pipeline:** A Copy Data activity in a pipeline physically **copies** the data from Amazon S3 into the lakehouse, violating the requirement to avoid making a copy.

---

### 6. Exam Keyword / Trap Alert

In DP-700 case studies, **"without making a copy of the data"** + **Amazon S3 / ADLS Gen2 / GCS** is a direct trigger for **OneLake shortcut**. (Also note that in this screenshot, the green highlight is slightly off—it highlighted the *book cover image* sentence right above, which is a separate requirement typically handled by a storage/blob event trigger in a pipeline or Data Activator, not shortcuts.)


## Q80

![Q80](/question-images/51-100/80.png)

### 1. Summary & Requirement

In the Litware case study, the sales data is captured via a **Dataflow Gen1** dataflow that currently pulls both new and historical rows on every refresh, and the case study notes that **data older than one month never changes** (while month-end sales are processed on the first calendar day of each month).

The goal is to resolve the sales data issue while **minimizing the amount of data transferred**.

---

### 2. Correct Answer

**E. Configure incremental refresh for the dataflow. Set Refresh rows from the past to 1 Month.**

---

### 3. Why E Is Correct

The visible key (**E**) is **correct**.

In Power BI / Fabric Dataflows, **Incremental Refresh** splits your data into two distinct windows:

* **Store rows from the past (Archive / Retention window):** How much historical data to *keep* in the dataflow (e.g., several years of sales history).
* **Refresh rows from the past (Incremental window):** How much recent data to *re-query and transfer* from the source on each scheduled refresh.

Because Litware's historical sales data older than one month never changes, setting **Refresh rows from the past to 1 Month** means the dataflow only pulls the most recent month of data on each refresh instead of reloading all historical records—minimizing data transfer while still keeping all historical sales available.

---

### 4. Why the Other Options Are Wrong

* **A. Split the dataflow into two dataflows:** Does not stop the full historical reload by itself and adds unnecessary maintenance overhead.
* **B. Configure scheduled refresh for the dataflow:** Scheduling determines *when* the dataflow runs, not *how much* data is pulled—without incremental refresh, every scheduled run still transfers the entire dataset.
* **C. Set Store rows from the past to 1 Month:** This sets the *retention/archive* period to only one month, meaning historical sales data older than one month would be dropped instead of preserved.
* **D. Set Refresh rows from the past to 1 Year:** Re-pulls an entire year of data on every refresh even though data older than one month is static—transferring 12× more data than necessary.


## Question 100

![Q100](/question-images/51-100/100.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Select **two** answers — Litware, Inc. Case Study)
* **Relevant Case Study Facts:**
* Litware has book cover image files loaded into the **`Files` folder** of a Lakehouse.
* **Requirement:** *"When a new book cover image arrives in the `Files` folder, process the image **as soon as possible**."*
* **Governance Constraint:** *"The data platform must use **only Fabric services and items**. Additional Azure resources must NOT be provisioned."*


* **Goal:** Select **two components** to include in the workflow for the new book cover images.
* **Options:**
* A. a time-based schedule
* B. a streaming dataflow
* C. a blob storage action
* D. **a data pipeline**
* E. a notebook that uses Apache Spark Structured Streaming
* F. **a reflex item**


* **Visible Answer:** Boxed options **D** and **F** (`Answer: DF`)

---

### 2. Correct Answer

* **D. a data pipeline**
* **F. a reflex item**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**DF**) is **Correct**. In Microsoft Fabric, a **Reflex item** (the workspace item type for **Data Activator / Fabric Activator**) listens for OneLake `FileCreated` events on the `Files` folder and immediately triggers a **data pipeline** to process the new book cover image—with no external Azure resources required.

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** / **Implement and manage an analytics solution** (building event-driven pipelines in Microsoft Fabric):

* **F. a reflex item (Fabric Activator):** In the Real-Time hub (or directly from a pipeline's **Trigger** button), setting up an alert/event trigger on **OneLake events** (`Files` folder) creates a **`Reflex` item** in your workspace. That Reflex item continuously listens for new file arrivals (`FileCreated` events) and automatically fires an action to run your target Fabric item as soon as the file lands.
* **D. a data pipeline:** The Reflex item triggers the **data pipeline** (with event-driven execution, passing file metadata/parameters if needed) to orchestrate processing the newly arrived book cover image—satisfying both the *"as soon as possible"* requirement and the *"Fabric-only, no extra Azure resources"* constraint.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **A. a time-based schedule:** Polling on a fixed schedule (e.g., hourly/daily) introduces unnecessary delay and runs even when no new files arrive, rather than processing images *as soon as possible* on arrival.
* **B. a streaming dataflow:** Not the right tool for triggering image-file processing on arrival in a Lakehouse `Files` folder.
* **C. a blob storage action:** Requires external Azure Blob Storage event/automation resources outside OneLake/Fabric, which conflicts with the case study's governance requirement to use *only* Fabric services and items.
* **E. a notebook that uses Apache Spark Structured Streaming:** Structured Streaming is designed for continuous micro-batch processing of high-throughput structured/semi-structured streams, not event-driven single-image file arrival triggers inside a Fabric-only workflow.

---

### 6. Exam Keyword / Trap Alert

In Microsoft Fabric DP-700 questions, **"when a new file arrives in the `Files` folder, process it as soon as possible"** maps directly to the **event-driven pipeline pattern**:

* **Event listener / trigger object** → **`Reflex` item** (Data Activator / Fabric Activator) watching **OneLake events**.
* **Orchestration / processing item** → **`Data pipeline`**.

A **Reflex item** is the Microsoft Fabric workspace item type for **Data Activator** (also called **Fabric Activator**)—Microsoft’s no-code, event-driven detection and alerting tool.

When you create a new Activator/Data Activator item in a Fabric workspace (or set up an alert/event trigger from the Real-Time hub, a report, or a pipeline), Fabric saves that item in your workspace as a **Reflex** item. (You will often see its type listed as `Reflex` or `Activator` in the workspace item list, because the original internal/preview name for Data Activator was *Reflex*.)

### How a Reflex Item Works

A Reflex item follows a simple three-part flow:

1. **Get Data (Sources):** Listens continuously to a stream of events—such as **OneLake events** (e.g., a file created or deleted in a Lakehouse `Files` folder), **Fabric job events** (e.g., a semantic model refresh failing), **Eventstreams**, or **Power BI visuals**.
2. **Detect Conditions (Triggers / Rules):** Watches for a specific condition to be met (for example, *"`FileCreated` happens in `/Files/book-covers/`"* or *"refresh status equals `Failed`"*).
3. **Take Action:** Automatically executes a response when the condition fires—such as **running a Fabric data pipeline or notebook**, **sending an email / Teams message**, or **calling a Power Automate flow**.

### How It Fits the Litware Example

In the Litware case study, when a new book cover image lands in the Lakehouse `Files` folder:

* The **Reflex item** acts as the **event listener** watching OneLake for that `FileCreated` event.
* As soon as it sees the new file, it **triggers the Data Pipeline** to process the image immediately—giving you event-driven automation entirely inside Fabric without provisioning extra Azure resources like Event Grid or Azure Functions.

### Exam Note

On older DP-700 practice questions (like CertyIQ), Microsoft often mixes the three names for the exact same feature:

* **Data Activator** (original GA name)
* **Activator** (current Fabric branding)
* **Reflex item** (the workspace item/object type name)


## Question 101
![Q101](/question-images/101-150/101.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Litware, Inc. Case Study)
* **Relevant Case Study Facts:**
* Litware plans to manage Search Engine Optimization (SEO) for the authors.
* The **SEO data will be streamed from a REST API**.
* **Requirement:** Process the SEO data in **near-real-time (NRT)**.
* **Governance Requirement:** Use **only Fabric services and items** (do not provision additional Azure resources).


* **Goal:** Recommend what the data engineering team should use to ingest the SEO data.
* **Options:**
* A. a streaming dataflow
* B. a streaming dataset
* C. a notebook that uses Apache Spark Structured Streaming
* D. **an eventstream**


* **Visible Answer:** Boxed option **D** and `Answer: D`



---

### 2. Correct Answer

**D. an eventstream**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**D**) is **Correct**. Microsoft Fabric **Eventstream** (part of Real-Time Intelligence) is the native, no-code/low-code ingestion service for capturing, transforming, and routing real-time or near-real-time event streams—including via a **Custom endpoint** (REST/HTTP API) without provisioning any external Azure Event Hubs or Azure resources.

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** (ingesting streaming data into Microsoft Fabric):

* **Native NRT ingestion (`Eventstream`):** An Eventstream provides a built-in **Custom app / Custom endpoint** source that exposes endpoints (including Event Hub, Kafka, and AMQP protocols) so a REST API producer or app can push streaming SEO data directly into Fabric in near-real-time.
* **Fabric-only constraint:** Because Eventstream is a native Fabric item, it satisfies Litware's governance rule to use **only Fabric services and items** with no extra Azure infrastructure.
* **Routing flexibility:** Once ingested into the Eventstream, the SEO data can be transformed in-flight (filtering, managing fields, aggregating) and routed directly to a **KQL database (Eventhouse)**, **Lakehouse**, or **Activator (Reflex)** item.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **A. a streaming dataflow:** Legacy Power BI Premium feature designed for real-time visual reporting via Azure Event Hubs/IoT Hub—not the standard Fabric data engineering ingestion item for a custom REST API stream.
* **B. a streaming dataset:** Legacy Power BI push/streaming dataset meant only for lightweight live dashboard tiles, not general-purpose data engineering ingestion and downstream transformation in a Lakehouse or Eventhouse.
* **C. a notebook that uses Apache Spark Structured Streaming:** Typically requires reading from a streaming source/sink (such as an Eventstream/Event Hub endpoint, Kafka, or Delta folder) and involves writing and maintaining custom PySpark streaming code rather than using Fabric's dedicated streaming ingestion item.

---

### 6. Exam Keyword / Trap Alert

In DP-700 case studies, **"streamed from a REST API"** + **"process in near-real-time (NRT)"** + **"Fabric-only (no additional Azure resources)"** points directly to **`an eventstream`**.



## Q120

![Q120](/question-images/101-150/120.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Select **two** answers — Litware, Inc. Case Study)
* **Relevant Case Study Facts:**
* When a new book cover image arrives in the **`Files` folder**, it must be processed **as soon as possible**.
* The data platform must use **only Fabric services and items** (no additional Azure resources provisioned).


* **Goal:** Create a workflow for the new book cover images by selecting **two components**.
* **Options:**
* A. **an activator item**
* B. **a data pipeline**
* C. a blob storage action
* D. a time-based schedule
* E. a streaming dataflow
* F. a notebook that uses Apache Spark Structured Streaming


* **Visible Answer:** Boxed options **A** and **B** (`Answer: AB`)



---

### 2. Correct Answer

* **A. an activator item**
* **B. a data pipeline**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**AB**) is **Correct**. This is the **exact same question** as the earlier Litware book-cover workflow question (`Answer: DF`), just updated with Microsoft's current branding—where **`a reflex item`** has been renamed to **`an activator item`**.

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** / **Implement and manage an analytics solution** (building event-driven pipelines in Microsoft Fabric):

* **A. an activator item:** Formerly called a **Reflex item** (or Data Activator), an Activator item listens continuously for **OneLake events** (specifically `FileCreated` events in the Lakehouse `Files` folder) and triggers an action immediately when a new book cover image lands.
* **B. a data pipeline:** Executes the processing logic as soon as it is triggered by the Activator item—satisfying both the *"as soon as possible"* requirement and the *"Fabric-only, no extra Azure resources"* constraint.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **C. a blob storage action:** Requires external Azure Blob Storage event/automation resources outside Fabric, violating the Fabric-only governance rule.
* **D. a time-based schedule:** Polls on a fixed interval rather than reacting immediately when a file arrives.
* **E. a streaming dataflow:** Not designed to trigger image-file processing on file arrival in a Lakehouse `Files` folder.
* **F. a notebook that uses Apache Spark Structured Streaming:** Intended for continuous micro-batch processing of high-throughput data streams rather than event-driven single-image arrival triggers.

---

### 6. Exam Keyword / Trap Alert

Good catch seeing both versions in CertyIQ—on the real DP-700 exam, Microsoft uses the updated name **`Activator`** (rather than the older preview name **`Reflex`**), though both refer to the exact same Fabric item type.


## Question 133
![Q133](/question-images/101-150/133.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Litware, Inc. Case Study)
* **Relevant Case Study Facts:**
* Litware recently signed a contract to receive **book reviews** exposed in **Amazon Simple Storage Service (Amazon S3) buckets**.
* Requirement: *"Make the book reviews available in the lakehouse **without making a copy of the data**."*


* **Goal:** Implement the solution for the **book reviews**.
* **Options:**
* A. Create a Dataflow Gen2 dataflow.
* B. **Create a shortcut.** (Most Voted)
* C. Enable external data sharing.
* D. Create a data pipeline.


* **Visible Answer:** Boxed option **B** and `Answer: B`



---

### 2. Correct Answer

**B. Create a shortcut.**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**B**) is **Correct**. This is the same Litware book-reviews question reviewed earlier, now with the green highlight properly placed on *"You need to implement the solution for the book reviews."* **OneLake shortcuts** natively connect to **Amazon S3** buckets so you can query the data directly inside the lakehouse without duplicating or moving the underlying files.

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** (choosing between data ingestion methods and shortcuts in Microsoft Fabric):

* **Zero-copy access via OneLake shortcuts:** Creating an **Amazon S3 shortcut** inside the lakehouse (`Files/` or `Tables/` depending on the source format) creates a virtual pointer to the external S3 bucket. Fabric engines (Spark, SQL analytics endpoint, Power BI Direct Lake) can read the book reviews directly in place without making a copy of the data.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **A. Create a Dataflow Gen2 dataflow:** Dataflows Gen2 ingest, transform, and **load a copy** of the data into a destination (Lakehouse/Warehouse), violating the zero-copy requirement.
* **C. Enable external data sharing:** Used to share OneLake data *outbound* to **other external Fabric tenants** (B2B sharing), not to pull in data from an Amazon S3 bucket.
* **D. Create a data pipeline:** A Copy Data activity in a pipeline physically **copies** the data from Amazon S3 into the lakehouse, violating the requirement to avoid making a copy.

---

### 6. Exam Keyword / Trap Alert

In DP-700 case studies, **"without making a copy of the data"** + **Amazon S3 / ADLS Gen2 / GCS** is a direct trigger for **Create a shortcut** (OneLake shortcut).


## Question 134

![Q134](/question-images/101-150/134.png)

The visible answer **E** (**Configure incremental refresh for the dataflow. Set Refresh rows from the past to 1 Month.**) is **correct**.

### Why E Is Right

In the Litware case study, the sales data is loaded through a **Dataflow Gen1** that currently pulls both new and historical records every time it runs. The case study also notes two key facts:

* Month-end sales data is finalized on the first calendar day of each month.
* Sales data **older than one month never changes**.

**Incremental refresh** splits your dataflow into two separate settings:

* **Store rows from the past (archive window):** How much historical data to retain inside the dataflow.
* **Refresh rows from the past (incremental window):** How far back the dataflow goes to re-query and transfer rows from the source on each refresh.

Setting **Refresh rows from the past to 1 Month** keeps all your historical sales intact while only transferring the most recent month of data on each refresh—directly minimizing data transfer.

### Why the Other Options Fall Short

* **A (Split into two dataflows):** Does not stop the full historical reload on its own and adds unnecessary maintenance overhead.
* **B (Scheduled refresh only):** Controls *when* the dataflow runs, not *how much* data is pulled—without incremental refresh, every run still transfers the entire history.
* **C (Store rows from the past = 1 Month):** Limits the *retention* window to one month, which would drop historical data older than a month.
* **D (Refresh rows from the past = 1 Year):** Re-transfers 12 months of data on every refresh even though everything older than 1 month is static, pulling far more data than needed.

### Quick Exam Takeaway

Whenever a Fabric/Power BI dataflow question says **data older than X never changes** and asks to **minimize data transferred**, look straight for **incremental refresh** and match the **Refresh rows from the past** setting to **X** (here, **1 Month**).


## Question 154
![Q154](/question-images/101-150/154.png)


## Question 155
![Q155](/question-images/101-150/155.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Litware, Inc. Case Study)
* **Relevant Case Study Facts:**
* Litware plans to manage Search Engine Optimization (SEO) for the authors, and the **SEO data will be streamed from a REST API**.
* **Requirement:** *"Process the SEO data in **near-real-time (NRT)**."*
* **Governance Requirement:** Use **only Fabric services and items** (do not provision additional Azure resources).


* **Goal:** Recommend what the data engineering team should use to ingest the SEO data.
* **Options:**
* A. a streaming dataflow
* B. a streaming dataset
* C. a notebook that uses Apache Spark Structured Streaming
* D. **an eventstream** (Most Voted)


* **Visible Answer:** Boxed option **D** and `Answer: D`

---

### 2. Correct Answer

**D. an eventstream**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**D**) is **Correct**. Microsoft Fabric **Eventstream** (part of Real-Time Intelligence) is the purpose-built item for capturing, transforming, and routing continuous streaming events in near-real-time without provisioning extra Azure resources.

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** (ingesting streaming data into Microsoft Fabric):

* **Native NRT ingestion (`Eventstream`):** An Eventstream provides built-in sources—including a **Custom endpoint**—so external applications or REST API producers can push streaming SEO data directly into Fabric in near-real-time.
* **In-flight processing and routing:** Once ingested into the Eventstream, you can apply real-time operators (such as Filter, Aggregate, Group By, or Join) and route the stream directly to a **Lakehouse**, **Eventhouse (KQL database)**, **Activator**, or another **Custom endpoint**.
* **Fabric-only constraint:** Because Eventstream is a native Microsoft Fabric workspace item, it satisfies Litware's requirement to avoid provisioning additional Azure infrastructure (like separate Azure Event Hubs namespaces).

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **A. a streaming dataflow:** Legacy Power BI Premium feature aimed at live visual reporting rather than general-purpose Fabric data engineering ingestion from a custom API stream.
* **B. a streaming dataset:** Legacy Power BI push/streaming dataset intended only for lightweight live dashboard tiles—not for ingesting, transforming, and storing SEO data in a Lakehouse or Eventhouse.
* **C. a notebook that uses Apache Spark Structured Streaming:** Typically requires connecting to an existing streaming broker or Delta folder and maintaining custom PySpark code, rather than using Fabric's dedicated, no-code/low-code streaming ingestion item.

---

### 6. Exam Keyword / Trap Alert

In DP-700 case studies, **"process in near-real-time (NRT)"** + **"streamed from a REST API"** + **"Fabric-only (no additional Azure resources)"** maps directly to **`an eventstream`**. (The other two bullets shown in the screenshot belong to separate Litware questions: zero-copy book reviews → **OneLake shortcut**, and book cover image arrival → **Activator/Reflex + Data pipeline**.)

For a hands-on walkthrough of ingesting streaming data with Eventstreams as part of DP-700 prep, check out [Lab 8: Ingest Real-Time Data with Eventstreams in Microsoft Fabric](https://www.youtube.com/watch?v=8ObC2R7xwbU), which demonstrates configuring Eventstream ingestion directly inside a Fabric workspace.

## Question 174
![Q174](/question-images/151-200/174.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Select **two** answers — Litware, Inc. Case Study)
* **Relevant Case Study Facts:**
* When a new book cover image arrives in the **`Files` folder**, it must be processed **as soon as possible**.
* The data platform must use **only Fabric services and items** (no additional Azure resources provisioned).


* **Goal:** Create a workflow for the new book cover images by selecting **two components**.
* **Options:**
* A. **an activator item**
* B. **a data pipeline**
* C. a blob storage action
* D. a time-based schedule
* E. a streaming dataflow
* F. a notebook that uses Apache Spark Structured Streaming


* **Visible Answer:** Boxed options **A** and **B** (`Answer: AB`)



---

### 2. Correct Answer

* **A. an activator item**
* **B. a data pipeline**



---

### 3. Verification of Visible Selection / Community Key

The visible answer (**AB**) is **Correct**. This is the updated version of the Litware book-cover workflow question reviewed earlier (where the older preview name **`a reflex item`** has been updated to Microsoft's current branding, **`an activator item`**).

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** / **Implement and manage an analytics solution** (building event-driven pipelines in Microsoft Fabric):

* **A. an activator item:** Listens continuously for **OneLake events** (specifically `FileCreated` events in the Lakehouse `Files` folder) and triggers an action immediately when a new book cover image lands.
* **B. a data pipeline:** Executes the image-processing workflow as soon as it is triggered by the Activator item—satisfying both the *"as soon as possible"* requirement and the *"Fabric-only, no extra Azure resources"* constraint.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **C. a blob storage action:** Requires external Azure Blob Storage event/automation resources outside Fabric, violating the Fabric-only governance rule.
* **D. a time-based schedule:** Polls on a fixed interval rather than reacting immediately when a file arrives.
* **E. a streaming dataflow:** Not designed to trigger image-file processing on file arrival in a Lakehouse `Files` folder.
* **F. a notebook that uses Apache Spark Structured Streaming:** Intended for continuous micro-batch processing of high-throughput data streams rather than event-driven single-image arrival triggers.

---

### 6. Exam Keyword / Trap Alert

Whenever a DP-700 question describes **"when a new file arrives in the `Files` folder, process it as soon as possible"** inside a **Fabric-only** environment, map it straight to the event-driven pair: **`Activator item`** (or older name **`Reflex item`**) + **`Data pipeline`**.


## Question 191
![Q191](/question-images/151-200/191.png)

### 1. Extracted Question Summary

* **Question Type:** Hotspot (Dropdowns — Litware, Inc. Case Study)
* **Requirement:** Troubleshoot the **ad-hoc query issue** by completing the T-SQL query against Microsoft Fabric **Query Insights**.
* **Code Template:**
```sql
SELECT last_run_start_time, last_run_command
FROM [Dropdown 1]
WHERE last_run_total_elapsed_time_ms > 7200000
AND [Dropdown 2]

```


* **Dropdown 1 Options:**
* `queryinsights.exec_requests_history`
* `queryinsights.exec_sessions_history`
* `queryinsights.frequently_run_queries`
* `queryinsights.long_running_queries`


* **Dropdown 2 Options:**
* `max_run_total_elapsed_time_ms > 7200000`
* `median_total_elapsed_time_ms > 7200000`
* `number_of_canceled_runs > 1`
* `number_of_failed_runs > 1`
* `number_of_runs > 1`



---

### 2. Correct Answer

```sql
SELECT last_run_start_time, last_run_command
FROM queryinsights.long_running_queries
WHERE last_run_total_elapsed_time_ms > 7200000
AND number_of_runs > 1

```

* **Blank 1 (`FROM`):** **`queryinsights.long_running_queries`**
* **Blank 2 (`AND`):** **`number_of_runs > 1`**

---

### 3. Official Microsoft Justification

Under the DP-700 domain **Monitor and optimize an analytics solution** (troubleshooting query performance in Microsoft Fabric Data Warehouse / SQL analytics endpoint):

* **Why `7200000`?** Time is measured in milliseconds:

$$7,200,000\text{ ms} = 7,200\text{ s} = 120\text{ min} = 2\text{ hours}$$



The `WHERE last_run_total_elapsed_time_ms > 7200000` filter targets queries whose most recent execution took **more than 2 hours**.
* **Blank 1 → `queryinsights.long_running_queries`:** This built-in Query Insights view tracks queries aggregated by query hash (`command`) ordered by execution duration, exposing `last_run_start_time`, `last_run_command`, `last_run_total_elapsed_time_ms`, and `number_of_runs`.
* **Blank 2 → `number_of_runs > 1`:** Filters the long-running queries down to **recurring/repeated** ad-hoc queries (executed more than once) rather than isolated one-off runs, helping you pinpoint the highest-impact performance offenders.

---

### 4. Distractor Analysis (Why Others Are Wrong)

* **`queryinsights.exec_requests_history`:** Logs every individual request execution (not aggregated by query text/hash), so it does **not** expose `last_run_start_time`, `last_run_command`, `last_run_total_elapsed_time_ms`, or `number_of_runs`.
* **`queryinsights.exec_sessions_history`:** Tracks session-level metadata (login, host, session start/end) rather than aggregated query duration and execution counts.
* **`queryinsights.frequently_run_queries`:** Aggregates queries by *execution frequency* rather than focusing specifically on the longest-running queries.
* **`max_run_total_elapsed_time_ms > 7200000` / `median_total_elapsed_time_ms > 7200000`:** Redundant with `last_run_total_elapsed_time_ms > 7200000` (if the last run exceeded 2 hours, the max already exceeds 2 hours).
* **`number_of_canceled_runs > 1` / `number_of_failed_runs > 1`:** Filters only for canceled or failed executions rather than repeated long-running queries overall.

---

### 5. Exam Keyword / Trap Alert

In Fabric DP-700 **`queryinsights`** questions, quickly match the view to the symptom:

* **Individual execution log** → `exec_requests_history`
* **Session metadata** → `exec_sessions_history`
* **Slow queries / high duration (`elapsed_time_ms`)** → `long_running_queries`
* **High execution count / frequent runs** → `frequently_run_queries`


## Question 201
![Q201](/question-images/201-250/201.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Litware, Inc. Case Study)
* **Relevant Context:** Business users run analytical queries against the Fabric Data Warehouse / SQL analytics endpoint, and you need to optimize query execution performance.
* **Requirement:** *"What should you do to optimize the query experience for the business users?"*
* **Options:**
* A. Enable V-Order.
* B. **Create and update statistics.**
* C. Run the `VACUUM` command.
* D. Introduce primary keys.


* **Visible Answer:** Boxed option **B** and `Answer: B`



---

### 2. Correct Answer

**B. Create and update statistics.**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**B**) is **Correct**. In Microsoft Fabric Data Warehouse and Lakehouse SQL analytics endpoints, **statistics** give the distributed query optimizer the data distribution metadata it needs to choose efficient execution plans (optimal join types, data movement/shuffle strategies, and memory grants).

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Monitor and optimize an analytics solution** (optimizing query performance in Fabric Data Warehouse / SQL analytics endpoint):

* **Why statistics matter:** The query optimizer relies on column and multi-column statistics (histograms and density vectors) to estimate row counts (**cardinality estimation**).
* **Outdated or missing statistics:** When tables change heavily or ad-hoc queries filter/join on non-indexed columns, stale statistics can cause the optimizer to pick poor execution plans (for example, choosing a nested-loop join or broadcasting a large table instead of a hash join).
* **Actionable best practice:** Although Fabric supports automatic statistics creation/updates for many common scenarios, manually **creating and updating statistics** (via `CREATE STATISTICS` / `UPDATE STATISTICS`)—especially after large bulk loads or for specific filter/join columns—directly improves query plan quality and reduces execution time for business users.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **A. Enable V-Order:** V-Order is a write-time Parquet optimization for Delta tables that is **enabled by default** in Microsoft Fabric (particularly for Power BI Direct Lake reads). It isn't the primary tuning step for an existing Warehouse/SQL query optimizer issue where statistics are missing or stale.
* **C. Run the `VACUUM` command:** `VACUUM` deletes obsolete, unreferenced Parquet files from storage to reclaim disk space and lower storage costs. It does not optimize the active query plan or speed up read execution by itself (unlike `OPTIMIZE`, which compacts small files).
* **D. Introduce primary keys:** In Fabric Data Warehouse, primary keys are supported only as **unenforced** (`NOT ENFORCED`) metadata constraints. While they can occasionally help the optimizer recognize uniqueness for certain joins, simply introducing primary keys does not replace actual column data distribution statistics.

---

### 6. Exam Keyword / Trap Alert

In Fabric DP-700 questions on query optimization:

* **"Optimize query experience / improve execution plans / cardinality estimation"** → **Create and update statistics**.
* **"Clean up old/unreferenced Delta files"** → **`VACUUM`**.
* **"Compact small files to speed up scans"** → **`OPTIMIZE`**.


## Q214
![Q214](/question-images/201-250/214.png)



## Q224
![Q224](/question-images/201-250/224.png)

