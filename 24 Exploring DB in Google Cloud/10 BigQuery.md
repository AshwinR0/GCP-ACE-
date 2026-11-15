# Google Cloud BigQuery - Study Notes

---

## 1. Overview

**BigQuery** is a fully managed, serverless, petabyte-to-exabyte scale enterprise data warehouse designed by Google Cloud to run lightning-fast SQL queries on massive datasets. It decouples storage and compute, allowing users to query terabytes of data in seconds and petabytes in minutes without managing any underlying infrastructure. 

BigQuery blends traditional data warehousing (relational schema, structured SQL querying, transactional consistency) with modern cloud capabilities (serverless architecture, real-time data streaming, automatic scaling, and external data federation).

---

## 2. ACE Exam Focus & Common Exam Traps

### High-Priority Exam Topics
- **Query Cost Model:** BigQuery charges primarily based on **bytes scanned** by your queries (on-demand pricing), *not* the amount of data written or stored (though storage has a separate nominal cost).
- **Cost Estimation Tools:** 
  - Using the Google Cloud Console UI (which automatically previews bytes scanned before running).
  - Using the `bq` command-line tool with the `--dry_run` flag to estimate scanned bytes without incurring charges.
- **External Tables:** Querying data directly where it lives (Cloud Storage, Cloud SQL, Bigtable, Google Drive) without copying or loading it into BigQuery storage first.
- **Data Import / Formats:** Supported file formats for data loading include CSV, JSON, Avro, Parquet, and ORC. Note compression formats: GZ for CSV/JSON, and Deflate/Snappy for Avro.
- **Data Governance / Lifecycle:** Table expiration features (`configurable table expiration`) for automated cleanup of old data.
- **CLI Command Distinction:** Using the specialized `bq` command-line tool (not `gcloud`) for BigQuery tasks.

### Exam Traps & Confusion Points
- **Pricing trap:** Assuming you pay for the results returned or the data written. BigQuery bills for data *scanned* by the query. Selecting `SELECT *` on a wide table scans every column and costs significantly more than selecting specific columns.
- **CLI Tool confusion:** Using `gcloud bq ...` instead of the correct `bq ...` CLI tool.

**Exam Importance: HIGH**

---

## 3. Detailed Concept Explanation

### 3.1 Architecture & Core Components
- **Datasets:** The top-level containers used to organize and control access to tables and views.
- **Tables:** Contain structured relational data organized in rows and columns with defined schemas. BigQuery tables can be native (stored inside BigQuery) or external (pointing to external data sources).
- **Serverless & Decoupled:** Compute (execution slots/query processing) and storage scale independently. There are no servers or virtual machines to manage.

### 3.2 Data Loading, Formats, and Compression
BigQuery supports importing data from multiple sources, including streaming inserts and batch loads.
- **File Formats:** CSV, JSON, Avro, Parquet, and ORC.
- **Compression Support:**
  - **CSV & JSON:** Support `GZ` (gzip) compression.
  - **Avro:** Supports `Deflate` and `Snappy` compression.
- **Data Export & Archiving:** Data can be exported to Cloud Storage buckets (often in CSV, JSON, or Avro formats) for long-term archiving. Visualization can be performed using tools like Looker Studio (formerly Data Studio).

### 3.3 External Tables
External tables allow BigQuery to query data stored in external data stores directly without ingestion:
- **Supported External Sources:** Cloud Storage, Cloud SQL, Bigtable, and Google Drive.
- **Types:** Can be set up as permanent or temporary external tables.

### 3.4 Cost Management and Estimation
Because BigQuery queries can become expensive when scanning large volumes of data, cost control is a primary exam focus.
- **On-Demand Pricing Mechanism:** Billed per terabyte of data scanned by queries.
- **`--dry_run` Flag:** Running a query with the `bq query --dry_run` command evaluates the query syntax and estimates the exact number of bytes the query will scan without executing it or charging for it.
- **Pricing Calculator:** Used alongside the dry-run byte estimate to calculate expected monetary costs.

---

## 4. Practical Setup & Implementation Guide

*Note: Practical steps derived from the transcript content and standard GCP operational patterns.*

### Prerequisites
- Active Google Cloud Project with billing enabled.
- Necessary IAM roles (e.g., BigQuery Admin or BigQuery User).

### Step 1: Using the `bq` CLI and Dry Run Feature
To verify query costs prior to execution using the command line:

