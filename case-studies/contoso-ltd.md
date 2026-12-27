# Contoso LTD

## Case Study

This is a case study. Case studies are not timed separately. You can use as much exam time as you would like to complete each case. However, there may be additional case studies and sections on this exam. You must manage your time to ensure that you are able to complete all questions included on this exam in the time provided.

To answer the questions included in a case study, you will need to reference information that is provided in the case study. Case studies might contain exhibits and other resources that provide more information about the scenario that is described in the case study. Each question is independent of the other questions in this case study.

At the end of this case study, a review screen will appear. This screen allows you to review your answers and to make changes before you move to the next section of the exam. After you begin a new section, you cannot return to this section.

### To start the case study

To display the first question in this case study, click the **Next** button. Use the buttons in the left pane to explore the content of the case study before you answer the questions.

Clicking these buttons displays information such as business requirements, existing environment, and problem statements. If the case study has an **All Information** tab, note that the information displayed is identical to the information displayed on the subsequent tabs. When you are ready to answer a question, click the **Question** button to return to the question.

---

## Overview

### Company Overview

Contoso, Ltd. is an online retail company that wants to modernize its analytics platform by moving to Fabric. The company plans to begin using Fabric for marketing analytics.

### IT Structure

The company's IT department has a team of data analysts and a team of data engineers that use analytics systems.

The data engineers perform the ingestion, transformation, and loading of data. They prefer to use Python or SQL to transform the data.

The data analysts query data and create semantic models and reports. They are qualified to write queries in Power Query and T-SQL.

---

## Existing Environment

### Fabric

Contoso has an F64 capacity named Cap1. All Fabric users are allowed to create items.

Contoso has two workspaces named WorkspaceA and WorkspaceB that currently use Pro license mode.

### Source Systems

Contoso has a point of sale (POS) system named POS1 that uses an instance of SQL Server on Azure Virtual Machines in the same Microsoft Entra tenant as Fabric. The host virtual machine is on a private virtual network that has public access blocked. POS1 contains all the sales transactions that were processed on the company's website.

The company has a software as a service (SaaS) online marketing app named MAR1. MAR1 has seven entities. The entities contain data that relates to email open rates and interaction rates, as well as website interactions. The data can be exported from MAR1 by calling REST APIs. Each entity has a different endpoint.

Contoso has been using MAR1 for one year. Data from prior years is stored in Parquet files in an Amazon Simple Storage Service (Amazon S3) bucket. There are 12 files that range in size from 300 MB to 900 MB and relate to email interactions.

### Product Data

POS1 contains a product list and related data. The data comes from the following three tables:

- Products
- ProductCategories
- ProductSubcategories

In the data, products are related to product subcategories, and subcategories are related to product categories.

### Azure

Contoso has a Microsoft Entra tenant that has the following mail-enabled security groups:

- **DataAnalysts:** Contains the data analysts
- **DataEngineers:** Contains the data engineers

Contoso has an Azure subscription.

The company has an existing Azure DevOps organization and creates a new project for repositories that relate to Fabric.

### User Problems

The VP of marketing at Contoso requires analysis on the effectiveness of different types of email content. It typically takes a week to manually compile and analyze the data. Contoso wants to reduce the time to less than one day by using Fabric.

The data engineering team has successfully exported data from MAR1. The team experiences transient connectivity errors, which causes the data exports to fail.

---

## Requirements

### Planned Changes

Contoso plans to create the following two lakehouses:

- **Lakehouse1:** Will store both raw and cleansed data from the sources
- **Lakehouse2:** Will serve data in a dimensional model to users for analytical queries

Additional items will be added to facilitate data ingestion and transformation.

Contoso plans to use Azure Repos for source control in Fabric.

### Technical Requirements

The new lakehouses must follow a medallion architecture by using the following three layers: bronze, silver, and gold. There will be extensive data cleansing required to populate the MAR1 data in the silver layer, including deduplication, the handling of missing values, and the standardizing of capitalization.

Each layer must be fully populated before moving on to the next layer. If any step in populating the lakehouses fails, an email must be sent to the data engineers.

Data imports must run simultaneously, when possible.

The use of email data from the Amazon S3 bucket must meet the following requirements:

- Minimize egress costs associated with cross-cloud data access.
- Prevent saving a copy of the raw data in the lakehouses.

Items that relate to data ingestion must meet the following requirements:

- The items must be source controlled alongside other workspace items.
- Ingested data must land in the bronze layer of Lakehouse1 in the Delta format.
- No changes other than changes to the file formats must be implemented before the data lands in the bronze layer.
- Development effort must be minimized and a built-in connection must be used to import the source data.
- In the event of a connectivity error, the ingestion processes must attempt the connection again.

Lakehouses, data pipelines, and notebooks must be stored in WorkspaceA. Semantic models, reports, and dataflows must be stored in WorkspaceB.

Once a week, old files that are no longer referenced by a Delta table log must be removed.

### Data Transformation

In the POS1 product data, ProductID values are unique. The product dimension in the gold layer must include only active products from product list. Active products are identified by an IsActive value of 1.

Some product categories and subcategories are NOT assigned to any product. They are NOT analytically relevant and must be omitted from the product dimension in the gold layer.

### Data Security

Security in Fabric must meet the following requirements:

- The data engineers must have read and write access to all the lakehouses, including the underlying files.
- The data analysts must only have read access to the Delta tables in the gold layer.
- The data analysts must NOT have access to the data in the bronze and silver layers.
- The data engineers must be able to commit changes to source control in WorkspaceA.

---

## Question 1

![Q1](/question-images/1-50/1.png)

