# Google Cloud Associate Cloud Engineer (ACE) Study Notes

## Chapter: Decoupling Applications with Google Cloud Pub/Sub
### Part 5: Managing Pub/Sub from the Command Line (`gcloud`)

---

### 1. Overview
This section covers how to manage Google Cloud Pub/Sub resources using the `gcloud` command-line interface. It details practical operations including setting active projects, creating topics, attaching multiple subscriptions, publishing messages, pulling messages with and without automatic acknowledgments (`--auto-ack`), listing topics/subscriptions, and cleaning up resources.

---

### 2. ACE Exam Focus & Common Exam Traps
* **Exam Importance:** **HIGH**
* **Core Commands & Flags:**
  * `gcloud config set project <PROJECT_ID>`: Sets the target project context.
  * `gcloud pubsub topics create <TOPIC_NAME>`: Creates a new Pub/Sub topic.
  * `gcloud pubsub subscriptions create <SUB_NAME> --topic=<TOPIC_NAME>`: Creates a subscription bound to a topic.
  * `gcloud pubsub topics publish <TOPIC_NAME> --message="<TEXT>"`: Publishes a message to a topic.
  * `gcloud pubsub subscriptions pull <SUB_NAME>`: Pulls messages from a subscription.
  * `--auto-ack`: Automatically sends an acknowledgment back to Pub/Sub upon pulling a message.
  * `--limit=<NUM>`: Specifies how many messages to pull at once (default is 1).
  * `gcloud pubsub topics list-subscriptions <TOPIC_NAME>`: Lists all subscriptions attached to a specific topic.
* **Common Exam Traps:**
  * Forgetting that pulling messages *without* `--auto-ack` or an explicit `ack` command results in the message returning to the queue after the acknowledgment deadline expires (leading to repeated message deliveries).

---

### 3. Detailed Concept Explanation

#### Core `gcloud` Pub/Sub Command Reference

| Action / Operation | `gcloud` Command Syntax | Description |
| :--- | :--- | :--- |
| **Set Project** | `gcloud config set project <PROJECT_ID>` | Configures the default project context for subsequent commands. |
| **Create Topic** | `gcloud pubsub topics create <TOPIC_ID>` | Creates a new Pub/Sub topic. |
| **List Topics** | `gcloud pubsub topics list` | Lists all topics within the current project. |
| **Delete Topic** | `gcloud pubsub topics delete <TOPIC_ID>` | Deletes an existing Pub/Sub topic. |
| **Create Subscription** | `gcloud pubsub subscriptions create <SUB_ID> --topic=<TOPIC_ID>` | Creates a subscription tied to a specific topic. |
| **List Subscriptions** | `gcloud pubsub subscriptions list` | Lists all subscriptions in the project. |
| **List Topic Subscriptions**| `gcloud pubsub topics list-subscriptions <TOPIC_ID>` | Lists all subscriptions attached to a specific topic. |
| **Publish Message** | `gcloud pubsub topics publish <TOPIC_ID> --message="<TEXT>"` | Publishes a single text message to a topic. |
| **Pull Message** | `gcloud pubsub subscriptions pull <SUB_ID>` | Pulls messages from a subscription (defaults to 1 message limit). |
| **Pull with Auto-ACK** | `gcloud pubsub subscriptions pull <SUB_ID> --auto-ack` | Pulls messages and automatically acknowledges them so they are removed from the queue. |
| **Acknowledge Message** | `gcloud pubsub subscriptions ack <SUB_ID> --ack-ids=<ACK_ID>` | Explicitly acknowledges a message using its returned acknowledgement ID. |

#### Message Redelivery Mechanics via CLI
* When you run `gcloud pubsub subscriptions pull <SUB_NAME>` **without** `--auto-ack`:
  * The message is retrieved along with a unique **Acknowledgment ID**.
  * If you do not explicitly acknowledge it (via `gcloud pubsub subscriptions ack`), the message remains in the unacknowledged pool.
  * Once the ACK deadline passes (default 10 seconds), the message becomes available for redelivery, causing subsequent pulls to return the exact same message again.
* Adding `--auto-ack` simplifies testing by acknowledging the message immediately during the pull operation, clearing it from the queue so the next pull fetches the *subsequent* message.

---

### 4. Practical Setup & Implementation Guide

#### Step 1: Set Project Context and Create a Topic
1. Open Cloud Shell or your local terminal configured with `gcloud`.
2. Set your active Google Cloud project:
   ```bash
   gcloud config set project my-first-project-id
   ```
3. Create a new Pub/Sub topic named `my-topic-from-gcloud`:
   ```bash
   gcloud pubsub topics create my-topic-from-gcloud
   ```
   * *Expected Outcome:* The command returns success confirmation (`Created topic [my-topic-from-gcloud].`).