```bash
bq query --dry_run --use_legacy_sql=false \
'SELECT name, count FROM `my_dataset.my_table` WHERE year = 2026'
```
* **Expected Outcome:** The command instantly returns the estimated bytes that will be scanned by the query without running it or billing your account.

### Step 2: Creating a Dataset and Loading Compressed Data
1. **Create a Dataset:**
   ```bash
   bq mk --dataset my_dataset
   ```
2. **Load Gzipped CSV data from Cloud Storage into a Table:**
   ```bash
   bq load --source_format=CSV my_dataset.my_table \
   gs://my_bucket/data.csv.gz \
   schema_file.json
   ```

### Step 3: Setting Table Expiration (Lifecycle Management)
To configure a table to automatically expire after a specified duration (e.g., temporary staging tables):
- This can be configured during table creation or updated later using `bq update` or the GCP Console by defining a **Table Expiration** policy.

---

## 5. Visual Representations

### BigQuery Decoupled Architecture & External Data Flow

```text
+-------------------------------------------------------------------+
|                        EXTERNAL SOURCES                           |
|  [ Cloud Storage ]  [ Cloud SQL ]  [ Bigtable ]  [ Google Drive ] |
+---------------------------------+---------------------------------+
                                  | 
                                  | (Queried directly via External Tables)
                                  v
+-------------------------------------------------------------------+
|                            BIGQUERY                               |
|                                                                   |
|   +--------------------+     +--------------------------------+   |
|   |   Native Dataset   |     | External Table Reference Layer |   |
|   |  (Managed Storage) |     | (Points to External Sources)   |   |
|   +---------+----------+     +----------------+---------------+   |
|             |                                 |                   |
|             +-----------------+---------------+                   |
|                               |                                   |
|                               v                                   |
|                      [ Serverless Compute ]                       |
|                 (Executes SQL / Scans Data Bytes)                 |
+-------------------------------------------------------------------+
                                  |
                                  v
                [ Results / Looker Studio Visualization ]
```

---

## 6. Mental Models & Analogies

### The Metered Taxi vs. Flat-Rate Rental Analogy
- **Traditional Databases (Flat-Rate Rental):** Imagine renting a car by the month. Whether you drive it 10 miles or 1,000 miles, you pay the same fixed operational maintenance fee for the infrastructure (servers/disks).
- **BigQuery On-Demand (Metered Taxi):** BigQuery doesn't charge you for merely keeping data parked in storage (which is cheap). Instead, it charges you based on the *distance the query engine has to travel* to fetch your answer—measured precisely by the **bytes scanned**. If a query forces the engine to scan the entire warehouse (`SELECT *`), the meter runs high. If it scans only a partitioned index slice, the meter stays low.

---

## 7. Step-by-Step Workflows / Comparison Tables

### Comparison Table: Traditional Data Warehousing vs. BigQuery Modern Approach

| Feature | Traditional Data Warehouse | BigQuery (Google Cloud) |
| :--- | :--- | :--- |
| **Infrastructure Management** | High (Provisioning clusters, sizing disks, tuning nodes) | None (Fully managed, serverless) |
| **Scaling** | Difficult and manual capacity planning | Automatic scaling of compute slots on-the-fly |
| **Pricing Model** | Fixed server infrastructure costs (24/7 uptime) | Pay-per-query data scanned (On-demand) or flat slot commitments |
| **Data Ingestion** | Batch-oriented ETL windows | Real-time streaming inserts + batch bulk loads |
| **External Federation** | Restricted to proprietary database links | Native external tables across Cloud Storage, Drive, etc. |

---

## 8. Common Mistakes & Exam Traps

- **Trap:** Believing that data storage size dictates query cost.
  - *Correction:* Storing 10 TB of data costs a standard flat storage fee, but running a poorly optimized query that scans only a small subset of that data only charges for the bytes scanned by that specific query execution. Conversely, scanning a 1GB table repeatedly with inefficient queries can accumulate costs if executed at high frequencies.
- **Trap:** Using `gcloud query` instead of `bq query`.
  - *Correction:* BigQuery has its own dedicated command-line interface tool (`bq`), distinct from the standard `gcloud` command suite.
- **Trap:** Assuming `SELECT *` is free or costs the same as specific column queries.
  - *Correction:* BigQuery is a column-store database. `SELECT *` forces the engine to scan every single column, substantially increasing bytes scanned and query costs.

---

## 9. Certification Practice Questions

