# AWS Certified Solutions Architect - Associate: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/aws-saa-c03/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/aws-saa-c03/

---

## Question 1

An application on Amazon EC2 needs to read objects from an S3 bucket. What is the most secure way to give it access?

- **A.** Store an IAM user's access keys in the application code
- **B.** Attach an IAM role with a least-privilege policy to the EC2 instance
- **C.** Make the bucket public
- **D.** Use the root user's credentials

<details>
<summary>Show answer</summary>

**Answer: B.** IAM roles give AWS services temporary, automatically rotated credentials.

- A: Long-term keys in code can leak and are hard to rotate.
- B: Correct. The instance profile provides temporary credentials automatically.
- C: Public access exposes the data to everyone.
- D: The root user should never be used for applications.

</details>

## Question 2

A web application in private subnets must download software updates from the internet, but must not be reachable from the internet. What should be used?

- **A.** An internet gateway route in the private subnets
- **B.** Elastic IP addresses on every instance
- **C.** A VPC peering connection to another VPC
- **D.** A NAT gateway in a public subnet with a route from the private subnets

<details>
<summary>Show answer</summary>

**Answer: D.** Deploy one NAT gateway per Availability Zone for high availability.

- A: This would make the subnets public.
- B: Public IPs would make the instances reachable.
- C: Peering connects VPCs; it does not provide internet access.
- D: Correct. A NAT gateway allows outbound connections while blocking inbound connections from the internet.

</details>

## Question 3

A company must encrypt data at rest in Amazon S3 and control and audit the use of the encryption keys. Which option fits best?

- **A.** Server-side encryption with AWS KMS keys (SSE-KMS)
- **B.** No encryption, but a strong bucket policy
- **C.** Client-side compression
- **D.** Enabling S3 Transfer Acceleration

<details>
<summary>Show answer</summary>

**Answer: A.** SSE-S3 is simpler but gives less control over keys than SSE-KMS.

- A: Correct. KMS keys allow key policies and CloudTrail auditing of key use.
- B: Access policies do not encrypt data.
- C: Compression is not encryption.
- D: Transfer Acceleration speeds up transfers.

</details>

## Question 4

A public web application is receiving SQL injection attempts. Which service can block them at the edge with minimal changes to the application?

- **A.** Amazon Inspector
- **B.** AWS WAF attached to the Application Load Balancer or CloudFront distribution
- **C.** Amazon Macie
- **D.** AWS Backup

<details>
<summary>Show answer</summary>

**Answer: B.** AWS Shield adds DDoS protection; AWS WAF handles application-layer filtering.

- A: Inspector scans for vulnerabilities; it does not block requests.
- B: Correct. AWS WAF managed rules can block common attacks such as SQL injection.
- C: Macie discovers sensitive data in S3.
- D: Backup protects data, it does not filter requests.

</details>

## Question 5

Orders are submitted faster than the processing service can handle during peaks, and orders are lost. Which change decouples the components?

- **A.** Increase the timeout of the API
- **B.** Process orders synchronously on a larger instance
- **C.** Put orders into an Amazon SQS queue and have the processing service consume from it
- **D.** Store orders in instance memory

<details>
<summary>Show answer</summary>

**Answer: C.** Queues absorb bursts; consumers can scale based on queue depth.

- A: A longer timeout does not buffer peaks.
- B: A larger instance can still be overwhelmed and remains tightly coupled.
- C: Correct. The queue buffers requests and lets the consumer process at its own pace.
- D: Memory is lost if the instance fails.

</details>

## Question 6

A relational database must survive the failure of an Availability Zone with automatic failover. What should be configured?

- **A.** An Amazon RDS read replica in the same Availability Zone
- **B.** A single larger RDS instance
- **C.** Daily snapshots only
- **D.** An Amazon RDS Multi-AZ deployment

<details>
<summary>Show answer</summary>

**Answer: D.** Read replicas are mainly for read scaling; Multi-AZ is for availability.

- A: A replica in the same AZ fails with it and does not provide automatic failover.
- B: Size does not protect against AZ failure.
- C: Restoring snapshots takes time and loses recent data.
- D: Correct. Multi-AZ keeps a standby in another AZ and fails over automatically.

