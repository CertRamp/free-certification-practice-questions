# CompTIA Cybersecurity Analyst (CySA+) V4: free practice questions

16 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/comptia-cysa-plus-cs0-004/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/comptia-cysa-plus-cs0-004/

---

## Question 1

Proxy logs show a workstation connecting to the same unfamiliar external domain every 60 seconds, around the clock, with small, similar-sized requests. What does this most likely indicate?

- **A.** Normal software update checks
- **B.** Command-and-control beaconing from malware
- **C.** A user streaming video
- **D.** A misconfigured DNS server

<details>
<summary>Show answer</summary>

**Answer: B.** Beaconing is often detected by its regularity. Next steps include checking the domain's reputation, isolating the host and examining running processes.

- A: Update checks usually go to known vendor domains and do not repeat every minute around the clock.
- B: Correct. Regular, small connections to an unknown domain are a classic sign of C2 beaconing.
- C: Video streaming produces large, continuous transfers, not small periodic requests.
- D: The traffic goes through the proxy to an external domain; a DNS misconfiguration would show different symptoms.

</details>

## Question 2

A SIEM rule generates hundreds of alerts per day for a backup server's scheduled file transfers, and analysts have started ignoring the rule. What is the best action?

- **A.** Disable the rule completely
- **B.** Increase the number of analysts
- **C.** Tune the rule to exclude the documented, expected backup activity while keeping detection for other hosts and patterns
- **D.** Lower the alert severity to informational for all hosts

<details>
<summary>Show answer</summary>

**Answer: C.** Alert fatigue is dangerous. Exclusions should be narrow, documented and reviewed so they do not become blind spots.

- A: Disabling the rule removes detection for real attacks it might catch.
- B: More analysts do not fix a noisy rule.
- C: Correct. Tuning reduces false positives without losing coverage.
- D: This hides real alerts from other systems too.

</details>

## Question 3

Which of the following is an indicator of compromise (IoC) rather than a vulnerability?

- **A.** A known malicious file hash found on a server
- **B.** An unpatched web server
- **C.** A weak password policy
- **D.** An open port without a firewall rule review

<details>
<summary>Show answer</summary>

**Answer: A.** Common IoCs include malicious hashes, IP addresses, domains, unexpected registry changes and unusual accounts. Threat intelligence feeds share them.

- A: Correct. An IoC is evidence that an attack has happened or is happening.
- B: An unpatched server is a vulnerability; it does not show that an attack occurred.
- C: A weak policy is a weakness, not evidence of compromise.
- D: This is an exposure or configuration issue.

</details>

## Question 4

What distinguishes threat hunting from traditional alert monitoring?

- **A.** Threat hunting only happens after an incident is declared
- **B.** Threat hunting relies only on antivirus alerts
- **C.** Threat hunting is performed only by external auditors
- **D.** Threat hunting proactively searches for threats based on a hypothesis, without waiting for an alert

<details>
<summary>Show answer</summary>

**Answer: D.** A hunt starts with a hypothesis, often based on threat intelligence or frameworks such as MITRE ATT&CK, and can lead to new detection rules.

- A: Hunting is proactive and can happen at any time.
- B: Hunting looks for threats that existing alerts may have missed.
- C: Hunting is usually done by internal analysts or managed security teams.
- D: Correct. Hunters assume a compromise may exist and look for evidence.

</details>

## Question 5

An analyst needs to see process trees, command lines and network connections on individual laptops to investigate suspicious behavior. Which tool provides this most directly?

- **A.** Endpoint detection and response (EDR)
- **B.** A network-based vulnerability scanner
- **C.** A web application firewall
- **D.** A data loss prevention policy for email

<details>
<summary>Show answer</summary>

**Answer: A.** EDR telemetry is often forwarded to a SIEM or XDR platform so analysts can correlate endpoint activity with network and identity events.

- A: Correct. EDR records detailed endpoint telemetry and supports investigation and response.
- B: A scanner finds weaknesses; it does not record process activity.
- C: A WAF filters HTTP traffic to web applications.
- D: Email DLP inspects outgoing messages, not process trees on laptops.

