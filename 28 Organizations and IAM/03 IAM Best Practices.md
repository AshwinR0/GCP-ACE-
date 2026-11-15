# GCP Associate Cloud Engineer (ACE) Study Notes

## Chapter: Identity and Access Management (IAM) Best Practices

---

### 1. Overview
Google Cloud Identity and Access Management (IAM) best practices define the security standards, organizational patterns, and operational guidelines required to secure a cloud environment safely. 

As teams scale and cloud infrastructure grows, managing individual permissions haphazardly introduces massive security vulnerabilities. Implementing structured principles—such as the **Principle of Least Privilege**, **Separation of Duties**, **Group-Based Management**, and **Service Account Isolation**—prevents unauthorized access, minimizes the blast radius of compromised credentials, and ensures regulatory compliance.

---

### 2. ACE Exam Focus & Common Exam Traps

- **Exam Importance:** **HIGH**
- **Core Concepts:**
  - **Principle of Least Privilege (PoLP):** Granting users and services *only* the absolute minimum permissions required to perform their specific tasks.
  - **Avoid Basic Roles in Production:** Basic roles (**Owner**, **Editor**, **Viewer**) are too broad and violate PoLP. Predefined roles or custom roles should be used instead.
  - **Service Account Best Practices:** 
    - Never share a single common service account across multiple applications.
    - Attach dedicated service accounts scoped strictly to individual applications or VMs.
  - **Separation of Duties (SoD):** Splitting critical or sensitive workflows across multiple people or roles (e.g., App Engine Deployer versus App Engine Service Admin) to prevent unilateral malicious actions or major mistakes.
  - **Group-Based Management:** Binding IAM roles to Google Groups rather than individual user accounts to simplify onboarding and offboarding.
  - **Monitoring and Auditing:** Regularly reviewing Cloud Audit Logs to track IAM policy modifications and service account key usage.
- **Common Exam Traps:**
  - *Trap:* Assigning the **Editor** role to a developer "to make things easier so they don't run into permission issues." *Correction:* This violates PoLP; scenario-based questions will mark Editor/Owner as incorrect for scoped developer tasks.
  - *Trap:* Using the default Compute Engine service account for all virtual machines regardless of what they need to access. *Correction:* Best practice dictates creating tailored, application-specific service accounts.

---

### 3. Detailed Concept Explanation

#### A. Principle of Least Privilege (PoLP) & Role Selection
- **Definition:** Users, applications, and service accounts should only have permissions required to complete their current function and nothing more.
- **Role Hierarchy Strategy:**
  1. **Basic / Primitive Roles (`Owner`, `Editor`, `Viewer`):** Broad, project-wide legacy roles. Avoid in production because an Editor can modify billing, manage all services, and change IAM policies.
  2. **Predefined Roles:** Fine-grained roles managed by Google (e.g., `roles/storage.objectViewer`) that target specific services. Recommended for standard operational needs.
  3. **Custom Roles:** User-defined roles created by combining a precise bundle of specific permissions when neither basic nor predefined roles fit.

#### B. Service Account Security and Isolation
- **Service Accounts:** Special Google accounts used by applications, virtual machine instances, or automated workloads (rather than human users) to make authorized API calls.
- **Isolation Rules:**
  - Never use a single "catch-all" service account for multiple apps. If an attacker compromises that service account, *all* connected applications are compromised.
  - Match service account permissions precisely to what the workload requires (e.g., if a VM only needs to read from a specific Cloud Storage bucket, give it `roles/storage.objectViewer` only on that bucket, not project-wide ownership).

#### C. Separation of Duties (SoD)
- **Concept:** Dividing high-risk or sensitive steps among multiple independent roles or individuals so that one person cannot execute a complete critical action end-to-end alone.
- **Classic GCP Example (App Engine):**
  - **App Engine Deployer (`roles/appengine.deployer`):** Can upload and deploy a new version of an app, but *cannot* route user traffic to it.
  - **App Engine Service Admin (`roles/appengine.serviceAdmin`):** Can shift and migrate traffic between app versions, but *cannot* deploy new versions.
  - *Result:* Releasing a code update to live users safely requires cooperation between two distinct roles/people.

