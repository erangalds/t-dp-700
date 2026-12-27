Here is the comprehensive reference note on **Microsoft Fabric Git Integration** connection scenarios, including single-workspace merging via Git Pull Requests, direction of flow, branching out, and multi-workspace promotion.

---

### 1. Commit vs. Sync / Update (Direction of Flow)

Inside a single connected workspace, **Commit** and **Sync (Update)** move item definitions in opposite directions between Fabric and Git:

```text
   +-----------------------------------+         +-----------------------------------+
   |      Fabric Workspace             |         |      Git Repository (Branch)      |
   |      (e.g., Workspace1)           |         |      (e.g., dev / Branch1)        |
   +-----------------------------------+         +-----------------------------------+
   |                                   |         |                                   |
   |   [ Item edits in Fabric UI ]     | COMMIT  |   [ Item definitions in Git ]     |
   |   (Notebook, Pipeline, Lakehouse) | ------> |   (JSON, TMDL, PBIR, PySpark)     |
   |                                   |         |                                   |
   |   [ Workspace updated from Git ]  |  SYNC   |   [ Pull Request merged /         |
   |   (Overwrites workspace items)    | <------ |     Changes pushed by others ]    |
   |                                   |         |                                   |
   +-----------------------------------+         +-----------------------------------+

```

* **Commit (`Workspace → Git`):** Takes uncommitted changes made directly in the Fabric portal (editing a notebook, creating a pipeline, updating a semantic model) and pushes their metadata definitions into the connected Git branch. *(Data inside Delta tables / OneLake is never committed—only item definitions.)*
* **Sync / Update (`Git → Workspace`):** Pulls the latest definitions from the connected Git branch **into** your Fabric workspace, updating or creating items so your workspace matches the branch.

---

### 2. Switching Branches Inside the Same Workspace

Used when you want an **existing** workspace (`Workspace1`) to point to a different branch (such as switching from `main` to `Branch1`):

```text
   BEFORE:
   [ Workspace1 ] <--------------------> [ main ]

   STEP 1: Change branch in Source Control / Workspace Settings
   [ Workspace1 ]       (disconnect)     [ main ]
         |
         +-----------------------------> [ Branch1 ]  (now connected)

   STEP 2: Select "Sync" / "Update all"
   [ Workspace1 ] <===== PULLS ========= [ Branch1 ]

```

* **What happens:** Fabric disconnects `Workspace1` from `main`, links it to `Branch1`, and prompts you to **Sync / Update** so all existing items in `Branch1` are pulled down into `Workspace1`.
* **Important caveat (no automatic merge):** Switching branches does **not** merge `main` and `Branch1` together inside Fabric:
* If `Workspace1` has **uncommitted changes** from the previous branch, Fabric typically blocks the switch or warns that uncommitted changes will be lost/overwritten.
* Once connected to the new branch, syncing **replaces** the workspace items with that branch's version—Fabric treats the connected Git branch as the single source of truth.



---

### 3. Merging Two Branches Into the Same Single Workspace (Merge in Git First)

You can combine work from multiple branches into the **same single workspace** without spinning up a second sandbox workspace by performing **all merging inside Git** (Azure DevOps or GitHub) first, then syncing once in Fabric:

```text
   IN GIT (Azure DevOps / GitHub):
   
   [ BranchA ] ----\
                    +--- Pull Request (Merge) ---> [ main / dev branch ]
   [ BranchB ] ----/                                         |
                                                             |  Sync / Update
                                                             v
                                                  +--------------------+
                                                  |    Workspace1      |
                                                  | (1 branch at time) |
                                                  +--------------------+

```

* **How it works:**
1. **Merge in Git first:** Suppose one developer updated a Notebook on `BranchA` and another updated a Pipeline on `BranchB`. In Azure DevOps or GitHub, open Pull Requests to merge both branches into your target branch (`dev` or `main`), resolving any JSON/TMDL merge conflicts directly in Git.
2. **Sync once in Fabric:** Keep `Workspace1` pointed at `dev` (or `main`) and click **Source control → Sync / Update all**. Fabric pulls the combined work from both branches into `Workspace1`.


* **When this is enough vs. when it isn't:** This works cleanly whenever changes are made in Git (or sequentially). If two developers need to **actively edit in the Fabric UI** on separate branches at the same time, you need Scenario 4 (**Branch out to new workspace**).

---

### 4. Branch Out to New Workspace (Parallel Feature Development)

Used when developers need an **isolated sandbox workspace** to build and test a feature in the Fabric UI without overwriting the shared `Dev` workspace:

