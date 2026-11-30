# ISC2 Certified Cloud Security Professional: free practice questions

24 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/isc2-ccsp/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/isc2-ccsp/

---

## Question 1

A finance team wants to charge each business unit for the cloud resources it actually consumes. Which essential characteristic of cloud computing makes this possible?

- **A.** Rapid elasticity
- **B.** Resource pooling
- **C.** Measured service
- **D.** Broad network access

<details>
<summary>Show answer</summary>

**Answer: C.** NIST SP 800-145 lists five essential characteristics. Measured service is the one that makes usage transparent to both provider and customer, and therefore billable and chargeable.

- A: Elasticity is about scaling capacity up and down quickly, not about metering what was used.
- B: Pooling describes the provider serving many tenants from shared resources; it does not by itself report consumption per consumer.
- C: Correct. Resource usage is monitored, controlled and reported, which is the basis for chargeback and pay-per-use billing.
- D: This describes access over the network from many client types, not usage reporting.

</details>

## Question 2

A company deploys its own web application on a PaaS offering. The provider manages and patches the operating system and the runtime. Which task remains primarily the customer's responsibility?

- **A.** Securing the application code and configuring access to its data
- **B.** Patching the operating system underneath the runtime
- **C.** Physical security of the data center
- **D.** Maintaining the hypervisor

<details>
<summary>Show answer</summary>

**Answer: A.** The further up the stack a service goes (IaaS → PaaS → SaaS), the more the provider manages. In PaaS, the customer's responsibility shrinks to the application, its configuration, access management and the data.

- A: Correct. In PaaS the customer still owns the application, its configuration, its identities and the data it processes.
- B: In PaaS the provider manages the operating system, so patching it is the provider's job.
- C: Physical security is always the provider's responsibility in public cloud service models.
- D: The virtualization layer is part of the provider's infrastructure in every public cloud service model.

</details>

## Question 3

During a business impact analysis, the owner of an order system states that the business can afford to lose at most 15 minutes of transactions after an outage. Which metric has the owner just defined?

- **A.** Recovery time objective (RTO)
- **B.** Maximum tolerable downtime (MTD)
- **C.** Service level agreement (SLA)
- **D.** Recovery point objective (RPO)

<details>
<summary>Show answer</summary>

**Answer: D.** RPO answers 'how much data can we lose?' and drives backup and replication frequency. RTO answers 'how fast must we be back?' and drives the recovery architecture.

- A: RTO is the target time to restore the service, not the amount of data that may be lost.
- B: MTD is how long the business function can be unavailable before the damage becomes unacceptable.
- C: An SLA is a contractual commitment; it may contain RPO/RTO values but is not itself the metric.
- D: Correct. RPO is the maximum tolerable data loss, expressed as a point in time before the incident.

</details>

## Question 4

A SOC uses a machine-learning model for anomaly detection that is retrained every week on recent telemetry. An attacker slowly increases malicious activity over several weeks so that the model learns to treat it as normal. Which control MOST directly reduces this risk?

- **A.** Encrypting the trained model at rest
- **B.** Validating the training data before each retraining, for example against a trusted baseline with review of unexpected drift
- **C.** Requiring MFA for SOC analysts
- **D.** Increasing the size of the model

<details>
<summary>Show answer</summary>

**Answer: B.** When a model learns from data an attacker can influence, the training data becomes an attack surface. Data source validation, baselining and human review of drift are the relevant controls.

- A: Encryption at rest protects the confidentiality of the stored model file, but the poisoned data arrives through the legitimate training pipeline.
- B: Correct. This is a training-data poisoning attack; checking what goes into the training set addresses the root cause.
- C: MFA protects analyst accounts; the attacker never needs analyst access to influence the telemetry.
- D: A larger model learns the poisoned pattern just as well; capacity is not a security control.

</details>

## Question 5

In the cloud secure data lifecycle (create, store, use, share, archive, destroy), in which phase should data ideally be classified?

- **A.** Store
- **B.** Create
- **C.** Share
- **D.** Archive

<details>
<summary>Show answer</summary>

**Answer: B.** Classification drives everything downstream: encryption, access, retention, deletion. The earliest point, creation, is therefore the right one.

