# CompTIA SecAI+: free practice questions

15 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/comptia-secai-plus-cy0-001/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/comptia-secai-plus-cy0-001/

---

## Question 1

Several hospitals want to train a shared model to detect anomalous access to patient records, but none of them may send raw records outside its own network. Which training technique fits this requirement?

- **A.** Reinforcement learning
- **B.** Transfer learning from a public model
- **C.** Federated learning
- **D.** Unsupervised learning on a central data lake

<details>
<summary>Show answer</summary>

**Answer: C.** Federated learning reduces the need to centralise sensitive data, which lowers the exposure of the raw records. OWASP lists it as a mitigation for sensitive information disclosure, alongside techniques such as differential privacy.

- A: Reinforcement learning trains an agent through rewards for actions in an environment. It does not address where the training data is held.
- B: Transfer learning reuses a pre-trained model, but the hospitals would still need to bring their data together to adapt it to their shared task.
- C: Correct. Federated learning trains on decentralised data, so each participant keeps its raw data locally and only model updates are shared.
- D: Unsupervised learning can detect anomalies, but a central data lake requires exactly the data transfer the hospitals must avoid.

</details>

## Question 2

An internal assistant uses retrieval-augmented generation over a shared document library that every employee can write to. A user notices the assistant quoting a fake bank account change policy that someone uploaded. Which measure BEST addresses the root cause?

- **A.** Only ingest vetted sources with controlled write access, and track provenance
- **B.** Increase the number of documents returned per query so the fake policy is outweighed
- **C.** Switch to a larger embedding model with more dimensions
- **D.** Encrypt the vector database at rest

<details>
<summary>Show answer</summary>

**Answer: A.** The data in a RAG knowledge base becomes part of the model's answers, so its provenance and integrity matter as much as training data. OWASP recommends tracking data origins and transformations and restricting the model to intended, vetted data sources.

- A: Correct. The problem is untrusted data entering the knowledge base. Verifying provenance and integrity and limiting who can add content addresses it at the source.
- B: Retrieving more chunks does not remove the malicious document and may even surface it more often.
- C: Better embeddings improve retrieval relevance, not the trustworthiness of the content being retrieved.
- D: Encryption at rest protects against theft of the storage, not against authorised users adding false content.

</details>

## Question 3

A threat modeling team wants a public knowledge base of adversary tactics and techniques against AI systems, with technique identifiers, mitigations and documented case studies. Which resource should they use?

- **A.** OWASP Top 10 for LLM Applications
- **B.** MIT AI Risk Repository
- **C.** NIST AI Risk Management Framework
- **D.** MITRE ATLAS

<details>
<summary>Show answer</summary>

**Answer: D.** The SecAI+ objectives list several threat-modeling resources, and each has a different purpose. ATLAS organises adversary behaviour into tactics and techniques (AML.TA and AML.T identifiers), links mitigations to techniques and documents real incidents as case studies.

- A: The OWASP list ranks the most critical risk categories for LLM applications with mitigations, but it is not a matrix of adversary tactics and techniques with case studies.
- B: The MIT repository catalogues AI risks drawn from published frameworks and research, not adversary techniques with identifiers.
- C: The AI RMF is a voluntary framework for governing and managing AI risk, not a catalogue of attacker techniques.
- D: Correct. MITRE ATLAS is a public knowledge base of adversary tactics, techniques and procedures targeting AI systems, with technique, mitigation and case study entries.

</details>

## Question 4

A public LLM API's monthly cloud bill tripled. Logs show a few API keys sending huge numbers of very long prompts around the clock. Which control should be implemented at the AI gateway FIRST?

- **A.** A stricter system prompt telling the model to give shorter answers
- **B.** Per-key rate limits, token limits and input size quotas
- **C.** Encryption of prompts in transit with TLS 1.3
- **D.** Fine-tuning the model on shorter example conversations

<details>
<summary>Show answer</summary>

**Answer: B.** This is unbounded consumption, also called denial of wallet when the goal is cost. OWASP recommends input size limits, rate limiting with per-source quotas, resource allocation management and timeouts, all of which fit naturally into an AI gateway.