#### D. Group-Based User Management
- **Anti-Pattern:** Assigning roles directly to individual user emails (e.g., `developer1@company.com`, `developer2@company.com`). When staff changes occur, managing permissions individually leads to stale access loops.
- **Best Practice:** Create a Google Group (e.g., `app-developers@company.com`), bind the required predefined roles to that group, and add or remove user memberships inside the group identity provider.

#### E. Continuous Monitoring & Auditing
- **Cloud Audit Logs:** Keep track of *who did what, where, and when*.
- Focus on auditing changes to IAM policy structures (to catch unexpected permission escalations) and monitoring service account key creations or usages.
- Archive logs long-term into Cloud Storage buckets for compliance mandates.

---

### 4. Practical Setup & Implementation Guide

*Note: The transcript covers conceptual IAM best practices rather than a single linear console walkthrough. Below is the standard administrative implementation pattern for group-based IAM and least-privilege scoping.*

#### A. Implementing Group-Based IAM Assignment via `gcloud`
1. **Assign a Predefined Role to a Google Group:**
   ```bash
   gcloud projects add-iam-policy-binding my-project-id \
       --member="group:app-developers@example.com" \
       --role="roles/storage.objectViewer"
   ```
   *Explanation:* This command binds the `Storage Object Viewer` predefined role to an entire group rather than an individual user account.

#### B. Creating a Dedicated, Scoped Service Account
1. **Create the service account:**
   ```bash
   gcloud iam service-accounts create my-app-sa \
       --display-name="Custom Service Account for My App"
   ```
2. **Grant least-privilege permissions to the service account on a specific resource (e.g., a storage bucket):**
   ```bash
   gsutil iam ch serviceAccount:my-app-sa@my-project-id.iam.gserviceaccount.com:objectViewer gs://my-target-bucket
   ```

---

### 5. Visual Representations

#### Group-Based vs. Direct IAM Assignment Pattern
```text
[Inefficient: Direct User Binding]
User 1 (Dev) --\
User 2 (Dev) ----+--> [Assigned Project IAM Role Directly] (Hard to manage on turnover)
User 3 (Dev) --/

[Recommended: Group-Based Binding]
User 1 (Dev) \
User 2 (Dev) --> [Google Group: app-devs@company.com] ---> [Assigned Project IAM Role once]
User 3 (Dev) /
```

#### Separation of Duties Workflow (App Engine)
```text
+-----------------------+                   +-----------------------+
| App Engine Deployer   |                   |App Engine Service Admin|
| (Deploys new code)    |                   | (Shifts traffic live) |
+-----------------------+                   +-----------------------+
            |                                           |
            +-------------------+-----------------------+
                                |
                                v
                +-------------------------------+
                | Safe, Verified Production App |
                | Deployment Update Completed   |
                +-------------------------------+
```

---

### 6. Mental Models & Analogies

- **Analogy: Hotel Room Master Keys vs. Electronic Keycards**
  - **Basic Roles (Owner/Editor):** Equivalent to handing a physical **master key** that opens every single room, safe, and back office in the entire hotel to every temporary contractor. Highly insecure.
  - **Principle of Least Privilege / Predefined Roles:** Equivalent to giving a maintenance contractor an **electronic keycard** programmed *only* to open Room 304 between 9 AM and 5 PM.
  - **Separation of Duties:** Equivalent to a bank vault security system requiring **two separate keys held by two different people** simultaneously to unlock the vault door, ensuring no single rogue employee can steal the contents alone.

---

### 7. Step-by-Step Workflows / Comparison Tables

#### Comparison Table: IAM Role Types

