# AWS Certified Solutions Architect - Professional: free practice questions

16 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/aws-sap-c03/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/aws-sap-c03/

---

## Question 1

A company has 60 VPCs across several accounts in one Region and two on-premises data centers connected with AWS Direct Connect. All VPCs need to reach each other and the data centers, and the network team wants central routing control with the least operational overhead. What should a solutions architect recommend?

- **A.** Create VPC peering connections between every pair of VPCs
- **B.** Use AWS Transit Gateway shared through AWS Resource Access Manager, attach the VPCs and connect Direct Connect through a Direct Connect gateway
- **C.** Deploy a VPN appliance on Amazon EC2 in each VPC
- **D.** Expose every service through public endpoints and restrict access with security groups

<details>
<summary>Show answer</summary>

**Answer: B.** Transit Gateway scales hub-and-spoke routing across accounts, supports segmentation with multiple route tables and integrates with Direct Connect gateways for hybrid connectivity.

- A: A full mesh of 60 VPCs needs 1,770 peering connections, and peering is not transitive, so it does not give central routing to on-premises.
- B: Correct. Transit Gateway acts as a central hub with route tables for VPC-to-VPC and hybrid routing.
- C: Self-managed appliances add significant operational overhead and single points of failure.
- D: This does not provide private connectivity and increases the attack surface.

</details>

## Question 2

A global shopping app must serve users in North America and Europe with low latency, keep running if one Region fails, and let users read and write their shopping carts in both Regions. Which design meets these requirements?

- **A.** Deploy the application in two Regions, use Amazon DynamoDB global tables for carts and Amazon Route 53 latency-based routing with health checks
- **B.** Deploy in one Region with an Amazon RDS Multi-AZ database and Amazon CloudFront in front
- **C.** Deploy in two Regions with an RDS read replica in the second Region
- **D.** Store carts in Amazon S3 in one Region and use S3 Transfer Acceleration

<details>
<summary>Show answer</summary>

**Answer: A.** Active-active multi-Region designs need a data layer that accepts writes in every Region. DynamoDB global tables provide multi-Region replication with conflict resolution.

- A: Correct. Global tables replicate writes across Regions, and Route 53 sends users to the nearest healthy Region.
- B: Multi-AZ protects against an Availability Zone failure, not a Regional failure, and writes still go to one Region.
- C: A read replica cannot accept writes, so users in the second Region could not update carts without failover.
- D: This keeps a single Region as a point of failure and is not suited to low-latency cart updates.

</details>

## Question 3

A company wants to add a generative AI assistant that answers questions from its internal documents. It does not want to train or host its own foundation models and wants answers grounded in its own data. Which approach fits best?

- **A.** Train a large language model from scratch on Amazon EC2 GPU instances
- **B.** Use Amazon Rekognition to analyze the documents
- **C.** Use Amazon Bedrock with a knowledge base that retrieves relevant document content for the model (retrieval-augmented generation)
- **D.** Load all documents into Amazon Redshift and query them with SQL

<details>
<summary>Show answer</summary>

**Answer: C.** Retrieval-augmented generation keeps company data out of model training and lets answers reflect current documents. Access to the knowledge base should follow existing permissions.

- A: Training a foundation model from scratch is costly and contradicts the requirement not to train models.
- B: Rekognition analyzes images and video; it does not generate answers to questions.
- C: Correct. Bedrock provides managed foundation models, and knowledge bases ground answers in the company's documents.
- D: SQL queries do not produce natural-language answers to free-form questions.

</details>

## Question 4

A company uses a single AWS Direct Connect connection for production traffic to AWS. It needs a cost-effective backup path if the connection fails. What should the solutions architect recommend?

- **A.** Rely on the Direct Connect SLA and add no backup
- **B.** Move all traffic to the public internet without encryption
- **C.** Order a second Direct Connect connection in the same location on the same device
- **D.** Configure an AWS Site-to-Site VPN as a backup path to the same virtual private gateway or transit gateway

<details>
<summary>Show answer</summary>

**Answer: D.** For maximum resiliency, AWS recommends multiple Direct Connect connections in separate locations. When cost matters more, a Site-to-Site VPN is a common backup with lower bandwidth.

- A: A single connection is a single point of failure, regardless of the provider's commitment.
- B: This removes privacy and security for production traffic.
- C: A connection on the same device and location shares failure points, and it costs more than a VPN backup.
- D: Correct. A VPN over the internet is a low-cost backup that takes over automatically through BGP routing.

</details>

## Question 5

Security requires that no one in any member account, including account administrators, can stop or delete the organization's AWS CloudTrail trails. What is the most effective control?

- **A.** An IAM policy attached to every user in every account
- **B.** A service control policy in AWS Organizations that denies the relevant CloudTrail actions
- **C.** An Amazon CloudWatch alarm that sends an email when CloudTrail is stopped
- **D.** A tag on each trail that says do not delete

<details>
<summary>Show answer</summary>

**Answer: B.** SCPs are preventive guardrails across the organization. They do not grant permissions; they limit what IAM policies in member accounts can allow.

