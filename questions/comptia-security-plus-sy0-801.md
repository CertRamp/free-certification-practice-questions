# CompTIA Security+ (SY0-801): free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/comptia-security-plus-sy0-801/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/comptia-security-plus-sy0-801/

---

## Question 1

A company installs CCTV cameras in its data center to record who enters. Which control type and category is this?

- **A.** Technical, preventive
- **B.** Physical, detective
- **C.** Managerial, corrective
- **D.** Operational, compensating

<details>
<summary>Show answer</summary>

**Answer: B.** Locks and fences would be physical preventive controls; cameras mainly detect and record.

- A: Cameras do not prevent entry.
- B: Correct. Cameras are physical controls that detect and record activity.
- C: Managerial controls are policies and processes.
- D: Cameras are not a substitute for another control here.

</details>

## Question 2

A developer must store user passwords so that the original passwords cannot be recovered even if the database leaks. What is the best approach?

- **A.** Encrypt passwords with AES and store the key in the same database
- **B.** Encode passwords with Base64
- **C.** Hash passwords with a salt using a slow algorithm designed for passwords
- **D.** Store passwords in plain text in a restricted table

<details>
<summary>Show answer</summary>

**Answer: C.** Key stretching algorithms such as bcrypt, scrypt or Argon2 are designed for this.

- A: An attacker with the database would get the key too.
- B: Encoding is reversible and provides no security.
- C: Correct. Salted, slow hashing resists rainbow tables and brute force.
- D: Plain text is never acceptable.

</details>

## Question 3

Logs show hundreds of failed logins for many different usernames from one IP address, each username tried with the same few common passwords. What attack is this most likely?

- **A.** Pass-the-hash
- **B.** Password spraying
- **C.** SQL injection
- **D.** Birthday attack

<details>
<summary>Show answer</summary>

**Answer: B.** Lockout policies per account are less effective against spraying; MFA and monitoring help.

- A: Pass-the-hash reuses captured hashes, not guessed passwords.
- B: Correct. A few common passwords are tried against many accounts to avoid lockouts.
- C: SQL injection targets application input fields.
- D: A birthday attack targets hash collisions.

</details>

## Question 4

A well-funded group with long-term goals breaches government networks and remains hidden for months to gather intelligence. Which threat actor fits best?

- **A.** Unskilled attacker
- **B.** Hacktivist
- **C.** Insider threat
- **D.** Nation-state actor

<details>
<summary>Show answer</summary>

**Answer: D.** Such campaigns are often called advanced persistent threats (APTs).

- A: Unskilled attackers lack resources and persistence.
- B: Hacktivists usually seek publicity for a cause.
- C: The scenario describes an external group.
- D: Correct. Nation-states have resources and pursue long-term espionage.

</details>

## Question 5

Employees paste confidential source code into a public generative AI chatbot to get help with bugs. What is the main risk?

- **A.** Data leakage of sensitive information to a third party
- **B.** Denial of service against the chatbot
- **C.** Physical theft of laptops
- **D.** Expired TLS certificates

<details>
<summary>Show answer</summary>

**Answer: A.** Acceptable use policies, approved tools and DLP controls reduce this risk.

- A: Correct. Prompts may be stored or used outside the company's control.
- B: This is not the main risk to the company.
- C: This is unrelated to the scenario.
- D: This is unrelated to AI usage.

</details>

## Question 6

Under the shared responsibility model for IaaS, who is typically responsible for patching the guest operating system of a virtual machine?

- **A.** The cloud provider
- **B.** The customer
- **C.** The internet service provider
- **D.** Nobody, because cloud VMs patch themselves

<details>
<summary>Show answer</summary>

**Answer: B.** In SaaS the provider takes on much more responsibility.

- A: The provider secures the underlying infrastructure, not the guest OS in IaaS.
- B: Correct. In IaaS the customer manages the OS, applications and data.
- C: The ISP has no role in patching cloud VMs.
- D: Patching is not automatic unless the customer configures it.

</details>

## Question 7

A business requires that after an outage, no more than 15 minutes of data may be lost. Which metric expresses this requirement?

- **A.** Recovery time objective (RTO)
- **B.** Mean time between failures (MTBF)
- **C.** Recovery point objective (RPO)
- **D.** Mean time to repair (MTTR)

<details>
<summary>Show answer</summary>

**Answer: C.** Backup and replication frequency must meet the RPO.

- A: RTO is the maximum acceptable downtime.
- B: MTBF measures reliability.
- C: Correct. RPO defines the maximum acceptable data loss measured in time.
- D: MTTR measures average repair time.

</details>

## Question 8

A new web server will be placed in production. Which action best reduces its attack surface?

- **A.** Leave all default services enabled for flexibility
- **B.** Share the admin password with the whole team
- **C.** Disable logging to improve performance
- **D.** Disable unnecessary services and ports and change default credentials

<details>
<summary>Show answer</summary>

**Answer: D.** Secure baselines document required hardening settings.

- A: Unneeded services increase the attack surface.
- B: This weakens accountability and security.
- C: Logging is needed for detection.
- D: Correct. Hardening removes unneeded functionality.

</details>

## Question 9

A company wants employees to sign in once and access several cloud applications without separate passwords. What should it implement?

- **A.** Single sign-on with a federated identity provider
- **B.** Separate local accounts in each application
- **C.** Shared accounts for each department
- **D.** Password hints stored in the browser

<details>
<summary>Show answer</summary>

**Answer: A.** Protocols such as SAML or OpenID Connect are commonly used for SSO.

- A: Correct. SSO lets one authentication grant access to multiple applications.
- B: This is the opposite of SSO.
- C: Shared accounts remove accountability.
- D: This does not provide SSO.

</details>

## Question 10

During incident response, the team has isolated an infected host from the network. According to the usual incident response process, what comes next?

- **A.** Preparation
- **B.** Lessons learned
- **C.** Eradication, removing the malware and its root cause
- **D.** Detection

<details>
<summary>Show answer</summary>

**Answer: C.** Containment limits damage; eradication removes the threat; recovery restores normal operations.

- A: Preparation happens before incidents.
- B: Lessons learned comes at the end.
- C: Correct. After containment comes eradication, then recovery.
- D: Detection already happened.

</details>

## Question 11

Which document defines what employees may and may not do with company IT systems?

- **A.** Acceptable use policy
- **B.** Service level agreement
- **C.** Business impact analysis
- **D.** Network diagram

<details>
<summary>Show answer</summary>

**Answer: A.** Employees typically acknowledge the AUP during onboarding.

- A: Correct. An AUP sets rules for using company systems.
- B: An SLA defines service commitments between parties.
- C: A BIA assesses the impact of disruptions.
- D: A diagram documents network topology.

</details>

## Question 12

A company decides to buy cyber insurance to cover potential losses from ransomware. Which risk response is this?

- **A.** Risk acceptance
- **B.** Risk avoidance
- **C.** Risk mitigation
- **D.** Risk transfer

<details>
<summary>Show answer</summary>

**Answer: D.** Transfer does not remove the risk itself; the company still needs controls.

- A: Acceptance means taking no further action.
- B: Avoidance means stopping the risky activity.
- C: Mitigation reduces likelihood or impact through controls.
- D: Correct. Insurance transfers part of the financial impact to another party.

</details>