You need to ensure that the data analysts can access the gold layer lakehouse.

What should you do?

- **A.** Add the DataAnalyst group to the Viewer role for WorkspaceA.
- **B.** Share the lakehouse with the DataAnalysts group and grant the Build reports on the default semantic model permission.
- **C.** Share the lakehouse with the DataAnalysts group and grant the Read all SQL Endpoint data permission.
- **D.** Share the lakehouse with the DataAnalysts group and grant the Read all Apache Spark permission.

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Case Study — Contoso, Ltd., Question 1)
* **Relevant Case Study Facts:**
* **Lakehouse1** (bronze + silver layers) and **Lakehouse2** (gold layer / dimensional model) are both stored in **WorkspaceA**.
* **DataAnalysts** (mail-enabled security group) query data, create semantic models and reports, and are qualified in **Power Query and T-SQL**.
* **Security Requirements:**
* Data analysts must **only have read access to the Delta tables in the gold layer** (`Lakehouse2`).
* Data analysts must **NOT have access to the data in the bronze and silver layers** (`Lakehouse1`).




* **Options:**
* A. Add the `DataAnalyst` group to the Viewer role for `WorkspaceA`.
* B. Share the lakehouse with the `DataAnalysts` group and grant the **Build reports on the default semantic model** permission.
* C. Share the lakehouse with the `DataAnalysts` group and grant the **Read all SQL Endpoint data** permission.
* D. Share the lakehouse with the `DataAnalysts` group and grant the **Read all Apache Spark** permission.



---

### 2. Correct Answer

**C. Share the lakehouse with the `DataAnalysts` group and grant the Read all SQL Endpoint data permission.**

---

### 3. Official Microsoft Justification

Under the DP-700 domain **Implement and manage an analytics solution** (configuring item-level access control and permissions for Lakehouses in Microsoft Fabric):

* **Item-level sharing isolates `Lakehouse2` (gold) from `Lakehouse1` (bronze/silver):** Because both lakehouses reside in `WorkspaceA`, granting a **workspace role** would expose *both* `Lakehouse1` and `Lakehouse2`. Sharing only `Lakehouse2` directly with `DataAnalysts` ensures they have zero access to the bronze and silver layers in `Lakehouse1`.
* **Read all SQL Endpoint data:** Grants read-only access to the Delta tables through the Lakehouse's **SQL analytics endpoint** using **T-SQL** (matching the data analysts' stated skillset in the case study) and allows them to query tables and connect from Power BI/Power Query without giving access to raw OneLake files (`Files/` folder) or Spark compute.

---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. Add the `DataAnalyst` group to the Viewer role for `WorkspaceA`:** Grants read access to **every item in `WorkspaceA`**, including **`Lakehouse1`** (bronze and silver layers). That directly violates the requirement that data analysts must **NOT** have access to bronze and silver data.
* **B. Share the lakehouse with the `DataAnalysts` group and grant the Build reports on the default semantic model permission:** Only allows building Power BI reports on top of the default semantic model—it does **not** grant direct T-SQL read access to query the Delta tables in the gold layer lakehouse.
* **D. Share the lakehouse with the `DataAnalysts` group and grant the Read all Apache Spark permission:** Grants read access to **all OneLake data (both `Tables` and underlying `Files`) via Apache Spark** (notebooks/Spark jobs). The analysts use **Power Query and T-SQL** (not Spark/Python), and this permission is broader than needed (it also exposes underlying files rather than just Delta tables via the SQL endpoint).

---

### 5. Exam Keyword / Trap Alert

In Fabric lakehouse security case studies on DP-700, always map the **persona + scope** directly to the sharing permission:

* **Workspace Viewer role** → Grants access to *all* lakehouses in the workspace (violates layer isolation when bronze/silver and gold share a workspace).
* **Share item + `Read all SQL Endpoint data`** → Best for **data analysts using T-SQL / Power Query** who only need read access to **Delta tables** in a specific gold lakehouse.
* **Share item + `Read all Apache Spark`** → Best for **Spark/Python users** who need read access to both Delta tables and underlying OneLake files.


## Question 54
![Q54](/question-images/51-100/54.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Select **two** answers — Contoso, Ltd. Case Study)
* **Relevant Case Study Facts:**
* Contoso has an **F64 capacity** named **`Cap1`**.
* **`WorkspaceA`** currently uses **Pro license mode** and will contain lakehouses, data pipelines, and notebooks.
* Contoso plans to use **Azure Repos** (in Azure DevOps) for source control in Fabric.
* The data engineers must be able to commit changes to source control in `WorkspaceA`.


* **Requirement:** Ensure that **`WorkspaceA` can be configured for source control**.
* **Options:**
* A. From Tenant setting, set **Users can synchronize workspace items with their Git repositories** to **Enabled**.
* B. From Tenant setting, set **Users can sync workspace items with GitHub repositories** to **Enabled**.
* C. Configure `WorkspaceA` to use a **Premium Per User (PPU)** license.
* D. Assign `WorkspaceA` to **`Cap1`**.


* **Visible Answer:** `Answer: AD`

---

### 2. Correct Answer

* **A. From Tenant setting, set Users can synchronize workspace items with their Git repositories to Enabled.**
* **D. Assign `WorkspaceA` to `Cap1`.**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**AD**) is **Correct**. Both actions are documented Microsoft Fabric prerequisites for connecting a workspace to **Azure Repos**:

1. Enabling the main Git integration tenant switch (`Users can synchronize workspace items with their Git repositories`).
2. Assigning the workspace to a qualifying **Fabric capacity** (`Cap1`, an F64 SKU).

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Implement and manage an analytics solution** (configuring Git integration and CI/CD in Microsoft Fabric):

