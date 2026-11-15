# GCP Associate Cloud Engineer (ACE) Study Notes
## Chapter: NoSQL Databases – Cloud Datastore and Cloud Firestore

---

### 1. Overview
This section covers GCP’s primary NoSQL document database offerings: **Cloud Datastore** and its modern successor, **Cloud Firestore**. These fully managed, serverless, and schemaless NoSQL databases automatically scale and partition data as applications grow. They are designed for flexible schemas, built-in transactions, and structured data storage (such as user profiles, product catalogs, and gaming state data).

---

### 2. ACE Exam Focus & Common Exam Traps
- **Exam Importance:** **HIGH**
- **High-Priority Topics:**
  - **Datastore Scale & Limitations:** Recommended for data volumes up to a *few terabytes*. Beyond that, **Cloud Bigtable** is recommended.
  - **Query Language & Restrictions:** Datastore uses **GQL** (Google Query Language, similar to SQL), but **does not support joins or aggregate operations** (such as `sum` or `count`).
  - **Firestore Modes:** Firestore operates in two distinct modes:
    - **Native Mode:** The modern default, optimized for mobile/web client integration, offline data synchronization, and real-time updates.
    - **Datastore Mode:** A compatibility layer designed for legacy applications migrating from Cloud Datastore without rewriting code.
  - **Export Rules:** Exports produce a metadata descriptor file paired with a folder containing the data payload.
- **Common Exam Traps:**
  - *Trap:* Expecting standard SQL joins or `SUM`/`COUNT` functions to work natively in Datastore or Firestore (Datastore mode). *(Correction: NoSQL document stores like Datastore/Firestore do not support native table joins or aggregate functions like sum/count).*
  - *Trap:* Choosing the wrong operational mode for Firestore on a new project. *(Correction: New projects should always use **Native Mode** unless explicitly migrating legacy Datastore apps, which require **Datastore Mode**).*

---

### 3. Detailed Concept Explanation

#### Cloud Datastore Core Characteristics
* **Type:** Highly scalable, schemaless NoSQL document database.
* **Capacity Recommendation:** Recommended for datasets up to a few terabytes. For massive multi-terabyte/petabyte analytics or high-throughput tabular data, **Cloud Bigtable** is the proper alternative.
* **Data Organization Structure:**
  * **Kinds:** Categorical groupings (analogous to tables in relational databases).
  * **Entities:** Individual records or documents stored within a kind.
  * **Namespaces:** Logical groupings used to isolate multi-tenant datasets or environments within the same database.
* **Querying & Transactions:** Supports atomic transactions, indexes, and **GQL** (Google Query Language). 
* **Limitations:** **Does not support joins** or aggregate math functions (e.g., `SUM`, `COUNT`).
* **Data Export:** Can export data out of Google Cloud to Cloud Storage buckets using management tools/CLI commands (`gcloud datastore export`), generating metadata files alongside data folders.

#### Cloud Firestore (Datastore Successor)
* **Definition:** Firestore is an enhanced, next-generation version of Datastore ("Datastore Plus Plus") optimized for modern application development.
* **Key Enhancements:** 
  * Optimized for multi-device access (mobile, web, IoT).
  * Native offline mode support and automatic data synchronization across client devices.
  * Comprehensive client-side SDK libraries for iOS, Android, and Web platforms.
* **The Two Operational Modes:**
  1. **Native Mode:** The modern standard choice for new applications, featuring collections/documents, real-time listeners, and client-side syncing.
  2. **Datastore Mode:** A compatibility wrapper designed specifically to maintain support for legacy App Engine or older applications dependent on Datastore APIs.

---

### 4. Practical Setup & Implementation Guide
*Note: The transcript covers conceptual architectural properties, schema structures, and operational modes rather than an active hands-on code walkthrough.*

For a high-level operational reference:
1. **Prerequisites:** Active GCP Project with billing enabled and the **Datastore API** or **Firestore API** enabled.
2. **IAM Permissions:** Project Editor or **Cloud Datastore Owner** / **Cloud Datastore Import Export Admin** (`roles/datastore.owner` or `roles/datastore.importExportAdmin`).
3. **Export Command Reference (`gcloud`):**
   ```bash
   gcloud datastore export gs://my-backup-bucket/folder-name
   ```
   *(Note: This creates an asynchronous export task exporting entity data and a companion metadata description file to Cloud Storage).*

---

### 5. Visual Representations

#### Cloud Datastore Structure Hierarchy
```text
[ Datastore Database / Namespace ]
  └── Kind (e.g., "ProductCatalog" or "UserProfile")
        ├── Entity 1 (Document / Key-Value Attributes)
        ├── Entity 2 (Document / Key-Value Attributes)
        └── Entity N (Document / Key-Value Attributes)
```

#### Firestore Dual Operational Modes Architecture
```text
[ Cloud Firestore Database Engine ]
  ├── 1. Native Mode (Modern Default)
  │     └── Collections & Documents, Real-time Sync, Client SDKs (Mobile/Web/IoT)
  │
  └── 2. Datastore Mode (Legacy Compatibility)
        └── Compatibility Layer for older App Engine & Datastore API apps
```

---

### 6. Mental Models & Analogies

* **Datastore/Firestore as a Filing Cabinet with Expanding Folders:** 
  * *Analogy:* Relational databases are like rigid spreadsheet templates where every row must have the exact same columns filled out. Datastore and Firestore are like a flexible filing cabinet where each folder (**Kind/Collection**) holds loose index cards (**Entities/Documents**) that can each have completely different custom tags and key-value details without breaking structure.
