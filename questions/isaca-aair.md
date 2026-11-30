# ISACA Advanced in AI Risk (AAIR): free practice questions

15 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/isaca-aair/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/isaca-aair/

---

## Question 1

A risk manager is aligning the organisation's AI risk program with the NIST AI Risk Management Framework. Which core function is designed to be cross-cutting, informing and running through the other three functions?

- **A.** Map
- **B.** Govern
- **C.** Measure
- **D.** Manage

<details>
<summary>Show answer</summary>

**Answer: B.** The AI RMF core has four functions: Govern, Map, Measure and Manage. Govern sets the risk culture, policies and accountability that every other activity depends on, which is why NIST positions it across the whole life cycle rather than as a single step.

- A: Map establishes context and frames risks for a specific AI system. Its outputs feed Measure and Manage, but it is not the cross-cutting function.
- B: Correct. NIST describes Govern as a cross-cutting function that is infused throughout Map, Measure and Manage, covering culture, policies and accountability structures.
- C: Measure analyses, benchmarks and monitors AI risks using methods and metrics. It draws on Map and informs Manage, but does not span the others.
- D: Manage allocates resources to mapped and measured risks and plans treatment, response and recovery. It is one of the three functions that Govern informs.

</details>

## Question 2

Several business units submit AI use cases for approval. The AI risk committee notices that each team rates its residual risk as acceptable, but the teams use very different reasoning. What should the committee establish FIRST?

- **A.** A single approved AI vendor list for all business units
- **B.** A requirement that every use case be red-teamed by an external firm before approval
- **C.** A central inventory of all AI models in production
- **D.** Documented AI risk tolerances that every assessment is measured against

<details>
<summary>Show answer</summary>

**Answer: D.** Without a common, documented risk tolerance, every team decides for itself what is acceptable, and the committee cannot compare or aggregate AI risk. Setting tolerances aligns AI decisions with the enterprise risk appetite and makes approvals consistent.

- A: A vendor list may help procurement, but it does not tell teams what level of risk the organisation is willing to accept.
- B: Testing produces risk information, but without a defined tolerance the results still cannot be judged consistently.
- C: An inventory is an important governance control, but it records what exists rather than setting the threshold for acceptance.
- D: Correct. Acceptability is only meaningful against an agreed tolerance. The NIST AI RMF (MAP 1.5) calls for organisational risk tolerances to be determined and documented.

</details>

## Question 3

The data science team built a model that pre-screens loan applications for the retail lending department, which now uses it daily. Who should be accountable for the risk of this AI use case?

- **A.** The data science team, because it designed and trained the model
- **B.** The chief information security officer, because the model runs on corporate infrastructure
- **C.** The internal audit function, because it provides independent assurance
- **D.** The head of retail lending, as owner of the business process that relies on the model

<details>
<summary>Show answer</summary>

**Answer: D.** AI risk ownership follows the business process and its outcomes, not the technology. Clear accountability means the process owner accepts or treats the risk, while developers, the second line and internal audit each support oversight from their own position.

- A: Developers are responsible for building and documenting the model, but they do not own the business decision or the risk it creates.
- B: The CISO owns security controls, not the business risk of how a lending decision tool is used.
- C: Internal audit must stay independent; owning the risk would impair its ability to assure it.
- D: Correct. The risk owner is the person accountable for the business process and its outcomes. Technical teams, security and audit support that owner in their own roles.

</details>

## Question 4

A review finds that employees in several departments paste customer data into free public generative AI chatbots to draft emails. There is no AI policy. What is the BEST first step for the AI risk practitioner to recommend?

- **A.** Block all AI websites at the web proxy for every user and consider the issue closed
- **B.** Issue an AI acceptable use policy, backed by staff training
- **C.** Deploy data loss prevention rules for AI sites as the only control
- **D.** Start disciplinary proceedings against the employees involved

<details>
<summary>Show answer</summary>

**Answer: B.** Unmanaged use of public AI tools is a governance gap first. A policy that defines sanctioned tools and data classes, combined with awareness training, gives a basis for technical controls and for accountability. The NIST AI RMF Govern function covers both policies and personnel training.

