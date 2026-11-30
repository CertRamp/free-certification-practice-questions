# GIAC AI Platform Security (GAIPS): free practice questions

30 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/giac-gaips/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/giac-gaips/

---

## Question 1

An MCP server sits in front of a third-party API. To keep the design simple, it accepts the access token sent by the MCP client and forwards it unchanged to the downstream API, without checking who the token was issued to. What should the security review conclude?

- **A.** The design is acceptable as long as the tokens are only ever sent over TLS between components
- **B.** The design is acceptable if the downstream API enforces rate limiting
- **C.** Reject it as token passthrough: MCP servers must not accept tokens not issued for them
- **D.** The server should store the client's token in the system prompt so the agent can reuse it

<details>
<summary>Show answer</summary>

**Answer: C.** Token passthrough lets clients bypass controls that rely on the token audience, muddies the audit trail and breaks trust boundaries. The fix is audience validation: an MCP server only accepts tokens issued for itself and obtains its own tokens for downstream APIs.

- A: TLS protects the token in transit, but does nothing about the server accepting tokens that were never issued to it.
- B: Downstream controls that depend on the token audience are exactly what token passthrough can circumvent; it also breaks accountability at the MCP server.
- C: Correct. The MCP security best practices call token passthrough an anti-pattern and state that MCP servers MUST NOT accept tokens not explicitly issued for the MCP server.
- D: Credentials should never be placed in prompts; this adds a leakage risk without addressing the audience problem.

</details>

## Question 2

An assistant summarises a user's inbox. Its mail plugin connects with a shared service account that can read, send and delete mail for every mailbox. Which change best addresses the excessive agency risk?

- **A.** Give the plugin read-only access, scoped to the requesting user's own mailbox
- **B.** Add an instruction to the system prompt telling the model never to delete mail
- **C.** Log every plugin call and review the logs weekly
- **D.** Switch to a larger model that follows instructions more reliably

<details>
<summary>Show answer</summary>

**Answer: A.** OWASP LLM06:2025 traces excessive agency to excessive functionality, excessive permissions and excessive autonomy. Minimising the extension's functions and running it with the user's least privilege removes the dangerous capability instead of hoping the model will not use it.

