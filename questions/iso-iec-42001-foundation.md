# PECB ISO/IEC 42001 Foundation (AI Management Systems): free practice questions

15 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/iso-iec-42001-foundation/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/iso-iec-42001-foundation/

---

## Question 1

A 40-person logistics company does not build AI, but it uses a purchased AI route-planning service in daily operations. Can it implement an AIMS based on ISO/IEC 42001?

- **A.** Yes. It applies to any organization that provides or uses AI
- **B.** No. Only organizations that develop and train their own AI models are in scope
- **C.** Only if it already holds an ISO/IEC 27001 certificate for its information security management system
- **D.** No. The standard is intended for large enterprises and public authorities

<details>
<summary>Show answer</summary>

**Answer: A.** ISO/IEC 42001 is a generic management system standard. Developers, providers and users of AI can all establish an AIMS, scaled to their size and the AI systems in scope.

- A: Correct. ISO states that ISO/IEC 42001 applies to organizations of any size involved in developing, providing or using AI-based products or services.
- B: Using AI is explicitly covered, not only developing it.
- C: ISO/IEC 42001 can be implemented on its own; an existing ISO/IEC 27001 system helps integration but is not a precondition.
- D: ISO describes the standard as applicable regardless of organization size.

</details>

## Question 2

An AIMS team wants dedicated guidance on how to identify, evaluate and document the potential effects of an AI system on individuals, groups and society. Which standard is designed for this purpose?

- **A.** ISO/IEC 22989
- **B.** ISO/IEC 23894
- **C.** ISO/IEC 42005
- **D.** ISO/IEC 23053

<details>
<summary>Show answer</summary>

**Answer: C.** Learn the SC 42 family by purpose: 22989 for terminology, 23053 for the machine learning framework, 23894 for AI risk management guidance and 42005 for AI system impact assessment. ISO/IEC 42001 is the only one of these with certifiable management system requirements.

- A: ISO/IEC 22989 defines AI concepts and terminology; it is not a method for assessing impacts.
- B: ISO/IEC 23894 gives guidance on AI risk management for organizations, which is related but not the dedicated impact assessment standard.
- C: Correct. ISO/IEC 42005:2025 gives guidance for conducting AI system impact assessments focused on individuals, groups and society, and complements ISO/IEC 42001.
- D: ISO/IEC 23053 is a framework describing AI systems that use machine learning, not an impact assessment method.

</details>

## Question 3

A bank trains a model on 10 years of past loan applications, each labelled with whether the borrower later defaulted, so that it can predict default for new applications. Which machine learning approach is this?

- **A.** Unsupervised learning
- **B.** Supervised learning
- **C.** Reinforcement learning
- **D.** A rule-based expert system

<details>
<summary>Show answer</summary>

**Answer: B.** Supervised learning uses labelled training data, which is typical for classification and regression tasks such as credit scoring. The quality and representativeness of those labels is also where many AI risks, such as bias, start.

- A: Unsupervised learning finds structure such as clusters in unlabelled data; here every example carries a known outcome.
- B: Correct. The model learns from input examples paired with known labels (defaulted or not) and predicts the label for new inputs.
- C: Reinforcement learning learns from rewards received while acting in an environment, not from a fixed labelled data set.
- D: An expert system applies rules written by people; it does not learn its behaviour from labelled data.

</details>

## Question 4

What best distinguishes deep learning from other machine learning approaches?

- **A.** It can only be used for image recognition
- **B.** It does not need any training data
- **C.** Its decision logic is written as explicit if-then rules by domain experts
- **D.** It uses neural networks with many hidden layers

<details>
<summary>Show answer</summary>

**Answer: D.** A neural network has an input layer, one or more hidden layers and an output layer; deep learning uses many hidden layers. ISO/IEC 23053 treats deep learning as a subset of machine learning.

- A: Deep learning is also used for language, speech, tabular data and more.
- B: Deep learning typically needs large amounts of training data.
- C: That describes symbolic, rule-based AI; deep learning learns its parameters from data.
- D: Correct. Deep learning is a subset of machine learning based on neural networks with multiple hidden layers, which learn increasingly abstract features.

</details>

## Question 5

ISO/IEC 42001 follows the Plan-Do-Check-Act approach. In which phase do internal audits and management reviews of the AIMS mainly belong?

- **A.** Plan
- **B.** Do
- **C.** Check
- **D.** Act

<details>
<summary>Show answer</summary>

**Answer: C.** Mapping clauses to PDCA is a quick way to orient yourself: planning up front, clause 8 for doing, clause 9 for checking and clause 10 for acting. Management review outputs then feed decisions on improvement.

- A: Plan covers setting the AI policy, objectives, risk and impact assessments and planned actions (clauses 4 to 7 broadly).
- B: Do is operating the planned processes and controls (clause 8 Operation).
- C: Correct. Monitoring, measurement, internal audit and management review sit in clause 9 Performance evaluation, the Check phase.
- D: Act is acting on the results through corrective action and continual improvement (clause 10 Improvement).

