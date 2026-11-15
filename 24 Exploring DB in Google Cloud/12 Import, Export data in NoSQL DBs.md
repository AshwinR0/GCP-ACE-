# Google Cloud NoSQL Database Import, Export, & Data Pipelines - Study Notes

---

## 1. Overview

This segment covers data import and export operations for Google Cloud NoSQL databases: **Cloud Datastore** (and **Cloud Firestore in Datastore mode**) and **Cloud Bigtable**. 

Just like relational and analytical databases, NoSQL databases on GCP rely heavily on **Cloud Storage (GCS)** as the standard intermediate storage destination and source. Because NoSQL databases (especially Bigtable) often store massive, petabyte-scale datasets, Google Cloud integrates **Cloud Dataflow** to orchestrate scalable, distributed import and export jobs, bulk operations, and schema translations across multiple formats. Furthermore, managing IAM permissions for service accounts is a critical operational security requirement to ensure these jobs can read from or write to GCS buckets successfully.

---

## 2. ACE Exam Focus & Common Exam Traps

### High-Priority Exam Topics
- **Intermediate Storage Hub:** Cloud Storage is universally used as the staging container for NoSQL exports and imports.
- **Tooling per Database:**
  - *Datastore / Firestore (Native/Datastore mode):* Managed via the Web Console, REST API, or `gcloud` (`gcloud datastore` / `gcloud filestore` style commands, supporting custom filters like `--kinds` and `--namespaces`), alongside Dataflow templates for bulk actions (such as bulk-deleting entities).
  - *Bigtable:* Large-scale imports and exports are handled primarily using **Cloud Dataflow templates** supporting multiple big data formats (Avro, SequenceFile, Parquet).
- **Service Account Permissions & Principle of Least Privilege:**
  - Operations use the backend service account of the specific service.
  - *Export jobs* require write privileges to GCS (e.g., `Storage Object Creator`).
  - *Import jobs* require read privileges from GCS (e.g., `Storage Object Viewer`).
  - Avoid broad admin roles like `Storage Admin` when narrower scopes suffice.

### Exam Traps & Confusion Points
- **Permission denial trap:** Forgetting to grant the specific service account access to the GCS bucket, causing import/export jobs to fail immediately with permission errors.
- **Format confusion for Bigtable:** Assuming Bigtable only supports simple CSV files; it handles massive analytical formats like Avro, SequenceFile, and Parquet via Dataflow.

**Exam Importance: HIGH**

---

## 3. Detailed Concept Explanation

### 3.1 Datastore & Firestore (Datastore Mode) Import/Export
- **Capabilities:** You can export either the entire database or specific subsets using filters such as `--kinds` and `--namespaces`.
- **Interfaces:** Available via the GCP Web Console, `gcloud` CLI commands, or REST API.
- **Bulk Actions:** Cloud Dataflow can also be used to run batch jobs for bulk tasks like deleting specific sets of entities.

### 3.2 Bigtable Import/Export via Cloud Dataflow
- **Scale Considerations:** Because Bigtable tables can scale to petabytes, standard point-and-click scripts are insufficient. **Cloud Dataflow** jobs are utilized to execute distributed, parallel processing.
- **Supported File Formats:** Avro, SequenceFile, and Parquet.

### 3.3 IAM & Service Account Security
- **The Service Account Requirement:** Every import or export execution relies on the underlying service account associated with the database service.
- **Access Control Methods:**
  - Granting specific permissions directly via access control lists (ACLs) using tools like `gsutil acl ch -u [SERVICE_ACCOUNT]:[PERMISSION]`.
  - Assigning specific IAM roles on the bucket:
    - **Storage Object Creator:** Recommended for *export* operations (writing data).
    - **Storage Object Viewer:** Recommended for *import* operations (reading data).
    - Avoid over-privileged roles like `Storage Admin` where possible to maintain the principle of least privilege.

---

## 4. Practical Setup & Implementation Guide

### Prerequisites
- Active Google Cloud Project with billing enabled.
- Firestore in Datastore mode or a Cloud Bigtable instance provisioned.
- Appropriate IAM permissions to manage buckets and service accounts.