- A: Administrators could remove or change their own IAM policies, and new users might be missed.
- B: Correct. SCPs set maximum permissions for member accounts and apply even to their administrators and root users.
- C: An alarm only detects the change after it happens; it does not prevent it.
- D: Tags do not enforce anything on their own.

</details>

## Question 6

A company with 40 AWS accounts wants employees to sign in once with their corporate identity provider and receive role-based access to the accounts they need. Which service fits best?

- **A.** AWS IAM Identity Center connected to the corporate identity provider
- **B.** Separate IAM users in each account with shared passwords
- **C.** Long-term access keys emailed to each employee
- **D.** Amazon Cognito user pools for employee console access

<details>
<summary>Show answer</summary>

**Answer: A.** IAM Identity Center issues short-term credentials through permission sets, so access is centrally granted and revoked when people change roles or leave.

- A: Correct. IAM Identity Center provides single sign-on and permission sets across accounts in an organization.
- B: This duplicates identities, weakens security and is hard to manage at scale.
- C: Long-term keys are a security risk and do not provide single sign-on.
- D: Cognito is designed for customer identities in applications, not workforce access to AWS accounts.

</details>

## Question 7

An analytics account must read objects in an S3 bucket in a data account. The objects are encrypted with a customer managed AWS KMS key in the data account. Reads fail with access denied even though the bucket policy allows the analytics role. What is missing?

- **A.** S3 Transfer Acceleration on the bucket
- **B.** A public bucket ACL
- **C.** Permission to use the KMS key: the key policy must allow the analytics account, and the analytics role needs kms:Decrypt in its IAM policy
- **D.** Switching the bucket to a different Region

<details>
<summary>Show answer</summary>

**Answer: C.** For cross-account use of a customer managed key, the key policy must trust the other account and an IAM policy in that account must allow the specific KMS actions.

- A: Transfer Acceleration speeds up transfers; it has nothing to do with permissions.
- B: Making the bucket public is insecure and would not grant use of the KMS key.
- C: Correct. Cross-account access to SSE-KMS objects needs both S3 permissions and permission to use the key.
- D: Moving the bucket does not solve a missing key permission.

</details>

## Question 8

A company's customer-facing generative AI chatbot runs on Amazon Bedrock. It must block harmful content and avoid revealing personally identifiable information in responses. Which feature addresses this most directly?

- **A.** Amazon GuardDuty
- **B.** AWS Shield Advanced
- **C.** Amazon Inspector
- **D.** Amazon Bedrock Guardrails with content filters and sensitive information filters

<details>
<summary>Show answer</summary>

**Answer: D.** Responsible AI controls work at the model interaction layer. They complement, but do not replace, identity, network and data protection controls.

- A: GuardDuty detects threats in AWS accounts and workloads; it does not filter model inputs and outputs.
- B: Shield protects against DDoS attacks, not harmful model content.
- C: Inspector scans workloads for software vulnerabilities.
- D: Correct. Guardrails can filter harmful content and detect or mask PII in prompts and responses.

</details>

## Question 9

A company runs a steady baseline of compute 24/7 across Amazon EC2, AWS Fargate and AWS Lambda, and expects to change instance families over the next three years. Which pricing option reduces cost while keeping this flexibility?

- **A.** Spot Instances for the whole baseline
- **B.** Standard Reserved Instances for a specific instance type
- **C.** Compute Savings Plans
- **D.** On-Demand Instances only

<details>
<summary>Show answer</summary>

**Answer: C.** Commit to the predictable baseline with Savings Plans, cover peaks On-Demand and use Spot for interruption-tolerant workloads.

- A: Spot capacity can be interrupted and is not suitable for an always-on baseline.
- B: Standard RIs are tied to instance attributes and do not cover Fargate or Lambda.
- C: Correct. Compute Savings Plans apply across EC2 instance families, Regions, Fargate and Lambda in exchange for a usage commitment.
- D: On-Demand gives flexibility but no discount for a predictable baseline.

</details>

## Question 10

Instances in private subnets download terabytes of data from Amazon S3 in the same Region every month through a NAT gateway, and the NAT data processing charges are high. What is the most cost-effective change?

- **A.** Add a gateway VPC endpoint for S3 and update the private subnet route tables
- **B.** Add a second NAT gateway
- **C.** Move the instances to public subnets with public IP addresses
- **D.** Use S3 Transfer Acceleration

<details>
<summary>Show answer</summary>

**Answer: A.** Gateway endpoints exist for S3 and DynamoDB. For other services, interface endpoints (PrivateLink) can also avoid NAT traffic but carry their own charges.

- A: Correct. Gateway endpoints for S3 have no hourly or data processing charges and keep traffic off the NAT gateway.
- B: More NAT gateways add cost and still process the same data.
- C: This weakens the security design that private subnets provide.
- D: Transfer Acceleration adds charges and is meant for long-distance transfers over the internet.

</details>

## Question 11

A business-critical application needs an RTO of 15 minutes and an RPO of a few seconds after a Regional failure. Running full capacity in two Regions is too expensive. Which DR strategy fits best?