</details>

## Question 6

An insurer tells customers when they are talking to an AI chatbot and gives them a plain-language explanation of the main factors behind automated claim decisions. Which responsible AI principle does this mainly support?

- **A.** Transparency
- **B.** Robustness
- **C.** Data minimization
- **D.** Environmental sustainability

<details>
<summary>Show answer</summary>

**Answer: A.** Transparency means people can know that AI is involved and understand, at an appropriate level, how outcomes are produced. It also underpins accountability, because decisions that cannot be explained are hard to challenge.

- A: Correct. Disclosing that AI is used and explaining how it reaches decisions supports transparency and explainability towards affected people.
- B: Robustness is about the system performing reliably under varied or adverse conditions, not about informing users.
- C: Data minimization limits the personal data collected and processed; the measures described do not change the data used.
- D: Sustainability concerns the resource use of AI systems, which the described measures do not address.

</details>

## Question 7

An organization starting its AIMS determines the external and internal issues relevant to its use of AI, the interested parties and their requirements, and its role (for example AI provider or AI user). Which clause of ISO/IEC 42001 does this work address?

- **A.** Clause 6 Planning
- **B.** Clause 4 Context of the organization
- **C.** Clause 5 Leadership
- **D.** Clause 8 Operation

<details>
<summary>Show answer</summary>

**Answer: B.** The context analysis drives everything else: the AIMS scope, the risks to address and the requirements of interested parties. In ISO/IEC 42001 it also includes the roles the organization plays in relation to its AI systems.

- A: Planning uses the results of the context analysis to address risks and set objectives, but determining the context itself comes earlier.
- B: Correct. Clause 4 covers understanding the organization and its context, the needs of interested parties and the scope of the AIMS.
- C: Clause 5 covers top management commitment, the AI policy and roles; it is not where the context analysis sits.
- D: Clause 8 covers operational planning and control, including carrying out assessments, once the system is set up.

</details>

## Question 8

Which of the following is a leadership responsibility of top management under ISO/IEC 42001?

- **A.** Personally carrying out every AI risk assessment and AI system impact assessment in the organization
- **B.** Acting as internal auditor for the AIMS processes they manage
- **C.** Approving each individual change to an AI model's code
- **D.** Ensuring the AI policy and AI objectives fit the strategic direction

<details>
<summary>Show answer</summary>

**Answer: D.** Leadership in a management system means direction, resources and accountability rather than doing every task. Top management sets the AI policy, makes sure roles are assigned and supports continual improvement.

- A: Top management must ensure the AIMS works, but tasks such as risk assessments can be assigned to competent people.
- B: Auditors should be objective and impartial; auditing your own work conflicts with that.
- C: Change approval is an operational process that can be delegated; it is not a defined leadership duty.
- D: Correct. Clause 5 requires top management to show leadership, including establishing the AI policy and objectives and integrating the AIMS into business processes.

</details>

## Question 9

After AI risk treatment, an organization concludes that some Annex A controls are not needed for its AI systems. What does ISO/IEC 42001 expect?

- **A.** Justify each inclusion and exclusion in the statement of applicability
- **B.** Implement every Annex A control anyway, because certification requires all of them to be in place
- **C.** Ask the certification body to remove the controls from the standard for that organization
- **D.** Leave the excluded controls out of all documentation so auditors do not ask about them

<details>
<summary>Show answer</summary>

**Answer: A.** Risk treatment decides which controls are needed, Annex A acts as a cross-check that nothing necessary was overlooked, and the statement of applicability documents the outcome. Organizations may also add controls from other sources.

- A: Correct. The statement of applicability lists the necessary controls and justifies inclusions and exclusions, so excluding a control is possible when it is justified.
- B: Annex A is a reference set of controls; the organization determines which are necessary based on risk treatment.
- C: Certification bodies audit against the standard; they do not change it per client.
- D: Exclusions must be documented and justified, not hidden.

</details>

## Question 10

What is the main focus of an AI system impact assessment under ISO/IEC 42001, compared with the AI risk assessment?

- **A.** It replaces the AI risk assessment for high-risk systems
- **B.** It estimates the financial return of an AI project
- **C.** Consequences of the AI system for individuals, groups and societies
- **D.** It measures the technical accuracy of the model on a held-out test data set before release

<details>
<summary>Show answer</summary>

**Answer: C.** The impact assessment widens the view beyond the organization to the people and societies affected by an AI system. It is documented, reviewed and updated when the system or its context changes.

- A: Both are required; the impact assessment does not replace the risk assessment.
- B: Business cases are useful but are not what the impact assessment requires.
- C: Correct. The impact assessment looks at how the AI system and its foreseeable uses can affect people and society, and its results feed into the risk assessment.
- D: Model testing is part of verification and validation in the life cycle, not the impact assessment.

