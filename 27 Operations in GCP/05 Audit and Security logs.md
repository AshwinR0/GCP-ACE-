# Google Cloud Associate Cloud Engineer (ACE) Study Notes

## Chapter: Cloud Operations, Monitoring, and Observability — Part 5 (Audit and Security Logs)

---

### 1. Overview
In cloud environments, security governance and accountability rely heavily on auditing and monitoring. Google Cloud provides specialized security logs to answer critical operational questions: *Who did what, when, and where?* These include **Access Transparency logs** (capturing actions performed by Google staff on your content) and **Cloud Audit Logs** (tracking administrative modifications, resource reads, system events, and policy rejections).

---

### 2. ACE Exam Focus & Common Exam Traps
* **Exam Importance:** **HIGH**
* **Key Concepts:**
  * **Access Transparency Logs:** Record actions performed by Google personnel (support/engineering) on your organization's content. Typically restricted to organizations with higher support tier levels.
  * **Four Types of Cloud Audit Logs:**
    1. *Admin Activity Logs:* Modify resource configuration/metadata. **Always enabled by default**.
    2. *Data Access Logs:* Read resource configuration or read/write user-provided data. **Disabled by default** (except BigQuery) due to volume and cost.
    3. *System Event Logs:* Automated Google Cloud administrative actions (e.g., host maintenance, instance preemption). **Always enabled by default**.
    4. *Policy Denied Logs:* Recorded when a user or service account is denied access due to a security policy violation. **Enabled by default**.
  * **Log Entry Structure:** Organizes data through attributes like `protoPayload.serviceName`, `protoPayload.methodName`, `resource.type`, and `authenticationInfo.principalEmail`.
  * **IAM Permissions Requirements:**
    * Standard logs (*Admin Activity*, *System Event*, *Policy Denied*) can be viewed with **Logs Viewer** (`roles/logging.viewer`) or **Project Viewer** (`roles/viewer`).
    * *Data Access Logs* require elevated privileges, such as **Private Logs Viewer** (`roles/logging.privateLogViewer`) or **Project Owner** (`roles/owner`).
* **Common Exam Traps:**
  * Assuming *Data Access logs* are enabled by default across all services. (They are disabled by default for most services to prevent storage bloat and high costs, with BigQuery being a notable exception).
  * Confusing the permission roles required to read general logs versus sensitive *Data Access logs*.

---

### 3. Detailed Concept Explanation

#### A. Access Transparency Logs
* **Purpose:** Capture near real-time audit trails of actions taken by Google internal personnel (such as support or engineering teams) when interacting with your data or configurations.
* **Features:** Includes business justifications and support case references where applicable. 

#### B. Cloud Audit Logs Structure
Every Cloud Audit Log entry captures structured JSON payloads containing key structural attributes:
* **Which Service:** `protoPayload.serviceName` (e.g., `appEngine.googleapis.com`)
* **Which Operation:** `protoPayload.methodName` (e.g., `SetIamPolicy`)
* **Which Resource Audited:** `resource.type` (e.g., `gae_app`)
* **Who is Making the Call:** `authenticationInfo.principalEmail` (displays the email address of the principal)

#### C. Comparison of the Four Cloud Audit Log Types

| Audit Log Type | What it Records | Default State | Examples |
| :--- | :--- | :--- | :--- |
| **Admin Activity** | API calls/actions modifying resource configuration or metadata. | **Always Enabled** (Cannot be turned off) | Creating a VM, modifying IAM permissions, updating a Cloud Storage bucket. |
| **Data Access** | API calls reading resource configuration, or reading/writing user data. | **Disabled by Default** (except BigQuery) | Listing instances, reading or writing files in a Cloud Storage bucket. |
| **System Event** | Automated internal Google Cloud administrative actions. | **Always Enabled** (Cannot be turned off) | Live host maintenance, automatic VM preemption, auto-healing restarts. |
| **Policy Denied** | Requests blocked due to security policy or IAM permission violations. | **Enabled by Default** | Unauthorized attempts to describe or modify restricted resources. |