- A: Blocking without a policy or approved alternative tends to push use to personal devices and does not set expectations for future tools.
- B: Correct. A policy sets the rules for sanctioned use and data handling, and training makes staff aware of them. Technical controls can then enforce the policy.
- C: DLP is a useful enforcing control, but on its own it lacks the policy basis that defines what is allowed and why.
- D: Without a policy in place, staff had no defined rule to break; this treats a governance gap as individual misconduct.

</details>

## Question 5

An EU-based company plans to use an AI tool that sorts and ranks CVs for job openings. Under the risk-based approach of the EU AI Act, how is this use case MOST likely classified?

- **A.** High risk, with duties such as risk management, logging and human oversight
- **B.** Unacceptable risk, so the tool is prohibited
- **C.** Transparency risk only, so the company just needs to disclose to applicants that AI is used
- **D.** Minimal risk, with no specific obligations

<details>
<summary>Show answer</summary>

**Answer: A.** The EU AI Act sorts AI systems into unacceptable, high, transparency and minimal risk. Employment uses such as CV sorting affect people's fundamental rights and fall into the high-risk tier, so the risk practitioner must plan for the related obligations before deployment.

- A: Correct. The European Commission lists CV-sorting software for recruitment as an example of a high-risk use case, which carries requirements such as risk mitigation, high-quality datasets, logging, documentation and human oversight.
- B: Prohibited practices include social scoring and emotion recognition in the workplace. CV sorting is regulated as high risk, not banned.
- C: Transparency obligations apply to systems such as chatbots and generated content. Employment use cases carry the heavier high-risk obligations.
- D: Minimal-risk examples are spam filters and AI in video games. A tool that affects access to employment is treated as high risk.

</details>

## Question 6

In the NIST AI Risk Management Framework, which characteristic of trustworthy AI is described as a necessary condition and the base for the other characteristics?

- **A.** Accountable and transparent
- **B.** Secure and resilient
- **C.** Valid and reliable
- **D.** Fair with harmful bias managed

<details>
<summary>Show answer</summary>

**Answer: C.** NIST lists seven characteristics: valid and reliable; safe; secure and resilient; accountable and transparent; explainable and interpretable; privacy-enhanced; and fair with harmful bias managed. A system that does not perform as intended cannot be trustworthy, so validity and reliability come first, and trade-offs between the others must be balanced in context.

- A: NIST shows accountable and transparent as relating to all other characteristics, but it is not the base condition.
- B: Security and resilience are one of the characteristics built on the base; a secure system can still be untrustworthy if it is not valid.
- C: Correct. NIST names valid and reliable as a necessary condition of trustworthiness and shows it as the base for the other characteristics.
- D: Fairness is a key characteristic, but NIST does not position it as the foundation for the others.

</details>

## Question 7

Before go-live, a model team reports 98% accuracy for a new claims classification model. During review, the risk practitioner learns the accuracy was measured on the same records used for training. What is the PRIMARY concern?

- **A.** Possible overfitting; it must be evaluated on separate, representative data
- **B.** Accuracy is an unacceptable metric for any classification model
- **C.** The model should be retrained with more epochs to reach 100%
- **D.** The training data must be deleted before deployment to protect the privacy of claimants

<details>
<summary>Show answer</summary>

**Answer: A.** A model evaluated on its own training data looks better than it will perform on new cases. The NIST AI RMF Measure function expects systems to be tested before deployment under conditions similar to their intended use, and the evidence should come from data the model has not seen.

- A: Correct. Scoring a model on its own training data hides overfitting. Validation needs held-out data that reflects the intended deployment setting.
- B: Accuracy can be misleading on imbalanced data, but it is not banned; the core problem here is the test data, not the metric.
- C: More training on the same data would increase the risk of overfitting, not prove that the model generalises.
- D: Data retention is a separate question; deleting training data would also remove the ability to retest and audit the model.

</details>

## Question 8

A customer churn model is being retired and replaced by a vendor service. Which action is MOST important to include in the decommissioning plan?

- **A.** Archiving the model's source code in the repository for future reference
- **B.** Revoking access and integrations, handling model artefacts and data per retention rules, and updating the AI inventory
- **C.** Announcing the retirement date to the model's users
- **D.** Running a final accuracy test on the retired model

