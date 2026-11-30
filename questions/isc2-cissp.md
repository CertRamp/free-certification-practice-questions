# ISC2 Certified Information Systems Security Professional: free practice questions

16 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/isc2-cissp/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/isc2-cissp/

---

## Question 1

A server worth $200,000 has an exposure factor of 25% for a flood. Floods are expected once every 10 years. What is the annualized loss expectancy (ALE)?

- **A.** $50,000
- **B.** $20,000
- **C.** $5,000
- **D.** $2,500

<details>
<summary>Show answer</summary>

**Answer: C.** Quantitative risk analysis uses SLE = asset value × exposure factor and ALE = SLE × annualized rate of occurrence. A safeguard is cost-justified if its annual cost is lower than the reduction in ALE it achieves.

- A: That is the single loss expectancy (SLE = $200,000 × 25%), before applying how often the event occurs.
- B: That would be the asset value divided by 10, ignoring the exposure factor.
- C: Correct. SLE = $200,000 × 0.25 = $50,000; ALE = SLE × ARO = $50,000 × 0.1 = $5,000.
- D: This halves the correct result; the annualized rate of occurrence is 0.1, not 0.05.

</details>

## Question 2

An organization regularly reviews whether its implemented security controls are still working as intended. Which concept does this ongoing activity best describe?

- **A.** Due diligence
- **B.** Due care
- **C.** Risk transference
- **D.** Separation of duties

<details>
<summary>Show answer</summary>

**Answer: A.** A common way to remember it: due care is doing the right thing, due diligence is checking that the right thing keeps working. Failing at either can expose management to negligence claims.

- A: Correct. Due diligence is the ongoing investigation and verification that protections are adequate and effective.
- B: Due care is acting as a reasonable person would, for example implementing the controls in the first place.
- C: Transference moves risk to a third party, for example through insurance.
- D: Separation of duties splits critical tasks between people; it is not about verifying controls.

</details>

## Question 3

Who is ultimately responsible for deciding the classification of a set of business data?

- **A.** The data custodian
- **B.** The data owner
- **C.** The security administrator
- **D.** The end user

<details>
<summary>Show answer</summary>

**Answer: B.** Ownership sits with the business, custody with IT. Classification drives the controls that custodians then apply.

- A: The custodian implements and maintains the protections the owner specifies, such as backups and access settings.
- B: Correct. The owner, usually a senior business manager, is accountable for the data and decides its classification.
- C: The administrator configures controls but does not decide how valuable or sensitive business data is.
- D: Users must follow handling rules but do not set the classification.

</details>

## Question 4

An organization is retiring laptops with solid-state drives that held confidential data. The drives will be reused by another department. Which method best addresses data remanence?

- **A.** Degaussing the drives
- **B.** Deleting the files and emptying the recycle bin
- **C.** A quick format of each drive
- **D.** Cryptographic erase of the drive's self-encrypting media, verified afterwards

<details>
<summary>Show answer</summary>

**Answer: D.** For SSDs, wear levelling leaves copies of data in blocks that overwriting may not reach. Cryptographic erase or the manufacturer's sanitize command are preferred if the drive is reused; physical destruction is the option if it is not.

- A: Degaussing relies on magnetic storage. It does not reliably erase flash-based solid-state drives.
- B: Deletion only removes references to the data, which can usually be recovered.
- C: A quick format rewrites file system structures, not the stored data.
- D: Correct. Destroying the media encryption key makes the data unreadable while keeping the drive reusable.

</details>

## Question 5

A military system must prevent users from reading data above their clearance and from writing data down to a lower classification. Which security model enforces this?

- **A.** Biba
- **B.** Bell-LaPadula
- **C.** Clark-Wilson
- **D.** Brewer-Nash

<details>
<summary>Show answer</summary>

**Answer: B.** Confidentiality models stop information flowing down; integrity models stop untrusted information flowing up. Matching the model to the goal is a frequent CISSP question type.

- A: Biba protects integrity with the opposite rules: no read down and no write up.
- B: Correct. Bell-LaPadula protects confidentiality with the simple security property (no read up) and the star property (no write down).
- C: Clark-Wilson enforces integrity through well-formed transactions and separation of duties.
- D: Brewer-Nash (the Chinese Wall model) prevents conflicts of interest between datasets.

</details>

## Question 6