</details>

## Question 6

A scan finds a CVSS 9.8 vulnerability on an isolated test server with no network access, and a CVSS 7.5 vulnerability with a public exploit on an internet-facing payment server. Which should be fixed first?

- **A.** The CVSS 9.8 vulnerability, because its score is higher
- **B.** The CVSS 7.5 vulnerability on the payment server
- **C.** Neither, until the next quarterly patch cycle
- **D.** Both at the same time by shutting down all servers

<details>
<summary>Show answer</summary>

**Answer: B.** Risk-based prioritization combines severity with context: exposure, known exploitation, asset criticality and compensating controls.

- A: Score alone ignores exposure, exploitability and asset value.
- B: Correct. It is internet-facing, actively exploitable and affects a critical asset, so the real risk is higher.
- C: An exploitable flaw on an exposed critical system should not wait.
- D: Shutting down everything disrupts the business unnecessarily.

</details>

## Question 7

A critical vulnerability affects an industrial control system that cannot be patched until the vendor releases an update in three months. What is the best interim measure?

- **A.** Accept the risk without further action
- **B.** Install an unofficial patch from a forum
- **C.** Remove the system from the asset inventory
- **D.** Apply compensating controls such as network segmentation and strict access rules, and document the exception

<details>
<summary>Show answer</summary>

**Answer: D.** Exceptions should be time-limited, approved by the risk owner and reviewed. Monitoring the segment adds a detective layer.

- A: Accepting a critical risk without mitigation is rarely appropriate.
- B: Unofficial patches can break the system and introduce new risks.
- C: Hiding the asset does not reduce risk.
- D: Correct. Compensating controls reduce exposure until a fix is available.

</details>

## Question 8

Why do credentialed vulnerability scans usually produce more accurate results than non-credentialed scans?

- **A.** They log in to the system and can check installed software, patch levels and configuration directly
- **B.** They run faster because they skip checks
- **C.** They only test web applications
- **D.** They do not need any network access

<details>
<summary>Show answer</summary>

**Answer: A.** Non-credentialed scans show what an outside attacker sees; credentialed scans show missing patches and misconfigurations more completely. Both views are useful.

- A: Correct. Authenticated access shows what is actually installed instead of guessing from network responses.
- B: Credentialed scans usually run more checks, not fewer.
- C: Credentialed scans can cover operating systems, databases and applications.
- D: They still connect to the target over the network.

</details>

## Question 9

A scanner reports an old Apache version on a server, but the administrator says the vendor backported all security fixes. What should the analyst do?

- **A.** Close the finding immediately based on the administrator's statement
- **B.** Escalate it as a confirmed critical incident
- **C.** Verify the installed package version and patch level, then mark the finding as a false positive with evidence if confirmed
- **D.** Uninstall Apache from the server

<details>
<summary>Show answer</summary>

**Answer: C.** Documented false positives can be suppressed in future scans, which keeps reports accurate and preserves trust in the process.

- A: Findings should be verified with evidence, not closed on assurance alone.
- B: A vulnerability finding is not an incident, and it may be a false positive.
- C: Correct. Backported fixes often cause version-based false positives that should be validated and documented.
- D: Removing a needed service is disproportionate before validation.

</details>

## Question 10

Ransomware is actively encrypting files on one workstation and trying to reach file shares. What should the analyst do first?

- **A.** Isolate the workstation from the network
- **B.** Pay the ransom to get the decryption key
- **C.** Reimage the workstation immediately
- **D.** Write the lessons-learned report

<details>
<summary>Show answer</summary>

**Answer: A.** Network isolation through EDR or switch port controls keeps the device available for forensic analysis while protecting the rest of the environment.

- A: Correct. Containment stops the spread to other systems and shares.
- B: Paying is not a technical response and does not stop the spread.
- C: Reimaging before containment and evidence collection can destroy evidence while the spread continues elsewhere.
- D: Lessons learned come after the incident is resolved.

</details>

## Question 11

