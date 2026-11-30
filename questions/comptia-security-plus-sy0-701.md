# CompTIA Security+ (SY0-701): free practice questions

30 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/comptia-security-plus-sy0-701/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/comptia-security-plus-sy0-701/

---

## Question 1

A company fixes signs at every entrance stating that the premises are monitored by CCTV and that intruders will be prosecuted. Which type of control do the signs primarily represent?

- **A.** Preventive
- **B.** Deterrent
- **C.** Compensating
- **D.** Corrective

<details>
<summary>Show answer</summary>

**Answer: B.** Deterrent controls work on the attacker's decision: warning signs, visible cameras and login banners make an attack look less attractive. The CCTV system itself would be detective, but the sign announcing it is a deterrent.

- A: A preventive control physically or technically stops an action, such as a locked door. A sign does not stop anyone from entering.
- B: Correct. The signs aim to discourage an attacker from trying in the first place, which is the purpose of a deterrent control.
- C: A compensating control replaces a control that cannot be implemented. Nothing here is being substituted.
- D: Corrective controls fix or limit damage after an incident, such as restoring from backup.

</details>

## Question 2

An online retailer wants to stop storing card numbers in its order database. Each card number should be replaced with a random value that has no mathematical relationship to the original, while a separate secured system can map the value back when a refund is processed. Which technique meets this requirement?

- **A.** Hashing
- **B.** Data masking
- **C.** Steganography
- **D.** Tokenisation

<details>
<summary>Show answer</summary>

**Answer: D.** Tokenisation removes the sensitive value from the application's systems entirely, because the token cannot be reversed mathematically. Only the token vault can map it back, which narrows the scope of systems that hold card data.

- A: Hashing is one-way. The original card number cannot be recovered for a refund.
- B: Masking hides part of the value (for example showing only the last four digits); it does not provide a mapped substitute that can be reversed through a separate system.
- C: Steganography hides data inside other data, such as an image. It does not remove card numbers from the database.
- D: Correct. Tokenisation replaces sensitive data with a random token and keeps the mapping in a separate, protected token vault.

</details>

## Question 3

A company is building a zero trust architecture with a control plane and a data plane. When a user requests an internal application, one component decides whether to grant access, and another component in the data plane actually allows, monitors and terminates the connection. Which component is the second one?

- **A.** Policy engine
- **B.** Policy administrator
- **C.** Policy enforcement point
- **D.** Implicit trust zone

<details>
<summary>Show answer</summary>

**Answer: C.** In the zero trust model the policy engine decides, the policy administrator relays the decision, and the policy enforcement point applies it in the data plane. Every request passes through the enforcement point instead of being trusted because of its network location.

- A: The policy engine makes the grant or deny decision from policy and signals. It sits in the control plane and does not carry the connection.
- B: The policy administrator turns the decision into commands that open or close the path. It is also a control plane component, not the point in the data path.
- C: Correct. The policy enforcement point sits in the data plane between subject and resource and enables, monitors and ends the session as instructed.
- D: An implicit trust zone is the area behind the enforcement point where entities are trusted. It is a zone, not a component that enforces decisions.

</details>

## Question 4

A change advisory board is reviewing a request to upgrade the firmware on the core firewall during Saturday night's maintenance window. Before approving it, the board asks how the team will return the firewall to its previous working state if the upgrade causes an outage. Which part of the change request answers this?

- **A.** Impact analysis
- **B.** Backout plan
- **C.** Maintenance window
- **D.** Standard operating procedure

<details>
<summary>Show answer</summary>

**Answer: B.** The objectives list approval, impact analysis, test results, backout plan, maintenance window and SOPs as parts of change management. A tested backout plan keeps downtime short when a change goes wrong.

- A: Impact analysis assesses which systems and users the change could affect and how risky it is. It does not define the steps for reverting.
- B: Correct. A backout plan documents how to roll the change back and restore the previous state if it fails.
- C: The maintenance window defines when the change is carried out, not how to undo it.
- D: An SOP documents the routine way to perform a task. It is not the change-specific plan for reverting a failed upgrade.