- A: Storage controls depend on the classification, so classification should already exist when data is stored.
- B: Correct. Classifying data when it is created or first acquired means the right controls can follow it through every later phase.
- C: By the time data is shared, a missing classification may already have led to the wrong controls.
- D: Archiving relies on the classification for retention decisions; it is far too late to classify then.

</details>

## Question 6

An analytics platform must not hold real card numbers. The numbers are to be replaced with substitute values that have no mathematical relationship to the originals, while an authorised payment system can still look up the original through a separate, secured store. Which technique fits?

- **A.** Hashing
- **B.** Format-preserving encryption
- **C.** Static data masking
- **D.** Tokenization

<details>
<summary>Show answer</summary>

**Answer: D.** The key phrases are 'no mathematical relationship' and 'separate store to look up the original'. That is the definition of tokenization with a token vault.

- A: A hash is mathematically derived from the original and cannot be reversed to look up the original value.
- B: The ciphertext is mathematically derived from the original using a key: exactly what the requirement excludes.
- C: Masking replaces or hides values permanently; there is no secured store to look up the original.
- D: Correct. In vault-based tokenization, tokens are random substitutes and the mapping to the original lives only in a separate, secured token vault.

</details>

## Question 7

A customer leaves a public IaaS provider and must make sure its data on the provider's shared storage cannot be recovered. Physical destruction of the disks is not possible. What is the BEST approach?

- **A.** Cryptographic erasure: destroying the keys used to encrypt the data
- **B.** Degaussing the storage media
- **C.** Deleting the volumes through the provider's console
- **D.** Overwriting the volumes several times

<details>
<summary>Show answer</summary>

**Answer: A.** In the cloud, crypto-shredding is the practical sanitisation method. It only works if all copies of the data were encrypted from the start and every copy of the key can be verifiably destroyed, which is easiest when the customer controls the keys.

- A: Correct. If all copies were encrypted and every copy of the key is destroyed, the remaining ciphertext is unreadable.
- B: The customer has no physical access to multi-tenant media, and degaussing does not work on SSDs anyway.
- C: A logical delete may leave recoverable data remnants on the underlying storage.
- D: On virtualised, distributed storage the customer cannot verify that every physical copy and block was overwritten.

</details>

## Question 8

Legal informs the security team that mailbox data of three employees is subject to a legal hold. The retention policy would automatically delete part of that data next week. What should the team do?

- **A.** Let the retention policy run, because policies must be applied consistently
- **B.** Archive the data to cheaper storage and delete the originals
- **C.** Suspend deletion for the data in scope of the hold until Legal releases it
- **D.** Delete the data now and restore it from backup if the court asks

<details>
<summary>Show answer</summary>

**Answer: C.** Retention policies must provide a way to exempt data from deletion when a legal hold applies, and to release it again when the hold ends.

- A: Deleting data under a legal hold can amount to destruction of evidence; the hold takes precedence.
- B: Changing location is fine only if integrity and the chain of custody are preserved: deleting originals as part of a workaround risks both.
- C: Correct. A legal hold overrides normal retention and deletion for the data it covers.
- D: Backups may not exist or be complete, and intentional deletion would still breach the hold.

</details>

## Question 9

Why are Type 1 hypervisors generally preferred over Type 2 hypervisors in cloud data centers from a security perspective?

- **A.** They encrypt all virtual machine memory automatically
- **B.** They never need to be patched
- **C.** They let guest VMs share memory directly with each other
- **D.** They run directly on the hardware, so there is no general-purpose host operating system to attack

<details>
<summary>Show answer</summary>

**Answer: D.** A Type 2 hypervisor runs as an application on a host OS, which adds that OS and everything running on it to the attack surface. A bare-metal Type 1 hypervisor avoids that layer.

- A: Memory encryption depends on specific hardware and configuration; it is not a property of Type 1 hypervisors as such.
- B: Every hypervisor has vulnerabilities and must be patched.
- C: Direct memory sharing between tenants would weaken isolation, not strengthen it.
- D: Correct. Removing the host OS layer reduces the attack surface.

</details>

## Question 10