</details>

## Question 7

A web tier runs on EC2 instances in one Availability Zone. How can it be made highly available?

- **A.** Use an Auto Scaling group across multiple Availability Zones behind an Application Load Balancer
- **B.** Use larger instances in the same AZ
- **C.** Take an AMI once a week
- **D.** Move the instances to a dedicated host

<details>
<summary>Show answer</summary>

**Answer: A.** Health checks let the load balancer and Auto Scaling replace unhealthy instances automatically.

- A: Correct. Spreading instances across AZs and balancing traffic survives an AZ failure.
- B: This keeps a single point of failure.
- C: AMIs help recovery but do not provide availability.
- D: Dedicated hosts do not add AZ redundancy.

</details>

## Question 8

Several Linux EC2 instances in different Availability Zones need to read and write the same files concurrently. Which storage fits?

- **A.** Amazon EBS gp3 volumes
- **B.** Amazon EFS
- **C.** Instance store
- **D.** Amazon S3 Glacier Flexible Retrieval

<details>
<summary>Show answer</summary>

**Answer: B.** For Windows workloads, Amazon FSx for Windows File Server provides shared SMB storage.

- A: EBS volumes are attached to instances in a single AZ.
- B: Correct. EFS is a shared, elastic file system accessible from multiple AZs.
- C: Instance store is temporary and local to one instance.
- D: Glacier is for archival, not shared file access.

</details>

## Question 9

A read-heavy application suffers from slow repeated queries for the same product data. What improves performance with the least change to the database?

- **A.** Add an Amazon ElastiCache layer to cache frequent query results
- **B.** Change the database engine
- **C.** Increase the backup retention
- **D.** Disable indexes

<details>
<summary>Show answer</summary>

**Answer: A.** Read replicas are another option for scaling reads, especially when caching is not suitable.

- A: Correct. Caching serves repeated reads from memory and reduces database load.
- B: Migration is a large change and may not fix repeated reads.
- C: Backups do not affect read performance.
- D: Removing indexes makes queries slower.

</details>

## Question 10

Users around the world download static images from an S3 bucket in one Region and report slow load times. What should be used?

- **A.** A larger S3 storage class
- **B.** More EC2 instances
- **C.** Amazon CloudFront in front of the S3 bucket
- **D.** An AWS Direct Connect connection

<details>
<summary>Show answer</summary>

**Answer: C.** Use origin access control so users reach the content only through CloudFront.

- A: Storage classes affect cost and availability, not global latency.
- B: The images are served from S3, not EC2.
- C: Correct. CloudFront caches content at edge locations close to users.
- D: Direct Connect links on-premises networks to AWS, not global users.

</details>

## Question 11

Log files are read frequently for 30 days and then rarely, but must be kept for five years. What is the most cost-effective approach?

- **A.** Keep everything in S3 Standard
- **B.** Store the logs on EBS volumes
- **C.** Delete logs after 30 days
- **D.** Use an S3 Lifecycle rule to move objects to a colder storage class after 30 days and expire them after five years

<details>
<summary>Show answer</summary>

**Answer: D.** Choose the archive class based on how quickly data must be retrieved.

- A: Standard is the most expensive class for rarely accessed data.
- B: EBS is more expensive and not suited to long-term archives.
- C: This violates the five-year retention requirement.
- D: Correct. Lifecycle rules automate transitions and expiration.

</details>

## Question 12

A nightly batch job can be interrupted and restarted without problems. Which EC2 purchase option minimizes cost?

- **A.** On-Demand Instances
- **B.** Dedicated Hosts
- **C.** Spot Instances
- **D.** Reserved Instances for three years

<details>
<summary>Show answer</summary>

**Answer: C.** Combine Spot with checkpointing so interrupted work can resume.

- A: On-Demand works but is more expensive.
- B: Dedicated Hosts are the most expensive option and not needed here.
- C: Correct. Spot offers large discounts for interruption-tolerant workloads.
- D: Reservations suit steady 24/7 usage, not a nightly job.

</details>

