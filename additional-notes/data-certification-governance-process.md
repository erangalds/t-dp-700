# Data Certification Gonvernance Process

An effective organizational **endorsement governance process** in Microsoft Fabric turns endorsement badges (`Promoted`, `Certified`, `Master data`) from casual labels into a trustworthy catalog signal. Because endorsement applies at the **item level** (not to individual tables inside a Lakehouse), your governance model should clearly define *who* can apply each badge, *what* qualifies, and *how* items are reviewed.

---

### 1. The Three Endorsement Tiers (What Each Badge Means)

| Badge | Purpose | Who Can Apply It | Typical Items |
| --- | --- | --- | --- |
| **Promoted** | Signals that an item is **ready for sharing and reuse** with colleagues, but has not gone through central review. | Item owner, or anyone with **Write / Member / Admin** permissions on the item. | Team-level Lakehouses, Warehouses, semantic models, Dataflows Gen2, reports, apps. |
| **Certified** | Confirms the item **meets organizational quality, security, and compliance standards** as a trusted source. | **Authorized reviewers** explicitly delegated by the Fabric Admin (via a security group). | Production semantic models, curated Lakehouses/Warehouses, enterprise reports, and apps. |
| **Master data** | Identifies **core organization entities** (single source of truth for canonical reference data like Customer, Product, or Chart of Accounts). | **Authorized reviewers** designated by the Fabric Admin (often data stewards / MDM leads). | Curated Lakehouses, Warehouses, or semantic models hosting core organizational entities. |

*(Important scope note: **Power BI dashboards** traditionally cannot be endorsed directly—governance should instead be applied to the underlying semantic model and reports feeding the dashboard.)*

---

### 2. Recommended Organizational Governance Process (5 Steps)

#### Step 1: Configure Tenant-Level Guardrails (Fabric Admin)

1. In **Admin Portal → Tenant settings → Endorsement**:
* **Enable Certification:** Restrict certification strictly to a dedicated Microsoft Entra ID security group (e.g., `SG-Fabric-Data-Certifiers`) rather than allowing all users to certify content.
* **Enable Master Data:** Restrict Master data endorsement to a separate steward/MDM security group (e.g., `SG-Fabric-MasterData-Stewards`).
* **Documentation Link:** Configure your internal **Certification documentation URL** pointing to a SharePoint/Confluence page explaining how teams submit items for review.


2. **Allow Promotion** broadly for workspace contributors/members so teams can self-service **Promoted** badges without bottlenecking central IT.

#### Step 2: Build & Self-Validate (Data Owner / Engineer)

* Before requesting a `Certified` or `Master data` badge, the owner applies **`Promoted`** (optional but helpful for internal testing) and ensures the item meets baseline readiness:
* Clear description, business glossary terms, and assigned **Item Owner / Contact**.
* Correct workspace **Domain / Subdomain** assignment.
* **Sensitivity labels** applied (e.g., Confidential, Internal).
* Automated refresh configured and succeeding reliably.
* Row-Level Security (RLS) / Object-Level Security (OLS) tested where applicable.



#### Step 3: Submit for Formal Review (Request Workflow)

* The item owner submits a ticket or lightweight form (e.g., Power Automate / Jira / ServiceNow) specifying:
* Item name, workspace, and requested badge (`Certified` vs. `Master data`).
* Upstream data lineage (source systems, transformations).
* Evidence of data quality validation (row counts, reconciliation checks, schema stability).



#### Step 4: Governance Review & Badge Assignment (Authorized Reviewer)

* A reviewer from `SG-Fabric-Data-Certifiers` (or `SG-Fabric-MasterData-Stewards`) verifies:
* **For `Certified`:** Accuracy, freshness SLAs, documentation, security permissions, and absence of hard-coded personal credentials.
* **For `Master data`:** Conformance to enterprise canonical schemas, unique business keys, deduplication rules, and stewardship ownership.


* Once approved, the reviewer opens **Item Settings → Endorsement and discovery**, selects the badge, and saves.

#### Step 5: Ongoing Maintenance & Recertification

* **Breaking changes:** Major schema changes or logic rewrites should trigger a re-review; reviewers can revoke a badge immediately if quality degrades or an SLA breaks.
* **Periodic audit:** Schedule a **quarterly or semi-annual review** using Fabric Admin APIs / Scanner APIs (or Purview) to list all `Certified` and `Master data` items, verify their owners are still active, and confirm they are still actively used.
* **Deprecation:** Remove endorsement badges from retired items before archiving or deleting them so consumers aren't pointed to stale assets in OneLake catalog.

---

### 3. Practical Tip on Lakehouse Tables vs. Items

Because Fabric applies endorsement at the **Lakehouse item level** rather than individual Delta tables:

* **Separate tiers into separate Lakehouses** (e.g., `LH_Bronze_Raw`, `LH_Silver_Cleansed`, `LH_Gold_MasterData`). Only endorse the **Gold / curated Lakehouse** (or the semantic model built on top of it) as `Certified` or `Master data`, leaving Bronze/Silver unendorsed or `Promoted`. That prevents raw staging tables from inheriting a `Certified` or `Master data` badge by association.