### Step 1: Performing a Datastore Export via `gcloud`
To export a Datastore database (or Firestore in Datastore mode) to a Cloud Storage bucket:

```bash
gcloud datastore export gs://my_datastore_backup_bucket \
--kinds=KindName \
--namespaces=NamespaceName
```
* **Expected Outcome:** Initiates an asynchronous export operation writing the specified kinds/namespaces into the target GCS bucket.

### Step 2: Executing a Dataflow Job for Bigtable / Datastore
1. Navigate to **Dataflow** in the Google Cloud Console.
2. Click **Create job from template**.
3. Search and select the appropriate template (e.g., *Cloud Storage to Cloud Bigtable* or *Cloud Storage to Datastore*).
4. Configure the required parameters:
   - GCS source path or output bucket destination.
   - Instance IDs, table IDs, or mapping files.
5. Click **Run Job**.

### Step 3: Granting Least-Privilege IAM Access to the Service Account
To ensure the service account can interact with the bucket without granting full admin rights:
- **For Import (Read Access):** Assign the `roles/storage.objectViewer` role on the GCS bucket to the database service account.
- **For Export (Write Access):** Assign the `roles/storage.objectCreator` role on the GCS bucket to the database service account.

---

## 5. Visual Representations

### NoSQL Import/Export Architecture with Cloud Storage & Dataflow

```text
+--------------------------------------------------------------------------+
|                     GOOGLE CLOUD STORAGE (GCS)                           |
|                  (Staging Bucket for Data Files)                         |
+------------------------------------+-------------------------------------+
                                     ^
                                     | (Read / Write via Service Account)
                                     v
+------------------------------------+-------------------------------------+
|                  DISTRIBUTED ORCHESTRATION LAYER                         |
|                                                                          |
|   - `gcloud datastore export / import` (Console / CLI / REST)            |
|   - **Cloud Dataflow Templates** (Batch scale for Bigtable & Datastore)  |
+------------------------------------+-------------------------------------+
                                     ^
                                     |
         +---------------------------+---------------------------+
         |                                                       |
         v                                                       v
+------------------+                                    +------------------+
|    DATASTORE     |                                    |    BIGTABLE      |
| (Datastore Mode) |                                    | (Petabyte Scale) |
+------------------+                                    +------------------+
```

---

## 6. Mental Models & Analogies

### The Secure Armored Truck Delivery Analogy
- **The Database & GCS:** Imagine your database is a secure vault (Datastore/Bigtable) and Cloud Storage is a central shipping depot. 
- **The Service Account & IAM Roles:** The import/export job is an authorized courier driver (the service account). If the courier tries to drop off packages (export) or pick up packages (import) at the depot without the right credentials, they are turned away. Giving them a **Storage Object Creator** badge lets them drop off packages safely, while a **Storage Object Viewer** badge lets them check manifest sheets and pick up packages, all without giving them keys to the entire building (`Storage Admin`).

---

## 7. Step-by-Step Workflows / Comparison Tables

### Comparison Table: NoSQL Import/Export Tools & Formats

| Feature / Dimension | Cloud Datastore / Firestore (Datastore Mode) | Cloud Bigtable |
| :--- | :--- | :--- |
| **Scale Context** | Moderate to large document/entity datasets. | Massive petabyte-scale analytical or operational datasets. |
| **Primary Export/Import Mechanisms** | Web Console, REST API, `gcloud datastore` CLI, Dataflow. | Cloud Dataflow templates exclusively. |
| **Supported Filters** | `--kinds`, `--namespaces` | Table-level configurations. |
| **Supported File Formats** | Internal Datastore export schema formats, GCS files. | Avro, SequenceFile, Parquet. |
| **Common Use Cases** | Backups, migrations, bulk entity deletions. | Large-scale analytical bulk loads, archiving petabyte tables. |

---

## 8. Common Mistakes & Exam Traps

- **Trap:** Forgetting to assign explicit GCS permissions to the database's internal service account, resulting in permission denied errors (`403 Forbidden`) during backup execution.
- **Trap:** Assuming Bigtable imports use basic single-line CSV commands via `gcloud`.
  - *Correction:* Because Bigtable handles massive scale, imports and exports leverage **Cloud Dataflow** templates supporting formats like Avro, Parquet, and SequenceFile.