Why is chain of custody important when collecting evidence during an incident?

- **A.** It makes the evidence collection faster
- **B.** It documents who handled the evidence and when, so its integrity can be shown, for example in legal proceedings
- **C.** It encrypts the evidence automatically
- **D.** It replaces the need for hashing evidence

<details>
<summary>Show answer</summary>

**Answer: B.** Hash values prove an image has not changed; the chain of custody shows who had access to it at every step.

- A: Chain of custody adds documentation; it does not speed things up.
- B: Correct. Without it, evidence may be challenged or rejected.
- C: Chain of custody is a documentation process, not encryption.
- D: Hashing and chain of custody complement each other.

</details>

## Question 12

When collecting data from a compromised running system, which should be captured first?

- **A.** Archived backup tapes
- **B.** The hard drive image
- **C.** System memory (RAM)
- **D.** Printed network diagrams

<details>
<summary>Show answer</summary>

**Answer: C.** The order of volatility collects the most short-lived data first: CPU registers and cache, memory, network state, then disks and finally archived media.

- A: Backups are among the least volatile sources and can be collected later.
- B: Disk contents persist longer than memory.
- C: Correct. RAM is highly volatile and is lost on shutdown, so it is captured early.
- D: Documentation does not change during the incident.

</details>

## Question 13

What is the main goal of the post-incident (lessons learned) phase?

- **A.** To find someone to blame
- **B.** To delete all logs from the incident
- **C.** To restart the incident from the beginning
- **D.** To identify improvements to controls, detection and response processes

<details>
<summary>Show answer</summary>

**Answer: D.** Typical outcomes are new detection rules, updated playbooks, training needs and changes to security controls.

- A: Effective reviews focus on processes and controls, not blame.
- B: Logs may be needed for legal, regulatory or future analysis purposes.
- C: The incident is already resolved at this point.
- D: Correct. The review turns the incident into concrete improvements.

</details>

## Question 14

What should a vulnerability report for the executive board mainly contain?

- **A.** Raw scanner output for every host
- **B.** Business risk, trends and key metrics, with clear recommendations and decisions needed
- **C.** Command-line instructions to fix each vulnerability
- **D.** Only the names of unpatched servers

<details>
<summary>Show answer</summary>

**Answer: B.** Tailor reports to the audience: executives need risk and trends, system owners need actionable details and timelines.

- A: Detailed output is for technical teams, not executives.
- B: Correct. Executives need risk in business terms and the decisions they must take.
- C: Remediation steps belong in technical reports.
- D: A list of hostnames gives no context about risk or priorities.

</details>

## Question 15

Which metric best shows how quickly the security team stops incidents once they are detected?

- **A.** Number of firewall rules
- **B.** Total number of vulnerabilities found
- **C.** Mean time to respond or contain (MTTR)
- **D.** Number of employees trained

<details>
<summary>Show answer</summary>

**Answer: C.** Mean time to detect (MTTD) and mean time to respond (MTTR) are common SOC metrics. Trends over time matter more than single values.

- A: Rule count does not measure response speed.
- B: This measures exposure, not response speed.
- C: Correct. MTTR measures the time from detection to response or containment.
- D: Training numbers do not measure incident handling speed.

</details>

## Question 16

During an incident, the team confirms that customer personal data was exfiltrated. Who should normally decide on and coordinate notifications to regulators and affected customers?

- **A.** The analyst who found the breach, by emailing customers directly
- **B.** Nobody, until the investigation is completely finished
- **C.** The vendor of the affected software
- **D.** The designated stakeholders in the incident response plan, such as legal, compliance and management, following defined communication procedures

<details>
<summary>Show answer</summary>

**Answer: D.** Incident response plans define escalation paths and communication roles in advance, including legal and public relations, so notifications are accurate and on time.

- A: Individual analysts should not send external notifications without coordination.
- B: Many regulations set deadlines for notification, so waiting until the very end can breach them.
- C: The vendor is not responsible for the organization's legal notification duties.
- D: Correct. The plan defines who communicates externally, when and how.

</details>