* **A. Tenant setting — `Users can synchronize workspace items with their Git repositories`:** This is the main tenant-level switch (under Admin portal / OneLake catalog → Govern → Configurations → Tenant settings) required to turn on Fabric Git integration for a workspace.
* **D. Assign `WorkspaceA` to `Cap1`:** Git integration in Microsoft Fabric requires the workspace to be backed by a **Fabric capacity (F SKU)**, a Fabric trial, or a Power BI Premium P SKU. Because `WorkspaceA` is currently in **Pro license mode**, you must reassign it to **`Cap1`** (Contoso's F64 capacity) before you can connect it to Azure Repos.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **B. `Users can sync workspace items with GitHub repositories`:** This tenant setting is only required for **GitHub** (and GitHub Enterprise) repositories. The Contoso case study explicitly specifies **Azure Repos** (Azure DevOps), not GitHub.
* **C. Configure `WorkspaceA` to use a Premium Per User (PPU) license:** Fabric Git integration requires a **Fabric F-SKU capacity** (or Power BI Premium P-SKU capacity) for non-Power BI Fabric items like lakehouses, notebooks, and data pipelines—PPU does not satisfy the capacity requirement for `WorkspaceA`.

---

### 6. Exam Keyword / Trap Alert

In Fabric Git integration prerequisite questions on DP-700, check **both** the **license mode** and the **Git provider**:

* **Azure Repos / Azure DevOps** → Enable **`Users can synchronize workspace items with their Git repositories`** (do *not* select the GitHub switch).
* **Pro / PPU workspace** → Move the workspace onto a **Fabric F-SKU capacity** (like `Cap1`).


## Question 81
![Q81](/question-images/51-100/81.png)

### 1. Extracted Question Summary

* **Question Type:** Hotspot (Dropdowns — Contoso, Ltd. Case Study)
* **Relevant Case Study Facts:**
* **POS1** is a SQL Server instance on Azure VMs (private virtual network, public access blocked) containing sales transactions and product tables.
* **Data engineers** prefer to use **Python or SQL** to transform data.
* **Bronze layer requirements:**
* Ingested data must land in the bronze layer of **`Lakehouse1`** in **Delta format**.
* **No changes other than changes to the file formats** before landing in bronze.
* **Development effort must be minimized** and a **built-in connection** must be used.
* Must **retry** on connectivity errors and be **source controlled** alongside other workspace items.


* **Silver layer requirements:**
* Extensive data cleansing required (deduplication, handling missing values, standardizing capitalization).
* Stored in **`Lakehouse1`** alongside bronze.
* Source controlled alongside other workspace items.




* **Requirement:** Recommend a method to populate the **POS1** data to each medallion layer (**Bronze** and **Silver**).
* **Visible Selections (boxed in red):**
* **Bronze layer:** **`A pipeline Copy activity`**
* **Silver layer:** **`A notebook`**



---

### 2. Correct Answer

* **Bronze layer:** **`A pipeline Copy activity`**
* **Silver layer:** **`A notebook`**

---

### 3. Verification of Visible Selection / Community Key

Both boxed selections are **Correct**. They align directly with Contoso's technical requirements, team skillset, and Microsoft Fabric's medallion architecture guidance.

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** (choosing the right ingestion and transformation tool for a medallion lakehouse architecture):

* **Bronze layer → `A pipeline Copy activity`:**
* Delivers raw ingestion with **no transformations other than file format conversion**—writing directly to **Delta format** tables in `Lakehouse1`.
* Uses a **built-in SQL Server connection** with **minimal development effort** (no custom ingestion code needed).
* Supports built-in **retry policies** for transient connectivity errors.
* Pipelines are **supported by Fabric Git integration** for source control in Azure Repos.


* **Silver layer → `A notebook`:**
* Ideal for **extensive data cleansing** (deduplication, null handling, string capitalization) using **Python (PySpark) or Spark SQL**, directly matching the data engineers' preferred skills.
* Notebooks are **supported by Fabric Git integration** for source control alongside pipelines and lakehouses in `WorkspaceA`.



---

### 5. Distractor Analysis (Why Others Are Wrong)

* **`A Dataflow Gen2 dataflow`:** Better suited for low-code/Power Query transformations by data analysts. Here, the data engineers prefer **Python or SQL**, and Dataflows Gen2 are intended to be stored in `WorkspaceB` (per the case study requirements), not `WorkspaceA`.
* **`A pipeline stored procedure`:** Executes T-SQL stored procedures inside a **Warehouse** or SQL Database—not raw ingestion from an external SQL Server into a Lakehouse Delta table, and not Python-based silver cleansing inside `Lakehouse1`.

---

### 6. Exam Keyword / Trap Alert

In Fabric medallion architecture case studies on DP-700, map the layer requirements directly to the tool:

* **Bronze ("no changes other than file format" + "minimize dev effort" + "built-in connection" + "retry")** → **Pipeline Copy activity**
* **Silver ("extensive cleansing: deduplication, missing values, capitalization" + "Python/SQL")** → **Notebook**

## Question 82
![Q82](/question-images/51-100/82.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Contoso, Ltd. Case Study)
* **Relevant Case Study Facts:**
* Historical email interaction data (12 Parquet files, 300 MB to 900 MB each) is stored in an **Amazon S3 bucket**.
* **Technical Requirements for the S3 bucket:**
* **Minimize egress costs** associated with cross-cloud data access.
* **Prevent saving a copy** of the raw data in the lakehouses.




* **Requirement:** Ensure that usage of the data in the Amazon S3 bucket meets the technical requirements.
* **Options:**
* A. Create a workspace identity and enable high concurrency for the notebooks.
* B. Create a shortcut and ensure that caching is disabled for the workspace.
* C. Create a workspace identity and use the identity in a data pipeline.
* D. Create a shortcut and ensure that caching is enabled for the workspace.


* **Visible Answer:** Boxed option **D** and `Answer: D`

---

### 2. Correct Answer

**D. Create a shortcut and ensure that caching is enabled for the workspace.**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**D**) is **Correct**. OneLake shortcuts to Amazon S3 paired with workspace-level shortcut caching directly satisfy both requirements from the Contoso case study.

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** (configuring OneLake shortcuts and cross-cloud access in Microsoft Fabric):

