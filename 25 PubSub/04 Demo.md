# Google Cloud Associate Cloud Engineer (ACE) Study Notes

## Chapter: Decoupling Applications with Google Cloud Pub/Sub
### Part 4: Practical Demonstration, Subscriptions, Snapshots, and Pub/Sub Lite

---

### 1. Overview
This section provides a practical walkthrough of **Google Cloud Pub/Sub** via the Google Cloud Console. It covers creating a Pub/Sub topic, configuring default and custom subscriptions (Pull delivery type), publishing messages manually, observing the fan-out mechanism across multiple subscriptions, managing message acknowledgments (`ACKs`), understanding message retention and ACK deadlines, creating snapshots, and distinguishing standard Pub/Sub from **Pub/Sub Lite**.

---

### 2. ACE Exam Focus & Common Exam Traps
* **Exam Importance:** **HIGH**
* **Core Concepts:**
  * **Topics and Subscriptions:** A topic receives messages; subscriptions deliver messages to consumers. Multiple subscriptions on a single topic implement a **fan-out** pattern.
  * **Pull vs. Push:** Pull requires subscribers to request messages; Push sends messages via HTTPS POST to a webhook endpoint.
  * **Acknowledgment Deadline:** The window of time a subscriber has to process and acknowledge a message before Pub/Sub assumes failure and redelivers it.
  * **Snapshots:** Captures the message acknowledgment state of a *subscription* (not a topic) at a specific point in time, allowing message replay if needed.
  * **Pub/Sub Lite vs. Standard Pub/Sub:** Pub/Sub Lite is a low-cost, *zonal* messaging service. Standard Pub/Sub is global, fully featured, and recommended for most workloads.
* **Common Exam Traps:**
  * Confusing what snapshots apply to: Snapshots capture state for **subscriptions**, not topics.
  * Choosing Pub/Sub Lite for high-availability enterprise applications: Remember that Lite is zonal and lacks global multi-region resilience features.

---

### 3. Detailed Concept Explanation

#### Step-by-Step Practical Workflow (Console-Based)
1. **Navigating to Pub/Sub:** Search for `pub sub` in the Google Cloud Console search box.
2. **Creating a Topic:**
   * Navigate to **Topics** $\rightarrow$ **Create a Topic**.
   * Provide a topic ID (e.g., `my-first-topic`).
   * Option to add a default subscription automatically during creation.
   * Advanced optional configurations include Schemas, Cloud Storage/BigQuery export, customer-managed encryption keys (CMEK), and message retention (up to 31 days).
3. **Creating a Second Subscription:**
   * Go to **Subscriptions** $\rightarrow$ **Create Subscription**.
   * Link it to `my-first-topic` and name it `my-first-topic-sub-2`.
   * Select delivery type: **Pull** (or Push, BigQuery export, Cloud Storage export).
   * Configure **Acknowledgement Deadline** (default is 10 seconds; dictates how long a client has to process and ACK a message before redelivery).
   * Configure advanced settings like message ordering, dead-letter topics, and retry policies (immediate vs. exponential backoff).
4. **Publishing Messages Manually:**
   * Go into `my-first-topic` details $\rightarrow$ **Publish Message**.
   * Enter payload data (e.g., "My First Message", "My Second Message", "My Third Message") and publish.
5. **Pulling and Acknowledging Messages:**
   * Open independent subscription tabs (`my-first-topic-sub` and `my-first-topic-sub-2`).
   * Perform a **Pull** to fetch messages. 
   * If messages are pulled without being explicitly acknowledged (`ACK`), or if the 10-second ACK deadline expires, the messages return to the unacknowledged queue for redelivery.
   * Sending explicit acknowledgments clears the messages permanently from that specific subscription's queue.

#### Advanced Concepts Explored
* **Snapshots:**
  * *Definition:* A snapshot captures the message acknowledgment state of a specific *subscription* at a given moment in time.
  * *Use Case:* Allows you to seek back or replay messages on a subscription if an application bug corrupts data processing.
* **Pub/Sub Lite:**
  * *Definition:* A zonal, low-cost alternative to standard Pub/Sub.
  * *Trade-off:* Cheaper, but restricted to a single zone (zonal storage) and requires manual capacity provisioning (topics, partitions, storage provisioning). Standard Pub/Sub is global and serverless.

---

### 4. Practical Setup & Implementation Guide