</details>

## Question 5

Authentication logs show one external IP address attempting to sign in to 400 different user accounts over an hour. Each account receives only one or two attempts, all using the password "Autumn2026!". No account is locked out. What is the most likely attack?

- **A.** Password spraying
- **B.** Brute force against a single account
- **C.** Privilege escalation
- **D.** Birthday attack

<details>
<summary>Show answer</summary>

**Answer: A.** Spraying turns the usual brute-force pattern around: many accounts, few passwords. Look for many distinct usernames from one source, a repeated password and attempts that stay below the lockout threshold.

- A: Correct. One or a few common passwords tried against many accounts, slowly enough to avoid lockout, is the signature of password spraying.
- B: A brute-force attack tries many passwords against one account and would usually trigger lockout.
- C: Privilege escalation happens after access is gained; these are failed sign-in attempts.
- D: A birthday attack targets hash collisions, not online logins.

</details>

## Question 6

Several employees receive a text message on their mobile phones claiming to be from the company's parcel courier, asking them to follow a link to pay a small customs fee. Which threat vector is being used?

- **A.** Vishing
- **B.** Whaling
- **C.** Smishing
- **D.** Typosquatting

<details>
<summary>Show answer</summary>

**Answer: C.** The objectives list message-based vectors such as SMS and instant messaging alongside email and voice. The delivery channel gives the attack its name: phishing by email, smishing by text, vishing by voice.

- A: Vishing uses voice calls, not text messages.
- B: Whaling targets senior executives specifically; this message went to ordinary employees.
- C: Correct. Smishing is phishing delivered by SMS or other text messages.
- D: Typosquatting relies on users mistyping a domain name; here the user is sent a link directly.

</details>

## Question 7

A factory runs a legacy controller whose operating system is end-of-life and can no longer be patched. Production depends on it for another two years. Which mitigation best reduces the risk in the meantime?

- **A.** Encrypt the controller's local storage
- **B.** Isolate it on a dedicated network segment with strict access control lists
- **C.** Enable automatic updates
- **D.** Decommission it immediately

<details>
<summary>Show answer</summary>

**Answer: B.** When a vulnerable system cannot be patched or retired, reduce who can talk to it. Segmentation, isolation and access control lists are the standard compensating approach for legacy and operational technology.

- A: Encryption protects data at rest but does nothing against network-based exploitation of the unpatched operating system.
- B: Correct. Segmentation and ACLs limit which systems can reach the controller, shrinking the attack surface when patching is impossible.
- C: The system is end-of-life; no further updates will be delivered.
- D: Decommissioning removes the risk but ignores the stated business requirement to keep it running.

</details>

## Question 8

Shortly after a chemical company announces a new pipeline project, its public website is defaced with a message criticising the project's environmental impact, and a group claims responsibility on social media. No data was stolen and no ransom was demanded. Which threat actor is most likely responsible?

- **A.** Organized crime
- **B.** Nation-state
- **C.** Insider threat
- **D.** Hacktivist

<details>
<summary>Show answer</summary>

**Answer: D.** Motivation is the key to identifying a threat actor: financial gain points to organized crime, espionage to nation-states, and philosophical or political beliefs to hacktivists. Defacing a website and announcing it publicly serves the message, not profit.

- A: Organized crime is driven by financial gain. With no ransom and no data theft, there is no money in this attack.
- B: Nation-state actors are well resourced and usually pursue espionage or strategic goals quietly. A public defacement over an environmental issue does not fit.
- C: Nothing points to an employee or contractor. The attackers are an outside group claiming the attack publicly.
- D: Correct. Hacktivists act on philosophical or political beliefs, and defacement with a public claim of responsibility is a typical tactic.

</details>

## Question 9

A program running with elevated privileges checks that a temporary file belongs to the calling user and then, a few milliseconds later, opens the file and writes to it. In the gap between the check and the write, an attacker replaces the file with a link to a system configuration file. Which type of vulnerability is being exploited?

- **A.** Race condition (time-of-check to time-of-use)
- **B.** Buffer overflow
- **C.** Memory injection
- **D.** Directory traversal

