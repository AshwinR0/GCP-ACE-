# Google Cloud Deployment Manager (Part 2) - Study Notes

---

## 1. Overview
This transcript continues exploring **Google Cloud Deployment Manager**, focusing on its internal mechanics, lifecycle behavior (such as automated rollbacks and dependency resolution), cost model, file structure (configurations vs. templates), and key terminology like deployments and manifests. 

Deployment Manager simplifies infrastructure management by allowing you to define multi-tier architectures in declarative YAML, Python, or Jinja2 files, automatically managing execution order, cleaning up resources upon failure, and providing automated configuration overviews.

---

## 2. ACE Exam Focus & Common Exam Traps
* **Exam Importance:** MEDIUM
* **High-Priority Topics:**
  * **Automated Rollback:** If a resource creation fails midway, Deployment Manager deletes already-created resources from that deployment batch.
  * **Dependency Management:** Automatically infers and sequences creation order (e.g., creating a VPC before a subnet, and a subnet before a database).
  * **Cost Model:** Deployment Manager itself is **free**; you only pay for the underlying Google Cloud resources you provision.
  * **Templates & Languages:** **Python** is the preferred and more powerful language for templates; **Jinja2** is only recommended for very simple logic.
  * **Manifests:** Read-only, automatically generated objects capturing the fully expanded resource list and configuration for auditing or troubleshooting.
* **Exam Trap to Avoid:** Thinking that Deployment Manager incurs an hourly service fee. It is entirely free to run; charges only stem from the deployed compute, storage, database, or network elements.

---

## 3. Detailed Concept Explanation

### Core Mechanics & Features
* **Automatic Dependency Resolution:** Deployment Manager reads your configuration, maps out the dependencies, and provisions items sequentially (e.g., VPC $\rightarrow$ Subnet $\rightarrow$ Database).
* **Automatic Rollbacks on Error:** If a script fails halfway through creation (e.g., invalid database parameters), Deployment Manager automatically rolls back the entire batch, deleting any partial elements (like the created VPC or subnet) so you can clean up cleanly and retry.
* **Pricing Structure:** 
  * *Deployment Manager Service:* Free.
  * *Provisioned Resources:* Standard billing rates apply (e.g., VM hours, persistent disk storage, database instances).
* **Cost Estimation:** Deployment Manager provides automated cost estimates for the script/configuration you are executing before or during deployment.

### Terminology Reference Guide
* **Configuration File:** A primary text file written in **YAML** (`.yaml`) containing the resource definitions for a single deployment.
* **Templates:** Reusable code blocks used to enforce organizational standards across multiple configurations (e.g., a standard enterprise database layout template).
  * *Python:* The preferred language for writing advanced, dynamic templates.
  * *Jinja2:* Supported, but recommended only for very simple scripts/templates.
* **Deployment:** A collection of GCP resources that are deployed, managed, and deleted together as a single entity using a configuration file.
* **Manifest:** A **read-only** object generated automatically by Deployment Manager during a deployment. It contains the fully expanded configuration list (including expanded templates) and serves as an audit/troubleshooting trail for what was deployed.

### Anatomy of a Simple Configuration File (Example)
A typical resource block inside a YAML configuration file to deploy a Compute Engine virtual machine:
```yaml
resources:
- name: my-vm-instance
  type: compute.v1.instance
  properties:
    zone: us-central1-a
    machineType: zones/us-central1-a/machineTypes/e2-medium
    disks:
    - boot: true
      autoDelete: true
      initializeParams:
        sourceImage: projects/debian-cloud/global/images/family/debian-11
```

---

## 4. Practical Setup & Implementation Guide
*Note: The transcript outlines concepts, file layouts, and snippet examples rather than a hands-on live console walkthrough. Below is the operational workflow derived from the text.*

### Prerequisites and Dependencies
* Google Cloud Project with the **Deployment Manager API** enabled.
* A text editor to create YAML configuration files and/or Python/Jinja2 template files.

### Step-by-Step Implementation Workflow
1. **Draft the Configuration:** Create a `.yaml` file outlining your resources (e.g., networks, VMs) and parameters (zones, machine types, image sources).
2. **(Optional) Create Templates:** If building reusable elements, write a `.py` (Python) or `.jinja` template file and reference it inside your configuration file.
3. **Execute Deployment via CLI:** Run the `gcloud` command to deploy the configuration file.
   ```bash
   gcloud deployment-manager deployments create <DEPLOYMENT_NAME> --config=<CONFIG_FILE_NAME>.yaml
   ```
4. **Verify and Troubleshoot:** Review the automatically generated **Manifest** via the Cloud Console or CLI if any errors or audits are needed.

---

## 5. Visual Representations

### Architecture: Automated Dependency Ordering & Rollback Mechanism

