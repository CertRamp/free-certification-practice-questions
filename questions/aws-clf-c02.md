# AWS Certified Cloud Practitioner: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/aws-clf-c02/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/aws-clf-c02/

---

## Question 1

A company wants to stop buying servers in advance for expected peak loads and pay only for what it uses. Which cloud benefit is this?

- **A.** Trade fixed expense for variable expense
- **B.** Increase the time to market
- **C.** Stop using encryption
- **D.** Lock in to a single data center

<details>
<summary>Show answer</summary>

**Answer: A.** Other benefits include economies of scale, elasticity and going global in minutes.

- A: Correct. You pay for capacity as you use it instead of investing upfront.
- B: The cloud usually reduces time to market.
- C: Encryption is unrelated to this benefit.
- D: Cloud does not require a single data center.

</details>

## Question 2

An application must keep running if one data center in a Region fails. Which design helps?

- **A.** Deploying in a single Availability Zone
- **B.** Using edge locations only
- **C.** Deploying across multiple Availability Zones
- **D.** Using a larger instance

<details>
<summary>Show answer</summary>

**Answer: C.** For protection against a Regional outage, use multiple Regions.

- A: One AZ is a single point of failure.
- B: Edge locations cache content; they do not run the main application.
- C: Correct. AZs are separate, isolated locations within a Region.
- D: Size does not protect against a data center failure.

</details>

## Question 3

Which AWS Well-Architected Framework pillar focuses on the ability of a workload to recover from failures and meet demand?

- **A.** Cost Optimization
- **B.** Reliability
- **C.** Sustainability
- **D.** Performance Efficiency

<details>
<summary>Show answer</summary>

**Answer: B.** The six pillars are operational excellence, security, reliability, performance efficiency, cost optimization and sustainability.

- A: Cost Optimization is about avoiding unnecessary costs.
- B: Correct. Reliability covers recovery from failures and handling demand.
- C: Sustainability is about environmental impact.
- D: Performance Efficiency is about using resources efficiently.

</details>

## Question 4

Under the shared responsibility model, who is responsible for patching the guest operating system on Amazon EC2?

- **A.** AWS
- **B.** The customer
- **C.** The internet provider
- **D.** Nobody

<details>
<summary>Show answer</summary>

**Answer: B.** With managed services such as Amazon RDS, AWS takes over more of these tasks.

- A: AWS manages the infrastructure, not the guest OS on EC2.
- B: Correct. On EC2 the customer manages the guest operating system.
- C: ISPs provide connectivity only.
- D: Operating systems need patching.

</details>

## Question 5

What is the best practice for the AWS account root user?

- **A.** Use it for daily administration
- **B.** Share its credentials with the team
- **C.** Delete it
- **D.** Enable MFA and use it only for tasks that require it

<details>
<summary>Show answer</summary>

**Answer: D.** Create administrative users or use IAM Identity Center for everyday tasks.

- A: Daily use increases risk.
- B: Sharing removes accountability.
- C: The root user cannot be deleted.
- D: Correct. Daily work should use IAM identities with least privilege.

</details>

## Question 6

Where can a customer download AWS compliance reports such as SOC reports?

- **A.** Amazon Inspector
- **B.** AWS Trusted Advisor
- **C.** AWS Artifact
- **D.** AWS Cost Explorer

<details>
<summary>Show answer</summary>

**Answer: C.** Compliance of the customer's own workloads remains the customer's responsibility.

- A: Inspector scans workloads for vulnerabilities.
- B: Trusted Advisor gives best-practice checks.
- C: Correct. Artifact provides on-demand access to AWS compliance reports and agreements.
- D: Cost Explorer analyzes spending.

</details>

## Question 7

A company wants to detect suspicious activity, such as unusual API calls, in its AWS account. Which service fits?

- **A.** AWS Snowball
- **B.** AWS Budgets
- **C.** Amazon S3 Glacier
- **D.** Amazon GuardDuty

<details>
<summary>Show answer</summary>

**Answer: D.** AWS CloudTrail records API activity; GuardDuty analyzes such data for threats.

- A: Snowball moves large data sets physically.
- B: Budgets track costs.
- C: Glacier is archival storage.
- D: Correct. GuardDuty is a threat detection service that analyzes account activity.

</details>

## Question 8

Which service runs code in response to events without managing servers?

- **A.** Amazon EC2
- **B.** AWS Lambda
- **C.** Amazon EBS
- **D.** Amazon VPC

<details>
<summary>Show answer</summary>

**Answer: B.** Lambda charges for the compute time used.

- A: EC2 provides virtual servers that you manage.
- B: Correct. Lambda is serverless compute triggered by events.
- C: EBS is block storage.
- D: VPC is a private network.

</details>

## Question 9

Which service provides object storage for files such as images and backups?

- **A.** Amazon RDS
- **B.** Amazon DynamoDB
- **C.** Amazon S3
- **D.** AWS Lambda

<details>
<summary>Show answer</summary>

**Answer: C.** S3 storage classes help optimize cost by access pattern.

- A: RDS is a managed relational database.
- B: DynamoDB is a NoSQL database.
- C: Correct. S3 stores objects in buckets with high durability.
- D: Lambda runs code.

</details>

## Question 10

A company wants a managed relational database without handling operating system patches or backups manually. Which service fits?

- **A.** Amazon RDS
- **B.** Amazon EC2 with a self-installed database
- **C.** Amazon S3
- **D.** Amazon CloudFront

<details>
<summary>Show answer</summary>

**Answer: A.** Amazon Aurora is a high-performance relational engine within RDS.

- A: Correct. RDS manages tasks such as patching, backups and failover.
- B: This leaves database administration to the customer.
- C: S3 is object storage.
- D: CloudFront is a content delivery network.

</details>

## Question 11

A website must be delivered with low latency to users around the world. Which service helps most?

- **A.** AWS Direct Connect
- **B.** Amazon EBS
- **C.** AWS Organizations
- **D.** Amazon CloudFront

<details>
<summary>Show answer</summary>

**Answer: D.** Route 53 can additionally route users to the closest healthy endpoint.

- A: Direct Connect links on-premises networks to AWS.
- B: EBS is block storage for EC2.
- C: Organizations manages multiple accounts.
- D: Correct. CloudFront caches content at edge locations close to users.

</details>

## Question 12

A company wants an alert when its monthly AWS spending is forecast to exceed a set amount. Which service fits?

- **A.** AWS Budgets
- **B.** AWS Artifact
- **C.** Amazon Macie
- **D.** AWS Shield

<details>
<summary>Show answer</summary>

**Answer: A.** Cost Explorer helps analyze past spending; Budgets helps control future spending.

- A: Correct. Budgets can alert on actual or forecast costs.
- B: Artifact provides compliance reports.
- C: Macie discovers sensitive data in S3.
- D: Shield protects against DDoS attacks.

</details>

