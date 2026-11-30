# Google Cloud Professional Cloud Architect: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/google-cloud-professional-cloud-architect/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/google-cloud-professional-cloud-architect/

---

## Question 1

A global application needs a relational database with strong consistency and horizontal scaling across regions. Which service fits best?

- **A.** Cloud SQL
- **B.** Spanner
- **C.** Memorystore
- **D.** Cloud Storage

<details>
<summary>Show answer</summary>

**Answer: B.** Bigtable is NoSQL and not relational.

- A: Cloud SQL is regional and scales vertically.
- B: Correct. Spanner offers global scale with strong consistency.
- C: Memorystore is an in-memory cache.
- D: Cloud Storage is object storage.

</details>

## Question 2

A team wants to run stateless containers that scale to zero when idle, without managing clusters. What should they use?

- **A.** Cloud Run
- **B.** Compute Engine managed instance groups
- **C.** GKE Standard
- **D.** Bare Metal Solution

<details>
<summary>Show answer</summary>

**Answer: A.** GKE Autopilot is an option when Kubernetes features are needed.

- A: Correct. Cloud Run is serverless for containers and scales to zero.
- B: These require managing VMs.
- C: Standard clusters require node management.
- D: This is for specialized workloads.

</details>

## Question 3

A company wants to move VMs to Google Cloud quickly with minimal changes, then modernize later. Which migration approach fits first?

- **A.** Rewrite all applications as microservices before moving
- **B.** Retire all applications
- **C.** Lift and shift (rehost) to Compute Engine
- **D.** Buy new on-premises hardware

<details>
<summary>Show answer</summary>

**Answer: C.** Migrate to Virtual Machines can support rehosting.

- A: This delays migration.
- B: Retiring needed apps is not migration.
- C: Correct. Rehosting moves workloads with minimal change.
- D: This is not migration to the cloud.

</details>

## Question 4

Several projects owned by different teams must use a common, centrally managed VPC network. What should be used?

- **A.** Separate VPCs with public IPs
- **B.** VPN between every project
- **C.** Cloud CDN
- **D.** Shared VPC

<details>
<summary>Show answer</summary>

**Answer: D.** Network admins manage the host project; teams deploy in service projects.

- A: This lacks central control.
- B: This is complex.
- C: CDN caches content.
- D: Correct. Shared VPC lets a host project share networks with service projects.

</details>

## Question 5

Logs must be kept for seven years at the lowest cost and are rarely accessed. Which Cloud Storage class fits best?

- **A.** Archive storage
- **B.** Standard storage
- **C.** Nearline for daily access
- **D.** Local SSD

<details>
<summary>Show answer</summary>

**Answer: A.** Bucket lock with retention policies can enforce retention.

- A: Correct. Archive is lowest cost for rarely accessed data.
- B: Standard is for frequently accessed data.
- C: Nearline is for roughly monthly access.
- D: Local SSD is ephemeral.

</details>

## Question 6

An application on Compute Engine needs access to Cloud Storage. What is the recommended way to authenticate?

- **A.** Store a user's password in the code
- **B.** Use a dedicated service account with least-privilege roles attached to the VM
- **C.** Make the bucket public
- **D.** Download a service account key and commit it to Git

<details>
<summary>Show answer</summary>

**Answer: B.** Avoid service account keys where possible.

- A: This is insecure.
- B: Correct. Service accounts provide workload identity without stored keys.
- C: This exposes data.
- D: Keys in repositories can leak.

</details>

## Question 7

Regulations require that resources are only created in EU regions across the whole organization. What should be configured?

- **A.** A naming convention
- **B.** A monthly manual audit
- **C.** An organization policy restricting resource locations
- **D.** Cloud CDN

<details>
<summary>Show answer</summary>

**Answer: C.** Apply at the organization or folder level.

- A: Names do not enforce location.
- B: This is detective and slow.
- C: Correct. Organization policies enforce constraints across projects.
- D: CDN does not restrict locations.

</details>

## Question 8

A batch workload can tolerate interruptions and must run at the lowest cost. Which compute option fits best?

- **A.** Spot VMs
- **B.** Sole-tenant nodes
- **C.** Committed use for unpredictable short jobs
- **D.** Larger standard VMs

<details>
<summary>Show answer</summary>

**Answer: A.** Design jobs to checkpoint progress.

- A: Correct. Spot VMs are much cheaper and suitable for fault-tolerant workloads.
- B: These cost more.
- C: Commitments fit steady usage.
- D: These cost more.

</details>

## Question 9

Management wants to understand and attribute cloud costs by team. What should the architect recommend?

- **A.** Use one project for everything without labels
- **B.** Turn off billing
- **C.** Delete unused projects only
- **D.** Structure projects by team, apply labels and export billing data to BigQuery for analysis

<details>
<summary>Show answer</summary>

**Answer: D.** Budgets and alerts help control spending.

- A: This hides attribution.
- B: This is impossible.
- C: This does not attribute costs.
- D: Correct. This enables cost attribution and reporting.

</details>

## Question 10

A team wants to manage Google Cloud infrastructure as code with review and repeatable deployments. What fits best?

- **A.** Manual console changes
- **B.** Terraform with code review and a CI/CD pipeline
- **C.** Screenshots of configuration
- **D.** Spreadsheets of settings

<details>
<summary>Show answer</summary>

**Answer: B.** Store state securely, for example in a Cloud Storage backend.

- A: These are not repeatable.
- B: Correct. IaC with reviews provides repeatability and control.
- C: These do not deploy anything.
- D: These are not executable.

</details>

## Question 11

An SRE team wants to balance reliability and release speed for a service. What should it define?

- **A.** No metrics, to keep it simple
- **B.** Unlimited releases regardless of failures
- **C.** Service level objectives with an error budget
- **D.** Daily full outages for testing

<details>
<summary>Show answer</summary>

**Answer: C.** When the error budget is exhausted, focus shifts to reliability work.

- A: Without metrics there is no objective basis.
- B: This ignores reliability.
- C: Correct. Error budgets govern how much unreliability is acceptable.
- D: This harms users.

</details>

## Question 12

Which service collects metrics, logs and alerts for Google Cloud resources?

- **A.** Cloud Build
- **B.** Artifact Registry
- **C.** Cloud Armor
- **D.** Google Cloud Observability (Cloud Monitoring and Cloud Logging)

<details>
<summary>Show answer</summary>

**Answer: D.** Uptime checks and alerting policies support operations.

- A: Cloud Build runs builds.
- B: This stores artifacts.
- C: Cloud Armor protects applications.
- D: Correct. It provides monitoring, logging and alerting.

</details>