#### Step 1: Create a Pub/Sub Topic with a Default Subscription
1. Open the **Google Cloud Console**.
2. Type `Pub/Sub` in the top search bar and click on the **Pub/Sub** service dashboard.
3. Click on **Topics** in the left-hand navigation menu.
4. Click **+ CREATE TOPIC**.
5. Enter **Topic ID**: `my-first-topic`.
6. Ensure **Add a default subscription** is checked (this automatically creates `my-first-topic-sub`).
7. Leave other settings at their default values (Google-managed encryption, no schema).
8. Click **CREATE**.
   * *Expected Outcome:* The topic is created within 15–20 seconds, and the default subscription appears under its details page.

#### Step 2: Create a Second (Custom) Subscription
1. Click on **Subscriptions** in the left-hand navigation menu.
2. Click **+ CREATE SUBSCRIPTION**.
3. **Subscription ID**: Enter `my-first-topic-sub-2`.
4. **Select a Cloud Pub/Sub topic**: Choose `projects/<your-project-id>/topics/my-first-topic`.
5. **Delivery type**: Select **Pull**.
6. **Acknowledgement deadline**: Leave as default (`10 seconds`).
7. Click **CREATE**.
   * *Expected Outcome:* The second subscription is active and tied to `my-first-topic`. Both subscriptions will now independently receive copies of all messages sent to the topic (Fan-out).

#### Step 3: Publish and Test Message Processing
1. Navigate back to **Topics** $\rightarrow$ `my-first-topic`.
2. Click on the **MESSAGES** tab (or scroll down to **PUBLISH MESSAGE**).
3. In the message body field, type: `My First Message`. Click **PUBLISH**.
4. Repeat to publish two more messages: `My Second Message` and `My Third Message`.
5. Open your subscriptions (`my-first-topic-sub` and `my-first-topic-sub-2`) in separate tabs.
6. Click **PULL** with message acknowledgement enabled to view and acknowledge messages.
   * *Expected Outcome:* Both subscriptions receive identical copies of all three messages. Unacknowledged messages trigger a "deadline exceeded" notification after 10 seconds and become available for redelivery.

---

### 5. Visual Representations

#### Pub/Sub Console Architecture Flow
```text
+-------------------------------------------------------------+
|                     Google Cloud Console                    |
|                                                             |
|   +--------------------+                                    |
|   | Pub/Sub Topic      |                                    |
|   | `my-first-topic`   |                                    |
|   +---------+----------+                                    |
|             |                                               |
|             +-----------------------+                       |
|             | Fan-out (Copies)      |                       |
|             v                       v                       |
|   +--------------------+  +--------------------+            |
|   | Subscription 1     |  | Subscription 2     |            |
|   | `my-first-topic-sub|  | `my-first-topic-sub|            |
|   +---------+----------+  +---------+----------+            |
|             |                       |                       |
|             v (Pull / ACK)          v (Pull / ACK)          |
|   +--------------------+  +--------------------+            |
|   | Subscriber Worker  |  | Subscriber Worker  |            |
|   +--------------------+  +--------------------+            |
+-------------------------------------------------------------+
```

---

### 6. Mental Models & Analogies

* **The Concept:** Pub/Sub Snapshots
* **Real-World Analogy:** **A Video Game Save Point / Checkpoint**
  * Imagine playing a challenging video game level. Before attempting a risky puzzle (processing a batch of risky messages), you create a manual save point (**Snapshot**). If your character dies or makes a critical mistake (an application crash or processing bug), you can reload that exact save point to restore your precise inventory and position state rather than starting the whole game over from scratch.

---

### 7. Step-by-Step Workflows / Comparison Tables

#### Comparison Table: Standard Pub/Sub vs. Pub/Sub Lite

| Feature / Attribute | Google Cloud Pub/Sub (Standard) | Google Cloud Pub/Sub Lite |
| :--- | :--- | :--- |
| **Storage Architecture** | Global, multi-regional durability. | Zonal storage (restricted to a single zone). |
| **Provisioning** | Fully serverless; auto-scaling without capacity planning. | Provisioned capacity model (you must provision storage and throughput capacity). |
| **Cost** | Higher cost reflecting global scale and serverless convenience. | Fraction of the cost, optimized for strict budget constraints. |
| **Google Recommendation** | **Recommended** for almost all production use cases. | Use only when cost minimization in a single zone is the absolute priority. |

---

### 8. Common Mistakes & Exam Traps

