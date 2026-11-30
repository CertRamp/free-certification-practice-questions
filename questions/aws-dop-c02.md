# AWS Certified DevOps Engineer - Professional: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/aws-dop-c02/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/aws-dop-c02/

---

## Question 1

A team deploys to an Auto Scaling group behind an ALB and needs zero downtime with instant rollback by switching traffic back. Which strategy fits best?

- **A.** In-place deployment on all instances at once
- **B.** Blue/green deployment with a new environment and traffic switch at the load balancer
- **C.** Manual SSH updates
- **D.** Deleting the Auto Scaling group before deploying

<details>
<summary>Show answer</summary>

**Answer: B.** CodeDeploy supports blue/green for EC2 and ECS.

- A: This causes downtime and slow rollback.
- B: Correct. Blue/green keeps the old environment for instant rollback.
- C: This is error-prone and slow.
- D: This causes downtime.

</details>

## Question 2

A pipeline should stop if integration tests fail in the staging stage. How should this be implemented in CodePipeline?

- **A.** Ask testers to email results
- **B.** Run tests weekly outside the pipeline
- **C.** Add a test action, for example with CodeBuild, in the staging stage before the production stage
- **D.** Add tests only in production

<details>
<summary>Show answer</summary>

**Answer: C.** Manual approval actions can add a human gate if required.

- A: This is manual and slow.
- B: Failures would not block deployments.
- C: Correct. A failing action stops the pipeline.
- D: Users would see failures.

</details>

## Question 3

Where should a team store versioned Docker images built by its pipeline for deployment to ECS?

- **A.** Amazon S3 Glacier
- **B.** An EC2 instance's local disk
- **C.** Amazon ECR
- **D.** AWS CloudTrail

<details>
<summary>Show answer</summary>

**Answer: C.** Lifecycle policies can remove old images.

- A: Glacier is archival storage.
- B: Local disks are not durable registries.
- C: Correct. ECR is a managed container registry with image scanning.
- D: CloudTrail logs API calls.

</details>

## Question 4

A company must deploy the same baseline CloudFormation template to all accounts in an organization, including new accounts. What is the most efficient solution?

- **A.** Log in to each account and deploy manually
- **B.** Email the template to account owners
- **C.** Use a single stack in the management account only
- **D.** CloudFormation StackSets with service-managed permissions and automatic deployment

<details>
<summary>Show answer</summary>

**Answer: D.** Target organizational units to control scope.

- A: This does not scale.
- B: This is unreliable.
- C: This does not deploy to other accounts.
- D: Correct. StackSets deploy across accounts and to new accounts automatically.

</details>

## Question 5

A team wants to detect when resources deployed by CloudFormation have been changed manually. What should it use?

- **A.** CloudFormation drift detection
- **B.** AWS Budgets
- **C.** Amazon Macie
- **D.** Route 53 health checks

<details>
<summary>Show answer</summary>

**Answer: A.** AWS Config can also track configuration changes continuously.

- A: Correct. Drift detection compares actual configuration with the template.
- B: Budgets track costs.
- C: Macie finds sensitive data.
- D: These check endpoint health.

</details>

## Question 6

A critical application must recover in another Region within minutes with minimal data loss. Which approach fits?

- **A.** Backup and restore from weekly snapshots
- **B.** Warm standby or active-active with continuous data replication to the second Region
- **C.** Single-AZ deployment
- **D.** Manual rebuild from documentation

<details>
<summary>Show answer</summary>

**Answer: B.** Route 53 failover routing can redirect traffic.

- A: Recovery would be slow and lose up to a week of data.
- B: Correct. These strategies meet low RTO and RPO.
- C: This provides no regional recovery.
- D: This is slow.

</details>

## Question 7

An application on ECS needs to scale with the number of messages waiting in an SQS queue. What should be configured?

- **A.** A fixed number of tasks
- **B.** Manual scaling by the on-call engineer
- **C.** Application Auto Scaling for the ECS service based on a queue backlog metric
- **D.** Larger instance types only

<details>
<summary>Show answer</summary>

**Answer: C.** A custom metric of backlog per task often works better than raw queue depth.

- A: This does not scale.
- B: This is slow.
- C: Correct. Scaling on backlog per task matches workload.
- D: This does not scale task count.

</details>

## Question 8

Logs from many accounts must be collected centrally for analysis and long-term retention. What is a suitable approach?

- **A.** Keep logs only on each instance
- **B.** Email logs daily
- **C.** Disable logging to save costs
- **D.** Send CloudWatch Logs from all accounts to a central logging account, for example with subscription filters and Kinesis Data Firehose to S3

<details>
<summary>Show answer</summary>

**Answer: D.** S3 lifecycle policies can move old logs to cheaper storage.

- A: Local logs are lost and hard to analyze.
- B: This does not scale.
- C: This removes visibility.
- D: Correct. Central aggregation supports analysis and retention.

</details>

## Question 9

Which CloudWatch feature extracts numeric metrics from log data, such as counting ERROR entries?

- **A.** Metric filters
- **B.** CloudWatch Synthetics
- **C.** Service Quotas
- **D.** AWS Artifact

<details>
<summary>Show answer</summary>

**Answer: A.** Alarms on these metrics can trigger notifications or automation.

- A: Correct. Metric filters turn log patterns into metrics.
- B: Synthetics runs canary scripts.
- C: This manages limits.
- D: Artifact provides compliance reports.

</details>

## Question 10

When GuardDuty reports a compromised EC2 instance, the instance should be isolated automatically. What is the most efficient design?

- **A.** An EventBridge rule for the GuardDuty finding that triggers automation to replace the instance's security group with an isolation group
- **B.** A weekly review of findings
- **C.** Terminate all instances in the account
- **D.** Disable GuardDuty

<details>
<summary>Show answer</summary>

**Answer: A.** Snapshot volumes first to preserve forensic evidence.

- A: Correct. Event-driven automation responds immediately.
- B: This is too slow.
- C: This is disproportionate.
- D: This removes detection.

</details>

## Question 11

A company must prevent any account in its organization from disabling CloudTrail. What is the strongest control?

- **A.** An IAM policy in each account
- **B.** A service control policy denying CloudTrail stop and delete actions
- **C.** A reminder in the wiki
- **D.** A CloudWatch dashboard

<details>
<summary>Show answer</summary>

**Answer: B.** An organization trail adds central logging.

- A: Account admins could change it.
- B: Correct. SCPs set guardrails that account admins cannot override.
- C: Documentation does not enforce.
- D: Dashboards only display data.

</details>

## Question 12

Database credentials used by a pipeline and applications must be rotated automatically and never stored in source code. What fits best?

- **A.** Environment variables committed in the repository
- **B.** A shared spreadsheet
- **C.** Hard-coded values in the build spec
- **D.** AWS Secrets Manager with rotation, referenced at runtime and in the pipeline

<details>
<summary>Show answer</summary>

**Answer: D.** IAM policies limit which roles can read each secret.

- A: Secrets would be in source control.
- B: This is insecure.
- C: Build specs are in source control.
- D: Correct. Secrets Manager stores and rotates secrets securely.

</details>