<details>
<summary>Show answer</summary>

**Answer: B.** Retired AI systems can leave behind open endpoints, service accounts, stored training data and stale inventory records. The NIST AI RMF (GOVERN 1.7) calls for processes to decommission and phase out AI systems safely, in a way that does not increase risk or reduce trustworthiness.

- A: Keeping code may be useful, but it does nothing about the live risks of the retired system.
- B: Correct. Safe decommissioning removes residual access and data exposure and keeps the inventory accurate, so retiring the system does not increase risk.
- C: Communication is helpful, but it does not remove access, data or downstream dependencies.
- D: Testing a model that is being switched off does not address the risks that decommissioning creates.

</details>

## Question 9

A team fine-tunes a language model on data aggregated from internal documents, a purchased dataset and public web sources. Which control BEST reduces the risk that poisoned data goes undetected?

- **A.** Increasing the size of the dataset so that any poisoned records are diluted by clean ones
- **B.** Encrypting the training dataset at rest
- **C.** Tracking data provenance and versions (for example ML-BOM, DVC) and vetting suppliers
- **D.** Restricting the model to answer only in a fixed output format

<details>
<summary>Show answer</summary>

**Answer: C.** Data and model poisoning is an integrity attack that is hard to detect once a model is trained, especially from external or unverified sources. Knowing where every dataset came from and how it changed, plus vetting suppliers, makes manipulation detectable and traceable.

- A: Targeted poisoning and backdoors can work with a small number of records, so more data does not reliably neutralise them.
- B: Encryption protects confidentiality in storage, but it does not reveal whether the data was manipulated before it was stored.
- C: Correct. OWASP recommends tracking data origins and transformations (for example with CycloneDX or an ML-BOM), using version control such as DVC to detect manipulation, and vetting data vendors.
- D: Output format checks address other risks, such as improper output handling, but not the integrity of the training data.

</details>

## Question 10

An LLM assistant reads incoming supplier emails and drafts payment instructions for the finance team. While building risk scenarios, the practitioner notes that an attacker could send an email containing hidden instructions that the assistant follows. Which threat does this scenario describe?

- **A.** Direct prompt injection
- **B.** Model inversion
- **C.** Data poisoning
- **D.** Indirect prompt injection

<details>
<summary>Show answer</summary>

**Answer: D.** Indirect prompt injection is a key scenario wherever an AI system reads untrusted content and can trigger actions. OWASP notes it cannot be fully prevented, so the assessment should drive impact-limiting controls such as least privilege, segregation of external content and human approval for high-risk actions.

- A: Direct injection comes from the user's own input to the model. Here the instructions arrive in external content the model processes.
- B: Model inversion aims to reconstruct training data from a model; it is not about instructions hidden in input content.
- C: Poisoning manipulates training, fine-tuning or embedding data. The email is processed at run time, not used to train the model.
- D: Correct. OWASP defines indirect prompt injection as instructions hidden in external content, such as files or emails, that the model processes.

</details>

## Question 11

After assessment, a retailer concludes that a planned in-store facial recognition feature exceeds its risk tolerance and that no available control brings the risk down far enough. Management cancels the feature. Which risk response is this?

- **A.** Avoidance
- **B.** Mitigation
- **C.** Transfer
- **D.** Acceptance

<details>
<summary>Show answer</summary>

**Answer: A.** The four classic responses are mitigate, transfer, avoid and accept. When a risk exceeds tolerance and cannot be reduced, avoiding the activity is a legitimate and often the most responsible choice.

- A: Correct. Ending or not starting the activity that creates the risk is avoidance, one of the response options the NIST AI RMF lists alongside mitigation, transfer and acceptance.
- B: Mitigation reduces likelihood or impact with controls while the activity continues. Here the activity was stopped.
- C: Transfer shifts the financial impact to another party, for example through insurance or contract. Nothing was shifted here.
- D: Acceptance means proceeding with the risk as it is. The retailer chose not to proceed.

</details>

## Question 12

A business unit bought a guardrail product that the vendor says blocks prompt injection and the release of personal data. Before the risk register shows the risk as reduced, what should the risk practitioner require?