</details>

## Question 11

In the AI risk management process, which step compares the results of risk analysis with the organization's AI risk criteria to decide which risks need treatment and in what priority?

- **A.** Risk identification
- **B.** Risk evaluation
- **C.** Risk treatment
- **D.** Risk monitoring

<details>
<summary>Show answer</summary>

**Answer: B.** The sequence is identify, analyse, evaluate, then treat, with monitoring and review throughout. Defined AI risk criteria are what make evaluation consistent and repeatable.

- A: Identification finds and describes risks; it comes before they are analysed or compared with criteria.
- B: Correct. Risk evaluation compares analysed risk levels with the risk criteria to support decisions on treatment and priorities.
- C: Treatment selects and implements options to modify risk after evaluation has decided what needs action.
- D: Monitoring and review keep track of risks and controls over time; it is not the comparison step.

</details>

## Question 12

A company builds a customer service assistant on top of a large language model provided by an external supplier through an API. How should its AIMS treat this supplier relationship?

- **A.** The assistant is out of scope, because the company does not own the model
- **B.** The company may only use suppliers that are certified to ISO/IEC 42001
- **C.** Signing a contract transfers all accountability for the assistant's outcomes to the supplier
- **D.** Allocate responsibilities and manage the supplier in line with its own AI requirements

<details>
<summary>Show answer</summary>

**Answer: D.** AI systems often depend on models, data and services from others. ISO/IEC 42001 expects the organization to allocate responsibilities clearly and to manage suppliers so that their contributions fit its AI policy and risk treatment.

- A: AI systems that rely on third-party components remain in scope when the organization provides or uses them.
- B: The standard does not require suppliers to hold ISO/IEC 42001 certification.
- C: Contracts can allocate tasks and responsibilities, but the organization remains accountable for its own AIMS and AI use.
- D: Correct. Third-party and customer relationships are part of the AIMS: responsibilities are allocated and suppliers are managed in line with the organization's requirements.

</details>

## Question 13

A hospital audits the AIMS of the vendor that supplies its AI triage software, using criteria from their contract. What type of audit is this?

- **A.** A second-party audit
- **B.** A first-party audit
- **C.** A third-party audit
- **D.** A management review

<details>
<summary>Show answer</summary>

**Answer: A.** First party means internal, second party means a customer or other interested party, and third party means an independent organization such as a certification body. ISO/IEC 42001 itself requires internal (first-party) audits at planned intervals.

- A: Correct. A second-party audit is performed by a party with an interest in the organization, typically a customer auditing its supplier.
- B: First-party audits are internal audits, carried out by or on behalf of the organization on itself.
- C: Third-party audits are performed by independent bodies, such as a certification body, not by a customer.
- D: Management review is top management's periodic review of the AIMS, not an audit by an external customer.

</details>

## Question 14

An internal audit finds that a model was deployed without the required impact assessment. The team completes the assessment the same week. What else does ISO/IEC 42001 expect as part of corrective action?

- **A.** Nothing, because the immediate fix closes the nonconformity
- **B.** A separate preventive action report under a dedicated preventive action clause
- **C.** Find the cause, act to prevent recurrence, and check the action worked
- **D.** Wait for the next certification audit to decide whether action is needed

<details>
<summary>Show answer</summary>

**Answer: C.** Correction fixes the symptom, corrective action removes the cause. Here, the root cause might be a release process that does not check for a completed impact assessment, so the process needs to change.

- A: Fixing the instance is a correction; corrective action also deals with why it happened.
- B: The harmonized management system structure has no separate preventive action clause; prevention is handled through risk-based planning.
- C: Correct. Corrective action means evaluating the cause, taking action proportionate to the effects, and reviewing whether it worked, with documented information as evidence.
- D: The organization must react to nonconformities itself; it does not defer the decision to the certification body.

</details>

## Question 15

Months after deployment, a fraud detection model starts missing more fraud cases because customer behaviour has changed. Which practice in the AIMS is best placed to catch this early?

- **A.** Testing the model thoroughly once before deployment and relying on those results
- **B.** Event logging and performance monitoring of the deployed system
- **C.** Retraining the model on a fixed schedule without measuring performance
- **D.** Reviewing the AI policy and AI objectives every three years during the management review

<details>
<summary>Show answer</summary>

**Answer: B.** The AI system life cycle does not end at deployment. Operation and monitoring, including event logs and performance measures, are what reveal drift, anomalies and security events, and they inform repair, update or decommissioning decisions.

- A: Pre-deployment testing is necessary but cannot detect changes that occur in operation.
- B: Correct. Monitoring in operation, with logs and performance indicators, detects degradation and anomalies so the organization can act.
- C: Scheduled retraining without measurement may miss or even worsen problems and gives no evidence of performance.
- D: Policy reviews matter but are far too infrequent and high level to detect model degradation.

</details>