<details>
<summary>Show answer</summary>

**Answer: A.** A time-of-check to time-of-use flaw exists whenever a program trusts a check that may no longer be true when it acts. The fix is to make check and use a single atomic operation, for example by opening the file once and verifying the opened handle.

- A: Correct. The state of the file changes between the moment it is checked and the moment it is used, which is a TOC/TOU race condition.
- B: A buffer overflow writes data beyond the bounds of allocated memory. The problem here is timing, not memory size.
- C: Memory injection places malicious code into the memory of a running process. The attacker here swaps a file on disk.
- D: Directory traversal uses sequences such as ../ in input to reach files outside the intended folder. The attacker does not manipulate a path in the program's input.

</details>

## Question 10

A SIEM shows that a user signed in to the company VPN from Hamburg at 08:55 and signed out at 09:05. At 09:30 the same account signed in successfully from an IP address in São Paulo. The user says they have been at their desk in Hamburg all morning. Which indicator best describes this activity?

- **A.** Concurrent session usage
- **B.** Impossible travel
- **C.** Account lockout
- **D.** Out-of-cycle logging

<details>
<summary>Show answer</summary>

**Answer: B.** Impossible travel compares the locations and times of successive sign-ins and flags distances that could not be covered in the time between them. The usual response is to revoke sessions, reset the credentials and review how the account is protected by MFA.

- A: Concurrent session usage means the account is active in two sessions at the same time. The Hamburg session had already ended.
- B: Correct. Nobody can travel from Hamburg to São Paulo in 25 minutes, so the second sign-in very likely uses stolen credentials.
- C: No account was locked; both sign-ins succeeded.
- D: Out-of-cycle logging refers to log entries generated at unusual times or outside normal schedules. The log timing itself is unremarkable here.

</details>

## Question 11

Attackers want to compromise the engineers of a small aerospace supplier, but the supplier's email filtering is strong. Instead, they plant malicious code on an industry forum the engineers visit regularly, so that it runs when the engineers browse the site. Which technique is this?

- **A.** Pretexting
- **B.** Business email compromise
- **C.** Brand impersonation
- **D.** Watering hole

<details>
<summary>Show answer</summary>

**Answer: D.** Watering hole attacks bypass email defences by exploiting trust in a legitimate third-party site. Patched browsers, web filtering and browser isolation reduce the risk.

- A: Pretexting uses an invented scenario to manipulate a person, usually through direct contact. Nobody is contacted here.
- B: Business email compromise abuses compromised or impersonated email accounts. The attackers deliberately avoided email.
- C: Brand impersonation imitates a well-known brand. The real forum is compromised, not imitated.
- D: Correct. A watering hole attack compromises a site the target group already trusts and visits, and waits for the victims to arrive.

</details>

## Question 12

A company needs a recovery site that can be operational within a day of a disaster. Budget rules out a fully mirrored facility, but leaving the site empty would take weeks to equip. Which option fits best?

- **A.** Hot site
- **B.** Cold site
- **C.** Snapshot of the main servers
- **D.** Warm site

<details>
<summary>Show answer</summary>

**Answer: D.** Recovery sites trade cost against recovery time: hot is fastest and most expensive, cold is cheapest and slowest, warm sits in between. Match the site to the required recovery time and the budget.

- A: A hot site is ready almost immediately with current data, but it is the most expensive option, which the budget rules out.
- B: A cold site provides space and power only; equipping it would take far longer than a day.
- C: Snapshots help restore systems, but they are not a recovery location.
- D: Correct. A warm site has hardware and connectivity in place; data and configuration must be brought up to date, which typically takes hours to a day.

</details>

## Question 13

A security architect must deploy a device that inspects traffic between the internet and the web servers and automatically drops packets matching known exploit signatures. How should the device be deployed?

- **A.** As an intrusion prevention system placed inline
- **B.** As an intrusion detection system connected to a SPAN port
- **C.** As a jump server in the DMZ
- **D.** As a load balancer in front of the web servers

<details>
<summary>Show answer</summary>