- **A.** The vendor's marketing white paper describing the detection approach
- **B.** Confirmation that the product is widely used by other companies in the sector
- **C.** Independent testing of the control against defined attack cases in the target environment, repeated after changes
- **D.** A signed statement from the business unit that the control is in place

<details>
<summary>Show answer</summary>

**Answer: C.** Selecting a control is only half of controls management; its effectiveness must be validated before risk is recorded as reduced. The NIST AI RMF (MEASURE 2.7) calls for AI system security and resilience to be evaluated and documented, and OWASP recommends regular adversarial testing for prompt injection defences.

- A: A description of design intent is not evidence that the control works in your environment.
- B: Popularity says nothing about whether the control is effective for this system and its threats.
- C: Correct. Control validation needs evidence of operating effectiveness. Adversarial testing in the real configuration shows what the control actually blocks.
- D: Attestation that a control exists does not show that it operates effectively against the risk.

</details>

## Question 13

Which metric is the BEST key risk indicator for the risk that a deployed fraud detection model becomes less effective over time?

- **A.** The number of models in the organisation's AI inventory
- **B.** The trend of detection rate and false positives against confirmed outcomes, with thresholds that trigger review
- **C.** The number of hours the data science team spent training the model
- **D.** The percentage of the AI budget spent this year

<details>
<summary>Show answer</summary>

**Answer: B.** Model effectiveness degrades as data and fraud patterns drift. The NIST AI RMF (MEASURE 2.4) calls for the functionality and behaviour of the AI system to be monitored in production, and thresholds turn that monitoring into a reportable risk indicator.

- A: Inventory size describes exposure at portfolio level, not the effectiveness of this model.
- B: Correct. A KRI should be forward-looking and tied to the risk. Tracking production performance against ground truth, with agreed thresholds, signals degradation early.
- C: Training effort is an input measure and says nothing about current performance in production.
- D: Budget consumption is a financial metric unrelated to the model's effectiveness.

</details>

## Question 14

A company uses a third-party generative AI service in a customer-facing process. The contract allows the provider to change the underlying model at any time without notice. Which contract change BEST addresses this risk?

- **A.** Advance notice of material model changes, a test window and an exit right
- **B.** A discount on the subscription fee if the service is unavailable
- **C.** A clause stating that the provider's model will never produce inaccurate or harmful output
- **D.** Moving all prompts to a private network connection

<details>
<summary>Show answer</summary>

**Answer: A.** A third-party model is part of the AI supply chain, and an unannounced change can invalidate earlier testing. The NIST AI RMF (GOVERN 6) calls for policies and procedures for third-party AI risks and for contingency processes for failures in high-risk third-party systems.

- A: Correct. Notice and a test window let the company re-validate the service, and an exit right gives a remedy if the new model is not acceptable.
- B: Service credits address availability, not unannounced changes in model behaviour.
- C: No provider can guarantee this, and such a clause would not give the company practical control over changes.
- D: Private connectivity protects data in transit, but the provider could still change the model without notice.

</details>

## Question 15

A customer service chatbot suddenly starts giving customers incorrect refund commitments. The incident team cannot quickly find who may switch the chatbot off or what the fallback is. Which control was MISSING?

- **A.** A larger model with better instruction following
- **B.** Monthly accuracy reporting to the steering committee
- **C.** A defined way to deactivate the system, with an assigned owner and a manual fallback
- **D.** A disclaimer on the website stating that chatbot answers are not legally binding commitments

<details>
<summary>Show answer</summary>

**Answer: C.** AI incident response needs a pre-agreed way to take a system out of service and keep the business process running. Assigning that authority and planning the fallback in advance, as part of business continuity planning, keeps the impact of an AI failure small.

- A: A different model might reduce errors, but it does not give the team a way to stop the harm now.
- B: Periodic reporting is useful oversight, but it does not provide an immediate response mechanism.
- C: Correct. The NIST AI RMF (MANAGE 2.4) calls for mechanisms, with assigned responsibilities, to supersede, disengage or deactivate AI systems whose performance is inconsistent with intended use.
- D: A disclaimer may limit legal exposure, but it does not stop the system or restore the service safely.

</details>