| Role Type | Scope / Granularity | Security Risk Level | Recommended Use Case |
| :--- | :--- | :--- | :--- |
| **Basic (Primitive) Roles** (`Owner`, `Editor`, `Viewer`) | Broad, project-wide permissions spanning all GCP services | **High** | Avoid completely in production environments; use only for personal sandbox test projects. |
| **Predefined Roles** | Service-specific roles managed by Google (e.g., `roles/compute.instanceAdmin`) | **Low to Medium** | Standard enterprise choice for operational tasks and team permissions. |
| **Custom Roles** | User-defined custom collection of specific granular permissions | **Lowest (when properly scoped)** | Use when predefined roles are too broad and violate strict least-privilege requirements. |

---

### 8. Common Mistakes & Exam Traps

- **Mistake:** Granting a developer the `Editor` role because they complained about getting "Permission Denied" errors when trying to test an experimental feature.
  - *Correction:* Troubleshoot the exact missing permission and grant a targeted predefined role instead of elevating them to Editor.
- **Exam Trap Scenario:** A security auditor notes that multiple distinct backend microservices running across different virtual machines are sharing a single common service account with broad project access. What recommendation should be made?
  - *Correct Answer:* Create isolated, dedicated service accounts for each microservice and limit their permissions to only what each individual app requires.
  - *Why other options fail:* Retaining a common service account bypasses service isolation and violates least-privilege tracking.

---

### 9. Certification Practice Questions

#### Q1: An administrator wants to provide a team of developers with access to view Cloud Storage buckets without granting them permission to modify project settings or delete resources. Which type of role should the administrator assign?
- A) Basic Owner role
- B) Basic Editor role
- C) Predefined Storage Viewer role
- D) Project Creator role
- **Correct Answer:** C
- **Explanation:** Predefined roles (`roles/storage.objectViewer` or similar) target specific services with exact operational permissions, adhering to the principle of least privilege.
- **Distractors:** Owner and Editor are basic roles that provide broad, excessive permissions across the entire project. Project Creator creates projects, not storage views.
- **Exam Takeaway:** Use predefined service-specific roles instead of basic roles to enforce least privilege.

#### Q2: A company is onboarding 50 new software engineers. Instead of adding each user individually to project IAM policies, what is the recommended best practice?
- A) Share a single personal login account among all 50 engineers.
- B) Create a Google Group, assign the required IAM roles to that group, and add the engineers to the group.
- C) Promote all 50 engineers to Project Owners.
- D) Disable IAM protection for the project.
- **Correct Answer:** B
- **Explanation:** Managing user access through Google Groups simplifies provisioning and deprovisioning; when users join or leave, you modify group membership rather than rewriting project IAM policies.
- **Distractors:** Sharing accounts violates security auditing. Promoting to Owners or disabling IAM creates massive security vulnerabilities.
- **Exam Takeaway:** Always use Google Groups for scalable, manageable user access control.

#### Q3: Two distinct backend microservices run on separate Compute Engine instances. Currently, both instances utilize the exact same default service account, which has broad read/write access across multiple unrelated cloud databases. What security principle is being violated?
- A) Data residency compliance
- B) The Principle of Least Privilege and Service Account Isolation
- C) Network load balancing parity
- D) Resource hierarchy inheritance rules
- **Correct Answer:** B
- **Explanation:** Sharing a common service account across independent workloads violates least privilege and service isolation, exposing apps to unnecessary cross-contamination risks.
- **Distractors:** Data residency, load balancing, and resource hierarchies do not address service account access scoping.
- **Exam Takeaway:** Isolate workloads by assigning dedicated, single-purpose service accounts to individual applications.

#### Q4: A developer successfully uploads a new version of a web application to App Engine, but lacks the permissions required to route live user traffic to that newly deployed version. Another administrator must shift the traffic. What security concept does this workflow demonstrate?
- A) Horizontal scaling
- B) Separation of Duties
- C) Infrastructure as Code
- D) Principle of Least Privilege delegation
- **Correct Answer:** B
- **Explanation:** Separation of duties divides sensitive tasks across multiple roles or people (e.g., App Engine Deployer versus Service Admin) so no single individual holds unilateral control over production changes.
- **Distractors:** Horizontal scaling deals with VM instance counts; IaC deals with automation scripts.
- **Exam Takeaway:** Splitting critical tasks across independent roles represents separation of duties.