#### Step 2: Create Multiple Subscriptions for Fan-Out
1. Create the first subscription (`subscription-gcloud-1`) attached to your topic:
   ```bash
   gcloud pubsub subscriptions create subscription-gcloud-1 --topic=my-topic-from-gcloud
   ```
2. Create a second subscription (`subscription-gcloud-2`) attached to the same topic:
   ```bash
   gcloud pubsub subscriptions create subscription-gcloud-2 --topic=my-topic-from-gcloud
   ```
   * *Expected Outcome:* Both subscriptions are successfully bound to `my-topic-from-gcloud`, demonstrating a 1-topic-to-many-subscriptions fan-out design.

#### Step 3: Publish Messages to the Topic
1. Publish three sequential messages to the topic:
   ```bash
   gcloud pubsub topics publish my-topic-from-gcloud --message="My First Message From Gcloud"
   gcloud pubsub topics publish my-topic-from-gcloud --message="My Second Message From Gcloud"
   gcloud pubsub topics publish my-topic-from-gcloud --message="My Third Message From Gcloud"
   ```
   * *Expected Outcome:* Each command successfully returns a unique Message ID.

#### Step 4: Pull and Process Messages with Auto-ACK
1. Pull messages from `subscription-gcloud-1` with automatic acknowledgment enabled:
   ```bash
   gcloud pubsub subscriptions pull subscription-gcloud-1 --auto-ack
   ```
   * *Expected Outcome:* Returns `"My First Message From Gcloud"` and acknowledges it automatically.
2. Run the pull command two more times to drain the remaining messages (`My Second Message...` and `My Third Message...`).
3. Run the pull command a fourth time when the queue is empty:
   * *Expected Outcome:* It pauses briefly and returns zero items (`[]`).
4. Verify that `subscription-gcloud-2` still contains all three original messages because subscriptions maintain independent queues (Fan-out pattern):
   ```bash
   gcloud pubsub subscriptions pull subscription-gcloud-2 --auto-ack
   ```

#### Step 5: Verify Subscriptions Attached to a Topic
1. List all subscriptions associated with your topic:
   ```bash
   gcloud pubsub topics list-subscriptions my-topic-from-gcloud
   ```
   * *Expected Outcome:* Lists `subscription-gcloud-1` and `subscription-gcloud-2`.

---

### 5. Visual Representations

#### `gcloud` Pub/Sub Workflow Architecture
```text
+-----------------------------------------------------------------+
|                        Cloud Shell / CLI                        |
|                                                                 |
|  1. `gcloud pubsub topics create my-topic-from-gcloud`          |
|  2. `gcloud pubsub subscriptions create subscription-gcloud-1`  |
|  3. `gcloud pubsub topics publish ... --message="..."`          |
|  4. `gcloud pubsub subscriptions pull ... --auto-ack`           |
+---------------------------------+-------------------------------+
                                  |
                                  v
+-----------------------------------------------------------------+
|                         Google Cloud                            |
|                                                                 |
|   +-----------------------+                                     |
|   | Pub/Sub Topic         |                                     |
|   | `my-topic-from-gcloud`|                                     |
|   +-----------+-----------+                                     |
|               |                                                 |
|               v (Fan-out)                                       |
|   +-----------+-----------+                                     |
|   | Subscription 1        | ---> Pulled via CLI (--auto-ack)    |
|   +-----------------------+                                     |
|   | Subscription 2        | ---> Still holds unpulled messages  |
|   +-----------------------+                                     |
+-----------------------------------------------------------------+
```

---

### 6. Mental Models & Analogies

* **The Concept:** Pulling Without Acknowledgment vs. With `--auto-ack`
* **Real-World Analogy:** **Taking a Library Book Home vs. Checking It Out**
  * **Pulling without ACK (Just reading on the shelf):** You walk up to the library shelf, pick up a book, read it, but leave it sitting on your lap. When you leave the room for a moment (the ACK deadline expires), the library staff assumes you forgot about it, takes the book back, and puts it back on the main table where someone else can pick it up. You end up reading the exact same book again.
  * **Pulling with `--auto-ack` (Proper Checkout):** You pick up the book and scan it out at the front desk. The library officially marks it as "checked out to you" and removes it from the active shelf inventory. Now, the next time you visit, you get a fresh book.

---

### 7. Step-by-Step Workflows / Comparison Tables

#### Step-by-Step Workflow: Investigating and Draining an Unacknowledged Message Queue
1. **Prerequisite:** Messages have been published to a topic, but a worker script pulled them without sending ACKs.
2. **Step 1:** Run `gcloud pubsub subscriptions pull <SUB_NAME>` without flags.
   * *Result:* You receive the message text plus an `ackId`.