#### D. Required IAM Permissions for Viewing Logs
* **For Admin Activity, System Event, & Policy Denied Logs:**
  * **Logs Viewer** (`roles/logging.viewer`)
  * **Project Viewer** (`roles/viewer`)
* **For Data Access Logs:**
  * **Private Logs Viewer** (`roles/logging.privateLogViewer`)
  * **Project Owner** (`roles/owner`)

---

### 4. Practical Setup & Implementation Guide
*Note: The transcript outlines audit log classifications and permission boundaries conceptually. Below is the standard setup context for enabling Data Access logs in the Google Cloud Console.*

#### Prerequisites
* Organization or Project Administrator permissions (such as **Organization Administrator** or **Security Admin**).

#### Step-by-Step: Enabling Data Access Audit Logs
1. **Navigate to IAM & Admin:**
   * Open the Google Cloud Console.
   * In the navigation menu, select **IAM & Admin** > **Audit Logs**.
2. **Configure Service Settings:**
   * Select the target service (e.g., *Cloud Storage* or *Compute Engine*) from the service list.
3. **Select Log Types to Enable:**
   * Check the boxes for the desired Data Access log categories:
     * **Admin Read** (reads configuration/metadata)
     * **Data Read** (reads user-provided data)
     * **Data Write** (writes user-provided data)
4. **Save Configuration:**
   * Click **Save**.
5. **Expected Outcome:**
   * The selected service will begin generating Data Access logs whenever read or write operations occur, routed to the project's default log storage bucket.

---

### 5. Visual Representations

#### Cloud Audit Logs Organization and Permissions Hierarchy
```text
 +-----------------------------------------------------------------+
 |                     Google Cloud Audit Logs                     |
 +-----------------------------------------------------------------+
          |                                       |
          v                                       v
  [ Always Enabled ]                      [ Disabled by Default ]
   - Admin Activity                        - Data Access (Read/Write)
   - System Event                          
   - Policy Denied                         
          |                                       |
          v                                       v
  Visible with:                           Visible ONLY with:
   - Logs Viewer (`roles/logging.viewer`)   - Private Logs Viewer (`roles/logging.privateLogViewer`)
   - Project Viewer (`roles/viewer`)        - Project Owner (`roles/owner`)
```
*Figure: Categorization of GCP audit logs by default enablement status and the corresponding minimum IAM role required to view them.*

---

### 6. Mental Models & Analogies

* **The Corporate Security and Badge Logs Analogy:**
  * **Admin Activity logs** are like logs tracking when security guards change the physical locks or master door codes on doors.
  * **System Event logs** are like building maintenance logs tracking when automatic fire suppression systems run tests or elevators shut down for routine service independently of staff.
  * **Data Access logs** are like tracking every single time an employee opens a filing cabinet folder to read or copy documents. Because it generates massive volume, it isn't recorded by default unless specifically requested.

---

### 7. Step-by-Step Workflows / Comparison Tables

#### Comparison: Audit Log Types and Defaults

| Audit Log Category | Generated By | Default State | Retention / Storage Bucket Notes |
| :--- | :--- | :--- | :--- |
| **Admin Activity** | User / Admin configuration changes | Enabled (Always on) | Stored in immutable `_Required` bucket (400 days). |
| **System Event** | Google Cloud automated actions | Enabled (Always on) | Stored in immutable `_Required` bucket (400 days). |
| **Policy Denied** | Security policy violations / blocks | Enabled (Always on) | Routed to `_Default` bucket. |
| **Data Access** | Metadata reads or user data reads/writes | **Disabled by default** (except BigQuery) | Routed to `_Default` bucket when enabled. |

---

### 8. Common Mistakes & Exam Traps