#### Q5: Why are basic roles (`Owner`, `Editor`, `Viewer`) strongly discouraged for production workloads in Google Cloud?
- A) They are significantly more expensive than predefined roles.
- B) They provide excessively broad permissions that violate the principle of least privilege.
- C) They cannot be applied to Google Groups.
- D) They automatically expire after 30 days.
- **Correct Answer:** B
- **Explanation:** Basic roles grant project-wide privileges across almost all services, exposing environments to severe security risks if an account is compromised.
- **Distractors:** Basic roles do not cost extra, can be assigned to groups, and do not expire automatically.
- **Exam Takeaway:** Avoid basic roles in production because they grant overly broad permissions.

#### Q6: An auditor requires proof that no unauthorized users have tampered with IAM policies over the past year. Where should the cloud administrator look to find a historical record of IAM policy mutations?
- A) Cloud Billing logs
- B) Cloud Audit Logs
- C) Virtual Machine serial console outputs
- D) VPC Flow Logs
- **Correct Answer:** B
- **Explanation:** Cloud Audit Logs record administrative activities, including changes made to IAM policies, providing traceability for security reviews.
- **Distractors:** Billing logs track costs; serial console tracks boot sequences; VPC flows track network traffic packets.
- **Exam Takeaway:** Use Cloud Audit Logs to track IAM policy changes and administrative tracking.

#### Q7: A security engineer wants to ensure that critical IAM audit logs are kept indefinitely for long-term legal compliance and analysis. What is a recommended best practice for these logs?
- A) Delete them weekly to save storage space.
- B) Stream or export the Cloud Audit Logs into a secure Cloud Storage bucket for long-term retention.
- C) Print physical paper copies of the log files.
- D) Route them exclusively to temporary local instance memory.
- **Correct Answer:** B
- **Explanation:** Archiving Cloud Audit Logs into Cloud Storage buckets ensures long-term persistence and compliance retention.
- **Distractors:** Deleting logs destroys compliance records; printing paper is impractical; local instance memory is ephemeral.
- **Exam Takeaway:** Archive audit logs to Cloud Storage for long-term compliance retention.

#### Q8: When defining a custom IAM role, what is the primary prerequisite before permissions can be bundled together?
- A) The user must have a Basic Owner role.
- B) The permissions must belong to the same cloud resource project.
- C) The permissions selected must be valid, existing GCP permissions supported by the IAM system.
- D) The custom role must be assigned directly to an Organization node before project use.
- **Correct Answer:** C
- **Explanation:** Custom roles require valid, system-supported granular permissions combined together to meet exact requirements.
- **Distractors:** Basic Owner is not required; custom roles can be created at project or organization levels depending on administrative scope.
- **Exam Takeaway:** Custom roles combine specific valid permissions to fit specialized least-privilege use cases.

#### Q9: Which App Engine role allows a user to deploy a new version of code, but explicitly prevents them from shifting live production traffic to that version?
- A) App Engine Service Admin
- B) App Engine Deployer
- C) Project Editor
- D) App Engine Administrator
- **Correct Answer:** B
- **Explanation:** The App Engine Deployer role grants permissions to upload code versions without granting traffic migration capabilities.
- **Distractors:** Service Admin can shift traffic; Administrator has full control over both deployment and traffic.
- **Exam Takeaway:** Know the distinction between App Engine Deployer and Service Admin roles for separation of duties.

#### Q10: If an organization needs to follow best practices for service account key management, what action should administrators take regularly?
- A) Hardcode service account keys directly into public application source code repositories.
- B) Monitor service account key creation and usage via audit logs, and rotate keys periodically.
- C) Share a single service account key across all company employees.
- D) Never use service accounts; instead, use personal user passwords for automated scripts.
- **Correct Answer:** B
- **Explanation:** Monitoring key usage via audit logs and periodically rotating service account keys mitigates credential compromise risks.
- **Distractors:** Hardcoding keys or sharing keys publicly are severe security violations. Automated scripts require service accounts, not user passwords.
- **Exam Takeaway:** Audit, rotate, and securely manage service account keys to protect workloads.