3. **Step 2:** Notice that re-running the same pull command repeats the exact same message.
4. **Step 3:** To clear it manually using the ACK ID, execute:
   ```bash
   gcloud pubsub subscriptions ack <SUB_NAME> --ack-ids=<ACK_ID>
   ```
   * *Result:* The message is permanently removed from the subscription queue.

---

### 8. Common Mistakes & Exam Traps

* **Exam Trap:** An administrator pulls a message from a subscription via `gcloud` to test an application, but forgets to acknowledge it. Ten seconds later, another test run pulls the exact same message. The administrator assumes Pub/Sub is broken.
  * **Correct Answer:** This is expected behavior due to the expiration of the **ACK deadline** without an explicit acknowledgment or `--auto-ack` flag.
  * **Reasoning:** Pub/Sub guarantees at-least-once delivery; unacknowledged messages are recycled back into the queue when their deadline passes.
* **Exam Trap:** Confusing the command syntax to list subscriptions attached to a *topic* versus listing all subscriptions in a project.
  * **Correct Answer:** `gcloud pubsub topics list-subscriptions <TOPIC_ID>` lists subscriptions for a specific topic, whereas `gcloud pubsub subscriptions list` lists all subscriptions project-wide.

---

### 9. Certification Practice Questions

#### Question 1
An engineer is testing a Pub/Sub workflow using the Google Cloud CLI (`gcloud`). They publish a message to a topic and run `gcloud pubsub subscriptions pull subscription-1`. A few minutes later, they run the exact same pull command again and notice the exact same message is returned. What is the cause of this behavior?

* A. The topic retention policy is set to infinite loop mode.
* B. The message was pulled without being acknowledged, and the ACK deadline expired, triggering message redelivery.
* C. The `--auto-ack` flag was enabled by default on the subscription resource.
* D. The message was automatically duplicated by the Pub/Sub global load balancer.

**Correct Answer:** B  
**Explanation:** When a message is pulled without an acknowledgment (and without `--auto-ack`), failing to acknowledge it before the ACK deadline expires causes Pub/Sub to redeliver the message.  
**Incorrect Answers:**  
* A: Infinite loop mode is not a Pub/Sub feature.  
* C: `--auto-ack` is not enabled by default on standard pull commands; it must be explicitly added as a flag.  
* D: Pub/Sub does not duplicate messages due to load balancers unless multiple subscriptions exist.  
* **Exam Takeaway:** Unacknowledged pulled messages are redelivered after the ACK deadline expires.

---

#### Question 2
Which `gcloud` command should an administrator execute to list all subscriptions attached to a specific topic named `sales-topic`?

* A. `gcloud pubsub subscriptions list --topic=sales-topic`
* B. `gcloud pubsub topics list-subscriptions sales-topic`
* C. `gcloud pubsub topics describe sales-topic --show-subscriptions`
* D. `gcloud pubsub subscriptions list-by-topic sales-topic`

**Correct Answer:** B  
**Explanation:** The correct command syntax to list all subscriptions bound to a specific topic is `gcloud pubsub topics list-subscriptions <TOPIC_ID>`.  
*Incorrect Answers:**  
* A, C, D: Invalid or incorrect command flags/subgroups for this specific operation.  
* **Exam Takeaway:** Memorize key `gcloud pubsub` syntax patterns, particularly `topics list-subscriptions`.

---

#### Question 3
How do you instruct the `gcloud pubsub subscriptions pull` command to automatically remove a pulled message from the subscription queue immediately upon retrieval during testing?

* A. Add the `--delete-on-read` flag.
* B. Add the `--auto-ack` flag.
* C. Add the `--purge` flag.
* D. Add the `--force-acknowledge` flag.

**Correct Answer:** B  
**Explanation:** The `--auto-ack` flag tells the `gcloud` tool to automatically send an acknowledgment back to Pub/Sub during a pull operation.  
*Incorrect Answers:**  
* A, C, D: These flags do not exist in the Pub/Sub CLI command set.  
* **Exam Takeaway:** Use `--auto-ack` during CLI testing to automatically clear pulled messages.

---

#### Question 4
An administrator wants to create a new Pub/Sub topic named `inventory-events` using the Google Cloud CLI. Which command is correct?

* A. `gcloud pubsub create topic inventory-events`
* B. `gcloud pubsub topics create inventory-events`
* C. `gcloud pubsub topic-add inventory-events`
* D. `gcloud pubsub topics new inventory-events`

**Correct Answer:** B  
*Explanation:* The correct command structure is `gcloud pubsub topics create <TOPIC_NAME>`.  
*Incorrect Answers:*  
* A, C, D: Incorrect command phrasing or subgroup ordering.  
* **Exam Takeaway:** `gcloud pubsub topics create` is the standard command for topic creation.