### Question 1
An engineering team is planning to run frequent SQL queries against a multi-terabyte dataset stored in BigQuery. To control operational budgets, management wants a quick way to check the projected cost of a query *before* running it in production. What is the most efficient method to achieve this?

* A. Execute the query inside the console UI or use the `bq query` command with the `--dry_run` flag.
* B. Run the query on a full sample table, check the billing invoice export the next day, and adjust the query.
* C. Use the `gcloud compute instances describe` command to review query scanner limits.
* D. Convert the dataset to a Cloud SQL instance and use MySQL EXPLAIN commands.

**Correct Answer:** A

**Explanation:** 
- **A is correct:** BigQuery provides a built-in dry-run option (`--dry_run` via the `bq` command-line tool, or auto-estimated in the Web UI) that evaluates query syntax and calculates the exact volume of data (bytes) the query will scan without executing it or incurring query charges.
- **B is incorrect:** Waiting for billing invoices after execution defeats the purpose of pre-cost estimation.
- **C is incorrect:** `gcloud compute` manages VMs, not BigQuery query execution budgets.
- **D is incorrect:** Migrating datasets to Cloud SQL does not solve BigQuery cost estimation and changes the data warehouse architecture entirely.

**Exam Takeaway:** Use `--dry_run` or the BigQuery UI preview feature to check bytes scanned and control costs before executing queries.

---

### Question 2
How does BigQuery primarily calculate costs for on-demand query execution?

* A. Based on the number of CPU hours consumed by the virtual machines executing the job.
* B. Based on the total size of the output results returned to the client application.
* C. Based on the amount of data scanned by the query.
* D. Based on the total size of the dataset stored in the database combined with query duration.

**Correct Answer:** C

**Explanation:** 
- **C is correct:** BigQuery on-demand pricing bills customers based on the number of bytes read (scanned) from tables by the query execution plan.
- **A is incorrect:** BigQuery is serverless; users do not pay for underlying VM CPU hours under on-demand pricing.
- **B is incorrect:** Output size does not determine query cost.
- **D is incorrect:** Storage has a separate minor fee, but query costs are driven explicitly by bytes scanned, not dataset size or query duration.

**Exam Takeaway:** BigQuery on-demand pricing is a function of **bytes scanned**.

---

### Question 3
Your company stores daily logs in CSV files compressed with gzip inside a Google Cloud Storage bucket. You need to run SQL queries against these logs regularly without permanently loading or duplicating the data into native BigQuery storage. What feature should you implement?

* A. A BigQuery native partitioned table with streaming inserts.
* B. A BigQuery external table pointing directly to the Cloud Storage bucket files.
* C. A Cloud SQL database importing the CSV files via cron jobs.
* D. A Memorystore for Redis cache cluster.

**Correct Answer:** B

**Explanation:** 
- **B is correct:** BigQuery external tables allow you to query data directly from external storage locations like Cloud Storage, Google Drive, Cloud SQL, or Bigtable without loading the data into BigQuery storage.
- **A is incorrect:** Native tables require loading and storing the data inside BigQuery.
- **C is incorrect:** Cloud SQL is an operational relational database, not an optimal choice for large log analytics queries compared to BigQuery external tables.
- **D is incorrect:** Redis is an in-memory data store cache, not a file-querying mechanism.

**Exam Takeaway:** Querying data in place without loading it into BigQuery storage calls for **External Tables**.

---

### Question 4
Which command-line interface tool is explicitly used to manage and run queries against Google Cloud BigQuery?

* A. `gcloud`
* B. `kubectl`
* C. `bq`
* D. `gsutil`

**Correct Answer:** C

**Explanation:** 
- **C is correct:** The `bq` command-line tool is the native CLI utility specifically designed for interacting with BigQuery (e.g., loading data, running queries, managing datasets).
- **A is incorrect:** `gcloud` manages general GCP resources (Compute Engine, IAM, etc.).
- **B is incorrect:** `kubectl` manages Kubernetes clusters.
- **D is incorrect:** `gsutil` manages Cloud Storage buckets and objects.

**Exam Takeaway:** Always select `bq` for BigQuery command-line operations.

---

### Question 5
A data compliance policy states that temporary ingestion log tables must be automatically purged and deleted from BigQuery exactly 90 days after creation, without requiring manual administrative cleanup scripts. Which BigQuery feature supports this requirement?

* A. Configurable table expiration
* B. Automatic query caching limits
* C. External table file synchronization
* D. Gzip compression lifecycle rules

**Correct Answer:** A