**Answer: A.** The objectives distinguish active versus passive and inline versus tap/monitor placement. Only an active, inline device can stop traffic; passive monitoring can only detect and alert.

- A: Correct. An IPS must sit in the traffic path (inline) so it can block malicious packets before they reach the servers.
- B: A passive IDS on a mirrored port only sees copies of traffic and can alert, but cannot drop the original packets.
- C: A jump server provides controlled administrative access; it does not inspect or block traffic.
- D: A load balancer distributes traffic for availability; signature-based blocking is not its role.

</details>

## Question 14

A national regulation states that personal data about the country's citizens is subject to that country's laws and must be stored and processed within its borders. Which concept does this describe?

- **A.** Data masking
- **B.** Data classification
- **C.** Data sovereignty
- **D.** Data in transit

<details>
<summary>Show answer</summary>

**Answer: C.** Data sovereignty affects cloud and backup design, because replicas in another region could break the rule. Geographic restrictions and geolocation-based controls are the usual technical answers.

- A: Masking hides parts of data values; it says nothing about where data must be kept.
- B: Classification labels data by sensitivity, such as confidential or public, not by legal jurisdiction.
- C: Correct. Data sovereignty means data is subject to the laws of the country where it is collected or stored, which drives location requirements like this one.
- D: Data in transit is a data state (moving across a network), not a legal concept.

</details>

## Question 15

A company runs its web application on virtual machines rented from an infrastructure as a service (IaaS) provider. According to the cloud responsibility matrix, which task remains the company's responsibility?

- **A.** Patching the hypervisor
- **B.** Physical security of the data center
- **C.** Patching the guest operating system
- **D.** Replacing failed storage hardware

<details>
<summary>Show answer</summary>

**Answer: C.** The responsibility matrix shows where the provider's duties end and the customer's begin. In IaaS the provider covers facilities, hardware and the hypervisor, while the customer covers the operating system, applications, data and configuration; in PaaS and SaaS the line moves further up.

- A: In IaaS the provider operates and patches the virtualization layer that hosts the customers' virtual machines.
- B: Physical facilities, access control and environmental protection are the provider's responsibility in every cloud model.
- C: Correct. In IaaS the customer manages everything from the guest operating system upward, including its patches.
- D: The provider owns and maintains the physical hardware, including disks and storage arrays.

</details>

## Question 16

A company wants every device plugged into a wall port in its offices to authenticate before it receives any network access. The switches should pass the credentials to a central RADIUS server using EAP and keep the port blocked until authentication succeeds. What should the company implement?

- **A.** Port-based network access control with IEEE 802.1X
- **B.** MAC address filtering on the switches
- **C.** A jump server for each office
- **D.** Port mirroring to an intrusion detection system

<details>
<summary>Show answer</summary>

**Answer: A.** 802.1X defines three roles: the supplicant (the device), the authenticator (the switch) and the authentication server (usually RADIUS). The objectives list 802.1X and EAP under port security.

- A: Correct. 802.1X keeps the switch port closed until the device authenticates through EAP against an authentication server such as RADIUS.
- B: MAC filtering only allows listed hardware addresses. It uses no credentials or RADIUS exchange, and MAC addresses are easy to spoof.
- C: A jump server provides a controlled path for administrative access. It does not control which devices may join the network.
- D: Port mirroring copies traffic for monitoring. It does not authenticate devices or block ports.

</details>

## Question 17

Employees should sign in to a third-party web application with their corporate credentials. The company's identity provider will authenticate users and send the application a signed XML assertion. Which standard is being used?

- **A.** LDAP
- **B.** SAML
- **C.** OAuth
- **D.** RADIUS

<details>
<summary>Show answer</summary>

**Answer: B.** SAML is the classic federation standard for browser-based SSO: the identity provider authenticates the user and the service provider trusts its signed assertion. The XML assertion is the key clue that separates it from OAuth.

- A: LDAP is a directory access protocol used inside the organisation; it does not issue signed assertions to external web applications.
- B: Correct. Security Assertion Markup Language exchanges signed XML assertions between an identity provider and a service provider to enable federated single sign-on.
- C: OAuth is an authorisation framework for delegated access using tokens; it is not defined around XML authentication assertions.
- D: RADIUS provides AAA for network access such as VPN or Wi-Fi, not web application federation.