* **Exam Trap:** A scenario asks how to restore the message acknowledgment state of a Pub/Sub *topic* after a processing failure.
  * **Incorrect Answer:** Create a topic snapshot.
  * **Correct Answer:** Create a **subscription snapshot**.
  * **Reasoning:** Snapshots in Pub/Sub are bound to and capture the state of **subscriptions**, not topics.
* **Exam Trap:** An exam question states that a company operates on a tight budget and asks which messaging service provides low-cost zonal message ingestion.
  * **Incorrect Answer:** Standard Pub/Sub.
  * **Correct Answer:** Pub/Sub Lite.
  * **Reasoning:** Pub/Sub Lite is specifically designed for zonal, cost-optimized messaging workloads.

---

### 9. Certification Practice Questions

#### Question 1
An administrator needs to create a backup point of the message acknowledgment state for a critical Pub/Sub subscription before deploying a new version of a consuming application. Which resource type should the administrator create?

* A. Topic snapshot
* B. Subscription snapshot
* C. Cloud Storage bucket backup
* D. BigQuery dataset partition

**Correct Answer:** B  
**Explanation:** Snapshots in Pub/Sub are specifically created against a **subscription** to capture its message acknowledgment state at a given time.  
**Incorrect Answers:**  
* A: Snapshots are not created at the topic level; they belong to subscriptions.  
* C, D: Unrelated storage mechanisms that do not capture Pub/Sub ACK states natively.  
* **Exam Takeaway:** Snapshots capture the acknowledgment state of subscriptions.

---

#### Question 2
When creating a new Google Cloud Pub/Sub topic via the console, what happens if the administrator leaves the "Add a default subscription" option checked?

* A. The topic remains empty until a manual pull command is executed via gcloud.
* B. Pub/Sub automatically creates a subscription linked to that topic.
* C. The topic is created as a Pub/Sub Lite instance.
* D. A push webhook endpoint must immediately be configured.

**Correct Answer:** B  
**Explanation:** Checking the default subscription option automatically provisions a ready-to-use subscription alongside the new topic.  
*Incorrect Answers:**  
* A: A subscription is created instantly.  
* C: Topics default to Standard Pub/Sub, not Lite.  
* D: Push is optional; default subscriptions use pull delivery.  
* **Exam Takeaway:** Default subscriptions provide an out-of-the-box queue tied to your new topic.

---

#### Question 3
An application pulls a message from a Pub/Sub subscription and has a default acknowledgment deadline of 10 seconds. The worker thread hangs during processing and fails to send an acknowledgment within 12 seconds. What action does the Pub/Sub service take?

* A. Permanently deletes the message to avoid clogging the queue.
* B. Terminates the worker thread using Cloud IAM policies.
* C. Assumes processing failed and makes the message available for redelivery (deadline exceeded).
* D. Sends an alert email to the project billing administrator.

**Correct Answer:** C  
**Explanation:** If the ACK deadline is exceeded without an acknowledgment, Pub/Sub releases the message back into the queue for redelivery.  
*Incorrect Answers:**  
* A: Messages are never deleted without an ACK or expiration of retention policies.  
* B, D: Pub/Sub does not terminate worker threads or send billing alerts for missed ACKs.  
* **Exam Takeaway:** Exceeding the ACK deadline triggers message redelivery.

---

#### Question 4
Your organization is designing a low-budget data pipeline where data durability across multiple availability zones is *not* a strict requirement, but minimizing infrastructure cost is paramount. Which messaging service should you choose?

* A. Standard Google Cloud Pub/Sub
* B. Google Cloud Pub/Sub Lite
* C. Cloud Bigtable
* D. Cloud Tasks

**Correct Answer:** B  
**Explanation:** Pub/Sub Lite is a zonal messaging service optimized specifically for low-cost scenarios where zonal storage constraints are acceptable.  
*Incorrect Answers:**  
* A: Standard Pub/Sub provides global multi-regional storage and higher costs.  
* C, D: Bigtable is a NoSQL database; Cloud Tasks is a task dispatcher, not a high-throughput messaging pub/sub queue.  
* **Exam Takeaway:** Choose Pub/Sub Lite when low cost and zonal constraints are specified.

---

#### Question 5
What is the primary operational difference between Standard Pub/Sub and Pub/Sub Lite regarding infrastructure management?