**Explanation:** 
- **A is correct:** BigQuery supports configurable table expiration policies, allowing administrators to set a lifespan for a table after which it is automatically deleted.
- **B, C, and D are incorrect:** These features handle query caches, external mappings, or file compressions, not automated table lifetime deletion.

**Exam Takeaway:** Use table expiration configurations for automated data retention and cleanup in BigQuery.

---

### Question 6
Which file formats and compression options are natively supported when loading data into BigQuery?

* A. CSV and JSON compressed with Gz, along with Avro using Deflate or Snappy compression.
* B. Proprietary ZIP archives containing unformatted text files.
* C. Windows Bitmap (.bmp) image arrays.
* D. Encrypted SQL dump files from legacy on-premise mainframes.

**Correct Answer:** A

**Explanation:** 
- **A is correct:** BigQuery supports loading CSV and JSON files compressed with Gz, as well as Avro files utilizing Deflate or Snappy compression, among other structured formats like Parquet and ORC.
- **B, C, and D are incorrect:** These are unsupported or invalid formats for direct BigQuery data loading.

**Exam Takeaway:** Remember supported loading formats: CSV/JSON (with Gz), Avro (Deflate/Snappy), Parquet, and ORC.

---

### Question 7
An analyst runs a `SELECT *` query on a wide BigQuery table containing 50 columns and 100 gigabytes of data, but only needs values from two specific columns. How does this impact billing under the on-demand pricing model?

* A. The query is free because it returned a small result set.
* B. The query bills for scanning all 50 columns because `SELECT *` reads the entire table structure.
* C. BigQuery automatically optimizes the query to only charge for the two retrieved columns.
* D. The user is charged a flat hourly server maintenance fee.

**Correct Answer:** B

**Explanation:** 
- **B is correct:** BigQuery uses a columnar storage layout. `SELECT *` forces the engine to read every column in the table, resulting in a scan of all 100 gigabytes and higher billing. Selecting explicit columns skips reading unneeded columns, reducing bytes scanned.
- **A is incorrect:** Result size does not dictate cost; data scanned dictates cost.
- **C is incorrect:** BigQuery does not automatically rewrite `SELECT *` to project only used columns unless explicitly queried by field name.
- **D is incorrect:** On-demand pricing bills for bytes scanned, not flat hourly fees.

**Exam Takeaway:** Avoid `SELECT *` in BigQuery to save money; query only the specific columns required.

---

### Question 8
Which of the following external data sources can be queried directly using BigQuery external tables?

* A. Local hard drives on a developer's local laptop
* B. Google Drive, Cloud Storage, Cloud SQL, and Bigtable
* C. Active Directory Domain Controllers
* D. Browser local storage objects

**Correct Answer:** B

**Explanation:** 
- **B is correct:** BigQuery external tables support querying data directly from sources like Cloud Storage, Google Drive, Cloud SQL, and Bigtable.
- **A, C, and D are incorrect:** These are outside the scope of supported external table data connectors.

**Exam Takeaway:** Know the supported external table sources: Cloud Storage, Cloud SQL, Bigtable, and Google Drive.

---

### Question 9
What architectural characteristic best describes BigQuery's data storage and query processing design?

* A. Monolithic server design where storage and compute scale together on a single node.
* B. Decoupled storage and serverless compute architecture.
* C. Peer-to-peer decentralized block storage requiring manual RAID configuration.
* D. Single-threaded sequential processing engine.

**Correct Answer:** B

**Explanation:** 
- **B is correct:** BigQuery features a serverless architecture that completely decouples storage from compute, allowing massive parallel processing scaling without server management.
- **A, C, and D are incorrect:** BigQuery is serverless, massively parallel, and decoupled, not monolithic or single-threaded.

**Exam Takeaway:** BigQuery is a **serverless, decoupled** data warehouse.

---

### Question 10
If an administrator wants to visualize data residing inside BigQuery tables easily without exporting the data manually, which native Google Cloud tool can they integrate with?

* A. Looker Studio (formerly Data Studio)
* B. Notepad++
* C. Windows PowerShell
* D. Local text log viewer

**Correct Answer:** A

**Explanation:** 
- **A is correct:** Looker Studio integrates natively with BigQuery to create live dashboards and data visualizations.
- **B, C, and D are incorrect:** These tools do not provide native data visualization integrations for BigQuery datasets.

**Exam Takeaway:** Use Looker Studio for native visualization of BigQuery data.