</details>

## Question 18

During an incident, the response team has isolated all malware-infected workstations from the network. Following the incident response process, which phase comes next?

- **A.** Preparation
- **B.** Lessons learned
- **C.** Eradication
- **D.** Detection

<details>
<summary>Show answer</summary>

**Answer: C.** The process in the objectives runs preparation, detection, analysis, containment, eradication, recovery and lessons learned. Recovering systems before eradication risks reinfection.

- A: Preparation happens before an incident occurs.
- B: Lessons learned comes at the end, after recovery.
- C: Correct. Isolation is containment; the next step is eradication: removing the malware and its persistence from the affected systems.
- D: Detection has already happened; the team is responding to a known incident.

</details>

## Question 19

Attackers are sending phishing emails that spoof the company's domain. The company already publishes SPF records and signs outgoing mail with DKIM. It now wants receiving mail servers to reject messages that fail these checks and to send it reports. What should it publish?

- **A.** A DMARC policy
- **B.** Another DKIM key
- **C.** A stricter SPF record
- **D.** DNS filtering

<details>
<summary>Show answer</summary>

**Answer: A.** SPF, DKIM and DMARC work together: SPF authorises senders, DKIM proves integrity and origin, and DMARC sets the policy and reporting. Rejecting spoofed mail requires a DMARC policy of reject.

- A: Correct. DMARC tells receivers what to do with mail that fails SPF and DKIM alignment (none, quarantine or reject) and where to send aggregate reports.
- B: DKIM signs messages, but it does not tell receivers what to do when a check fails or where to report.
- C: SPF lists authorised sending servers; on its own it does not define a reporting mechanism or a policy covering both checks.
- D: DNS filtering blocks users from resolving malicious domains; it does not affect how other organisations treat spoofed mail.

</details>

## Question 20

A vulnerability scan flags a web server for a flaw in a software version that, after manual checking, is not installed on that server. How should the analyst classify the finding?

- **A.** True positive
- **B.** False negative
- **C.** Exception
- **D.** False positive

<details>
<summary>Show answer</summary>

**Answer: D.** Validating scan results is part of the vulnerability analysis step. Confirmed false positives should be documented so they do not waste remediation effort, while false negatives are the more dangerous error because they go unnoticed.

- A: A true positive is a real vulnerability that was correctly reported. Here the vulnerability is not present.
- B: A false negative is a real vulnerability the scanner missed: the opposite situation.
- C: An exception is a documented decision to accept a real vulnerability, not a classification for an incorrect finding.
- D: Correct. The scanner reported a vulnerability that does not exist on the system.

</details>

## Question 21

A small office is replacing its wireless network. It has no RADIUS server and wants staff to join with a shared passphrase. The previous network was attacked by capturing the handshake and running an offline dictionary attack against it. Which configuration best meets the requirements?

- **A.** WPA2-Personal with a longer pre-shared key
- **B.** WPA3-Personal using SAE
- **C.** WPA2-Enterprise with PEAP
- **D.** A hidden SSID combined with MAC filtering

<details>
<summary>Show answer</summary>

**Answer: B.** WPA3 replaces the WPA2 pre-shared key exchange with SAE, so capturing the handshake no longer gives an attacker material for offline guessing. Enterprise authentication is stronger still, but it needs AAA infrastructure such as RADIUS.

- A: A longer key makes guessing harder, but a captured WPA2-PSK handshake can still be attacked offline.
- B: Correct. Simultaneous Authentication of Equals keeps the shared passphrase but resists offline dictionary attacks on captured handshakes.
- C: Enterprise mode authenticates users individually through a RADIUS server, which the office does not have.
- D: Hiding the SSID and filtering MAC addresses are easily bypassed and do nothing to protect the handshake.

</details>

## Question 22

Threat intelligence reports that a malware family contacts a command-and-control domain whose IP addresses change every few minutes. An analyst needs to find which internal hosts tried to reach that domain during the last week. Which data source is most useful?