- **Trap:** Assigning `Storage Admin` to service accounts for routine exports or imports.
  - *Correction:* Adhere to the principle of least privilege: use `Storage Object Creator` for exports and `Storage Object Viewer` for imports.

---

## 9. Certification Practice Questions

### Question 1
An administrator is configuring a scheduled export job for a Cloud Datastore database into a dedicated Google Cloud Storage bucket. The export keeps failing with permission errors. What is the most likely root cause?

* A. The `bq` command-line tool was omitted from the script.
* B. The database's backend service account lacks the required write permissions (such as Storage Object Creator) on the destination GCS bucket.
* C. Datastore does not support exporting to Cloud Storage buckets.
* D. The file format was set to Parquet instead of SQL.

**Correct Answer:** B

**Explanation:** 
- **B is correct:** Import and export jobs execute using the service account associated with the specific database service. That service account must be explicitly granted write access (e.g., `Storage Object Creator`) to the target GCS bucket.
- **A is incorrect:** Datastore uses `gcloud datastore` or console workflows, not the `bq` tool.
- **C is incorrect:** Datastore natively supports GCS exports.
- **D is incorrect:** Datastore exports use native export formats, not Parquet.

**Exam Takeaway:** Always ensure the service account performing the database export/import has the correct permissions (`Storage Object Creator` for exports, `Storage Object Viewer` for imports) on the GCS bucket.

---

### Question 2
Your company manages a petabyte-scale Cloud Bigtable database and needs to execute a bulk data export into Cloud Storage using standardized big data file formats like Avro or Parquet. Which GCP service must be used to orchestrate this export?

* A. Cloud SQL Proxy
* B. Cloud Dataflow
* C. Cloud Logging sink router
* D. Memorystore for Redis client manager

**Correct Answer:** B

**Explanation:** 
- **B is correct:** Cloud Bigtable leverages Cloud Dataflow templates to handle large-scale, distributed imports and exports across formats like Avro, SequenceFile, and Parquet.
- **A is incorrect:** Cloud SQL Proxy securely connects local clients to Cloud SQL.
- **C is incorrect:** Cloud Logging sinks route log entries, not database tables.
- **D is incorrect:** Memorystore is a caching engine.

**Exam Takeaway:** Bigtable large-scale data imports and exports rely on **Cloud Dataflow** templates.

---

### Question 3
When performing an export of a Cloud Datastore database using the `gcloud` command-line interface, which flags can be used to scope the export data?

* A. `--kinds` and `--namespaces`
* B. `--bucket-size` and `--threads`
* C. `--table-shard` and `--region`
* D. `--sql-engine` and `--port`

**Correct Answer:** A

**Explanation:** 
- **A is correct:** The `gcloud datastore export` command supports filtering parameters like `--kinds` and `--namespaces` to target specific elements of the database.
- **B, C, and D are incorrect:** These flags are invalid or belong to entirely different service toolsets.

**Exam Takeaway:** Datastore exports can be targeted using `--kinds` and `--namespaces`.

---

### Question 4
An engineer is preparing a service account to run a routine database **import** job from a Cloud Storage bucket. Following best security practices and the principle of least privilege, which IAM role should be assigned to the service account on the bucket?

* A. Project Owner
* B. Storage Admin
* C. Storage Object Viewer
* D. Billing Account Administrator

**Correct Answer:** C

**Explanation:** 
- **C is correct:** An *import* job requires reading data from Cloud Storage, so the `Storage Object Viewer` role provides the precise read-only permission needed without over-privileging the account.
- **A, B, and D are incorrect:** These roles grant excessive administrative control and violate the principle of least privilege.

**Exam Takeaway:** Use `Storage Object Viewer` for imports and `Storage Object Creator` for exports on GCS buckets.

---

### Question 5
Which file formats are supported when performing bulk data transfers for Cloud Bigtable using Cloud Dataflow templates?

* A. Windows Registry files (.reg) and INI configurations
* B. Avro, SequenceFile, and Parquet
* C. Proprietary Microsoft Access databases (.accdb)
* D. Uncompressed raw bitmap arrays (.bmp)

