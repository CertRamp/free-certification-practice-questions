# ISC2 Certified in Cybersecurity: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/isc2-cc/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/isc2-cc/

---

## Question 1

An attacker changes the amount of a bank transfer while it is being sent. Which security goal is violated?

- **A.** Confidentiality
- **B.** Integrity
- **C.** Availability
- **D.** Non-repudiation

<details>
<summary>Show answer</summary>

**Answer: B.** Hashes, digital signatures and access controls help protect integrity.

- A: Confidentiality is about unauthorized disclosure, not modification.
- B: Correct. Unauthorized modification of data violates integrity.
- C: Availability is about access to systems and data when needed.
- D: Non-repudiation prevents denying an action, which is not the main issue here.

</details>

## Question 2

Which of the following is a vulnerability rather than a threat?

- **A.** A hacker group targeting the company
- **B.** A flood in the region
- **C.** An unpatched software flaw on a server
- **D.** A phishing campaign

<details>
<summary>Show answer</summary>

**Answer: C.** Risk arises when a threat can exploit a vulnerability and cause impact.

- A: This is a threat actor.
- B: This is a natural threat.
- C: Correct. A vulnerability is a weakness that a threat could exploit.
- D: This is a threat event.

</details>

## Question 3

A company installs security cameras to discourage theft and record incidents. Which control types does this represent?

- **A.** Deterrent and detective
- **B.** Corrective and compensating
- **C.** Administrative only
- **D.** Preventive and recovery

<details>
<summary>Show answer</summary>

**Answer: A.** Controls are often classified by type (physical, technical, administrative) and by function (preventive, detective, corrective, deterrent).

- A: Correct. Visible cameras deter, and recordings help detect and investigate incidents.
- B: Cameras do not correct damage or replace another control.
- C: Cameras are physical controls, not policies.
- D: Cameras do not physically prevent theft or restore systems.

</details>

## Question 4

Which document describes mandatory, high-level management intent, such as 'all company data must be protected according to its classification'?

- **A.** A guideline
- **B.** A procedure
- **C.** A baseline
- **D.** A policy

<details>
<summary>Show answer</summary>

**Answer: D.** Standards, procedures and baselines put policies into practice.

- A: Guidelines are recommendations, not mandatory.
- B: Procedures describe step-by-step instructions.
- C: A baseline defines a minimum configuration.
- D: Correct. Policies state management intent and are mandatory.

</details>

## Question 5

A company must follow a law that requires protecting customer personal data. What is this an example of?

- **A.** A regulatory requirement that influences security policies and controls
- **B.** An optional guideline
- **C.** A technical vulnerability
- **D.** A threat actor

<details>
<summary>Show answer</summary>

**Answer: A.** Governance translates legal, regulatory and contractual requirements into policies and controls.

- A: Correct. Laws and regulations set requirements that the organization must meet.
- B: Laws are not optional.
- C: A law is not a weakness.
- D: A law is not an actor.

</details>

## Question 6

A user enters a password and then a code from an authenticator app. Why is this multifactor authentication?

- **A.** Because two passwords are used
- **B.** Because the code changes
- **C.** Because it combines something you know with something you have
- **D.** Because the user logs in twice

<details>
<summary>Show answer</summary>

**Answer: C.** Factor categories are something you know, something you have and something you are.

- A: Two passwords are the same factor.
- B: Changing codes alone do not define MFA.
- C: Correct. MFA uses factors from different categories.
- D: Logging in twice is not the definition of MFA.

</details>

## Question 7

Giving users only the access they need to perform their job is called what?

- **A.** Least privilege
- **B.** Defense in depth
- **C.** Separation of duties
- **D.** Single sign-on

<details>
<summary>Show answer</summary>

**Answer: A.** Least privilege reduces the damage a compromised account can cause.

- A: Correct. Least privilege limits access to what is necessary.
- B: Defense in depth layers multiple controls.
- C: Separation of duties splits critical tasks between people.
- D: SSO lets users sign in once to access several systems.

</details>

## Question 8

Access rights are assigned to job roles such as 'HR clerk', and users receive the rights of their role. Which access control model is this?

- **A.** Discretionary access control (DAC)
- **B.** Mandatory access control (MAC)
- **C.** Rule-based access control
- **D.** Role-based access control (RBAC)

<details>
<summary>Show answer</summary>

**Answer: D.** RBAC simplifies administration when people change jobs.

- A: In DAC, data owners grant access at their discretion.
- B: MAC uses labels and clearances set by the system.
- C: Rule-based control uses rules such as time of day.
- D: Correct. RBAC assigns permissions to roles rather than to individual users.

</details>

## Question 9

Which protocol should be used to browse websites securely?

- **A.** HTTP
- **B.** HTTPS
- **C.** FTP
- **D.** Telnet

<details>
<summary>Show answer</summary>

**Answer: B.** HTTPS uses port 443 by default; HTTP uses port 80.

- A: HTTP sends data in clear text.
- B: Correct. HTTPS encrypts web traffic with TLS.
- C: FTP transfers files and is unencrypted by default.
- D: Telnet is an unencrypted remote terminal protocol.

</details>

## Question 10

A company runs virtual machines in an IaaS cloud. Who is responsible for patching the guest operating system?

- **A.** The cloud provider only
- **B.** Nobody; cloud systems do not need patching
- **C.** The customer
- **D.** The internet service provider

<details>
<summary>Show answer</summary>

**Answer: C.** The customer's share of responsibility decreases from IaaS to PaaS to SaaS.

- A: In IaaS the provider manages the underlying infrastructure, not the guest OS.
- B: All operating systems need patching.
- C: Correct. Under the shared responsibility model, the customer manages the guest OS in IaaS.
- D: ISPs provide connectivity, not OS management.

</details>

## Question 11

What is the main goal of the containment step in incident response?

- **A.** To find out who is responsible for the attack
- **B.** To limit the spread and impact of the incident
- **C.** To write the final report
- **D.** To buy new hardware

<details>
<summary>Show answer</summary>

**Answer: B.** After containment come eradication, recovery and lessons learned.

- A: Attribution is not the goal of containment.
- B: Correct. Containment stops the incident from getting worse.
- C: Reporting comes later.
- D: Purchasing is not part of containment.

</details>

## Question 12

What is the difference between a business continuity plan (BCP) and a disaster recovery plan (DRP)?

- **A.** They are the same document
- **B.** The DRP covers the whole business, the BCP only IT
- **C.** The BCP is only for natural disasters
- **D.** The BCP keeps critical business functions running; the DRP restores IT systems and data after a disruption

<details>
<summary>Show answer</summary>

**Answer: D.** Both rely on a business impact analysis to set priorities.

- A: They have different focus areas.
- B: This reverses the scope.
- C: BCP covers many kinds of disruption.
- D: Correct. DRP is usually part of the broader BCP.

</details>