- A: A prompt instruction does not stop the volume or size of incoming requests and can be ignored or overridden.
- B: Correct. Rate limits, token limits and input quotas cap how much any single client can consume, which directly addresses denial of wallet and resource exhaustion.
- C: Transport encryption protects confidentiality but has no effect on how many requests a client can send.
- D: Fine-tuning changes model behaviour, not the volume of requests the API accepts.

</details>

## Question 5

An AI agent answers employees' questions about their own HR records. It connects to the HR database with a shared service account that has read and write access to all employee records. Which change BEST applies appropriate access control?

- **A.** Add a guardrail that blocks answers containing other employees' names
- **B.** Rotate the service account password every 30 days
- **C.** Have the agent act in the requesting user's context with read-only access to that user's own record
- **D.** Instruct the agent in its system prompt to only look up the current user

<details>
<summary>Show answer</summary>

**Answer: C.** OWASP traces excessive agency to excessive functionality, permissions and autonomy. Executing in the user's context with least privilege, and enforcing authorisation in the downstream system, limits what a manipulated agent can do.

- A: Output filtering may catch some leaks, but the agent still holds write access to every record and can be manipulated into using it.
- B: Credential rotation limits the lifetime of a stolen password but does not reduce the account's excessive permissions.
- C: Correct. Running the action with the user's own, narrowly scoped access removes both excessive permissions and excessive functionality, and authorisation is enforced by the database rather than the model.
- D: A prompt instruction is not an access control and can be bypassed by prompt injection; the agent's permissions stay the same.

</details>

## Question 6

A company wants to fine-tune a model on three years of customer support tickets. Many tickets contain names, phone numbers and account numbers that the model does not need. Which control should be applied before training?

- **A.** Redact or mask the personal data and keep only needed fields
- **B.** Encrypt the tickets at rest and decrypt them during training
- **C.** Tell users in the chatbot interface not to ask about other customers
- **D.** Lower the model's temperature setting to reduce random output

<details>
<summary>Show answer</summary>

**Answer: A.** Data that is not in the training set cannot leak from the model. OWASP recommends data sanitisation, including scrubbing or masking sensitive content before it is used in training, and the SecAI+ objectives list redaction, masking and minimisation as data safety controls.

- A: Correct. Sanitising and minimising the data before training means the model cannot memorise and later disclose personal data it never saw.
- B: Encryption at rest protects the stored files, but the model still learns from the full personal data during training.
- C: User guidance does not prevent the model from revealing memorised data through other prompts.
- D: Temperature affects output variability, not whether personal data is present in the model.

</details>

## Question 7

For audit purposes, a team enables full logging of all prompts and responses for an internal LLM assistant. Which additional control is MOST important?

- **A.** Keeping the logs indefinitely so every interaction can be reviewed later
- **B.** Sending the logs to the model as extra context for future answers
- **C.** Logging only the model's responses and dropping the prompts
- **D.** Sanitising sensitive data in the logs and restricting access to them

<details>
<summary>Show answer</summary>

**Answer: D.** Prompt and response logs are valuable for detecting attacks, hallucinations and misuse, but they quickly become a store of sensitive information. Redacting sensitive fields and limiting access keeps the monitoring benefit without creating a new data leak.

- A: Unlimited retention increases the amount of sensitive data at risk; retention should follow policy and need.
- B: Feeding logs back into the model would spread any sensitive content to other users' sessions.
- C: Dropping prompts removes evidence needed to detect prompt injection and misuse, which defeats the purpose of prompt monitoring.
- D: Correct. Prompts and responses often contain personal data and secrets, so the SecAI+ objectives pair prompt and log monitoring with log sanitisation and protection.

</details>

## Question 8

Logs for a credit risk model's API show a client submitting records of specific, named individuals and comparing the model's responses, apparently to work out whether those people's records were in the training data. Which attack is this, and which control helps against it?

- **A.** Model inversion; mitigated by encrypting the model weights
- **B.** Membership inference; mitigated by differential privacy and regularisation to reduce overfitting
- **C.** Data poisoning; mitigated by dataset version control
- **D.** Prompt injection; mitigated by a prompt firewall

<details>
<summary>Show answer</summary>