* A. Standard Pub/Sub requires manual provisioning of storage partitions, whereas Pub/Sub Lite is completely serverless.
* B. Pub/Sub Lite requires provisioning storage and throughput capacity and is zonal, whereas Standard Pub/Sub is global and serverless.
* C. Standard Pub/Sub only supports push delivery, while Pub/Sub Lite only supports pull delivery.
* D. There are no technical differences; Lite is simply a marketing name for older topics.

**Correct Answer:** B  
**Explanation:** Standard Pub/Sub is a fully managed, serverless global service. Pub/Sub Lite requires manual provisioning of storage and throughput capacity and is restricted to a single zone.  
*Incorrect Answers:**  
* A: The statement is reversed; Lite requires provisioning, while Standard is serverless.  
* C: Both support pull/push variations depending on configuration, but Lite has structural provisioning differences.  
* **Exam Takeaway:** Pub/Sub Lite is zonal and requires capacity provisioning; Standard Pub/Sub is global and serverless.

---

#### Question 6
If an administrator publishes 5 messages to a Pub/Sub topic that has 4 active, independent subscriptions attached to it, how many total message deliveries occur across the subscriptions?

* A. 5 deliveries
* B. 9 deliveries
* C. 20 deliveries
* D. 0 deliveries

**Correct Answer:** C  
**Explanation:** Fan-out multiplies messages across independent subscriptions. 5 messages $\times$ 4 subscriptions = 20 total deliveries.  
*Incorrect Answers:**  
* A, B: Incorrect multiplication of the fan-out behavior.  
* D: Messages are delivered successfully.  
* **Exam Takeaway:** Every subscription receives an independent copy of every published message.

---

#### Question 7
What happens when a subscriber successfully processes a message and sends an explicit acknowledgment (ACK) back to the Pub/Sub subscription?

* A. The message is marked as acknowledged and permanently removed from that subscription's storage queue.
* B. The publisher application is immediately deleted from the project.
* C. The topic automatically scales down its regional endpoints.
* D. The message is duplicated to all other project topics.

**Correct Answer:** A  
**Explanation:** An ACK tells Pub/Sub the message was successfully handled, prompting the service to delete it from that subscription's queue.  
*Incorrect Answers:**  
* B, C, D: Unrelated and incorrect system reactions.  
* **Exam Takeaway:** ACKs result in the permanent removal of the message from the subscription queue.

---

#### Question 8
Which configuration parameter controls how long an unacknowledged message is retained in a Pub/Sub subscription queue before it expires and is discarded?

* A. Acknowledgement deadline
* B. Message retention duration
* C. TTL timeout policy
* D. Snapshot retention window

**Correct Answer:** B  
*Explanation:** Message retention duration specifies how long unacknowledged (or acknowledged) messages are retained in a topic/subscription (up to 31 days).  
*Incorrect Answers:**  
* A: ACK deadline is the short-term processing timeout (seconds), not long-term message retention.  
* C, D: Incorrect terminology.  
* **Exam Takeaway:** Message retention duration governs how long messages are kept in storage.

---

#### Question 9
Why does Google Cloud generally recommend Standard Pub/Sub over Pub/Sub Lite for most enterprise applications?

* A. Standard Pub/Sub is completely free of charge.
* B. Standard Pub/Sub offers global scale, automatic serverless scaling, and rich feature sets without manual capacity planning.
* C. Pub/Sub Lite only works with Python and Java applications.
* D. Standard Pub/Sub does not require topics or subscriptions.

**Correct Answer:** B  
**Explanation:** Standard Pub/Sub's serverless, globally managed architecture eliminates capacity planning and provides higher reliability and features.  
*Incorrect Answers:**  
* A: Standard Pub/Sub is a paid service.  
* C: Lite works across multiple languages, but has provisioning overhead.  
* **Exam Takeaway:** Standard Pub/Sub is preferred due to its serverless, global, fully managed nature.

---

#### Question 10
If a developer configures a push subscription in Pub/Sub, what must be provided during setup to ensure messages can be delivered successfully?

* A. A Google Cloud Storage bucket path
* B. An HTTPS webhook endpoint URL
* C. A BigQuery dataset table name
* D. A Compute Engine virtual machine SSH key

**Correct Answer:** B  
**Explanation:** Push subscriptions require an active HTTPS webhook endpoint URL where Pub/Sub can post incoming messages automatically.  
*Incorrect Answers:**  
* A, C: Storage/BigQuery can be export targets, but standard push subscriptions require webhook endpoints.  
* D: SSH keys are used for VM access, not webhooks.  
* **Exam Takeaway:** Push subscriptions require an HTTPS webhook endpoint URL.