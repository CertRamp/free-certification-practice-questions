# AWS Certified Security - Specialty: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/aws-scs-c03/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/aws-scs-c03/

---

## Question 1

A company wants a central view of security findings from GuardDuty, Inspector and Macie across all accounts, checked against best-practice standards. What should it use?

- **A.** AWS Security Hub with a delegated administrator account
- **B.** Amazon CloudFront
- **C.** AWS Cost Explorer
- **D.** Amazon SQS

<details>
<summary>Show answer</summary>

**Answer: A.** Cross-Region aggregation can centralize findings further.

- A: Correct. Security Hub aggregates findings and runs standards checks.
- B: CloudFront delivers content.
- C: Cost Explorer shows costs.
- D: SQS is a message queue.

</details>

## Question 2

CloudTrail log files must be protected so that tampering can be detected. What should be enabled?

- **A.** S3 Transfer Acceleration
- **B.** Route 53 query logging
- **C.** CloudWatch detailed monitoring
- **D.** CloudTrail log file integrity validation

<details>
<summary>Show answer</summary>

**Answer: D.** Store logs in a separate, locked-down logging account.

- A: This speeds up uploads.
- B: This logs DNS queries.
- C: This is for metrics.
- D: Correct. Digest files let you verify logs were not changed.

</details>

## Question 3

An IAM access key has been exposed publicly. What should be done first?

- **A.** Delete the CloudTrail logs
- **B.** Wait to see if it is used
- **C.** Deactivate or delete the exposed key and rotate credentials
- **D.** Make the S3 buckets public

<details>
<summary>Show answer</summary>

**Answer: C.** Review CloudTrail for actions taken with the key.

- A: Logs are needed for investigation.
- B: Waiting increases damage.
- C: Correct. Stop further misuse first, then investigate activity.
- D: This increases exposure.

</details>

## Question 4

Before terminating a compromised EC2 instance, what should the team do to support forensics?

- **A.** Nothing, terminate it immediately
- **B.** Change the instance type
- **C.** Disable CloudTrail
- **D.** Isolate the instance and capture EBS snapshots and memory if possible

<details>
<summary>Show answer</summary>

**Answer: D.** Tag the instance and restrict access to the evidence.

- A: Evidence would be lost.
- B: This does not preserve evidence.
- C: This removes audit data.
- D: Correct. Preserve evidence while containing the threat.

</details>

## Question 5

A public web application must be protected against SQL injection and common web exploits. What should be deployed?

- **A.** AWS WAF with managed rule groups on the ALB or CloudFront
- **B.** AWS Backup
- **C.** Amazon Inspector only
- **D.** A larger instance

<details>
<summary>Show answer</summary>

**Answer: A.** Shield Advanced adds enhanced DDoS protection.

- A: Correct. WAF filters malicious HTTP requests.
- B: Backup does not block attacks.
- C: Inspector finds vulnerabilities but does not filter traffic.
- D: Size does not block attacks.

</details>

## Question 6

Administrators need shell access to EC2 instances without opening inbound SSH ports or managing keys. What fits best?

- **A.** Open port 22 to 0.0.0.0/0
- **B.** AWS Systems Manager Session Manager
- **C.** Share a key pair among admins
- **D.** Disable security groups

<details>
<summary>Show answer</summary>

**Answer: B.** Session activity can be logged to CloudWatch Logs or S3.

- A: This exposes instances.
- B: Correct. Session Manager provides audited access without inbound ports.
- C: This weakens accountability.
- D: This is unsafe.

</details>

## Question 7

An IAM policy allows s3:* on a bucket, but an SCP for the account denies s3:DeleteObject. Can users delete objects?

- **A.** Yes, because the IAM policy allows it
- **B.** Yes, if they use the console
- **C.** No, because the explicit deny in the SCP overrides the allow
- **D.** Only the root user of a member account can bypass the SCP

<details>
<summary>Show answer</summary>

**Answer: C.** SCPs set maximum permissions; they never grant access.

- A: An explicit deny in an SCP applies.
- B: The interface does not matter.
- C: Correct. Explicit deny always wins.
- D: SCPs also apply to the root user of member accounts.

</details>

## Question 8

A company wants developers to create IAM roles for their applications but never grant more permissions than a defined maximum. What should be used?

- **A.** Give developers AdministratorAccess
- **B.** Share the root user
- **C.** Disable IAM
- **D.** Permissions boundaries that developers must attach to roles they create

<details>
<summary>Show answer</summary>

**Answer: D.** Enforce with a condition requiring the boundary on iam:CreateRole.

- A: This gives unlimited permissions.
- B: Never share root.
- C: This is impossible and unsafe.
- D: Correct. Boundaries cap the effective permissions.

</details>

## Question 9

Data in S3 must be encrypted with a key whose use is logged and controlled by the company, with the ability to disable the key. What fits best?

- **A.** SSE-KMS with a customer managed key
- **B.** No encryption
- **C.** Client-side encoding with Base64
- **D.** SSE-S3 only

<details>
<summary>Show answer</summary>

**Answer: A.** S3 Bucket Keys can reduce KMS request costs.

- A: Correct. Customer managed keys give control and CloudTrail logging of key use.
- B: This fails the requirement.
- C: Encoding is not encryption.
- D: SSE-S3 keys are not managed by the customer.

</details>

## Question 10

Which service discovers sensitive data such as personal information in S3 buckets?

- **A.** AWS Shield
- **B.** Amazon Macie
- **C.** Amazon Route 53
- **D.** AWS Batch

<details>
<summary>Show answer</summary>

**Answer: B.** Findings can be sent to Security Hub and EventBridge.

- A: Shield protects against DDoS.
- B: Correct. Macie uses discovery to find sensitive data in S3.
- C: Route 53 is DNS.
- D: Batch runs compute jobs.

</details>

## Question 11

A company wants to set up a secure multi-account environment with guardrails and account vending quickly. What should it use?

- **A.** A single account for everything
- **B.** AWS Control Tower
- **C.** Amazon Lightsail
- **D.** AWS Snowball

<details>
<summary>Show answer</summary>

**Answer: B.** Control Tower builds on Organizations and IAM Identity Center.

- A: This limits isolation.
- B: Correct. Control Tower sets up a landing zone with guardrails.
- C: Lightsail is for simple workloads.
- D: Snowball moves data offline.

</details>

## Question 12

Resources must be continuously evaluated against required configurations, such as encrypted EBS volumes, with automatic remediation. What should be used?

- **A.** Manual quarterly reviews
- **B.** CloudFront signed URLs
- **C.** AWS Config rules with automatic remediation using Systems Manager Automation
- **D.** Amazon Polly

<details>
<summary>Show answer</summary>

**Answer: C.** Conformance packs group rules for frameworks.

- A: These are slow.
- B: These control content access.
- C: Correct. Config evaluates and can remediate noncompliant resources.
- D: Polly converts text to speech.

</details>