* **Firestore Native Mode vs. Datastore Mode as Smartphones:**
  * *Analogy:* **Native Mode** is like buying a brand-new smartphone equipped with live app syncing, real-time push notifications, and offline capability. **Datastore Mode** is like running a legacy software emulator shell on that same phone so older apps designed for an obsolete device layout can still open without crashing.

---

### 7. Step-by-Step Workflows / Comparison Tables

#### Comparison: Cloud Datastore vs. Cloud Firestore (Native vs. Datastore Mode)
| Feature / Characteristic | Cloud Datastore (Legacy / Datastore Mode) | Cloud Firestore (Native Mode) |
| :--- | :--- | :--- |
| **Primary Target Use Case** | Legacy apps, backend server applications migrating from Datastore. | Modern web, mobile, and IoT apps needing real-time sync. |
| **Client SDK Support** | Primarily server-side language SDKs. | Direct client-side SDKs (iOS, Android, Web) with security rules. |
| **Offline Sync / Real-time** | Limited or absent real-time capability. | Built-in offline mode and real-time data listeners. |
| **Data Hierarchy Model** | Kinds, Entities, and Namespaces. | Collections, Documents, and Subcollections. |

---

### 8. Common Mistakes & Exam Traps

- **Trap 1:** Assuming Datastore or Firestore supports SQL-like multi-table joins or aggregate functions like `SUM` or `COUNT`.
  * *Correction:* Neither Datastore nor Firestore supports table joins or built-in aggregate math functions directly inside GQL/queries. Data modeling requires denormalization.
- **Trap 2:** Choosing "Datastore Mode" for a brand-new mobile app project on the exam.
  * *Correction:* New applications should always target **Firestore Native Mode**. Datastore Mode is strictly a backward-compatibility path for legacy applications.
- **Trap 3:** Expecting an export to be a single neat flat-file CSV.
  * *Correction:* Exports output a metadata description file alongside a specific folder directory structure containing the binary entity elements.

---

### 9. Certification Practice Questions

**Q1: You are designing a mobile application that requires real-time data synchronization across iOS and Android devices, as well as native offline data caching. Which GCP database service and operational mode should you choose?**
- A) Cloud SQL (MySQL) with read replicas
- B) Cloud Firestore in Native Mode
- C) Cloud Firestore in Datastore Mode
- D) Cloud Bigtable with HBase API integration
- **Correct Answer:** B
- **Explanation:** Firestore in **Native Mode** is specifically optimized for mobile and web applications, featuring real-time data listeners, direct client SDK connectivity, and built-in offline synchronization.
- **Incorrect Answers:** 
- A is a regional relational database, not optimized for direct client-side mobile syncing.
- C is for legacy compatibility, lacking native mobile real-time push features.
- D is a wide-column NoSQL store for high-throughput analytical/tabular data, not mobile client apps.
- **Exam Takeaway:** Real-time mobile/web synchronization points directly to **Firestore Native Mode**.

**Q2: A legacy application built years ago on Google Cloud Datastore needs to be migrated to Firestore without rewriting its core backend data queries. Which Firestore mode should you select during setup?**
- A) Native Mode
- B) Datastore Mode
- C) Bigtable Compatibility Mode
- D) Spanner Migration Mode
- **Correct Answer:** B
- **Explanation:** **Datastore Mode** acts as a compatibility layer that allows existing applications built on Datastore APIs to run on Firestore without code modifications.
- **Incorrect Answers:** A is for new apps. C and D are incorrect mode names.
- **Exam Takeaway:** Use **Datastore Mode** specifically for legacy migrations requiring API compatibility.

**Q3: Which of the following operations are NOT natively supported by Cloud Datastore or Firestore queries?**
- A) Filtering by property values and sorting
- B) Simple key-value lookups
- C) Table joins and aggregate functions like `SUM` or `COUNT`
- D) Atomic transactions across entities
- **Correct Answer:** C
- **Explanation:** NoSQL document databases like Datastore and Firestore do not support native table joins or aggregate functions like `SUM` or `COUNT`.
- **Incorrect Answers:** A, B, and D are fully supported capabilities of Datastore/Firestore.
- **Exam Takeaway:** Remember that **joins and aggregate functions (`sum`/`count`) are unsupported** in Datastore/Firestore.

**Q4: When exporting data out of Cloud Datastore to Google Cloud Storage, what does the export package typically consist of?**
- A) A single flat CSV spreadsheet file
- B) A metadata file and a folder containing the exported entity data
- C) A compressed ZIP archive containing SQL dump scripts
- D) A read-only SQLite database file
- **Correct Answer:** B
- **Explanation:** Datastore and Firestore exports generate a descriptor metadata file along with an associated folder containing the exported entity files.
- **Incorrect Answers:** A, C, and D misrepresent the format of document store exports.
- **Exam Takeaway:** Exports include a **metadata file and a data folder**.

**Q5: Your team is building a rapidly growing product catalog application with flexible schemas and transactions, projected to scale up to roughly 2 terabytes of data. Which GCP database service is best suited for this use case?**
- A) BigQuery
- B) Cloud Datastore / Firestore
- C) Cloud Storage
- D) Cloud Spanner with Global Multi-Region Nodes
- **Correct Answer:** B
- **Explanation:** Cloud Datastore and Firestore are recommended document databases for flexible schema transactional use cases (like product catalogs and user profiles) up to a few terabytes.
- **Incorrect Answers:** 
  - A is an analytical data warehouse.
  - C is object storage, not a structured NoSQL database.
  - D is meant for massive relational multi-region scale far exceeding typical Datastore app targets, and is much more expensive.
- **Exam Takeaway:** Flexible schemas with transactions up to a few terabytes point to **Datastore / Firestore**.