* **Prevent saving a copy of raw data (`Create a shortcut`):** An Amazon S3 shortcut provides virtual, read-only access to the Parquet files directly in S3 without importing or copying them into your lakehouse.
* **Minimize cross-cloud egress costs (`Enable caching for the workspace`):** When you turn on **Enable Cache for S3 Shortcuts** in **Workspace settings → OneLake**, files read through the S3 shortcut are stored in a temporary workspace cache. Subsequent read requests are served from the OneLake cache rather than pulling from AWS S3 again, greatly reducing cross-cloud egress charges. Cached files have a **24-hour retention period** that resets on each access, and if an S3 file is updated, the newer version is fetched and cached.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **A. Create a workspace identity and enable high concurrency for the notebooks:** Neither workspace identity nor high concurrency prevents raw data copies or reduces AWS S3 egress costs.
* **B. Create a shortcut and ensure that caching is disabled for the workspace:** While a shortcut avoids copying the raw data into lakehouse tables, **disabling caching** forces every read request to pull the files directly from Amazon S3, increasing cross-cloud egress costs instead of minimizing them.
* **C. Create a workspace identity and use the identity in a data pipeline:** Using a data pipeline to ingest from S3 typically copies the data into the lakehouse, violating the requirement to prevent saving a copy of the raw data.

---

### 6. Exam Keyword / Trap Alert

In Fabric DP-700 case studies involving **Amazon S3**:

* **"Without making a copy"** → **OneLake S3 shortcut**.
* **"Minimize egress costs associated with cross-cloud data access"** → **Enable caching for the workspace** (`Workspace settings → OneLake → Enable Cache for S3 Shortcuts`).


## Question 83

![Q83](/question-images/51-100/83.png)

### 1. Extracted Question Summary

* **Question Type:** Hotspot (Dropdowns — Contoso, Ltd. Case Study)
* **Relevant Case Study Facts:**
* POS1 product data comes from three tables: `Products`, `ProductCategories`, and `ProductSubcategories`.
* Products are related to product subcategories, and subcategories are related to product categories.
* **Data Transformation Requirements:**
* The product dimension in the gold layer must include **only active products** from the product list, identified by an **`IsActive` value of `1`**.
* **Some product categories and subcategories are NOT assigned to any product.** They are NOT analytically relevant and must be **omitted** from the product dimension in the gold layer.




* **Requirement:** Complete the Apache Spark SQL query to create the product dimension.
* **Target Blanks:**
1. Join type between `ContosoLake.Products p` and `ContosoLake.ProductSubCategories s ON p.SubCategoryID = s.SubCategoryID`
2. Join type between `ProductSubCategories s` and `ContosoLake.ProductCategories c ON c.CategoryID = s.CategoryID`
3. `WHERE` filter condition



---

### 2. Correct Answer

```sql
SELECT ProductID, ProductNumber, ProductName, ModelName, SubCategoryName, CategoryName
FROM ContosoLake.Products p
INNER JOIN ContosoLake.ProductSubCategories s ON p.SubCategoryID = s.SubCategoryID
INNER JOIN ContosoLake.ProductCategories c ON c.CategoryID = s.CategoryID
WHERE IsActive = 1;

```

* **Blank 1:** **`INNER JOIN`**
* **Blank 2:** **`INNER JOIN`**
* **Blank 3:** **`IsActive = 1;`**

---

### 3. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** (transforming data using Spark SQL to build a gold-layer dimensional model):

* **`INNER JOIN` (both joins):** An `INNER JOIN` returns **only rows with matching keys in both tables**.
* Using `INNER JOIN` between `Products` and `ProductSubCategories` ensures that any **unassigned subcategories** (with no matching products) are omitted from the result.
* Using `INNER JOIN` between `ProductSubCategories` and `ProductCategories` ensures that any **unassigned categories** (with no matching subcategories/products) are also omitted from the result.


* **`WHERE IsActive = 1;`:** Directly filters the product dimension to include **only active products**, matching the case study's explicit rule: *"Active products are identified by an `IsActive` value of `1`."*

---

### 4. Distractor Analysis (Why Others Are Wrong)

* **`FULL JOIN` / `OUTER JOIN`:** Would keep unmatched product categories and subcategories (returning `NULL` for product columns), directly violating the requirement to omit unassigned categories and subcategories.
* **`LEFT OUTER JOIN`:** While starting from `Products` on the left would omit unassigned subcategories/categories, if a product happens to have a `NULL` or unmatched `SubCategoryID`, it would still keep that row with `NULL` hierarchy attributes. `INNER JOIN` is the standard, explicit choice for matching valid hierarchies across all three tables here.
* **`LEFT ANTI JOIN`:** Returns only rows from the left table (`Products`) that have **no match** in the right table—the exact opposite of building a combined product dimension.
* **Other `WHERE` options (`CategoryID = 1;`, `SubCategoryID = 1;`, `IsActive is not null;`, etc.):** None of these correctly filter for active products (`IsActive = 1`). In particular, `IsActive is not null;` would include inactive products (e.g., `IsActive = 0`).