A data center design must allow any component on the power and cooling paths to be taken offline for planned maintenance without affecting IT operations. Full fault tolerance against unplanned failures is not required. Which Uptime Institute tier matches this requirement?

- **A.** Tier I
- **B.** Tier II
- **C.** Tier III
- **D.** Tier IV

<details>
<summary>Show answer</summary>

**Answer: C.** The key words are 'planned maintenance without affecting operations': concurrent maintainability, which is Tier III. Fault tolerance would point to Tier IV.

- A: Tier I is basic capacity without redundant components; maintenance usually requires a shutdown.
- B: Tier II adds redundant capacity components, but the distribution path is not concurrently maintainable.
- C: Correct. Tier III is defined as concurrently maintainable.
- D: Tier IV adds fault tolerance, which goes beyond what the requirement asks for.

</details>

## Question 11

To limit the impact of a region-wide outage at its cloud provider, a company deploys a critical workload actively in two regions. Which risk treatment is this?

- **A.** Risk mitigation
- **B.** Risk transfer
- **C.** Risk avoidance
- **D.** Risk acceptance

<details>
<summary>Show answer</summary>

**Answer: A.** Adding redundancy is a classic mitigation: the risk still exists, but its likelihood of causing an outage or its impact is reduced.

- A: Correct. The company adds a control that reduces the impact of the risk.
- B: Transfer shifts the financial impact to a third party, for example through insurance or contract terms.
- C: Avoidance would mean not running the workload in that environment at all.
- D: Acceptance would mean taking no further action and living with the risk.

</details>

## Question 12

A team wants to test its disaster recovery plan by actually bringing up systems at the recovery site and processing data there, while production keeps running normally. Which type of test is this?

- **A.** Tabletop exercise
- **B.** Parallel test
- **C.** Full interruption test
- **D.** Checklist review

<details>
<summary>Show answer</summary>

**Answer: B.** Parallel tests give real evidence that the recovery site works without putting production at risk. Full interruption tests give the strongest evidence but carry real business risk.

- A: A tabletop walks through the plan in discussion; no systems are actually brought up.
- B: Correct. Recovery systems are activated and run alongside production, which is not interrupted.
- C: Here production is actually shut down and operations move to the recovery site: the most disruptive option.
- D: A checklist review only verifies that the plan's contents and contact details are complete and current.

</details>

## Question 13

During threat modeling, the team notes that users could deny having approved a payment because the application does not record who approved what and when. Which STRIDE category does this threat belong to?

- **A.** Repudiation
- **B.** Spoofing
- **C.** Tampering
- **D.** Information disclosure

<details>
<summary>Show answer</summary>

**Answer: A.** Repudiation threats are countered with non-repudiation controls: reliable, tamper-evident audit logs and, where needed, digital signatures.

- A: Correct. Repudiation is the ability to deny an action because there is no reliable evidence of it.
- B: Spoofing is pretending to be someone else, for example with stolen credentials.
- C: Tampering is unauthorised modification of data or code.
- D: Information disclosure means exposing data to people who should not see it.

</details>

## Question 14

Developers want every build to fail automatically if it includes an open-source library with a known, published vulnerability. Which tool type should be added to the pipeline?

- **A.** Static application security testing (SAST)
- **B.** Dynamic application security testing (DAST)
- **C.** Fuzz testing
- **D.** Software composition analysis (SCA)

<details>
<summary>Show answer</summary>

**Answer: D.** Third-party and open-source components are part of the software supply chain. SCA, ideally together with a software bill of materials, makes that supply chain visible.

- A: SAST analyses your own source code for insecure patterns; it is not designed to inventory third-party libraries against vulnerability databases.
- B: DAST tests the running application from the outside and cannot reliably name the vulnerable library version.
- C: Fuzzing feeds unexpected input to find unknown flaws; it does not check dependencies against known vulnerabilities.
- D: Correct. SCA inventories dependencies and matches them against known vulnerabilities and licence data.

</details>

## Question 15

Employees sign in to a SaaS application through the company's identity provider. The SaaS application accepts the SAML assertion it receives and grants access. In this federation, what role does the SaaS application play?

- **A.** Identity provider
- **B.** Cloud access security broker
- **C.** Service provider (relying party)
- **D.** Certificate authority