Ten people must be able to exchange messages confidentially with every other person in the group. How many keys are needed with symmetric cryptography, and how many with asymmetric cryptography?

- **A.** 45 symmetric keys and 20 asymmetric keys
- **B.** 90 symmetric keys and 10 asymmetric keys
- **C.** 10 symmetric keys and 45 asymmetric keys
- **D.** 20 symmetric keys and 20 asymmetric keys

<details>
<summary>Show answer</summary>

**Answer: A.** The poor scaling of symmetric key distribution is why systems such as TLS use asymmetric cryptography to exchange a symmetric session key, combining the strengths of both.

- A: Correct. Symmetric needs n(n−1)/2 = 10 × 9 / 2 = 45 keys; asymmetric needs one key pair per person, so 20 keys.
- B: 90 counts each pair twice, and asymmetric cryptography needs a public and a private key per person.
- C: This reverses the scaling. Symmetric key counts grow much faster with group size.
- D: Symmetric cryptography needs a unique shared key for every pair, not two keys per person.

</details>

## Question 7

At which layer of the OSI model does a router make forwarding decisions based on IP addresses?

- **A.** Layer 2, data link
- **B.** Layer 4, transport
- **C.** Layer 7, application
- **D.** Layer 3, network

<details>
<summary>Show answer</summary>

**Answer: D.** Knowing where devices and protocols sit in the OSI model helps you decide which control fits: for example a packet filter at layer 3 or 4 versus a web application firewall at layer 7.

- A: Layer 2 devices such as switches forward frames based on MAC addresses.
- B: Layer 4 handles end-to-end delivery with protocols such as TCP and UDP.
- C: Layer 7 is where application protocols such as HTTP operate.
- D: Correct. Routers work at the network layer and route packets using logical IP addresses.

</details>

## Question 8

A company needs a site-to-site IPsec VPN that keeps the content of traffic confidential between two offices. Which IPsec component provides confidentiality?

- **A.** Authentication Header (AH)
- **B.** Encapsulating Security Payload (ESP)
- **C.** Internet Key Exchange (IKE)
- **D.** Transport mode

<details>
<summary>Show answer</summary>

**Answer: B.** Site-to-site VPNs usually use ESP in tunnel mode, which encrypts the whole original packet and adds a new IP header between the gateways.

- A: AH provides integrity and origin authentication but does not encrypt the payload.
- B: Correct. ESP encrypts the payload and can also provide integrity and authentication.
- C: IKE negotiates security associations and keys; it does not itself protect the traffic.
- D: Transport mode is a way of applying AH or ESP, not a component that provides confidentiality on its own.

</details>

## Question 9

In a finance team, one employee can create a new supplier and also approve payments to that supplier. Which principle is violated?

- **A.** Need to know
- **B.** Defense in depth
- **C.** Separation of duties
- **D.** Fail secure

<details>
<summary>Show answer</summary>

**Answer: C.** Separation of duties prevents a single person from completing a sensitive process alone. Where staff numbers make it impossible, compensating controls such as independent review of logs are used.

- A: Need to know limits access to information required for a task; the problem here is combining incompatible duties.
- B: Defense in depth layers multiple controls; it does not address one person holding conflicting tasks.
- C: Correct. Creating a supplier and approving payments should be split so that fraud requires collusion.
- D: Fail secure describes how a system behaves when it fails.

</details>

## Question 10

Employees should sign in to a partner's web portal with their own corporate credentials, without the partner storing their passwords. Which approach fits best?

- **A.** Federated identity using SAML or OpenID Connect
- **B.** Creating local accounts on the partner portal with the same passwords
- **C.** Sharing one generic account for all employees
- **D.** Sending passwords to the partner by encrypted email

<details>
<summary>Show answer</summary>

**Answer: A.** Federation separates the identity provider from the service provider. The partner only receives a signed statement about who the user is, not the credential itself.

- A: Correct. The corporate identity provider authenticates the user and sends an assertion or token that the partner trusts.
- B: This stores passwords at the partner and duplicates identities, which is what the requirement wants to avoid.
- C: Shared accounts remove accountability and violate basic identity management practice.
- D: This still discloses credentials to a third party.

</details>

## Question 11

Before an external firm starts a penetration test, what is the most important thing to have in place?