---

### 5. Exam Keyword / Trap Alert

In Fabric Spark SQL dimensional modeling questions, whenever a case study says *"unassigned categories/subcategories must be **omitted**"* and *"only active records identified by **`IsActive = 1`**"*, use **`INNER JOIN`** to enforce matches across the hierarchy and **`WHERE IsActive = 1;`** to filter out inactive rows.


## Q84
![Q84](/question-images/51-100/84.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Select **two** answers — Contoso, Ltd. Case Study)
* **Relevant Case Study Facts:**
* **MAR1** is a SaaS online marketing app with **seven entities**, each exposed through a **different REST API endpoint**.
* **Technical Requirements:**
* Data imports must **run simultaneously, when possible**.
* Ingested data must land in the **bronze layer of `Lakehouse1` in Delta format**.
* **No changes other than changes to the file formats** before landing in bronze.
* **Development effort must be minimized** and a **built-in connection** must be used.
* In the event of a connectivity error, the ingestion processes must **retry**.




* **Requirement:** Populate the **MAR1** data in the bronze layer by selecting **two types of activities** to include in the pipeline.
* **Options:**
* A. **ForEach**
* B. **Copy data**
* C. WebHook
* D. Stored procedure


* **Visible Answer:** Boxed options **A** and **B** (`Answer: AB`)

---

### 2. Correct Answer

* **A. ForEach**
* **B. Copy data**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**AB**) is **Correct**. Combining a **`ForEach`** control-flow loop with a parameterized **`Copy data`** activity inside it is the standard Microsoft Fabric Data Factory pattern for ingesting multiple REST API endpoints concurrently into a bronze lakehouse layer.

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** (orchestrating concurrent ingestion pipelines in Microsoft Fabric Data Factory):

* **A. `ForEach`:** Iterates over a collection of items—in this case, the list of **seven MAR1 entity endpoints**—and passes each endpoint dynamically into child activities using `@item()`. With **Sequential** left unchecked, the `ForEach` activity processes multiple endpoints **in parallel** (up to the configured batch count), directly satisfying *"Data imports must run simultaneously, when possible"*.
* **B. `Copy data`:** Uses the built-in **REST connector** (with a parameterized relative URL such as `@item()`) to pull data from each endpoint with **minimal development effort**, supports **retry policies** for transient connectivity errors, and lands the raw data directly into `Lakehouse1`'s bronze layer in **Delta format** with no transformations other than format conversion.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **C. WebHook:** Used to call a custom endpoint and **wait for an asynchronous callback** from an external service; it does not ingest or write REST API payloads directly into Delta tables in a lakehouse.
* **D. Stored procedure:** Executes T-SQL stored procedures inside a SQL database or Fabric Warehouse—it cannot call external SaaS REST APIs or copy raw API payloads into bronze lakehouse tables.

---

### 6. Exam Keyword / Trap Alert

In Fabric Data Factory pipeline questions on DP-700, whenever you see **multiple entities/endpoints** + **"run simultaneously"** + **"land in bronze with minimal dev effort"**:

* Loop across endpoints in parallel → **`ForEach`** (Sequential unchecked).
* Pull raw data via built-in REST connector with retries → **`Copy data`**.



## Question 114

![Q114](/question-images/101-150/114.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Contoso, Ltd. Case Study)
* **Relevant Case Study Facts:**
* The data engineering team experiences **transient connectivity errors** when exporting data from the **MAR1** SaaS REST API endpoints.
* **Technical Requirements:**
* *"In the event of a connectivity error, the ingestion processes must **attempt the connection again**."*
* **Minimize development effort.**




* **Requirement:** Recommend a solution to resolve the MAR1 connectivity issues while minimizing development effort.
* **Options:**
* A. Add a `ForEach` activity to the data pipeline.
* B. **Configure retries for the Copy data activity.**
* C. Call a notebook from the data pipeline.
* D. Configure Fault tolerance for the Copy data activity.


* **Visible Answer:** Boxed option **B** and `Answer: B`

---

### 2. Correct Answer

**B. Configure retries for the Copy data activity.**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**B**) is **Correct**. Microsoft Fabric Data Factory pipelines provide built-in activity-level **Retry** and **Retry interval** settings directly inside the **General** tab of the **Copy data** activity, which handle transient connectivity errors automatically with minimal configuration.

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** (configuring ingestion reliability and error handling in Fabric Data Factory):

* **Built-in activity retries:** In the **General** tab of the `Copy data` activity, you can enable retries, set the **Retry** count (between 1 and 1,000), and choose a **Retry interval type** (`Fixed` or `Increasing Delay` for exponential back-off).
* **Minimal development effort:** Unlike writing custom Python retry loops or `Until` / `Wait` loop logic in a pipeline, enabling retries is a few clicks directly on the existing `Copy data` activity.
* **Transient REST API errors:** Fabric also supports **conditional retries** (preview) where you can match specific error codes (such as `429` for rate limiting) or messages so the pipeline only retries transient connectivity or throttling errors.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **A. Add a `ForEach` activity to the data pipeline:** Used to iterate over multiple items (such as the seven MAR1 endpoints) in parallel—it does not retry a failed connection on its own.
* **C. Call a notebook from the data pipeline:** Requires writing and maintaining custom Python/PySpark HTTP request and retry code, which increases development effort.
* **D. Configure Fault tolerance for the Copy data activity:** Fault tolerance is designed to **skip incompatible data rows or missing/inconsistent files** (such as type mismatches, column count mismatches, or primary key violations) so the rest of the copy can continue—it does *not* re-attempt failed REST API connections.