- **A.** Firewall logs
- **B.** Vulnerability scan output
- **C.** Application logs on the company web server
- **D.** DNS server query logs

<details>
<summary>Show answer</summary>

**Answer: D.** Choose the data source that records the indicator you actually have. When the indicator is a domain name and its addresses keep changing, DNS query logs tie the name directly to the requesting hosts.

- A: Firewall logs normally record IP addresses and ports rather than the domain names that were looked up. With constantly rotating addresses, matching them to the domain is unreliable.
- B: Scan output shows weaknesses on systems, not which hosts communicated with a destination in the past.
- C: These record events of the web application itself, not outbound lookups made by internal workstations.
- D: Correct. DNS logs show which client asked to resolve which name and when, regardless of the IP address returned.

</details>

## Question 23

An organisation wants administrators to hold no standing administrative rights. When administrators need elevated access, they request it for a specific task, and the rights are granted for a limited time and removed automatically afterward. Which privileged access management capability is described?

- **A.** Just-in-time permissions
- **B.** Password vaulting
- **C.** Role-based access control
- **D.** Single sign-on

<details>
<summary>Show answer</summary>

**Answer: A.** The objectives list just-in-time permissions, password vaulting and ephemeral credentials as privileged access management tools. Removing standing privileges shrinks the window in which a compromised admin account can be abused.

- A: Correct. Just-in-time permissions grant elevated rights only when needed and only for a limited period.
- B: Password vaulting stores and controls access to privileged credentials. The privileged account itself still keeps its standing rights.
- C: RBAC assigns permissions based on job role. The permissions persist as long as the role assignment does, without time limits per task.
- D: SSO lets users authenticate once for many applications. It does not control how long privileges last.

</details>

## Question 24

A company plans to sell 200 retired laptops to a refurbisher. The drives must remain usable for the buyer, but no company data may be recoverable from them. Which disposal approach fits?

- **A.** Destruction
- **B.** Data retention
- **C.** Sanitization
- **D.** Certification

<details>
<summary>Show answer</summary>

**Answer: C.** Disposal choices depend on what happens to the hardware next: sanitize media that will be reused or resold, destroy media that will not. In both cases a certificate provides evidence for audits.

- A: Destruction (shredding, degaussing, incineration) makes the media unusable, but the buyer needs working drives.
- B: Data retention defines how long data must be kept. It does not remove data from devices leaving the company.
- C: Correct. Sanitization, such as secure overwriting or cryptographic erasure, removes the data while leaving the drive usable.
- D: Certification documents that disposal was carried out. It proves the work but does not itself remove the data.

</details>

## Question 25

A server worth 200,000 would lose 25% of its value in a flood. A flood is expected once every five years. What is the annualised loss expectancy (ALE)?

- **A.** 50,000
- **B.** 40,000
- **C.** 10,000
- **D.** 2,500

<details>
<summary>Show answer</summary>

**Answer: C.** Quantitative risk analysis uses SLE = asset value × exposure factor and ALE = SLE × ARO. An event that happens once every five years has an ARO of 0.2.

- A: This is the single loss expectancy (200,000 × 0.25); it has not been multiplied by the annualised rate of occurrence.
- B: This multiplies the full asset value by the annual rate (200,000 × 0.2) and ignores the exposure factor.
- C: Correct. SLE = 200,000 × 0.25 = 50,000. ARO = 1/5 = 0.2. ALE = 50,000 × 0.2 = 10,000.
- D: This applies the exposure factor a second time (200,000 × 0.25 × 0.25 × 0.2 = 2,500). The exposure factor belongs in the SLE only once.

</details>

## Question 26

A company is signing a contract with a cloud payroll provider. It wants the contractual right to assess the provider's security controls itself or through an independent assessor. Which contract element provides this?

- **A.** Right-to-audit clause
- **B.** Non-disclosure agreement
- **C.** Service-level agreement
- **D.** Memorandum of understanding

<details>
<summary>Show answer</summary>