**Answer: B.** Membership inference exploits differences in how a model responds to records it was trained on, which is stronger when the model is overfitted. Differential privacy, regularisation and monitoring for unusual query patterns reduce the risk.

- A: Model inversion tries to reconstruct training data features, and encrypting weights at rest does not change what the API reveals.
- B: Correct. Determining whether a specific record was in the training set is membership inference. OWASP recommends adding noise through differential privacy and regularisation to reduce what the model reveals.
- C: Poisoning manipulates training data to change model behaviour. The client here is probing the model, not altering its data.
- D: Prompt injection manipulates model instructions. A credit risk model receiving structured records is being probed for training data membership.

</details>

## Question 9

A SOC wants to detect unusual insider behaviour, such as an account suddenly downloading large volumes of files at night. It has no labelled examples of past insider incidents. Which AI approach fits BEST?

- **A.** Signature matching against known malware hashes
- **B.** Unsupervised anomaly detection on a baseline of normal user behaviour
- **C.** A supervised classifier trained on labelled examples of past insider incidents
- **D.** A chatbot that answers analysts' questions about the security policy

<details>
<summary>Show answer</summary>

**Answer: B.** The SecAI+ objectives list anomaly detection and pattern recognition among the use cases for AI-enabled security tools. When there are no labelled attack examples, an unsupervised model that baselines normal behaviour is the practical choice, with analysts reviewing what it flags.

- A: Signature matching finds known artefacts. Insider misuse with legitimate credentials leaves no malware signature.
- B: Correct. Unsupervised learning does not need labelled attacks; it learns what normal looks like and flags deviations, which suits insider and novel threats.
- C: Supervised learning needs labelled examples, which the SOC does not have.
- D: A policy chatbot can help analysts, but it does not detect behavioural anomalies in activity data.

</details>

## Question 10

An accounts payable clerk receives a video call from someone who looks and sounds exactly like the CFO, urgently requesting a transfer to a new supplier account. Which control BEST protects against this type of attack?

- **A.** Out-of-band verification, such as a call back to a known number
- **B.** Training staff to look for visual glitches and lip-sync errors in video calls
- **C.** Requiring video instead of audio for all executive requests
- **D.** Blocking all external video conferencing tools

<details>
<summary>Show answer</summary>

**Answer: A.** The SecAI+ objectives list deepfakes for impersonation as an AI-enhanced attack vector. Because the media itself cannot be trusted, verification through an independent, pre-registered channel is the reliable control for high-risk requests.

- A: Correct. Deepfakes can convincingly imitate a person's face and voice, so the defence is a process control that does not rely on recognising the caller.
- B: Awareness helps, but deepfake quality keeps improving, so spotting artefacts cannot be the main control.
- C: Video can be faked as well, so it does not establish identity on its own.
- D: This disrupts business and does not stop impersonation through other channels such as phone calls.

</details>

## Question 11

A SOC introduces an AI agent that summarises alerts, correlates them and proposes response actions. Some proposed actions include disabling user accounts and isolating production servers. What is the BEST design?

- **A.** Let the agent execute all actions automatically to minimise response time
- **B.** Use the agent only for summaries and never let it propose actions
- **C.** Let the agent handle low-impact steps, but require analyst approval for high-impact actions such as disabling accounts or isolating servers
- **D.** Allow the agent to act automatically if its confidence score is above 90%

<details>
<summary>Show answer</summary>

**Answer: C.** AI can speed up triage and correlation, but high-impact response actions need human oversight. OWASP recommends requiring human approval for high-impact actions, and the SecAI+ objectives stress human-in-the-loop design across the AI life cycle.

- A: Full autonomy for high-impact actions creates excessive agency; a wrong or manipulated decision could take down production.
- B: This discards much of the value of AI-assisted triage; the risk can be managed without removing it.
- C: Correct. Human-in-the-loop approval for high-impact actions keeps the speed benefit while preventing an error or a manipulated input from causing major damage.
- D: Model confidence is not a reliable safeguard; a manipulated or wrong decision can still score high.

</details>

## Question 12

Developers increasingly accept AI-generated code. A review finds that the assistant sometimes suggests importing packages that do not exist in the official registry, and attackers are known to register such names. Which CI/CD control MOST directly addresses this risk?