---

### 6. Exam Keyword / Trap Alert

In Fabric Data Factory questions on DP-700, keep **`Retry`** and **`Fault tolerance`** clearly separated:

* **Transient connectivity / timeout / throttling errors ("attempt the connection again")** → **Configure retries** (`General` tab).
* **Bad rows, schema mismatches, duplicate keys, or deleted files during copy ("skip incompatible data")** → **Configure fault tolerance** (`Settings` tab).

To see how Fabric pipelines handle transient API errors and rate limiting with retry settings in practice, check out [Conditional Activity Retries in Microsoft Fabric Pipelines](https://www.youtube.com/watch?v=WfYwDE7xFno).


## Question 115
![Q115](/question-images/101-150/115.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Contoso, Ltd. Case Study)
* **Relevant Case Study Fact:** *"Once a week, **old files that are no longer referenced by a Delta table log** must be removed."*
* **Requirement:** Recommend a solution for handling old files that meets the technical requirements.
* **Options:**
* A. a data pipeline that includes a Copy data activity
* B. a data pipeline that includes a Delete data activity
* C. **a notebook that runs the `VACUUM` command**
* D. a notebook that runs the `OPTIMIZE` command


* **Visible Answer:** Boxed option **C** and `Answer: C`

---

### 2. Correct Answer

**C. a notebook that runs the `VACUUM` command**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**C**) is **Correct**. In Microsoft Fabric and Delta Lake, **`VACUUM`** is the dedicated command for deleting obsolete Parquet data files that are no longer referenced by the Delta transaction log (`_delta_log`).

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Implement and manage an analytics solution** (maintaining Delta tables in Microsoft Fabric):

* **Removes unreferenced files:** `VACUUM` identifies and deletes data files that are no longer referenced by the Delta transaction log **and** are older than the configured retention threshold.
* **Default 7-day retention:** By default, `VACUUM` retains files for **7 days (168 hours)** to protect concurrent readers, writers, and time-travel queries, which fits the requirement to run cleanup once a week.
* **Typical usage in a Fabric notebook:**
```sql
VACUUM schema_name.table_name RETAIN 168 HOURS;

```


*(or in PySpark: `deltaTable.vacuum(168)`)*
* **Note on `_delta_log`:** `VACUUM` only deletes obsolete *data* files—it does not delete the Delta log files inside `_delta_log`.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **A. a data pipeline that includes a Copy data activity:** Used for ingesting/moving data, not cleaning up unreferenced Delta table files.
* **B. a data pipeline that includes a Delete data activity:** Deletes files blindly based on file path/filter criteria; it does **not** read the Delta transaction log (`_delta_log`), so it risks deleting active files that the Delta table still relies on and corrupting the table.
* **D. a notebook that runs the `OPTIMIZE` command:** `OPTIMIZE` performs **bin compaction** (merging many small Parquet files into fewer, larger ones to speed up reads). It actually creates *more* unreferenced pre-compaction files behind the scenes—which you then clean up by running `VACUUM` afterward.

---

### 6. Exam Keyword / Trap Alert

In DP-700 questions on Delta table maintenance, keep **`OPTIMIZE`** and **`VACUUM`** strictly separated:

* **"Old files no longer referenced by a Delta table log" / reduce storage cost / clean up stale files** → **`VACUUM`**.
* **"Compact small files" / improve read performance / apply V-Order** → **`OPTIMIZE`**.


## Question 135
![Q135](/question-images/101-150/135.png)


## Question 136
![Q136](/question-images/101-150/136.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Contoso, Ltd. Case Study)
* **Relevant Case Study Facts:**
* Historical email interaction data (12 Parquet files ranging from **300 MB to 900 MB** each) is stored in an **Amazon S3 bucket**.
* **Technical Requirements for the S3 bucket:**
* **Minimize egress costs** associated with cross-cloud data access.
* **Prevent saving a copy** of the raw data in the lakehouses.




* **Requirement:** Ensure that usage of the data in the Amazon S3 bucket meets the technical requirements.
* **Options:**
* A. Create a workspace identity and enable high concurrency for the notebooks.
* B. Create a shortcut and ensure that caching is disabled for the workspace.
* C. Create a workspace identity and use the identity in a data pipeline.
* D. **Create a shortcut and ensure that caching is enabled for the workspace.** (Most Voted)


* **Visible Answer:** Boxed option **D** and `Answer: D`

---

### 2. Correct Answer

**D. Create a shortcut and ensure that caching is enabled for the workspace.**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**D**) is **Correct**. It is the same Contoso Amazon S3 question reviewed earlier (just the **Most Voted** community view), and both parts of **D** match Microsoft Fabric's documented cross-cloud access and caching behavior.

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** (configuring OneLake shortcuts and caching in Microsoft Fabric):