```text
   +---------------------+                 +------------------------+
   |   Shared Dev WS     | <-------------> |   Git: dev branch      |
   +---------------------+                 +------------------------+
                                                       |
                                                       | (Branch out to new workspace)
                                                       v
   +---------------------+                 +------------------------+
   |  Feature1 Sandbox   | <-------------> | Git: feature/Feature1  |
   |  (New Workspace)    |   Commit/Sync   |      (new branch)      |
   +---------------------+                 +------------------------+

```

* **What happens:**
1. From your shared `Dev` workspace, select **Source control → Branch out to new workspace**.
2. Fabric creates a **new branch** (e.g., `feature/Feature1`) in Git and a **new isolated Fabric workspace** connected to it.
3. You develop, run notebooks, and **Commit** safely inside `Feature1 Sandbox`.
4. When finished, open a **Pull Request (PR)** in Azure DevOps or GitHub to merge `feature/Feature1` back into `dev`.
5. **Sync** the shared `Dev` workspace to pull the merged changes in.



---

### 5. Multiple Workspaces (Enterprise CI/CD: Dev → Test → Prod)

In a full multi-workspace setup, each Fabric workspace maps **1-to-1** to a Git branch (or deployment stage), combining **Git integration** for development with either **Fabric Deployment Pipelines** or **CI/CD (Azure DevOps / GitHub Actions)** for promotion:

```text
   FEATURE WORKSPACE        SHARED DEV              TEST / UAT               PROD
   +---------------+     +---------------+       +---------------+      +---------------+
   | Feature1 WS   |     |   Dev WS      |       |   Test WS     |      |   Prod WS     |
   +---------------+     +---------------+       +---------------+      +---------------+
          ^                     ^                       ^                      ^
          | Commit              | Sync / Commit         | Sync (or Deploy)     | Sync (or Deploy)
          v                     v                       v                      v
   +---------------+ PR  +---------------+  PR   +---------------+ PR   +---------------+
   | feature/feat1 | --> |  dev branch   | ----> |  test branch  | ---> |  main branch  |
   +---------------+     +---------------+       +---------------+      +---------------+
                                            (or Fabric Deployment Pipeline / CI/CD)

```

---

### Quick Comparison Table

| Scenario | Primary Action | Workspace Count | Where Merging Happens | Typical Use Case |
| --- | --- | --- | --- | --- |
| **Commit** | `Workspace → Git` | 1 | N/A | Saving Fabric UI edits to source control |
| **Sync / Update** | `Git → Workspace` | 1 | N/A | Pulling teammates' merged code or a branch's content into your workspace |
| **Switch Branch** | Re-point + `Sync` | 1 (existing) | **None** (overwrites workspace) | Moving an existing workspace onto a newly created branch (e.g., `Branch1`) |
| **Merge into Same WS** | PR in Git → `Sync` | 1 (existing) | **Inside Git** (Pull Request) | Combining work from two branches into one workspace without adding sandboxes |
| **Branch Out** | Create new WS + new branch | +1 (new sandbox) | Inside Git (PR back to `dev`) | Parallel feature development in the Fabric UI without breaking shared `Dev` |
| **Multi-Workspace** | 1:1 branch mapping + PRs | 3+ (`Dev`, `Test`, `Prod`) | Inside Git (or promoted via pipeline) | Isolated testing, peer code review, and governed production releases |

### DP-700 Exam Rule of Thumb

One Fabric workspace can connect to **only one Git branch at a time**:

* **Combine two branches into one workspace?** Merge them in **Git** first (Pull Request), then **Sync** the workspace.
* **Pull a branch's existing content into a workspace?** **Sync / Update** (`Git → Workspace`), *not* Commit.
* **Edit in the Fabric UI on separate branches in parallel?** **Branch out to new workspace**.


Yes—you have both points right. Here is the quick answer to each question, followed by the rewritten walkthrough and diagram:

1. **How shortcuts are added:** Most users add OneLake shortcuts through the **Fabric UI** (`Lakehouse1` → `...` → **New shortcut**), though you can also create and manage them programmatically via the **OneLake Shortcuts REST API** (which you can call from a Python/PySpark notebook or CI/CD script). You **cannot** create a OneLake shortcut using T-SQL or native Spark SQL (`CREATE TABLE` / `df.write`), because shortcuts are OneLake metadata definitions rather than SQL objects.
2. **How `feature1` is created (and what options you have):**
* **Option A — Inside Git (Azure DevOps / GitHub UI):** Go to the repo → **Branches** → **New branch** → name it `feature1` (based on `main`).
* **Option B — Inside Fabric Source Control (staying in `Workspace1`):** Open `Workspace1` → **Source control** → **Branches** → **Create new branch** (or switch via **Workspace settings → Git integration**).
* **Option C — Inside Fabric Source Control (`Branch out to new workspace`):** Open `Workspace1` → **Source control** → **Branches** → **Branch out to new workspace**. This creates **both** the `feature1` branch in Git **and** a brand-new isolated sandbox workspace connected to it (the recommended pattern for UI-based edits).