- A: Correct. This removes excessive functionality (send and delete are not needed) and excessive permissions (the action runs in the user's context with minimum privileges).
- B: A prompt instruction is not a security control; a successful prompt injection can override it, and the plugin still holds the permissions.
- C: OWASP notes that logging and monitoring can limit damage but do not prevent excessive agency.
- D: Model capability does not reduce the permissions granted to the plugin.

</details>

## Question 3

A remote MCP server runs on several stateful HTTP instances. After the first login it identifies callers only by their session ID, and session IDs are issued as sequential numbers. A penetration tester calls tools as another user by guessing a neighbouring session ID. Which remediation matches the MCP security best practices?

- **A.** Keep session-based authentication but require all remote clients to move to the stdio transport instead
- **B.** Authorise every request instead of the session, and bind random session IDs to the user ID
- **C.** Keep the sequential IDs but make sure they are only ever sent over TLS
- **D.** Extend the session lifetime so that users authenticate less often and fewer IDs are issued

<details>
<summary>Show answer</summary>

**Answer: B.** Session hijacking lets an attacker who knows or guesses a session ID impersonate a client or inject events into a shared queue. Binding the session to a user ID derived from the user's token means a guessed session ID alone is worthless, and authorising each request removes the reliance on the session.

- A: stdio is a local transport that limits access to the MCP client on the same machine; it is not a fix for a remote server that authenticates by session.
- B: Correct. The specification says servers MUST verify all inbound requests, MUST NOT use sessions for authentication and MUST use non-deterministic session IDs, and SHOULD bind them to user-specific information such as <user_id>:<session_id>.
- C: TLS protects the ID in transit, but a guessable ID can still be produced by the attacker without intercepting anything.
- D: Longer-lived sessions widen the window in which a stolen or guessed ID is useful; the guidance suggests rotating or expiring IDs instead.

</details>

## Question 4

To avoid repeated consent prompts, an MCP server lists every scope it supports (files:*, db:*, admin:*) and the client requests all of them on first connection. Which design does the MCP guidance on scope minimisation recommend instead?

- **A.** Keep the broad scopes but shorten the access token lifetime to a few minutes
- **B.** Collapse the scopes into a single full-access scope so the audit log is easier to read
- **C.** Grant whatever scopes the token claims and skip further authorisation logic on the server
- **D.** Begin with minimal scopes and elevate through targeted scope challenges when needed

<details>
<summary>Show answer</summary>

**Answer: D.** Broad up-front scopes turn a single leaked token into access to unrelated tools and data and make revocation disruptive. Progressive scope elevation limits what a compromised token can do and leaves a clearer audit trail of which privileges were requested and granted.

- A: Short lifetimes help, but a stolen token still carries every privilege for as long as it is valid; the blast radius stays the same.
- B: Wildcard or omnibus scopes are listed as a common mistake: they mask user intent per operation and make audit harder, not easier.
- C: Treating claimed scopes as sufficient without server-side authorisation logic is explicitly named as a common mistake.
- D: Correct. The guidance describes a progressive, least-privilege model: baseline scopes first, then incremental elevation via WWW-Authenticate scope challenges.

</details>

## Question 5

A browsing assistant summarises a web page that contains hidden text instructing the model to send the user's chat history to an external URL. The user never typed anything malicious. How is this attack best classified?

- **A.** Direct prompt injection
- **B.** Model inversion
- **C.** Training data poisoning
- **D.** Indirect prompt injection

<details>
<summary>Show answer</summary>

**Answer: D.** OWASP distinguishes direct prompt injection (the user's input alters the model's behaviour) from indirect prompt injection (the model accepts input from external sources such as websites or files). Indirect injection matters most for agents and RAG systems that read untrusted content.

- A: Direct injection comes from the user's own prompt. Here the instructions arrive via external content.
- B: Model inversion tries to reconstruct training data from a model; it is not about instructions hidden in input content.
- C: Poisoning manipulates data used to train or fine-tune the model, not content processed at inference time.
- D: Correct. The malicious instructions reach the model through an external source the application processes, such as a website or file.

</details>

## Question 6

According to the NIST adversarial machine learning taxonomy (NIST AI 100-2 E2025), what distinguishes an evasion attack from a poisoning attack?

- **A.** Evasion targets generative models only, while poisoning targets predictive classifiers only
- **B.** Evasion alters inputs to a deployed model; poisoning corrupts the training stage
- **C.** Evasion requires white-box access; poisoning always requires black-box access
- **D.** Evasion extracts the model's weights; poisoning extracts its training data

<details>
<summary>Show answer</summary>

**Answer: B.** NIST classifies attacks partly by the lifecycle stage in which they occur. Evasion attacks craft adversarial examples against a deployed model, while poisoning attacks, including backdoor poisoning, corrupt the training stage.

- A: Both attack classes are described across machine learning types; this is not the distinguishing factor.
- B: Correct. NIST describes evasion as modifying test samples against an already trained model, and poisoning as attacks during the training stage.
- C: Attacker knowledge is a separate dimension of the taxonomy; neither class is defined by it.
- D: Extracting model information or training data is a privacy attack in the NIST taxonomy, not evasion or poisoning.

</details>

## Question 7

An attacker repeatedly queries a model trained on hospital records to determine whether one specific patient's record was part of the training set. How does the NIST adversarial machine learning taxonomy (NIST AI 100-2 E2025) classify this?

- **A.** Membership inference, a privacy attack
- **B.** Property inference, also a privacy attack
- **C.** Evasion, an integrity attack
- **D.** Availability poisoning

<details>
<summary>Show answer</summary>

**Answer: A.** NIST groups data reconstruction, membership inference and property inference under privacy compromise, because the attacker seeks information about the training data. For sensitive data such as health records, even confirming that a person is in the dataset can be a breach.

- A: Correct. NIST lists membership inference under the privacy compromise objective and describes it as inferring the presence of data in the training set.
- B: Property inference is also a privacy attack, but it targets properties of the training data distribution, not whether an individual record was used.
- C: Evasion crafts adversarial inputs to change a deployed model's output; it does not try to learn about the training data.
- D: Poisoning requires influence over the training stage and aims to degrade the model, not to reveal who is in the data.

</details>

## Question 8

A vision-enabled assistant accepts uploaded images. Its prompt injection filter scans only the text that users type. An attacker uploads an image with instructions rendered inside it, together with a harmless question, and the model follows the hidden instructions. What is the key lesson?

- **A.** This is training data poisoning, because the malicious content arrived as a file
- **B.** Images cannot carry instructions, so the system prompt must have been leaked first
- **C.** Every input modality is attack surface, so text-only filtering is not enough
- **D.** Downscaling every uploaded image is a proven way to remove injected instructions

<details>
<summary>Show answer</summary>

**Answer: C.** Every input modality the model processes is part of its attack surface. Because no single filter reliably catches cross-modal injection, the impact has to be limited by other layers too, such as least privilege and human approval for high-risk actions.

- A: Poisoning targets data used to train or fine-tune the model; this content was processed at inference time.
- B: Images can carry instructions; OWASP explicitly describes hiding instructions in images that accompany benign text.
- C: Correct. OWASP notes that multimodal systems let attackers exploit interactions between data types, and that these cross-modal attacks are hard to detect.
- D: No such guarantee exists; OWASP states that robust defences for multimodal systems still need further research.

</details>

## Question 9

A reporting feature asks an LLM to turn natural-language questions into SQL, then runs the generated statement directly against the production database. Which control most directly addresses the resulting risk?

- **A.** Ask the model in the system prompt to produce only safe, read-only SELECT statements
- **B.** Increase the model's temperature to make outputs less predictable
- **C.** Treat output as untrusted: parameterised queries and a least-privilege DB account
- **D.** Cache the model's responses so the same query is not generated twice

<details>
<summary>Show answer</summary>

**Answer: C.** Improper output handling occurs when LLM output is passed to downstream components without validation, which can lead to SQL injection, XSS or remote code execution. Treat the model like any other untrusted user and apply the same controls you would to user input.

- A: Prompt instructions can be bypassed; they are not a reliable control over what reaches the database.
- B: Randomness does nothing to make generated SQL safe.
- C: Correct. OWASP recommends a zero-trust approach to model output and parameterised queries or prepared statements for database operations; a least-privilege database account further limits the impact.
- D: Caching affects cost and latency, not injection risk.

</details>

## Question 10

A developer puts the database connection string and the rule "only managers may see salary data" into the system prompt of a chatbot. What is the main design flaw?

- **A.** The system prompt is too long and will reduce the quality of the model's responses
- **B.** The system prompt should be encrypted at rest in the application's configuration store
- **C.** The rules should be moved into the user prompt, where they are closer to each request
- **D.** Keep secrets out of the model's reach and enforce authorisation in application code

<details>
<summary>Show answer</summary>

**Answer: D.** System prompts can leak, so credentials and connection strings must live in systems the model cannot read. Permission checks such as who may see salary data belong in deterministic code, not in instructions the model is asked to follow.

- A: Length is not the security problem here.
- B: Encryption at rest does not help once the model can be induced to reveal its prompt.
- C: That makes the problem worse: the user then controls the rules, and they are still only instructions to the model.
- D: Correct. OWASP states that the system prompt should not be treated as a secret or used as a security control, that credentials and connection strings do not belong in it, and that authorisation checks must not be delegated to the LLM.

</details>

## Question 11

A coding assistant tells a developer to install a helper package. The install succeeds, but the package was registered only recently by an unknown publisher. Which supply chain risk does this illustrate, and what is the right control?

- **A.** No risk: a successful install proves the package is the one the model meant
- **B.** Package hallucination: verify suggested dependencies before installing them
- **C.** Model drift; ask the assistant to confirm the package exists before installing it
- **D.** Version drift; pin the package to the exact version the assistant suggested

<details>
<summary>Show answer</summary>

**Answer: B.** LLMs can suggest code libraries that do not exist, and attackers can turn those names into real, malicious packages. Treat model suggestions as unverified: check publisher, age and reputation, or restrict installs to an approved internal registry.

- A: Attackers can register exactly the names that models tend to invent, so a successful install proves nothing about legitimacy.
- B: Correct. OWASP describes attackers finding frequently hallucinated package names and publishing malicious packages under them, and recommends verification and secure coding practices.
- C: The same model can confirm a non-existent or malicious package just as confidently; that is not independent verification.
- D: Pinning makes builds reproducible, but pinning a malicious package simply installs the malicious code every time.

</details>

## Question 12

A chat interface renders model output as Markdown, including images. After a user asks it to summarise an attacker's web page, the reply contains an image whose URL points to the attacker's domain, with parts of the conversation in the query string. The browser loads the image automatically. Which control addresses this at the application layer?

- **A.** Instruct the model in the system prompt never to output image links
- **B.** Use parameterised queries for every operation that involves model output
- **C.** Limit the conversation history passed to the model to only the last few turns
- **D.** Sanitise or encode output for the rendering context and enforce a strict CSP

<details>
<summary>Show answer</summary>

**Answer: D.** OWASP describes a summariser that is prompt-injected into sending sensitive data to an attacker-controlled server, and cites Markdown image exfiltration in its references. The renderer must decide what model output may do in the browser, for example by not loading images from arbitrary external origins.

- A: Prompt instructions can be overridden by the injected content; they do not control what the browser renders.
- B: Parameterised queries protect database operations; this output is rendered in a browser, which needs encoding for that context.
- C: Less context may reduce what leaks, but the exfiltration channel stays open.
- D: Correct. OWASP recommends encoding model output to prevent unwanted execution through JavaScript or Markdown, context-aware output encoding and strict CSPs.

</details>

## Question 13

A public chatbot runs on a pay-per-token cloud model API. Overnight, automated clients send very large prompts at high volume and the monthly bill spikes. Which controls address this most directly?

- **A.** Rate limiting, per-user quotas and limits on input size
- **B.** Fine-tuning the model on examples of abusive prompts
- **C.** Moving the system prompt into a vector database
- **D.** Enabling detailed logprobs in API responses

<details>
<summary>Show answer</summary>

**Answer: A.** Unbounded consumption covers attacks that exploit uncontrolled inference, including denial of wallet against pay-per-use services. Limits on who can call the model, how often and with how much input are the first line of defence.

- A: Correct. OWASP lists rate limiting, user quotas and input size validation as mitigations for unbounded consumption, including denial of wallet.
- B: Fine-tuning changes model behaviour, but every request is still processed and billed.
- C: This has no effect on request volume or cost.
- D: Exposing logprobs helps attackers with model extraction and does nothing to limit consumption.

</details>

## Question 14

A company exposes its proprietary model through an API that returns full token log-probabilities and allows unlimited queries. Which threat does this configuration most increase?

- **A.** Training data poisoning
- **B.** Model extraction
- **C.** System prompt leakage
- **D.** Vector and embedding weaknesses

<details>
<summary>Show answer</summary>

**Answer: B.** NIST AI 100-2 classes model extraction as a privacy attack against deployed models, and OWASP lists functional model replication under unbounded consumption. Expose only the output detail the use case needs and limit query volume.

- A: Poisoning requires influence over training data; query access and logprobs do not provide that.
- B: Correct. In model extraction, an attacker uses query outputs to replicate the model; detailed probabilities and unlimited queries help build a functional copy. OWASP recommends restricting logit_bias and logprobs exposure and rate limiting.
- C: Logprobs do not by themselves reveal the system prompt; this is a different risk.
- D: This risk concerns RAG stores and embeddings, not the model API's output detail.

</details>

## Question 15

An agent platform runs an MCP client on a cloud VM and lets users connect it to any remote MCP server. During OAuth discovery, a malicious server returns a resource_metadata URL pointing to http://169.254.169.254/. Which set of controls best fits the MCP security guidance?

- **A.** Enforce HTTPS, block private and link-local ranges on every hop, use an egress proxy
- **B.** Allow any URL whose hostname resolves to a public IP address at validation time
- **C.** Write a custom string filter that rejects URLs containing "169.254"
- **D.** Validate the first URL carefully, then let the HTTP client follow any redirects automatically

<details>
<summary>Show answer</summary>

**Answer: A.** A server-side MCP client that fetches URLs supplied by an untrusted server can be turned into a proxy into the internal network, and cloud metadata endpoints often expose credentials. Network-level egress controls combined with careful URL validation give defence in depth.

- A: Correct. The guidance recommends enforcing HTTPS, blocking private and reserved ranges including 169.254.0.0/16, validating redirect targets and using egress proxies for server-side clients.
- B: A domain can resolve to a safe IP during the check and to an internal IP at use (DNS rebinding); a one-time check is not enough on its own.
- C: The guidance warns against hand-written IP validation because encoding tricks such as octal, hex or IPv4-mapped IPv6 bypass it.
- D: Redirect chains are a named SSRF pattern; each hop needs the same validation.

</details>

## Question 16

A company ships a mobile app that runs a small LLM on the device. The threat model includes attackers who reverse-engineer the app, swap in a tampered model and redistribute it. Which controls address this most directly?

- **A.** Publish a detailed model card describing the model's training and intended use
- **B.** Add rate limiting to the backend API
- **C.** Encrypt the model, verify its integrity and use vendor attestation APIs
- **D.** Quantise the model so it is smaller and harder to read

<details>
<summary>Show answer</summary>

**Answer: C.** Edge deployment puts the model on hardware the attacker controls, so integrity has to be checked where the model runs. OWASP describes a real pattern of reverse-engineered mobile apps with replaced models that steer users to scam sites.

- A: Model cards document a model but, as OWASP notes, offer no guarantees on its origin.
- B: On-device inference does not pass through the backend, so server-side rate limits do not see or stop it.
- C: Correct. These are the controls OWASP lists for protecting models deployed to edge devices.
- D: Quantisation reduces size and compute needs; it is not a tamper protection.

</details>

## Question 17

Your team needs a structured threat modelling method designed specifically for multi-agent AI systems, which examines threats layer by layer from foundation models up to the agent ecosystem. Which framework fits best?

- **A.** The NIST Cybersecurity Framework
- **B.** The OWASP Top 10 for LLM Applications
- **C.** The Cloud Security Alliance's MAESTRO framework
- **D.** The Common Vulnerability Scoring System (CVSS)

<details>
<summary>Show answer</summary>

**Answer: C.** MAESTRO was published by the Cloud Security Alliance to address threats that traditional methods miss in agentic systems. Its layers cover foundation models, data operations, agent frameworks, deployment and infrastructure, evaluation and observability, security and compliance, and the agent ecosystem.

- A: A general cyber security risk framework, not a threat modelling method for agentic AI.
- B: A list of the most critical risks for LLM applications, not a layered threat modelling method.
- C: Correct. MAESTRO (Multi-Agent Environment, Security, Threat, Risk, and Outcome) is a seven-layer threat modelling framework for agentic AI, from Foundation Models to the Agent Ecosystem.
- D: CVSS scores the severity of individual vulnerabilities; it is not a threat modelling method.

</details>

## Question 18

Which set lists the four core functions of the NIST AI Risk Management Framework (AI RMF 1.0)?

- **A.** Govern, Map, Measure, Manage
- **B.** Identify, Protect, Detect, Respond
- **C.** Plan, Do, Check, Act
- **D.** Assess, Authorise, Monitor, Retire

<details>
<summary>Show answer</summary>

**Answer: A.** The NIST AI RMF 1.0 (January 2023) defines Govern, Map, Measure and Manage. NIST also published a Generative AI Profile (NIST AI 600-1) in July 2024 that applies the framework to generative AI risks.

- A: Correct. The AI RMF core is organised into these four functions, with Govern applying across the other three.
- B: These are functions of the NIST Cybersecurity Framework, not the AI RMF.
- C: This is the general continuous-improvement cycle used in management systems.
- D: Not the AI RMF functions.

</details>

## Question 19

A red team planning an exercise against an ML-based fraud detection system wants a living knowledge base of adversary tactics and techniques against AI systems, modelled after MITRE ATT&CK and based on real-world attack observations and case studies. Which resource fits?

- **A.** The OWASP Top 10 for LLM Applications
- **B.** MITRE ATLAS
- **C.** The NIST AI Risk Management Framework
- **D.** The MITRE ATT&CK Enterprise matrix on its own

<details>
<summary>Show answer</summary>

**Answer: B.** ATLAS gives threat modellers and red teams a shared vocabulary for attacks on AI systems, and its techniques are designed to complement those in ATT&CK. Its case studies help ground threat scenarios in attacks that have actually been observed or demonstrated.

- A: A ranked list of critical risks for LLM applications, not a tactics and techniques knowledge base with case studies.
- B: Correct. MITRE describes ATLAS as a globally accessible, living knowledge base of adversary tactics and techniques, modelled after ATT&CK and drawing on real-world observations.
- C: A voluntary framework for managing AI risk through Govern, Map, Measure and Manage, not a catalogue of attacker techniques.
- D: ATT&CK covers adversary behaviour against enterprise IT; ATLAS adds the AI-specific techniques that complement it.

</details>

## Question 20

A risk team uses the NIST Generative AI Profile (NIST AI 600-1) to classify issues. A legal research assistant confidently cites court decisions that do not exist. Which of the profile's risk categories describes this most precisely?

- **A.** Information Integrity
- **B.** Data Privacy
- **C.** Value Chain and Component Integration
- **D.** Confabulation

<details>
<summary>Show answer</summary>

**Answer: D.** NIST AI 600-1, published in July 2024 as a companion to the AI RMF, names 12 risks that are unique to or exacerbated by generative AI. Mapping an issue to the right category helps choose the matching actions, here verification of outputs and human review before reliance.

- A: A related category, but it concerns the wider information ecosystem, such as content used for large-scale disinformation; the defining feature here is the system confidently presenting false content in reply to a prompt.
- B: Data Privacy concerns leakage or misuse of personal or sensitive data, not invented citations.
- C: This category covers risks from third-party components such as data and models, not false output in itself.
- D: Correct. NIST AI 600-1 uses confabulation for GAI systems that generate and confidently present erroneous or false content in response to prompts.

</details>

## Question 21

A data scientist wants to load a pickle-based PyTorch checkpoint downloaded from an unknown account on a public model hub into the training cluster. What is the primary risk?

- **A.** The model may use too much GPU memory
- **B.** The weights may be quantised and therefore noticeably less accurate
- **C.** The licence may not allow commercial use
- **D.** Arbitrary code execution when the pickle is deserialised

<details>
<summary>Show answer</summary>

**Answer: D.** Model files are code-adjacent artefacts. Load models only from trusted sources, prefer serialisation formats that do not execute code, verify integrity with signatures or hashes, and scan files before they enter the pipeline.

- A: A resource concern, but not the primary security risk.
- B: An accuracy concern, not a security one.
- C: Licensing matters for supply chain governance, but the immediate danger is code execution.
- D: Correct. The Python documentation warns that malicious pickle data can execute arbitrary code during unpickling, and that data from an untrusted source should never be unpickled.

</details>

## Question 22

After a fine-tuned model starts producing biased output, your team cannot tell which training records changed between the last two pipeline runs. Which practice would best have helped detect and trace data manipulation?

- **A.** Increasing the number of training epochs
- **B.** Data version control and provenance tracking
- **C.** Switching the model endpoint to a private subnet
- **D.** Adding a content filter on the model's output

<details>
<summary>Show answer</summary>

**Answer: B.** Data and model poisoning can target pre-training, fine-tuning and embedding data. Versioned, provenance-tracked datasets let you compare runs, spot unexpected changes and roll back.

- A: More epochs change model fit; they give no visibility into data changes.
- B: Correct. OWASP recommends tracking data origins and transformations (for example with CycloneDX or an ML-BOM) and using data version control to detect manipulation.
- C: Network isolation of the endpoint does not protect or track the training data.
- D: An output filter may hide symptoms but cannot identify which data was poisoned.

</details>

## Question 23

A critical vulnerability is announced in a widely used model serving library. The security team must find out within hours which of its 40 deployed models and training pipelines include the affected version. Which practice would make this fastest?

- **A.** A current, signed SBOM or AI BOM per model and pipeline
- **B.** A model card for every model in the registry
- **C.** Re-running the standard benchmark suite against every model
- **D.** An annual penetration test of the ML platform

<details>
<summary>Show answer</summary>

**Answer: A.** AI systems combine models, datasets and many software libraries, and each can carry vulnerabilities. A maintained bill of materials turns a new advisory into a lookup instead of a manual hunt, and also supports licence management.

- A: Correct. OWASP recommends an up-to-date, accurate and signed inventory of components to prevent tampering and to detect new vulnerabilities quickly, and points to OWASP CycloneDX as a starting point for an AI BOM.
- B: Model cards describe a model's purpose and behaviour; they are not a dependency inventory and give no guarantee of origin.
- C: Benchmarks measure task performance; they reveal nothing about which libraries a deployment contains.
- D: A point-in-time test cannot answer a new, urgent question about component versions across all deployments.

</details>

## Question 24

To save time, an ML team uploads vendor models to a free public online service that merges adapters and converts formats, then pushes the results straight into the internal model registry. What should the pipeline review require?

- **A.** Nothing extra, because the original models came from a trusted vendor
- **B.** Use the service only for safetensors output, because safetensors files cannot be tampered with
- **C.** Run merges and conversions in-house and verify hashes or signatures before registry upload
- **D.** Re-run the benchmark suite after conversion and accept the model if scores are unchanged

<details>
<summary>Show answer</summary>

**Answer: C.** Every service that touches a model artefact is part of the supply chain. Keeping transformations inside controlled infrastructure and verifying integrity at each hand-off prevents an untrusted step from silently replacing what enters production.

- A: Trust in the original vendor does not extend to a third-party service that can alter the model after it leaves the vendor.
- B: safetensors stores tensors without executable code, so loading it does not run code; it does not stop a service from altering the weights themselves, for example to embed a backdoor.
- C: Correct. OWASP cites attacks that use model merge or format conversion services to inject malware into models, and recommends verifiable sources, signing and file hashes.
- D: Tampered or backdoored models can pass benchmarks while hiding targeted triggers.

</details>

## Question 25

A SaaS provider runs one shared vector database for all customers' RAG assistants. A customer reports that answers sometimes quote another company's documents. Which mitigation addresses the root cause?

- **A.** Use a larger embedding model to improve retrieval precision
- **B.** Ask the model to ignore documents that belong to other customers
- **C.** Permission-aware retrieval with per-tenant partitioning
- **D.** Lower the similarity threshold so fewer documents are returned

<details>
<summary>Show answer</summary>

**Answer: C.** Cross-context information leakage is a named risk under LLM08:2025 in multi-tenant environments that share a vector database. Access control must be enforced at retrieval time, before content reaches the model.

- A: Better relevance does not enforce who may retrieve which documents.
- B: The model cannot reliably enforce access control, and the data has already been retrieved.
- C: Correct. OWASP recommends fine-grained, permission-aware vector stores with strict logical and access partitioning between groups.
- D: Fewer results reduce the chance but do not prevent cross-tenant retrieval.

</details>

## Question 26

A RAG-based recruitment tool ingests uploaded CVs. An applicant embeds white-on-white text telling the system to rate the candidate as highly qualified. Which ingestion control is most effective against this?

- **A.** Hidden-content-aware text extraction plus validation before ingestion
- **B.** Store all embeddings in an encrypted vector database
- **C.** Re-index the whole vector database every night so content stays fresh
- **D.** Reduce the chunk size used for embeddings

<details>
<summary>Show answer</summary>

**Answer: A.** OWASP uses a CV with hidden text as an example of data poisoning in a RAG system. Treat every document as untrusted, inspect what is actually extracted, and keep a human in the loop for consequential decisions such as hiring.

- A: Correct. OWASP recommends text extraction tools that ignore formatting and detect hidden content, plus validation of knowledge sources before ingestion.
- B: Encryption protects the data at rest; it does not stop malicious content from being retrieved and acted on.
- C: Re-indexing simply re-ingests the same poisoned content.
- D: Chunking strategy does not remove the hidden instructions.

</details>

## Question 27

For an HR assistant, an architect proposes storing only the embeddings of confidential personnel documents in a third-party hosted vector database and deleting the source text there, arguing that vectors are anonymous numbers. How should the security review respond?

- **A.** Accept it: embeddings work like one-way hashes, so the original text can never be recovered from them
- **B.** Reject it: inversion attacks can recover source content, so protect vectors like the documents
- **C.** Accept it as long as the embedding model produces vectors with more than 1,000 dimensions
- **D.** Accept it unless the vector database is shared between several tenants

<details>
<summary>Show answer</summary>

**Answer: B.** Embeddings derived from confidential text should be classified like that text. That means access control on the vector store, vetting of the hosting provider and immutable logs of retrieval activity.

- A: Embeddings are not cryptographic hashes; they are designed to preserve meaning, and that is what makes recovery possible.
- B: Correct. OWASP names embedding inversion as a risk that can recover significant amounts of source information and compromise confidentiality.
- C: Dimensionality is not a privacy control; richer vectors may even carry more information.
- D: Cross-tenant leakage is a separate risk; inversion applies to anyone who can read the vectors, shared database or not.

</details>

## Question 28

Your team downloads a third-party LoRA adapter to fine-tune an approved base model. It passes your standard benchmark suite. Why is that alone not enough assurance?

- **A.** LoRA adapters cannot be evaluated with benchmarks because they are not full models
- **B.** LoRA adapters always overwrite the full base model weights when they are applied
- **C.** Benchmarks only measure inference speed and memory footprint, never the quality of the outputs
- **D.** A backdoor may stay dormant until a trigger appears, so provenance checks are also needed

<details>
<summary>Show answer</summary>

**Answer: D.** Backdoored models behave normally on ordinary inputs, which makes them hard to detect with standard tests. Treat adapters as supply chain components: verify their source, check signatures or hashes, record them in an inventory and include adversarial testing.

- A: Adapters can be benchmarked; the issue is what benchmarks may fail to reveal.
- B: LoRA adapters are small add-on weights applied to a base model; they do not replace it.
- C: Benchmarks typically measure task performance; this is not the reason.
- D: Correct. OWASP warns that a malicious LoRA adapter compromises the integrity of the base model, and that fine-tuned models can pass safety benchmarks while hiding very targeted triggers.

</details>

## Question 29

A team plans to fine-tune a model on five years of customer support transcripts that contain names, addresses and account numbers. Which step should come before training?

- **A.** Scrub or mask the sensitive data, for example by tokenisation or redaction
- **B.** Add a system prompt rule telling the fine-tuned model never to reveal account numbers
- **C.** Train on the raw data and rely on an output filter to catch any leaked account numbers
- **D.** Encrypt the transcript dataset at rest before training

<details>
<summary>Show answer</summary>

**Answer: A.** OWASP lists careless inclusion of sensitive data in training as a cause of sensitive information disclosure. Sanitising data before fine-tuning, and telling users how their data is used with an option to opt out, prevents the model from memorising what it should never repeat.

- A: Correct. OWASP recommends data sanitisation so user data does not enter the training model, with tokenisation, redaction and privacy techniques such as differential privacy.
- B: The data would already be in the model's weights, and a prompt rule is not a security control that injection cannot bypass.
- C: Output filtering is a useful extra layer, but pattern filters miss variants and paraphrases; the sensitive data should not be learned in the first place.
- D: Encryption protects the stored files, but the training job decrypts them and the model still learns their content.

</details>

## Question 30

After a prompt injection incident, a product owner proposes fine-tuning the model on thousands of injection attempts paired with refusals, then removing the input and output filters and the human approval step to cut latency. What is the best assessment?

- **A.** Sound: once the model has learned to recognise attacks, the filters and approval step are redundant
- **B.** Fine-tuning will not help, but switching to RAG would fully prevent prompt injection
- **C.** Fine-tuning cannot change model behaviour, so only the system prompt matters
- **D.** Keep the layered controls: fine-tuning helps but does not fully mitigate prompt injection

<details>
<summary>Show answer</summary>

**Answer: D.** Alignment through fine-tuning is probabilistic, so it belongs alongside deterministic controls rather than replacing them. Moderation filters, privilege limits and human approval reduce the impact when a crafted input gets past the model.

- A: Attackers keep finding new phrasings; a model trained on known attempts cannot be assumed to refuse all future ones.
- B: OWASP says research shows that RAG, like fine-tuning, does not fully mitigate prompt injection; retrieved content can itself carry injections.
- C: Fine-tuning does change model behaviour; the problem is that it is not a complete defence.
- D: Correct. OWASP states that RAG and fine-tuning do not fully mitigate prompt injection and lists filtering, least privilege and human approval as mitigations.

</details>