* **Prevent saving a copy of raw data (`Create a shortcut`):** An Amazon S3 shortcut provides virtual, read-only access to the Parquet files directly in S3 without moving or duplicating bytes into your lakehouse.
* **Minimize cross-cloud egress costs (`Enable caching for the workspace`):** When you turn on shortcut caching in **Workspace settings → OneLake** (and select a retention period), files read through the external S3 shortcut are stored in a workspace cache so subsequent read requests are served from OneLake rather than pulling from AWS S3 again.
* **Fits the 300 MB–900 MB file-size detail:** Individual files **greater than 1 GB** are not cached. Because Contoso's 12 Parquet files range from **300 MB to 900 MB**, every single file is eligible for OneLake shortcut caching.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **A. Create a workspace identity and enable high concurrency for the notebooks:** Neither workspace identity nor high concurrency prevents copying raw data or reduces AWS S3 egress costs.
* **B. Create a shortcut and ensure that caching is disabled for the workspace:** Avoids copying raw data into lakehouse tables, but disabling caching forces every read to fetch from Amazon S3, increasing cross-cloud egress charges.
* **C. Create a workspace identity and use the identity in a data pipeline:** Using a data pipeline to pull from S3 typically copies the raw data into the lakehouse, violating the zero-copy requirement.

---

### 6. Exam Keyword / Trap Alert

In Fabric DP-700 case studies involving **Amazon S3**:

* **"Without making a copy"** → **OneLake S3 shortcut**.
* **"Minimize egress costs associated with cross-cloud data access"** → **Enable caching for the workspace** (`Workspace settings → OneLake`).
* Keep an eye on the **1 GB per-file caching limit**—if a scenario mentions individual files over 1 GB, those specific files are skipped by shortcut caching.

For a walkthrough covering all OneLake shortcut types and how caching works in practice, check out [OneLake Shortcuts in Microsoft Fabric — Complete Guide 2026](https://www.youtube.com/watch?v=9D4RtjYrzjI), which directly demonstrates setting up external shortcuts like Amazon S3 in Fabric.


## Question 137
![Q137](/question-images/101-150/137.png)


## Question 138
![Q138](/question-images/101-150/138.png)


## Question 168
![Q168](/question-images/101-150/168.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Contoso, Ltd. Case Study)
* **Relevant Case Study Facts:**
* The data engineering team experiences **transient connectivity errors** when exporting data from the **MAR1** SaaS REST API endpoints.
* **Technical Requirements:**
* *"In the event of a connectivity error, the ingestion processes must **attempt the connection again**."*
* **Minimize development effort.**




* **Requirement:** Recommend a solution to resolve the MAR1 connectivity issues while minimizing development effort.
* **Options:**
* A. Add a `ForEach` activity to the data pipeline.
* B. **Configure retries for the Copy data activity.** (Most Voted)
* C. Call a notebook from the data pipeline.
* D. Configure Fault tolerance for the Copy data activity.


* **Visible Answer:** Boxed option **B** and `Answer: B`



---

### 2. Correct Answer

**B. Configure retries for the Copy data activity.**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**B**) is **Correct**. It is the same Contoso MAR1 connectivity question reviewed earlier (just the **Most Voted** community view), and configuring built-in retries directly on the `Copy data` activity is the standard low-effort way to handle transient API/network failures in Microsoft Fabric Data Factory.

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** (configuring ingestion reliability and error handling in Fabric Data Factory):

* **Built-in activity retries:** On the **General** tab of the `Copy data` activity, you can configure **Retry** count and **Retry interval** (such as a fixed delay or exponential backoff) so Fabric automatically re-attempts the connection if a transient error occurs.
* **Minimal development effort:** Enabling retries is a declarative setting on the existing activity—requiring no custom Python code, `Until` loops, or extra orchestration logic.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **A. Add a `ForEach` activity to the data pipeline:** Used for looping across multiple items (such as the seven MAR1 endpoints) in parallel, not for retrying failed connections.
* **C. Call a notebook from the data pipeline:** Requires writing and maintaining custom HTTP request and retry logic in Python/PySpark, which increases development effort.
* **D. Configure Fault tolerance for the Copy data activity:** Designed to **skip incompatible data rows or missing/inconsistent files** (schema mismatches, type errors, duplicate keys) so the copy can continue—it does *not* re-attempt failed connections.

---

### 6. Exam Keyword / Trap Alert

In Fabric Data Factory questions on DP-700, keep **`Retry`** and **`Fault tolerance`** clearly separated:

* **Transient connectivity / timeout / throttling errors ("attempt the connection again")** → **Configure retries** (`General` tab).
* **Bad rows, schema mismatches, duplicate keys, or deleted files during copy ("skip incompatible data")** → **Configure fault tolerance** (`Settings` tab).


## Question 169
![Q169](/question-images/151-200/169.png)


## Question 192
![Q192](/question-images/151-200/192.png)

### 1. Extracted Question Summary

* **Question Type:** Multiple Choice (Contoso, Ltd. Case Study)
* **Relevant Case Study Technical Requirements:**
* The new lakehouses must follow a medallion architecture using **bronze, silver, and gold** layers.
* *"Each layer must be **fully populated before moving on to the next layer**."*
* *"If **any step** in populating the lakehouses **fails**, an **email must be sent** to the data engineers."*
* *"Data imports must **run simultaneously, when possible**."*
* The data engineers must be able to commit changes to **source control** in `WorkspaceA`.


* **Goal:** Schedule the population of the medallion layers to meet the technical requirements.
* **Options:**
* A. **Schedule a data pipeline that calls other data pipelines.**
* B. Schedule a notebook.
* C. Schedule an Apache Spark job.
* D. Schedule multiple data pipelines.


* **Visible Answer:** Boxed option **A** and `Answer: A`

---

### 2. Correct Answer

**A. Schedule a data pipeline that calls other data pipelines.**

---

### 3. Verification of Visible Selection / Community Key

The visible answer (**A**) is **Correct**. Using a single parent (orchestrator) data pipeline with **`Invoke pipeline`** activities is the standard Microsoft Fabric Data Factory pattern for coordinating sequential medallion-layer dependencies with centralized error alerting.