---

#### Question 5
What is the default message limit returned when executing a standard `gcloud pubsub subscriptions pull` command without specifying a limit flag?

* A. 10 messages
* B. 100 messages
* C. 1 message
* D. All available messages in the queue

**Correct Answer:** C  
**Explanation:** The default limit value for the `gcloud pubsub subscriptions pull` command is 1 message unless explicitly overridden with `--limit=<NUM>`.  
*Incorrect Answers:**  
* A, B, D: Incorrect default limits; pulling defaults to a single message for safety and controlled testing.  
* **Exam Takeaway:** Default CLI pull limit is 1 message.

---

#### Question 6
After pulling a message using `gcloud pubsub subscriptions pull sub-1` (without auto-ack), the output provides message text and an `ackId`. If the administrator wishes to manually acknowledge that specific message using its ID, which command should they run?

* A. `gcloud pubsub subscriptions ack sub-1 --ack-ids=<ACK_ID>`
* B. `gcloud pubsub topics acknowledge sub-1 --id=<ACK_ID>`
* C. `gcloud pubsub messages confirm --subscription=sub-1 --ack=<ACK_ID>`
* D. `gcloud pubsub subscriptions confirm-read sub-1 <ACK_ID>`

**Correct Answer:** A  
**Explanation:** The correct syntax for manual acknowledgment is `gcloud pubsub subscriptions ack <SUB_NAME> --ack-ids=<ACK_ID>`.  
*Incorrect Answers:**  
* B, C, D: Incorrect subcommand groups and flag names.  
* **Exam Takeaway:** Manual acknowledgment uses `gcloud pubsub subscriptions ack <SUB> --ack-ids=<ID>`.

---

#### Question 7
If an administrator runs `gcloud pubsub subscriptions list`, what does the output display?

* A. All subscriptions across the entire Google Cloud project.
* B. Only the subscriptions attached to the default topic.
* C. Only active push webhook endpoints.
* D. All topics currently provisioned in the project.

**Correct Answer:** A  
**Explanation:** `gcloud pubsub subscriptions list` lists all subscription resources configured within the current active project.  
*Incorrect Answers:**  
* B: It lists all subscriptions, not just those on a default topic.  
* D: Topics are listed via `gcloud pubsub topics list`.  
* **Exam Takeaway:** `subscriptions list` is project-wide.

---

#### Question 8
Which command is used to delete a Pub/Sub topic named `legacy-topic` via the CLI?

* A. `gcloud pubsub remove topic legacy-topic`
* B. `gcloud pubsub topics delete legacy-topic`
* C. `gcloud pubsub topics remove legacy-topic`
* D. `gcloud pubsub delete topics legacy-topic`

**Correct Answer:** B  
**Explanation:** The correct command syntax for topic deletion is `gcloud pubsub topics delete <TOPIC_NAME>`.  
*Incorrect Answers:*  
* A, C, D: Invalid syntax structures.  
* **Exam Takeaway:** Use `gcloud pubsub topics delete` to remove topics.

---

#### Question 9
When publishing a message to a topic using the CLI, how is the message payload string passed into the command?

* A. Using the `--payload` flag
* B. Using the `--text` flag
* C. Using the `--message` flag
* D. Using the `--data` flag

**Correct Answer:** C  
**Explanation:** The message text content is passed using the `--message="<CONTENT>"` flag in `gcloud pubsub topics publish`.  
*Incorrect Answers:**  
* A, B, D: Incorrect flags for standard Pub/Sub message publishing.  
* **Exam Takeaway:** `--message` is the correct flag for passing publication text strings in `gcloud`.

---

#### Question 10
Why might a developer use two separate subscriptions (`subscription-1` and `subscription-2`) attached to the same Pub/Sub topic when testing with `gcloud`?

* A. To verify that publishing a message triggers a fan-out behavior where both subscriptions receive identical copies of the message independently.
* B. To load balance incoming messages so that `subscription-1` receives half and `subscription-2` receives the other half.
* C. Because Google Cloud requires a minimum of two subscriptions per topic.
* D. To automatically enable Pub/Sub Lite zonal redundancy.

**Correct Answer:** A  
**Explanation:** Multiple subscriptions attached to a single topic demonstrate the fan-out pattern, where every message published is copied and delivered to each independent subscription queue.  
*Incorrect Answers:**  
* B: Separate subscriptions do not split messages; they duplicate messages. Splitting/load balancing occurs when multiple *clients* share a *single* subscription.  
* C, D: False requirements.  
* **Exam Takeaway:** Multiple subscriptions = Fan-out (duplicate delivery); Multiple clients on one subscription = Load balancing (split delivery).