```text
Step 1: Dependency Order Execution
[Create VPC Network] -----> [Create Subnet] -----> [Create Database Instance]
                                                             |
                                                       (ERROR OCCURS!)
                                                             v
Step 2: Automated Rollback Triggered
[Delete Database] --------> [Delete Subnet] ------> [Delete VPC Network] 
(Ensures project is left clean without orphaned partial resources)
```

### Resource Hierarchy & Component Relationships

```text
+-------------------------------------------------------+
|                       Deployment                      |
|  (Manages a group of resources as a single unit)      |
+-------------------------------------------------------+
                           |
                           v  Generates automatically upon creation
+-------------------------------------------------------+
|                    Manifest Object                    |
|       (Read-only, fully expanded configuration)       |
+-------------------------------------------------------+
                           |
        +------------------+------------------+
        |                                     |
        v                                     v
+------------------+                 +------------------+
| Configuration    |                 | Template Files   |
| (YAML File)      |                 | (Python / Jinja) |
+------------------+                 +------------------+
```

---

## 6. Mental Models & Analogies

* **The Restaurant Kitchen Assembly Line Analogy:**
  * *Analogy:* Imagine a meal kit assembly line. The recipe card tells the kitchen staff the correct sequence: you must cook the rice *before* adding it to the bowl, and prep the vegetables *before* tossing them in the pan (dependencies). If a critical ingredient is rotten halfway through preparation, the chef halts everything, throws out the partial bowl, and cleans the station (automated rollback) so you can start fresh.
  * *GCP Mapping:* The recipe card is your **Configuration file / Template**, the assembly sequence is **Deployment Manager's dependency handling**, and throwing out a botched meal is the **automated rollback on error**.

---

## 7. Step-by-Step Workflows / Comparison Tables

### Comparison Table: Configuration File vs. Template vs. Manifest

| Feature | Configuration File (`.yaml`) | Template (`.py` or `.jinja`) | Manifest (`.yaml`) |
| :--- | :--- | :--- | :--- |
| **Primary Role** | Main entry point defining top-level resources for a deployment. | Reusable modular code snippet to enforce corporate standards. | Read-only audit log capturing the fully expanded layout of a deployment. |
| **Languages** | YAML | Python (preferred) or Jinja2 | YAML (auto-generated by system) |
| **User Interaction** | Created and edited manually by the user. | Created and edited manually by the user for reuse. | Generated automatically by Deployment Manager; viewed for troubleshooting. |

---

## 8. Common Mistakes & Exam Traps

* **Trap:** Believing that using Google Cloud Deployment Manager costs an hourly flat-rate or service subscription fee.
  * **Correct Concept:** Deployment Manager is entirely free. You only pay for the underlying infrastructure resources (like Compute Engine instances or Cloud SQL databases) created by the tool.
* **Trap:** Assuming that if a resource fails to build halfway through a deployment script, you have to manually find and delete the created items one by one.
  * **Correct Concept:** Deployment Manager features an automated rollback mechanism that cleans up already-instantiated parts of a failing deployment batch automatically.
* **Trap:** Choosing Jinja2 over Python for complex, enterprise-grade dynamic deployments.
  * **Correct Concept:** Python is the preferred and fully featured language for advanced templates; Jinja2 is recommended only for very simple scripts.

---

## 9. Certification Practice Questions

### Q1: You are writing a Deployment Manager configuration that creates a VPC network, a subnet inside that VPC, and a database inside that subnet. If the database creation step fails due to an invalid parameter, what action does Deployment Manager take by default?
* A) It leaves the VPC and subnet running, requiring you to manually delete them.
* B) It pauses the deployment indefinitely until you log in to click "Resume."
* C) It automatically rolls back the changes, deleting the subnet and VPC to keep your project clean.
* D) It automatically converts the failed database into a persistent disk instead.
* **Correct Answer:** C
* **Explanation:** Deployment Manager provides automated rollbacks on errors, meaning if any resource fails during creation, it tears down the previously created components in that batch.
* **Distractors:** A describes manual handling, which Deployment Manager prevents. B and D are fictitious behaviors.
* **Exam Takeaway:** Deployment Manager automatically rolls back resources upon a deployment failure.

---

### Q2: What is the pricing structure for Google Cloud Deployment Manager?
* A) Charged at $0.10 per deployment hour.
* B) Free to use; you only pay for the underlying resources that are provisioned.
* C) Flat-rate monthly enterprise subscription fee based on the number of developers.
* D) Free for up to 10 deployments, after which a per-resource fee applies.
* **Correct Answer:** B
* **Explanation:** Deployment Manager service itself does not cost money; charges only apply to the actual GCP infrastructure components provisioned by your scripts.
* **Distractors:** A, C, and D describe invented pricing models.
* **Exam Takeaway:** Deployment Manager is free; underlying resources cost money.

---

