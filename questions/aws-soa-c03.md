# AWS Certified CloudOps Engineer - Associate: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/aws-soa-c03/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/aws-soa-c03/

---

## Question 1

An operations team needs to monitor memory utilization of EC2 instances in CloudWatch. What must they do?

- **A.** Nothing, memory is a default EC2 metric
- **B.** Install and configure the CloudWatch agent on the instances
- **C.** Enable detailed monitoring only
- **D.** Enable VPC Flow Logs

<details>
<summary>Show answer</summary>

**Answer: B.** The agent can also send log files to CloudWatch Logs.

- A: Memory is not collected by default.
- B: Correct. The agent publishes OS-level metrics such as memory.
- C: Detailed monitoring increases frequency, not metric types.
- D: Flow logs capture network traffic metadata.

</details>

## Question 2

When an EC2 instance fails its system status check, it should recover automatically. What is the simplest solution?

- **A.** Increase the instance size
- **B.** A daily Lambda function that reboots all instances
- **C.** Manual checks by the team every hour
- **D.** A CloudWatch alarm on StatusCheckFailed_System with the EC2 recover action

<details>
<summary>Show answer</summary>

**Answer: D.** Auto Scaling groups can also replace unhealthy instances.

- A: Size does not fix hardware failures.
- B: This is unnecessary and disruptive.
- C: This is slow and error-prone.
- D: Correct. The recover action moves the instance to healthy hardware.

</details>

## Question 3

An RDS database is under heavy read load from reporting queries, slowing down the main application. What helps most?

- **A.** Disable automated backups
- **B.** Move the database to a smaller instance
- **C.** Create a read replica and send reporting queries to it
- **D.** Turn off Multi-AZ

<details>
<summary>Show answer</summary>

**Answer: C.** Caching with ElastiCache can also reduce read load.

- A: Backups do not cause steady read load.
- B: This makes performance worse.
- C: Correct. Read replicas offload read traffic.
- D: Multi-AZ standby does not serve reads; removing it reduces availability.

</details>

## Question 4

A web application behind an Application Load Balancer must handle varying load by adding and removing instances automatically. What should be used?

- **A.** A single large EC2 instance
- **B.** An Amazon S3 lifecycle policy
- **C.** AWS Config rules
- **D.** An Auto Scaling group with a target tracking scaling policy

<details>
<summary>Show answer</summary>

**Answer: D.** Use ALB health checks so unhealthy instances are replaced.

- A: This does not scale automatically.
- B: Lifecycle policies manage objects.
- C: Config evaluates compliance.
- D: Correct. Target tracking adjusts capacity to keep a metric near a target.

</details>

## Question 5

A company wants centralized, policy-based backups for EC2, EBS, RDS and DynamoDB across accounts. Which service fits?

- **A.** AWS Backup with backup plans
- **B.** Amazon CloudFront
- **C.** Amazon Inspector
- **D.** AWS Shield

<details>
<summary>Show answer</summary>

**Answer: A.** Backup vaults and vault lock can protect backups from deletion.

- A: Correct. AWS Backup centralizes backup policies across services and accounts.
- B: CloudFront delivers content.
- C: Inspector scans for vulnerabilities.
- D: Shield protects against DDoS.

</details>

## Question 6

An RDS MySQL database must survive the failure of an Availability Zone with automatic failover. What should be enabled?

- **A.** A larger storage volume
- **B.** Multi-AZ deployment
- **C.** Cross-Region snapshots only
- **D.** Enhanced Monitoring

<details>
<summary>Show answer</summary>

**Answer: B.** Applications should connect via the DB endpoint, which follows the failover.

- A: Storage size does not provide failover.
- B: Correct. Multi-AZ keeps a standby in another AZ with automatic failover.
- C: Snapshots require manual restore.
- D: Monitoring does not provide failover.

</details>

## Question 7

A team must apply OS patches to hundreds of EC2 instances on a schedule and report compliance. What should it use?

- **A.** SSH into each instance manually
- **B.** AWS Systems Manager Patch Manager with maintenance windows
- **C.** Amazon Route 53 health checks
- **D.** AWS Budgets

<details>
<summary>Show answer</summary>

**Answer: B.** Instances need the SSM Agent and an instance profile with the right permissions.

- A: This does not scale.
- B: Correct. Patch Manager automates patching and compliance reporting.
- C: Health checks do not patch instances.
- D: Budgets track costs.

</details>

## Question 8

A CloudFormation stack update would replace a production database. How can the team see this before applying the update?

- **A.** Delete the stack and recreate it
- **B.** Run the update and check afterwards
- **C.** Create a change set and review the proposed changes
- **D.** Disable rollback

<details>
<summary>Show answer</summary>

**Answer: C.** Stack policies and DeletionPolicy can add protection.

- A: This destroys resources.
- B: The database would already be replaced.
- C: Correct. Change sets show which resources will be modified or replaced.
- D: This increases risk.

</details>

## Question 9

The security team wants to be notified when any S3 bucket in the account becomes publicly accessible, and track configuration compliance over time. What fits best?

- **A.** AWS Config with a managed rule for public S3 buckets and notifications
- **B.** Amazon CloudFront logs
- **C.** AWS Cost Explorer
- **D.** EC2 Auto Recovery

<details>
<summary>Show answer</summary>

**Answer: A.** S3 Block Public Access prevents public exposure in the first place.

- A: Correct. Config evaluates resources against rules and records compliance history.
- B: CloudFront logs do not evaluate bucket settings.
- C: Cost Explorer shows costs.
- D: This is unrelated.

</details>

## Question 10

Which service records API calls made in an AWS account for auditing?

- **A.** Amazon CloudWatch Metrics
- **B.** AWS Trusted Advisor
- **C.** Amazon GuardDuty
- **D.** AWS CloudTrail

<details>
<summary>Show answer</summary>

**Answer: D.** An organization trail can log all accounts to a central S3 bucket.

- A: Metrics show numeric data, not API calls.
- B: Trusted Advisor gives recommendations.
- C: GuardDuty detects threats using logs but is not the audit record.
- D: Correct. CloudTrail logs API activity for auditing.

</details>

## Question 11

Instances in a private subnet must download updates from the internet but must not be reachable from the internet. What should be configured?

- **A.** An internet gateway route in the private subnet with public IPs
- **B.** A VPC peering connection
- **C.** A NAT gateway in a public subnet and a route from the private subnet to it
- **D.** A security group allowing all inbound traffic

<details>
<summary>Show answer</summary>

**Answer: C.** Deploy a NAT gateway per AZ for resilience.

- A: This makes instances reachable.
- B: Peering connects VPCs, not the internet.
- C: Correct. NAT allows outbound connections only.
- D: This increases exposure.

</details>

## Question 12

An instance can send requests to a server, but responses never arrive. The security group allows the traffic. The subnet's network ACL allows inbound and outbound on port 443 only. What is the likely cause?

- **A.** The network ACL does not allow return traffic on ephemeral ports
- **B.** Security groups are stateless
- **C.** The instance type is too small
- **D.** Route 53 is not configured

<details>
<summary>Show answer</summary>

**Answer: A.** Use VPC Flow Logs to see accepted and rejected traffic.

- A: Correct. NACLs are stateless, so return traffic on ephemeral ports must be allowed.
- B: Security groups are stateful.
- C: Size does not block responses.
- D: DNS is not the issue if requests are sent.

</details>