- **A.** Unit tests that check the business logic of the generated functions
- **B.** Automated rollback of deployments when error rates rise
- **C.** Linting the generated code for style issues
- **D.** Software composition analysis that checks every dependency against approved, verified packages before the build

<details>
<summary>Show answer</summary>

**Answer: D.** OWASP describes LLMs suggesting insecure or non-existent code libraries and attackers publishing malicious packages under commonly hallucinated names. Treating AI-generated code like any other code, with software composition analysis and an approved dependency list in CI/CD, closes this gap.

- A: Unit tests verify behaviour, but a malicious package can pass them while running harmful code at install time.
- B: Rollback reacts after deployment and does not stop a malicious dependency from entering the build.
- C: Linting improves code quality, but it does not verify that a dependency is legitimate.
- D: Correct. SCA in the pipeline inspects dependencies and can block unknown or unapproved packages, catching hallucinated names before they are installed.

</details>

## Question 13

A security team discovers that staff regularly paste confidential contract text into a free public AI chatbot. The company has no approved AI tool. Which response BEST balances risk and business need?

- **A.** Allow the use to continue because the chatbot provider is large and well known
- **B.** Block the chatbot and ban all AI use permanently
- **C.** Set a sanctioned-use policy, offer an approved private model and govern data
- **D.** Ask the chatbot provider to delete all past conversations

<details>
<summary>Show answer</summary>

**Answer: C.** Shadow AI is a form of shadow IT that can leak sensitive data. A clear policy, an approved alternative and data governance give staff a safe way to use AI and give the organisation a basis for monitoring and enforcement.

- A: A provider's reputation does not make unsanctioned processing of confidential data compliant with company policy.
- B: A blanket ban without an alternative tends to push use to personal devices, creating more shadow AI.
- C: Correct. The SecAI+ objectives (4.3) list sanctioned versus unsanctioned use, private versus public models and sensitive data governance as corporate policy topics.
- D: Deletion requests may help clean up, but they do not prevent the behaviour from continuing.

</details>

## Question 14

A company adopting the NIST AI RMF is documenting an AI system's intended purpose, users, deployment setting, potential impacts and the organisation's risk tolerance. Which AI RMF function does this work belong to?

- **A.** Map
- **B.** Measure
- **C.** Manage
- **D.** Govern

<details>
<summary>Show answer</summary>

**Answer: A.** The NIST AI RMF core has four functions: Govern, Map, Measure and Manage. Map creates the context for each AI system, and its outcomes support an initial go or no-go decision before the risks are measured and managed.

- A: Correct. Map establishes the context to frame risks, including intended purposes, deployment settings, impacts and risk tolerances, and its results inform Measure and Manage.
- B: Measure uses methods and metrics to analyse, assess and monitor risks that Map has identified.
- C: Manage prioritises and treats mapped and measured risks and plans response and recovery.
- D: Govern sets the cross-cutting culture, policies and accountability, but documenting the context of a specific system is Map.

</details>

## Question 15

A retailer deploys a customer service chatbot for EU customers. It does not make decisions about credit, employment or access to essential services. Under the EU AI Act's risk-based approach, which obligation is MOST relevant?

- **A.** A ban on the system, because chatbots are a prohibited practice
- **B.** Full high-risk obligations, including a conformity assessment before go-live
- **C.** No obligations at all, because chatbots are minimal risk
- **D.** Transparency: users must be told they are interacting with a machine

<details>
<summary>Show answer</summary>

**Answer: D.** The EU AI Act sorts AI systems into unacceptable, high, transparency and minimal risk. Chatbots fall under transparency obligations, so the key requirement is clear disclosure that the customer is talking to AI.

- A: Prohibited practices include social scoring and harmful manipulation. Ordinary customer service chatbots are not banned.
- B: High-risk obligations apply to use cases such as recruitment or credit scoring, not to a general customer service chatbot.
- C: The European Commission names chatbots specifically as systems with transparency obligations, so they are not in the no-rules tier.
- D: Correct. The European Commission describes chatbots as a transparency risk, where users must be informed that they are talking to a machine.

</details>