* **Trap:** Assuming that *Data Access logs* are enabled by default for all services just like Admin Activity logs.
  * *Correction:* Data Access logs are disabled by default for most services (with BigQuery being an exception) because recording every read operation can generate massive data volumes and unexpected storage costs.
* **Trap:** Believing that a user with the basic **Logs Viewer** role (`roles/logging.viewer`) can inspect Data Access logs.
  * *Correction:* Data Access logs contain sensitive information and require the **Private Logs Viewer** role (`roles/logging.privateLogViewer`) or **Project Owner** (`roles/owner`).

---

### 9. Certification Practice Questions

#### Question 1
An administrator is reviewing audit logs to find out who modified the IAM permissions of a Compute Engine virtual machine. Which type of cloud audit log contains this information, and what is its default status?

* B. Data Access logs; enabled by default
* C. Admin Activity logs; enabled by default
* D. System Event logs; disabled by default
* A. Policy denied logs; disabled by default

**Correct Answer:** **C**

**Explanation:** 
* **Option C is correct:** Admin Activity logs record API calls and operations that modify resource configurations or metadata (such as creating VMs or changing IAM permissions), and they are always enabled by default.
* **Options A, B, and D are incorrect:** They misstate either the log category or the default configuration state.

**Exam Takeaway:** Configuration changes and IAM updates are recorded in **Admin Activity logs**, which are always enabled by default.

---

#### Question 2
An engineer wants to review Cloud Audit Logs to see who read the configuration metadata of a specific Cloud Storage bucket. After checking the default logs bucket using the `Logs Viewer` (`roles/logging.viewer`) role, the engineer cannot find any data read entries. What is the most likely reason?

* A. Data Access audit logs are disabled by default for Cloud Storage and must be explicitly enabled.
* B. Admin Activity logs only record deletes, not reads.
* C. The user lacks the Project Billing Manager role.
* D. Cloud Storage does not support audit logging.

**Correct Answer:** **A**

**Explanation:** 
* **Option A is correct:** Data Access logs (which include reads of configuration metadata or user data) are disabled by default for most GCP services to prevent excessive volume and storage costs.
* **Options B, C, and D are incorrect:** Read operations belong to Data Access logs, which must be turned on explicitly.

**Exam Takeaway:** Read operations are tracked under **Data Access logs**, which are turned off by default.

---

#### Question 3
An auditor attempting to inspect **Data Access audit logs** receives a permission error, even though they currently hold the standard **Logs Viewer** (`roles/logging.viewer`) role on the project. What role must be granted to the auditor to allow them to view Data Access logs?

* A. Project Billing Viewer (`roles/billing.viewer`)
* B. Private Logs Viewer (`roles/logging.privateLogViewer`)
* C. Compute Instance Admin (`roles/compute.instanceAdmin`)
* D. Monitoring Viewer (`roles/monitoring.viewer`)

**Correct Answer:** **B**

**Explanation:** 
* **Option B is correct:** Reading Data Access logs requires elevated permissions provided by the **Private Logs Viewer** role (`roles/logging.privateLogViewer`) or Project Owner. The standard Logs Viewer role cannot view Data Access logs in the default log bucket.
* **Options A, C, and D are incorrect:** They do not grant permissions to read private logging data.

**Exam Takeaway:** Access to **Data Access logs** requires the **Private Logs Viewer** role or Project Owner.

---

#### Question 4
Which of the following events would automatically trigger a **System Event** audit log?

* A. A user manually updating a firewall rule via the Google Cloud Console.
* B. A user attempting to delete a database without having sufficient IAM permissions.
* C. Google Cloud automatically performing live host maintenance or instance preemption on a virtual machine.
* D. An external developer reading an object from a Cloud Storage bucket.

**Correct Answer:** **C**

**Explanation:** 
* **Option C is correct:** System Event audit logs record automated administrative actions initiated by Google systems (not direct user actions), such as host maintenance or VM preemption.
* **Option A is an Admin Activity log.**
* **Option B is a Policy Denied log.**
* **Option D is a Data Access log (if enabled).**