### Q3: Which programming language is recommended by Google as the preferred choice for writing dynamic, reusable Deployment Manager templates?
* A) Java
* B) Python
* C) Ruby
* D) C++
* **Correct Answer:** B
* **Explanation:** Python is the preferred and more robust language for building templates in Deployment Manager, while Jinja2 is reserved for simple scripts.
* **Distractors:** A, C, and D are not natively supported template languages for Deployment Manager.
* **Exam Takeaway:** Python is the preferred template language for Deployment Manager.

---

### Q4: What is a Deployment Manager manifest file?
* A) A writeable text file where you manually type out your project passwords.
* B) A read-only object automatically generated by Deployment Manager that contains the fully expanded resource list and configurations used in a deployment.
* C) An invoice statement showing the exact hourly cost of your deployment.
* D) A backup snapshot of your virtual machine disks.
* **Correct Answer:** B
* **Explanation:** Manifests are automatically generated, read-only objects detailing the complete expanded configuration of a deployment, which helps immensely with auditing and troubleshooting.
* **Distractors:** A, C, and D misrepresent the definition and purpose of a manifest.
* **Exam Takeaway:** Manifests are automatically generated, read-only expansion records used for troubleshooting.

---

### Q5: If your configuration file creates a Compute Engine instance and a persistent disk, how does Deployment Manager know which order to create them in?
* A) It flips a random coin for each resource.
* B) It analyzes references and dependencies declared within the configuration to sequence the steps correctly.
* C) It requires you to write a sequential shell script using bash loops.
* D) It creates everything simultaneously at the exact same millisecond, ignoring dependencies.
* **Correct Answer:** B
* **Explanation:** Deployment Manager parses configurations to evaluate resource dependencies and determines the correct chronological provisioning order.
* **Distractors:** A, C, and D are false; Deployment Manager handles dependencies natively.
* **Exam Takeaway:** Deployment Manager automatically resolves resource dependencies.

---

### Q6: When should you use Jinja2 templates instead of Python templates in Deployment Manager?
* A) For highly complex enterprise architectures requiring extensive programmatic logic.
* B) Only for very simple scripts and formatting requirements.
* C) When you want to execute containerized microservices.
* D) Jinja2 is deprecated and should never be used under any circumstances.
* **Correct Answer:** B
* **Explanation:** Jinja2 templates are supported by Deployment Manager but are explicitly recommended only for very simple use cases.
* **Distractors:** A describes Python's use case. C is unrelated. D is incorrect as Jinja2 is still supported.
* **Exam Takeaway:** Python = robust/preferred; Jinja2 = simple scripts.

---

### Q7: An administrator wants to check the fully expanded resource list of a past deployment to audit what specific configurations were applied. Where can they find this information?
* A) In the deployment's generated manifest file
* B) In the GCP billing export CSV
* C) In the project's default SSH public keys file
* D) In the Cloud SQL transaction logs
* **Correct Answer:** A
* **Explanation:** The manifest file contains the fully expanded list of all resources and properties included in a deployment, making it ideal for auditing and troubleshooting.
* **Distractors:** B, C, and D serve completely different logging, billing, or access functions.
* **Exam Takeaway:** Use manifests for inspection and troubleshooting of past deployments.

---

### Q8: Which file format is standard for writing the main configuration file in Google Cloud Deployment Manager?
* A) HTML
* B) YAML
* C) PDF
* D) SQL
* **Correct Answer:** B
* **Explanation:** Configuration files in Deployment Manager are standard YAML files (`.yaml`).
* **Distractors:** A, C, and D are entirely different file types.
* **Exam Takeaway:** Deployment Manager configurations use YAML.

---

### Q9: Can an enterprise use templates in Deployment Manager to enforce standard configurations across multiple different database deployments?
* A) No, every single configuration file must be written completely from scratch with no sharing allowed.
* B) Yes, by creating reusable templates that can be called across multiple configuration files to enforce consistency.
* C) Yes, but only by purchasing a separate Enterprise Governance add-on license.
* D) No, templates can only be used for virtual machines, not databases.
* **Correct Answer:** B
* **Explanation:** Templates exist specifically to enable reusable resource definitions, allowing teams to enforce strict standards across various deployments.
* **Distractors:** A, C, and D are incorrect limitations.
* **Exam Takeaway:** Templates enable reusability and standard configuration enforcement.

---

### Q10: What defines a "Deployment" in the context of Google Cloud Deployment Manager?
* A) A single virtual machine disk image stored in Cloud Storage.
* B) A collection of GCP resources created, managed, and deleted together using a single configuration file.
* C) A pricing tier that determines your monthly cloud discount.
* D) A network firewall rule that blocks external traffic.
* **Correct Answer:** B
* **Explanation:** A deployment represents the group of resources instantiated together and bound to a single configuration file lifecycle.
* **Distractors:** A, C, and D describe unrelated cloud entities.
* **Exam Takeaway:** A deployment represents a managed collection of resources tied to a single configuration.