**Answer: A.** Third-party risk management combines assessment before signing with ongoing monitoring. A right-to-audit clause makes independent verification possible instead of relying only on the vendor's own statements.

- A: Correct. A right-to-audit clause gives the customer the contractual right to examine the vendor's controls and records.
- B: An NDA protects confidential information shared between the parties; it does not grant audit rights.
- C: An SLA defines measurable service levels such as availability and response times, not audit access.
- D: An MOU records a general, usually non-binding, intent to cooperate; it is too weak to secure audit rights.

</details>

## Question 27

A company hires a penetration testing firm and deliberately gives the testers no network diagrams, credentials or system details, so that the test simulates an outside attacker. What type of test is this?

- **A.** Known environment
- **B.** Unknown environment
- **C.** Partially known environment
- **D.** Passive reconnaissance

<details>
<summary>Show answer</summary>

**Answer: B.** Penetration tests are classified by what the testers know in advance: known, partially known or unknown environment. Unknown-environment tests are the most realistic for an outside attacker but may cover less of the estate in the time available.

- A: In a known-environment test the testers receive full information about the target.
- B: Correct. Testers start with no information about the target, just like an external attacker.
- C: A partially known test gives the testers some information, such as a network range or a user account.
- D: Passive reconnaissance is an information-gathering technique, not a type of penetration test defined by how much the testers are told.

</details>

## Question 28

In a company, the head of HR decides how employee records are classified and who may access them. The database administrators run daily backups, apply the access permissions HR has approved and maintain the database's security controls. Which role do the database administrators hold for this data?

- **A.** Data owner
- **B.** Data subject
- **C.** Data processor
- **D.** Data custodian

<details>
<summary>Show answer</summary>

**Answer: D.** Owners decide and are accountable; custodians implement and maintain the protection. Separating the two makes it clear who sets the rules and who operates them.

- A: The owner is accountable for the data and decides on classification and access. Here that is the head of HR.
- B: The data subjects are the employees the records describe, not the people who manage the database.
- C: A processor is a separate party that processes personal data on behalf of the controller, such as an outsourced payroll provider. The administrators are internal staff carrying out technical safeguards.
- D: Correct. Custodians handle the day-to-day protection of data, such as backups and applying controls, according to the owner's decisions.

</details>

## Question 29

During a business impact analysis, the finance department states that if the accounting system fails, it can accept losing at most the last four hours of entered transactions. Which metric does this define?

- **A.** Recovery time objective (RTO)
- **B.** Recovery point objective (RPO)
- **C.** Mean time to repair (MTTR)
- **D.** Mean time between failures (MTBF)

<details>
<summary>Show answer</summary>

**Answer: B.** RPO drives backup and replication frequency: a four-hour RPO needs a usable copy at least every four hours. RTO, by contrast, drives how quickly recovery must happen and therefore the choice of recovery site and process.

- A: RTO is the maximum time allowed to restore the system, not the amount of data that may be lost.
- B: Correct. RPO is the maximum acceptable data loss, measured as time back from the failure to the last usable copy.
- C: MTTR is the average time needed to fix a failed component. It describes repair speed, not tolerable data loss.
- D: MTBF measures reliability as the average operating time between failures.

</details>

## Question 30

A former customer in the European Union asks an online shop to delete all personal data it holds about them. Which privacy concept is the customer exercising?

- **A.** Data retention
- **B.** Data sovereignty
- **C.** Right to be forgotten
- **D.** Attestation and acknowledgement

<details>
<summary>Show answer</summary>

**Answer: C.** The objectives list the right to be forgotten under privacy. Honouring it requires a data inventory that shows every place the person's data is stored, while legal retention duties can override erasure for some records.

- A: Data retention defines how long data is kept. Legal retention periods can limit what may be deleted, but they are not the customer's request.
- B: Data sovereignty means data is subject to the laws of the country where it is stored. It does not give an individual a right to deletion.
- C: Correct. The right to be forgotten lets a data subject ask an organisation to erase their personal data.
- D: Attestation and acknowledgement confirm that people have read and accepted policies, a compliance monitoring activity.

</details>