**Exam Takeaway:** System events are generated by Google's automated infrastructure actions (like host maintenance).

---

#### Question 5
Which type of cloud audit log records requests that were blocked because a user or service account violated an organization security policy or lacked sufficient permissions?

* A. Policy Denied audit logs
* B. Admin Activity audit logs
* C. System Event audit logs
* D. Data Access read logs

**Correct Answer:** **A**

**Explanation:** 
* **Option A is correct:** Policy Denied audit logs are recorded when a service denies access due to security policy or permission violations.
* **Options B, C, and D are incorrect:** They cover configuration changes, Google system maintenance, and data reads respectively.

**Exam Takeaway:** Blocked access attempts due to policy violations are tracked in **Policy Denied audit logs**.

---

#### Question 6
Within a structured Cloud Audit Log entry JSON payload, where is the specific email address of the user or service account making the API call stored?

* A. `resource.type`
* B. `protoPayload.serviceName`
* C. `authenticationInfo.principalEmail`
* D. `protoPayload.methodName`

**Correct Answer:** **C**

**Explanation:** 
* **Option C is correct:** The identity of the caller is recorded under `authenticationInfo.principalEmail`.
* **Options A, B, and D are incorrect:** They track resource types, service names, and method names respectively.

**Exam Takeaway:** Caller identity in audit logs is found at `authenticationInfo.principalEmail`.

---

#### Question 7
Which of the following Cloud Audit Log categories are **always enabled by default** and cannot be turned off by an administrator? (Choose two)

* A. Admin Activity logs
* B. Data Access logs
* C. System Event logs
* D. Custom application debug logs

**Correct Answer:** **A and C**

**Explanation:** 
* **Options A and C are correct:** Admin Activity and System Event logs are always enabled by default and cannot be disabled.
* **Option B is incorrect:** Data Access logs are disabled by default.
* **Option D is incorrect:** Custom application debug logs depend on application configuration.

**Exam Takeaway:** Admin Activity and System Event logs are **always on** by default.

---

#### Question 8
Which audit log type is unique because it is enabled by default for BigQuery, whereas it remains disabled by default for almost all other GCP services?

* A. Admin Activity logs
* B. Data Access logs
* C. System Event logs
* D. Policy Denied logs

**Correct Answer:** **B**

**Explanation:** 
* **Option B is correct:** BigQuery Data Access logs are an exception to the rule and are enabled by default, whereas Data Access logs for other services are turned off by default.
* **Options A, C, and D are incorrect:** They do not follow this exception rule.

**Exam Takeaway:** BigQuery is an exception where **Data Access logs** are enabled by default.

---

#### Question 9
An administrator wants to view logs capturing actions performed by Google Cloud support personnel and engineers on the organization's content. Which log stream should they inspect?

* A. VPC Flow Logs
* B. Access Transparency logs
* C. System Event audit logs
* D. App Engine standard output logs

**Correct Answer:** **B**

**Explanation:** 
* **Option B is correct:** Access Transparency logs record actions taken by Google staff when accessing customer content or configurations.
* **Options A, C, and D are incorrect:** They track network packets, Google system events, and application stdout streams respectively.

**Exam Takeaway:** Google internal staff access actions are tracked via **Access Transparency logs**.

---

#### Question 10
What structural field inside an audit log payload designates the specific operation or API method being executed (e.g., `SetIamPolicy` or `CreateInstance`)?

* A. `resource.type`
* B. `protoPayload.serviceName`
* C. `protoPayload.methodName`
* D. `authenticationInfo.principalEmail`

**Correct Answer:** **C**

**Explanation:** 
* **Option C is correct:** `protoPayload.methodName` specifies the exact operation or method executed during the API call.
* **Options A, B, and D are incorrect:** They represent resource type, service name, and principal email respectively.

**Exam Takeaway:** The specific operation performed is identified by `protoPayload.methodName`.