<details>
<summary>Show answer</summary>

**Answer: C.** In federated identity, the identity provider authenticates and asserts; the service provider (relying party) trusts the assertion and authorises access.

- A: The identity provider is the company system that authenticates users and issues assertions.
- B: A CASB sits between users and cloud services to enforce policy; it is not a party in the SAML trust relationship described.
- C: Correct. The SaaS application relies on assertions from the identity provider instead of authenticating users itself.
- D: A certificate authority issues certificates; it does not consume authentication assertions.

</details>

## Question 16

A tester replays the same 'apply discount' API call 50 times to check whether a single voucher can be redeemed more than once. Which kind of testing is this?

- **A.** Regression testing
- **B.** Abuse case testing
- **C.** Load testing
- **D.** Unit testing

<details>
<summary>Show answer</summary>

**Answer: B.** Abuse (or misuse) cases describe how features can be used against the business. They complement functional tests, which only prove that the feature works as intended.

- A: Regression testing checks that existing functionality still works after a change.
- B: Correct. The tester deliberately misuses a legitimate feature to see whether business rules can be bypassed.
- C: Load testing measures performance under volume; the goal here is misuse, not performance.
- D: Unit tests check individual functions in isolation, usually written by developers for expected behaviour.

</details>

## Question 17

The same storage outage has caused three separate incidents this month. Each time the service was restored quickly, but nobody has found out why it keeps happening. Which process should take this on?

- **A.** Incident management
- **B.** Release management
- **C.** Problem management
- **D.** Capacity management

<details>
<summary>Show answer</summary>

**Answer: C.** Incidents are about restoring service; problems are about the cause. Recurring incidents are the typical trigger for a problem record.

- A: Incident management restores service as quickly as possible; it did that each time.
- B: Release management plans and controls the rollout of releases.
- C: Correct. Problem management identifies and removes the underlying root cause of recurring incidents.
- D: Capacity management ensures there are enough resources; it may contribute, but finding the root cause is problem management.

</details>

## Question 18

A virtual machine in IaaS shows clear signs of compromise. The organisation may need to take legal action later. What should be done FIRST from the options below?

- **A.** Capture memory and a disk snapshot, and record hashes of what was collected
- **B.** Terminate the instance to stop the attack
- **C.** Reboot the instance to clear malicious processes
- **D.** Restore the instance from the last clean backup

<details>
<summary>Show answer</summary>

**Answer: A.** Collect in order of volatility and document everything. In IaaS, memory capture and snapshots are the customer's main tools, ideally alongside isolating the instance's network access. Anything at or below the hypervisor depends on the provider.

- A: Correct. This preserves volatile and persistent evidence and supports the chain of custody.
- B: Terminating the instance destroys volatile evidence and possibly the disk.
- C: A reboot wipes memory contents, which often hold the most valuable evidence.
- D: Restoring overwrites the evidence before it has been collected.

</details>

## Question 19

A company wants to run a penetration test against its own workloads hosted on a public cloud platform. What should it do FIRST?

- **A.** Start with automated scans to keep the impact low
- **B.** Include the provider's management plane in scope to test it thoroughly
- **C.** Inform other tenants on the same hosts
- **D.** Review the provider's penetration testing policy and obtain any approvals it requires

<details>
<summary>Show answer</summary>

**Answer: D.** In the cloud you test your own resources within the provider's rules. Ignoring them can breach the contract and, in the worst case, affect other customers.

- A: Even scans may be restricted by the provider's terms; check the rules before testing anything.
- B: Testing the provider's shared infrastructure is normally prohibited and could affect other tenants.
- C: Customers cannot identify co-tenants, and testing must not target them in the first place.
- D: Correct. The provider's terms define what may be tested, how, and whether notification or approval is needed.

</details>

## Question 20

An EU-based company uses a SaaS provider to process its customers' personal data on its behalf. A personal data breach occurs at the provider. Under the GDPR, who is responsible for notifying the supervisory authority?

- **A.** The SaaS provider, because the breach happened on its systems
- **B.** The customer, as the controller
- **C.** Nobody, if the data was stored outside the EU
- **D.** The affected data subjects themselves