**Correct Answer:** B

**Explanation:** 
- **B is correct:** BigData formats like Avro, SequenceFile, and Parquet are supported natively by Dataflow templates when working with Cloud Bigtable.
- **A, C, and D are incorrect:** These formats are unsupported by Bigtable import/export templates.

**Exam Takeaway:** Bigtable Dataflow templates support **Avro, SequenceFile, and Parquet**.

---

### Question 6
Besides the GCP Web Console and REST API, what interface tool can be used to run Cloud Datastore exports?

* A. `gcloud datastore export`
* B. `bq extract`
* C. `kubectl datastore-sync`
* D. `gsutil datastore-backup`

**Correct Answer:** A

**Explanation:** 
- **A is correct:** Datastore exports can be performed via the GCP Console, REST API, or the `gcloud datastore export` command.
- **B, C, and D are incorrect:** These commands manage BigQuery, Kubernetes, and Cloud Storage respectively.

**Exam Takeaway:** Use `gcloud datastore` for command-line Datastore operations.

---

### Question 7
What is the primary function of Cloud Storage in the context of Google Cloud NoSQL database imports and exports?

* A. It acts as the execution compute cluster for running MapReduce jobs.
* B. It serves as the centralized intermediate staging repository for files read or written during the operation.
* C. It functions as an active transactional journal log sync.
* D. It compiles custom Java source code for Dataflow pipelines.

**Correct Answer:** B

**Explanation:** 
- **B is correct:** Cloud Storage acts as the intermediate staging repository where exported database files are saved or imported files are fetched from.
- **A, C, and D are incorrect:** Cloud Storage is an object store, not a compute cluster, transaction journal, or compiler.

**Exam Takeaway:** Cloud Storage is the staging hub for all database import/export operations across GCP.

---

### Question 8
If an engineer needs to perform a bulk deletion of specific entities inside Cloud Datastore without writing custom application logic from scratch, which GCP service can be leveraged?

* A. Cloud Dataflow batch jobs
* B. Cloud DNS zone transfers
* C. Virtual Private Cloud (VPC) flow logs
* D. Cloud Armor security policies

**Correct Answer:** A

**Explanation:** 
- **A is correct:** Cloud Dataflow templates can be used to run batch jobs capable of performing bulk operations, such as bulk-deleting entities in Datastore.
- **B, C, and D are incorrect:** These are networking, logging, and security services unrelated to Datastore entity management.

**Exam Takeaway:** Cloud Dataflow can orchestrate batch bulk operations like entity deletion in Datastore.

---

### Question 9
Why does Google Cloud recommend against using broad administrative roles (like `Storage Admin`) for simple database import or export service accounts?

* A. Because admin roles cause data compression failures in Cloud Storage.
* B. Because it violates the security principle of least privilege, exposing the storage environment to unnecessary security risks.
* C. Because Storage Admin roles prevent Dataflow pipelines from starting up.
* D. Because admin roles are strictly forbidden on Google Cloud Platform.

**Correct Answer:** B

**Explanation:** 
- **B is correct:** Giving broader permissions than necessary violates the principle of least privilege, increasing security exposure if credentials are ever compromised.
- **A, C, and D are incorrect:** Admin roles do not break compression or prevent Dataflow startup; they are simply overly permissive.

**Exam Takeaway:** Always follow the principle of least privilege by scoping GCS permissions to `Storage Object Creator` or `Storage Object Viewer`.

---

### Question 10
Which service account identity executes import and export operations for a given GCP database service?

* A. The personal Google Account (Gmail) of the engineer currently logged into the browser console.
* B. The backend service account associated with that specific database service.
* C. The root billing account administrator user exclusively.
* D. An anonymous public IAM service principal.

**Correct Answer:** B

**Explanation:** 
- **B is correct:** Database import and export jobs run under the context of the service-specific backend service account, which requires explicit authorization to access GCS buckets.
- **A, C, and D are incorrect:** Jobs are executed by managed service accounts, not individual user accounts or public principals.

**Exam Takeaway:** Database jobs run as the service's backend service account, which must be explicitly granted bucket permissions.