- **A.** The latest vulnerability scanner licenses
- **B.** An announcement to all staff about the test date
- **C.** A list of all employee passwords
- **D.** Written authorization from senior management with an agreed scope and rules of engagement

<details>
<summary>Show answer</summary>

**Answer: D.** Rules of engagement define targets, timing, allowed techniques, contacts and how to handle discovered data. They protect both the organization and the testers.

- A: Tools are the tester's concern and are secondary to authorization.
- B: Announcing a test may be undesirable, for example when social engineering or detection is being tested.
- C: Handing over passwords would undermine the test and the organization's security.
- D: Correct. Without written permission and a defined scope, the test could be illegal and could disrupt the business.

</details>

## Question 12

A company wants assurance that a cloud provider's security controls not only were designed properly but actually operated effectively over the last year. Which report fits best?

- **A.** A SOC 2 Type I report
- **B.** A SOC 1 Type I report
- **C.** A marketing white paper from the provider
- **D.** A SOC 2 Type II report

<details>
<summary>Show answer</summary>

**Answer: D.** SOC 2 reports are typically shared under NDA with customers. SOC 3 is a shorter, general-use version without detailed test results.

- A: Type I reports on the design of controls at a single point in time.
- B: SOC 1 covers controls relevant to financial reporting, and Type I is a point-in-time report.
- C: A white paper is not an independent attestation.
- D: Correct. Type II covers the operating effectiveness of controls over a period, and SOC 2 addresses security and related trust services criteria.

</details>

## Question 13

A fire breaks out in a data center during business hours. What is the first priority?

- **A.** The safety of people
- **B.** Shutting down servers gracefully to protect data
- **C.** Activating the backup site
- **D.** Notifying customers about possible downtime

<details>
<summary>Show answer</summary>

**Answer: A.** CISSP questions about disasters and physical security consistently put people first. Any answer that risks human safety to protect assets is wrong.

- A: Correct. Human life and safety always come first, before systems, data or facilities.
- B: Protecting data matters, but never at the expense of human safety.
- C: Failing over is part of continuity, after people are safe.
- D: Communication follows once people are safe and the situation is assessed.

</details>

## Question 14

The business states it can lose at most 15 minutes of order data after an outage. Which metric does this define, and what does it mainly drive?

- **A.** Recovery time objective; it drives how quickly systems must be restored
- **B.** Maximum tolerable downtime; it drives the choice of alternate site
- **C.** Recovery point objective; it drives how often data must be backed up or replicated
- **D.** Mean time between failures; it drives hardware selection

<details>
<summary>Show answer</summary>

**Answer: C.** RPO looks backwards to the last good data; RTO looks forward to when service is back. Both come from the business impact analysis.

- A: RTO is the maximum acceptable downtime, not the maximum acceptable data loss.
- B: MTD is the longest outage the business can survive, not a data loss limit.
- C: Correct. An RPO of 15 minutes requires backups or replication at least every 15 minutes.
- D: MTBF measures reliability, not acceptable data loss.

</details>

## Question 15

Which measure most effectively prevents SQL injection in a web application?

- **A.** Hiding database error messages from users
- **B.** Parameterized queries (prepared statements)
- **C.** Encrypting the database at rest
- **D.** Running the web server on a non-standard port

<details>
<summary>Show answer</summary>

**Answer: B.** Parameterized queries are the primary defence; input validation and least-privilege database accounts add further layers.

- A: This makes attacks harder to tune but does not stop injected SQL from running.
- B: Correct. User input is passed as data and can never change the structure of the SQL statement.
- C: Encryption at rest protects stored data on disk, not queries sent by the application.
- D: Obscurity does not fix the underlying flaw.

</details>

## Question 16

At which point in the software development life cycle should security requirements first be defined?

- **A.** During testing, when vulnerabilities can be found
- **B.** After deployment, during the first penetration test
- **C.** During the requirements phase, alongside functional requirements
- **D.** During maintenance, when patches are applied

<details>
<summary>Show answer</summary>

**Answer: C.** Building security in from the start, for example with threat modelling during design, is cheaper and more effective than adding it at the end.

- A: Finding issues in testing is useful but late; security should already be part of the requirements.
- B: Fixing security after release is the most expensive option.
- C: Correct. Security requirements defined early shape the design and are far cheaper to meet than late fixes.
- D: Maintenance keeps software secure over time but cannot replace early requirements.

</details>

