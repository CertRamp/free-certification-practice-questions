# AWS Certified Developer - Associate: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/aws-dva-c03/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/aws-dva-c03/

---

## Question 1

A Lambda function opens a new database connection on every invocation, causing high latency. What is the best improvement?

- **A.** Store the connection in an environment variable
- **B.** Increase the function timeout to 15 minutes
- **C.** Create a new function version for every request
- **D.** Initialize the connection outside the handler so it can be reused across invocations in the same execution environment

<details>
<summary>Show answer</summary>

**Answer: D.** For relational databases, RDS Proxy can also pool connections.

- A: Environment variables hold strings, not live connections.
- B: A longer timeout does not reduce connection overhead.
- C: Versions do not affect connection reuse.
- D: Correct. Code outside the handler runs once per execution environment and can be reused.

</details>

## Question 2

A DynamoDB table stores orders with partition key customerId. The application must also query orders by status efficiently. What should the developer add?

- **A.** A Scan with a filter expression for every query
- **B.** A global secondary index with status as the partition key
- **C.** A second table with identical data written manually
- **D.** A larger read capacity only

<details>
<summary>Show answer</summary>

**Answer: B.** Consider key design carefully; low-cardinality keys can create hot partitions.

- A: Scans read the whole table and are inefficient.
- B: Correct. A GSI enables efficient queries on a different key.
- C: This adds complexity; a GSI is built for this.
- D: More capacity does not change access patterns.

</details>

## Question 3

An application sends orders to a downstream service that sometimes becomes unavailable for minutes. Orders must not be lost. What should the developer use?

- **A.** Synchronous HTTP calls with no retries
- **B.** Writing orders to local disk on the web server
- **C.** An Amazon SQS queue between the application and the downstream service
- **D.** Amazon CloudFront

<details>
<summary>Show answer</summary>

**Answer: C.** A dead-letter queue can capture messages that repeatedly fail processing.

- A: Orders would be lost during outages.
- B: Local disk is not durable across instances.
- C: Correct. SQS decouples components and buffers messages durably.
- D: CloudFront is a CDN, not a message queue.

</details>

## Question 4

A Lambda function processes messages from an SQS queue. Some messages fail repeatedly and block progress. What should the developer configure?

- **A.** A shorter function name
- **B.** Disable retries in SQS entirely
- **C.** Increase memory to the maximum
- **D.** A dead-letter queue with a maximum receive count

<details>
<summary>Show answer</summary>

**Answer: D.** Partial batch responses can also prevent successful messages from being retried.

- A: Names do not affect processing.
- B: Messages would be lost.
- C: Memory does not fix bad messages.
- D: Correct. Failing messages move to a DLQ after the configured attempts.

</details>

## Question 5

An application on EC2 needs to read objects from an S3 bucket. What is the most secure way to grant access?

- **A.** Attach an IAM role with the required S3 permissions to the instance
- **B.** Store an access key in the application code
- **C.** Make the bucket public
- **D.** Use the root user's access keys

<details>
<summary>Show answer</summary>

**Answer: A.** Grant only the permissions the application needs.

- A: Correct. Instance roles provide temporary credentials automatically.
- B: Hard-coded keys can leak.
- C: This exposes data to everyone.
- D: Root keys should never be used by applications.

</details>

## Question 6

A developer needs to store a database password, rotate it automatically and retrieve it at runtime. Which service fits best?

- **A.** Amazon S3 with a text file
- **B.** AWS Secrets Manager
- **C.** Amazon CloudWatch Logs
- **D.** AWS CodeCommit

<details>
<summary>Show answer</summary>

**Answer: B.** Parameter Store SecureString is an alternative without built-in rotation for most secrets.

- A: S3 has no built-in rotation for secrets.
- B: Correct. Secrets Manager stores secrets and supports automatic rotation.
- C: Logs should never contain passwords.
- D: Source repositories should not store secrets.

</details>

## Question 7

A mobile app needs user sign-up and sign-in, and users should get temporary AWS credentials to upload files to S3. What should be used?

- **A.** IAM users for every app user
- **B.** API keys embedded in the app
- **C.** Amazon Cognito user pools and identity pools
- **D.** AWS Organizations

<details>
<summary>Show answer</summary>

**Answer: C.** Scope identity pool roles to each user's own S3 prefix where possible.

- A: IAM users do not scale for app users and create long-term credentials.
- B: Embedded keys can be extracted.
- C: Correct. User pools handle sign-in; identity pools issue temporary AWS credentials.
- D: Organizations manages accounts, not app users.

</details>

## Question 8

A team wants new Lambda versions to receive 10% of traffic for 10 minutes before full rollout, with automatic rollback on errors. What should it use?

- **A.** Manual updates of the $LATEST version
- **B.** Amazon S3 versioning
- **C.** Delete the old function first
- **D.** AWS CodeDeploy with a canary deployment configuration and CloudWatch alarms on a Lambda alias

<details>
<summary>Show answer</summary>

**Answer: D.** AWS SAM can configure this with DeploymentPreference.

- A: This gives no gradual rollout or rollback.
- B: S3 versioning does not shift Lambda traffic.
- C: This causes downtime.
- D: Correct. CodeDeploy shifts alias traffic gradually and rolls back on alarms.

</details>

## Question 9

Which tool lets developers define serverless applications with simplified templates and test Lambda functions locally?

- **A.** AWS SAM
- **B.** Amazon Inspector
- **C.** AWS Trusted Advisor
- **D.** Amazon Macie

<details>
<summary>Show answer</summary>

**Answer: A.** sam build, sam local invoke and sam deploy are common commands.

- A: Correct. SAM extends CloudFormation and provides a CLI for local testing.
- B: Inspector scans for vulnerabilities.
- C: Trusted Advisor gives best-practice checks.
- D: Macie discovers sensitive data in S3.

</details>

## Question 10

Where should automated unit tests run so that failing code never reaches production?

- **A.** Only in production after deployment
- **B.** In a build stage of the CI/CD pipeline before deployment
- **C.** Only on the developer's laptop, optionally
- **D.** In CloudFront edge locations

<details>
<summary>Show answer</summary>

**Answer: B.** CodeBuild can run tests and report results.

- A: Bugs would already affect users.
- B: Correct. Failing tests stop the pipeline early.
- C: Optional local tests are unreliable.
- D: Edge locations do not run build tests.

</details>

## Question 11

Users report slow responses from an API made of API Gateway, several Lambda functions and DynamoDB. How can the developer find which component causes the delay?

- **A.** Enable AWS X-Ray tracing and analyze the service map and traces
- **B.** Increase every timeout
- **C.** Delete and recreate the API
- **D.** Read the AWS bill

<details>
<summary>Show answer</summary>

**Answer: A.** CloudWatch Logs and metrics complement tracing.

- A: Correct. X-Ray shows latency per component across a request.
- B: This hides the problem.
- C: This does not diagnose the cause.
- D: Billing data does not show request latency.

</details>

## Question 12

DynamoDB requests are throttled during short traffic peaks on a table with provisioned capacity. The application uses an AWS SDK. What should the developer do first?

- **A.** Remove all retries
- **B.** Switch to a relational database
- **C.** Ensure retries with exponential backoff, and consider on-demand capacity or auto scaling
- **D.** Make the table public

<details>
<summary>Show answer</summary>

**Answer: C.** Also check for hot partitions caused by uneven key distribution.

- A: Retries help absorb short throttling.
- B: This is a disproportionate change.
- C: Correct. Backoff smooths peaks; capacity settings address sustained demand.
- D: Public access is unrelated and unsafe.

</details>