---

### End-to-End Flow Diagram (Rewritten)

```text
  [ STEP 1: Initial State ]
  Workspace1 (Fabric) <====================> Git: main branch
    └─ Lakehouse1 (no shortcut)                └─ Lakehouse1/
                                                    ├─ .platform
                                                    └─ lakehouse.metadata.json

  ------------------------------------------------------------------------------

  [ STEP 2: Create `feature1` & Add Shortcut to `Lakehouse1` ]
  Choose ONE of the 3 ways to create `feature1`:
    ├─ (A) In Azure DevOps/GitHub: Repos -> Branches -> New branch (`feature1`)
    ├─ (B) In Fabric (`Workspace1`): Source control -> Branches -> Create branch
    └─ (C) In Fabric (`Workspace1`): Source control -> Branch out to new workspace
                                        (creates `feature1` + isolated Feature1 WS)

  Then add the ADLS Gen2 `sales_raw` shortcut to `Lakehouse1`:
    ├─ Fabric UI (most common): Open Lakehouse1 -> Files/Tables -> "..." ->
    │                           New shortcut -> ADLS Gen2 -> Commit to `feature1`
    └─ Programmatic (REST API): Call OneLake Shortcuts REST API from a Python
                                notebook / script -> Commit to `feature1`
       (Note: T-SQL & Spark SQL cannot create OneLake shortcuts.)

  Result in Git `feature1`:
    └─ Lakehouse1/
         ├─ .platform
         ├─ lakehouse.metadata.json
         └─ shortcuts.metadata.json   <-- NEW shortcut definition!

  ------------------------------------------------------------------------------

  [ STEP 3: Merge in Git (Pull Request) ]
  Git: feature1 branch ---(PR & Merge)---> Git: main branch
                                              └─ Lakehouse1/
                                                   ├─ .platform
                                                   ├─ lakehouse.metadata.json
                                                   └─ shortcuts.metadata.json

  * At this exact moment, Git `main` has the new shortcut,
    but `Workspace1` STILL does NOT see it! (Git is ahead of Workspace1.)

  ------------------------------------------------------------------------------

  [ STEP 4: Pull Into Workspace1  (Answer B) ]
  Workspace1 (Fabric) <---(Source control -> Updates -> Update all)--- Git: main
    └─ Lakehouse1
         └─ Files/sales_raw (Shortcut now appears!)

```

---

### Step-by-Step Breakdown

1. **Step 1 — Initial Connection (`Workspace1` ↔ `main`):**
`Workspace1` is connected to the Git repo on the **`main`** branch. Both Fabric and Git agree that `Lakehouse1` only contains its base metadata (no `sales_raw` shortcut yet).
2. **Step 2 — Create `feature1` & Modify `Lakehouse1`:**
* **Creating `feature1`:** You click **Source control → Branches → Branch out to new workspace** (best for isolating your Fabric UI edits in a temporary workspace), **Source control → Branches → Create new branch** inside `Workspace1`, or **Branches → New branch** directly in Azure DevOps/GitHub.
* **Adding the shortcut:** Inside the `feature1` workspace, you either use the **Fabric UI** (`Lakehouse1` → `Files` → `...` → **New shortcut** → **Azure Data Lake Storage Gen2**) or call the **OneLake Shortcuts REST API** from a Python notebook/script. Once added, you **Commit** the change to `feature1`, which writes the new **`shortcuts.metadata.json`** file to Git. *(T-SQL and Spark SQL are not used here because shortcuts are OneLake metadata, not database objects.)*


3. **Step 3 — Merge `feature1` into `main` (in Git):**
In Azure DevOps or GitHub, you open a Pull Request and merge `feature1` into `main`. Now **`main`** contains `shortcuts.metadata.json`. However, **Fabric does not auto-sync** when a PR completes—`Workspace1` simply displays an incoming update badge on **Source control**.
4. **Step 4 — Select `Source control` → `Updates` (Answer B):**
Inside `Workspace1`, you click **Source control → Updates** and select **Update all**. Fabric pulls `shortcuts.metadata.json` from `main`, applies it to `Lakehouse1`, and the `sales_raw` shortcut appears inside `Workspace1` without disconnecting the workspace or switching branches.