<details>
<summary>Show answer</summary>

**Answer: B.** Communication duties follow data roles. That is why contracts with cloud providers must define how and how quickly the provider reports incidents to the customer.

- A: As a processor, the provider must inform the controller without undue delay: the notification to the authority is the controller's duty.
- B: Correct. Under GDPR Article 33, the controller notifies the supervisory authority; the processor must inform the controller.
- C: GDPR obligations can apply regardless of where the data is stored.
- D: Data subjects must be informed by the controller when the breach is likely to result in a high risk (Article 34), but they do not notify the authority.

</details>

## Question 21

A customer wants independent assurance that a cloud provider's security controls not only exist but operated effectively over a period of several months. Which report should the customer ask for?

- **A.** SOC 1 Type I
- **B.** SOC 2 Type I
- **C.** SOC 3
- **D.** SOC 2 Type II

<details>
<summary>Show answer</summary>

**Answer: D.** Two questions decide the report: what is covered (SOC 1 financial reporting, SOC 2 trust services criteria such as security) and when (Type I a point in time, Type II a period).

- A: SOC 1 covers controls relevant to financial reporting, and Type I only looks at one point in time.
- B: Type I assesses the design of controls at a single point in time, not their operation over a period.
- C: A SOC 3 is a short general-use summary without the detailed test results.
- D: Correct. SOC 2 covers security-related trust services criteria, and Type II tests operating effectiveness over a period.

</details>

## Question 22

A retailer stores its customers' personal data in a SaaS CRM. The CRM provider only processes the data on the retailer's documented instructions. Which roles do they have under the GDPR?

- **A.** The retailer is the controller and the CRM provider is the processor
- **B.** The retailer is the processor and the CRM provider is the controller
- **C.** Both are joint controllers
- **D.** The CRM provider is the data subject

<details>
<summary>Show answer</summary>

**Answer: A.** Accountability stays with the controller even when processing is outsourced. That is why the contract (a data processing agreement) and the provider's assurance reports matter.

- A: Correct. The retailer decides why and how the data is processed; the provider processes it on the retailer's behalf.
- B: The roles are reversed: the party that decides purposes and means is the controller.
- C: Joint control requires both to determine purposes and means together, which is not the case here.
- D: Data subjects are the individuals the data is about: here, the retailer's customers.

</details>

## Question 23

Which ISO/IEC standard series provides guidance on electronic discovery (eDiscovery)?

- **A.** ISO/IEC 27017
- **B.** ISO/IEC 27018
- **C.** ISO/IEC 27050
- **D.** ISO/IEC 27037

<details>
<summary>Show answer</summary>

**Answer: C.** Several 270xx standards appear in cloud security work. Knowing which one covers what (27017 cloud controls, 27018 PII in public cloud, 27037 evidence handling, 27050 eDiscovery) helps you pick the right standard in a scenario.

- A: ISO/IEC 27017 gives information security controls for cloud services.
- B: ISO/IEC 27018 covers the protection of personally identifiable information in public clouds.
- C: Correct. The ISO/IEC 27050 series addresses electronic discovery.
- D: ISO/IEC 27037 covers identifying, collecting, acquiring and preserving digital evidence: related, but not eDiscovery.

</details>

## Question 24

A SaaS provider's SOC 2 report uses the carve-out method for the IaaS provider that hosts the service. What does this mean for the SaaS customer?

- **A.** The IaaS provider's controls were tested as part of the SaaS provider's report
- **B.** The customer should obtain other assurance for the IaaS provider, such as that provider's own report
- **C.** The report is invalid and must be rejected
- **D.** The IaaS provider has no relevant controls

<details>
<summary>Show answer</summary>

**Answer: B.** Always read the scope section of an audit report. Carved-out subservice organisations and complementary user entity controls show where your own assurance work starts.

- A: That describes the inclusive method. With carve-out, the subservice organisation's controls are excluded.
- B: Correct. The carved-out controls are outside the auditor's opinion, so the customer needs separate assurance for them.
- C: Carve-out is a recognised and common method; it limits the scope but does not invalidate the report.
- D: The controls exist; they simply were not tested in this report.

</details>