- **A.** Backup and restore from daily snapshots
- **B.** Pilot light with only data replicated and no running application servers
- **C.** Multi-site active-active at full capacity
- **D.** Warm standby: continuous data replication and a scaled-down but running copy of the application that scales up on failover

<details>
<summary>Show answer</summary>

**Answer: D.** The four classic DR strategies trade cost against RTO and RPO: backup and restore, pilot light, warm standby and multi-site active-active.

- A: Restoring from backups takes hours and loses up to a day of data.
- B: Starting and scaling the application tier from scratch may not reliably meet a 15-minute RTO.
- C: This meets the targets but is ruled out by the cost requirement.
- D: Correct. Warm standby meets short RTO and RPO targets at lower cost than active-active.

</details>

## Question 12

A company must move 300 on-premises virtual machines to AWS within four months because its data center lease ends. It wants to change the applications as little as possible. Which approach fits best?

- **A.** Refactor every application to serverless before migrating
- **B.** Rehost the servers with AWS Application Migration Service
- **C.** Repurchase all applications as SaaS products
- **D.** Retire all applications

<details>
<summary>Show answer</summary>

**Answer: B.** Rehosting first and optimizing later is a common pattern when time is the main constraint. Applications can be refactored once they run on AWS.

- A: Refactoring 300 workloads would not fit a four-month deadline.
- B: Correct. Rehost (lift and shift) with continuous block-level replication moves servers quickly with minimal changes.
- C: Replacing every application is slow and depends on suitable SaaS products.
- D: Retiring applications that are still needed would stop the business.

</details>

## Question 13

A company wants consistent backup policies for Amazon EBS, Amazon RDS and Amazon DynamoDB across all accounts in its organization, with backup copies in another Region. What should it use?

- **A.** AWS Backup with organization-level backup policies and cross-Region copy rules
- **B.** Custom scripts on EC2 instances in each account
- **C.** Amazon S3 Lifecycle rules
- **D.** Manual snapshots taken by each team

<details>
<summary>Show answer</summary>

**Answer: A.** Organization-wide backup policies reduce gaps between teams. Vault locks can additionally protect backups from deletion.

- A: Correct. AWS Backup centralizes backup plans across services and accounts and can copy backups to other Regions.
- B: Scripts are hard to keep consistent and auditable across many accounts.
- C: Lifecycle rules manage S3 object storage classes; they do not back up EBS, RDS or DynamoDB.
- D: Manual processes are error-prone and not centrally enforced.

</details>

## Question 14

A platform team must deploy the same baseline resources, such as IAM roles and AWS Config rules, to every existing and future account in specific organizational units. Which approach requires the least ongoing effort?

- **A.** Deploy a CloudFormation stack manually in each account
- **B.** Ask each account owner to create the resources
- **C.** AWS CloudFormation StackSets with service-managed permissions and automatic deployment to the target organizational units
- **D.** Copy a golden AMI to every account

<details>
<summary>Show answer</summary>

**Answer: C.** StackSets integrated with AWS Organizations keep account baselines consistent. AWS Control Tower uses similar mechanisms for its guardrails.

- A: Manual deployments do not scale and miss new accounts.
- B: This leads to inconsistent baselines.
- C: Correct. StackSets deploy across accounts and Regions and automatically include new accounts added to the OUs.
- D: An AMI defines instance images, not account-level resources such as IAM roles or Config rules.

</details>

## Question 15

Security wants any S3 bucket that becomes publicly accessible to be detected and fixed automatically within minutes, without manual work. Which solution fits best?

- **A.** A monthly manual review of bucket policies
- **B.** An AWS Config managed rule for public S3 buckets with automatic remediation through an AWS Systems Manager Automation runbook
- **C.** Amazon S3 Storage Lens dashboards
- **D.** Larger instance types for the web servers

<details>
<summary>Show answer</summary>

**Answer: B.** Preventive controls such as S3 Block Public Access at the account level are even better. Config with remediation adds a detective and corrective layer.

- A: A monthly review is far too slow and not automated.
- B: Correct. AWS Config detects the noncompliant bucket, and the remediation action corrects it automatically.
- C: Storage Lens provides storage usage and activity insights; it does not remediate public access.
- D: Instance size has nothing to do with bucket access settings.

</details>

## Question 16

Users report slow checkouts in a microservices application that spans Amazon API Gateway, AWS Lambda and Amazon ECS. The team needs to see which service in the request path adds the latency. What should the solutions architect add?

- **A.** More Amazon CloudWatch dashboards showing CPU usage per service
- **B.** AWS Trusted Advisor checks
- **C.** AWS CloudTrail data events
- **D.** Distributed tracing with AWS X-Ray, instrumenting the services and viewing the trace map

<details>
<summary>Show answer</summary>

**Answer: D.** Metrics, logs and traces complement each other. Tracing answers where time is spent in a distributed request; CloudWatch alarms and logs answer what failed and when.

- A: CPU metrics per service do not show how a single request moves through the services.
- B: Trusted Advisor gives best-practice recommendations, not request-level latency analysis.
- C: CloudTrail records API activity for auditing, not application request latency.
- D: Correct. X-Ray traces requests end to end and shows the latency of each segment in the path.

</details>