---

### 4. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** (orchestrating dependencies and monitoring in Microsoft Fabric Data Factory):

* **Sequential layer dependency (`Bronze → Silver → Gold`):** Using **`Invoke pipeline`** activities inside a parent pipeline with **`On success`** completion dependencies ensures each layer finishes completely before the next layer begins. With **Wait on completion** enabled, the parent pipeline holds downstream execution until the child pipeline succeeds.
* **Parallel imports within a layer:** Inside the bronze child pipeline (or using parallel branches in the parent pipeline), multiple independent ingestion pipelines or `ForEach` loops can still run simultaneously.
* **Centralized failure notifications:** A Fabric data pipeline provides a built-in **Office 365 Outlook** (or Web/Teams) activity that can be wired to the **`On failure`** path of any step to immediately email the data engineers if a layer fails.
* **Source control & modularity:** Breaking ingestion/transformation into modular child pipelines orchestrated by one parent pipeline keeps every artifact cleanly managed and **Git-integrated** in `WorkspaceA`.

---

### 5. Distractor Analysis (Why Others Are Wrong)

* **B. Schedule a notebook:** While a notebook can coordinate child notebooks (for example with `mssparkutils.notebook.runMultiple`), it does not provide built-in, low-code email-on-failure notification activities or natively orchestrate Fabric Data Factory pipelines (like the Copy activity used for bronze ingestion).
* **C. Schedule an Apache Spark job:** An Apache Spark job definition has the same limitations as a standalone notebook here—it is designed to run Spark code directly, not orchestrate mixed Fabric data pipelines or send built-in failure emails.
* **D. Schedule multiple data pipelines:** Independent time-based schedules cannot enforce execution dependencies between layers. If the bronze pipeline runs late or fails, the silver pipeline would still kick off on its own schedule, violating the requirement that each layer must be fully populated before moving to the next.

---

### 6. Exam Keyword / Trap Alert

In Fabric DP-700 case studies, whenever you see:

* **"Each layer must be fully populated before moving on to the next"** (strict dependency)
* **"If any step fails, send an email"** (centralized failure handling)
* **"Schedule the population of the medallion layers"**

The right pattern is **one parent orchestrator pipeline** calling modular child pipelines via **`Invoke pipeline`**, rather than scheduling multiple pipelines independently.


## Q205
![Q205](/question-images/201-250/205.png)

### 1. Extracted Question Summary

* **Question Type:** Hotspot (Dropdowns — Contoso, Ltd. Case Study)
* **Relevant Case Study Technical Requirement:**
* *"If **any step** in populating the lakehouses **fails**, an **email must be sent** to the data engineers."*


* **Goal:** Ensure that the data engineers are notified if any step in populating the lakehouses fails while meeting the technical requirements and **minimizing development effort**.
* **Dropdown 1 — `To identify the failure:`**
* A Fail activity
* An If condition activity
* **An On failure dependency condition**
* An On completion dependency condition


* **Dropdown 2 — `To send the notification:`**
* A Teams activity
* An Invoke pipeline activity
* **An Office365Outlook activity**



---

### 2. Correct Answer

* **To identify the failure:** **`An On failure dependency condition`**
* **To send the notification:** **`An Office365Outlook activity`**

---

### 3. Official Microsoft Justification

Under the DP-700 domain **Ingest and transform data** (orchestrating dependencies, error handling, and alerting in Microsoft Fabric Data Factory):

* **To identify the failure → `An On failure dependency condition`:** Every activity in a Fabric data pipeline has built-in conditional path connectors (**`On success`**, **`On failure`**, **`On completion`**, and **`On skipped`**). Wiring the red **`On failure`** arrow directly to the notification step catches any failed activity with no extra code or conditional expressions required.
* **To send the notification → `An Office365Outlook activity`:** Because Contoso's requirement specifically calls for an **email** notification, the built-in **Office 365 Outlook** activity sends email alerts natively from within the pipeline and supports dynamic expressions (such as `@pipeline().RunId` or `@pipeline().DataFactory`) in the subject and body—minimizing development effort compared to calling external services or custom code.

---

### 4. Distractor Analysis (Why Others Are Wrong)

* **`A Fail activity`:** Intentionally *throws* a custom error message and error code to mark a pipeline run as failed—it does not detect failures or route execution to an alert.
* **`An If condition activity`:** Used for branching on custom Boolean expressions rather than handling built-in activity execution failures.
* **`An On completion dependency condition`:** Fires whether the upstream activity **succeeds or fails** (typically used for cleanup steps), which would send false-positive failure emails on every normal run.
* **`A Teams activity`:** Posts a message to a Microsoft Teams channel or chat rather than sending an **email**, missing Contoso's requirement.
* **`An Invoke pipeline activity`:** Calls another Fabric pipeline rather than sending an email directly (though in real-world design you can wrap a shared `Office365Outlook` activity inside a reusable helper pipeline and call it via `Invoke pipeline` if you want to standardize email logic across multiple pipelines).

---

### 5. Exam Keyword / Trap Alert

In Fabric Data Factory pipelines, keep this real-world gotcha in mind alongside the exam answer:

* **AND logic on multiple failure paths:** If you connect **multiple** upstream activities directly to a single `Office365Outlook` activity on `On failure`, **all** of those activities must fail before the email is sent. In practice, you should use a separate `Office365Outlook` activity (or invoke a reusable notification pipeline) for each activity you want to monitor.


## Q215
![Q215](/question-images/201-250/215.png)



## Q228
![Q228](/question-images/201-250/228.png)

