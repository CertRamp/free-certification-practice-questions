# IAPP Artificial Intelligence Governance Professional (AIGP): free practice questions

15 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/iapp-aigp/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/iapp-aigp/

---

## Question 1

The OECD and the EU AI Act both define an AI system in similar terms. Which characteristic in these definitions most clearly separates an AI system from conventional, rule-based software?

- **A.** It runs on cloud infrastructure and processes large volumes of data
- **B.** It infers from the input it receives how to generate outputs such as predictions, content, recommendations or decisions
- **C.** It is able to operate without any human involvement
- **D.** It always continues to learn after deployment

<details>
<summary>Show answer</summary>

**Answer: B.** Inference is what makes a system "AI" for regulatory purposes: the system derives how to generate outputs from inputs and data. Both definitions accept varying levels of autonomy, so full independence from humans is not required, and adaptiveness after deployment is optional ("may exhibit").

- A: Where software runs and how much data it handles are not part of the definition; conventional software can do both.
- B: Correct. The capability to infer how to produce outputs, rather than only executing rules written by people, is the core element of both definitions.
- C: The definitions refer to varying levels of autonomy. Full autonomy is not required, and many AI systems operate with a human in the loop.
- D: Adaptiveness after deployment is something an AI system may exhibit, not a defining requirement.

</details>

## Question 2

An organisation has dozens of AI use cases spread across business units. Audits show that nobody can say who approved several of the systems or who is responsible for monitoring them. What should the AI governance lead do first?

- **A.** Ask the data science team to take responsibility for all AI systems
- **B.** Pause all AI use until a regulator issues guidance
- **C.** Define and document roles and responsibilities, including an accountable owner for each AI system and a cross-functional oversight body
- **D.** Purchase an AI monitoring tool for every business unit

<details>
<summary>Show answer</summary>

**Answer: C.** Accountability starts with defined roles and responsibilities for AI governance stakeholders. Each AI system needs an accountable owner, and cross-functional oversight ensures that legal, ethical, privacy and security perspectives are considered.

- A: Data scientists are key stakeholders, but business ownership, legal, privacy and risk accountability cannot sit with one technical team.
- B: Waiting for external guidance does not fix an internal accountability gap and is disproportionate for low-risk use cases.
- C: Correct. Clear roles, named owners and a cross-functional body (for example legal, privacy, security, risk and business) close the accountability gap the audit revealed.
- D: Tools can support oversight, but without defined responsibilities nobody is accountable for acting on what they show.

</details>

## Question 3

A software vendor adds a generative AI feature to a service your organisation has used for years. The feature was switched on in an update without passing through your AI governance review. Which policy change best prevents this from happening again?

- **A.** Update procurement and third-party risk policies so that new or changed AI functionality in existing vendor products triggers an AI governance review
- **B.** Ban all vendor products that contain AI
- **C.** Add an AI clause to the employee acceptable use policy
- **D.** Rely on the vendor's own responsible AI statement

<details>
<summary>Show answer</summary>

**Answer: A.** The body of knowledge expects policies that manage third-party risk across the AI life cycle. AI capabilities often appear in existing products, so review triggers must cover changes to vendor services, not only new procurements.

- A: Correct. Third-party risk policies need to cover AI that arrives through renewals and product updates, not only new purchases.
- B: A blanket ban is rarely workable and ignores the risk-based approach that AI governance relies on.
- C: Acceptable use rules guide staff behaviour but do not control what vendors introduce into contracted services.
- D: A vendor statement is useful input, but the organisation remains responsible for assessing how the feature affects its own use and obligations.

</details>

## Question 4

A company subject to the GDPR wants to use customer support chat transcripts, originally collected to resolve customer queries, to fine-tune a language model. Which step is required before it does so?

- **A.** None: data the company already holds can be reused for any internal purpose
- **B.** Anonymise the transcripts by removing customer names only
- **C.** Obtain approval from the supervisory authority
- **D.** Assess whether the new purpose is compatible with the original one, identify a lawful basis and provide transparent information to the individuals

<details>
<summary>Show answer</summary>

**Answer: D.** Privacy law applies to AI training just as it does to any other processing. Purpose limitation, lawful basis and transparency are the first questions to answer when existing personal data is reused to build or fine-tune a model.

- A: The purpose limitation principle does not allow unrestricted reuse of personal data for new purposes.
- B: Removing names alone rarely makes free-text transcripts anonymous; other identifiers and context usually remain.
- C: The GDPR does not require prior approval from the supervisory authority for a new processing purpose (prior consultation applies only in specific high-risk cases after a DPIA).
- D: Correct. Reuse for model training is a further purpose that must meet purpose limitation, have a lawful basis and be explained to data subjects.

</details>

## Question 5

An employer uses a vendor's AI tool to screen job applications. Analysis shows that the tool rejects applicants from a protected group at a markedly higher rate. Which statement best reflects how non-discrimination law applies?

- **A.** Only the vendor can be liable, because it designed the model
- **B.** There is no issue as long as the tool does not use the protected characteristic as an input
- **C.** Non-discrimination law does not apply to automated decisions
- **D.** The employer can be responsible for the discriminatory outcome even though a third party built the tool

<details>
<summary>Show answer</summary>

**Answer: D.** Using AI does not remove existing legal duties. Employment, credit, housing and insurance decisions remain subject to non-discrimination law, and organisations need to test for and address disparate outcomes, including those caused by proxies.

- A: Liability is not shifted entirely to the vendor; the employer makes the hiring decision using the tool.
- B: Proxy variables can produce discriminatory outcomes even when the protected characteristic itself is excluded.
- C: Existing employment non-discrimination laws apply regardless of whether a person or a system makes the decision.
- D: Correct. Employers remain subject to non-discrimination law for their hiring decisions, including decisions made with the help of AI tools.

</details>

## Question 6

A company in the EU plans to use an AI system that infers employees' emotions from webcam footage during working hours to measure engagement. There is no medical or safety reason. How does the EU AI Act classify this use?

- **A.** Prohibited AI practice
- **B.** High-risk AI system that may be used after a conformity assessment
- **C.** Limited-risk system subject only to transparency obligations
- **D.** Minimal-risk system with no specific obligations

<details>
<summary>Show answer</summary>

**Answer: A.** The AI Act's risk-based structure starts with a list of prohibited practices. Emotion recognition in the workplace and in education is on that list unless it is used for medical or safety reasons.

- A: Correct. The AI Act prohibits AI systems that infer the emotions of natural persons in the workplace and in education institutions, except for medical or safety reasons.
- B: Some emotion recognition systems are high-risk, but this specific workplace use falls under the prohibitions, so no conformity assessment can make it lawful.
- C: Transparency duties for emotion recognition apply to permitted uses; they do not legitimise a prohibited one.
- D: Emotion inference in the workplace is expressly addressed by the Act and is not minimal risk.

</details>

## Question 7

The NIST AI Risk Management Framework organises its core into four functions. Which function is designed to be cross-cutting, informing and being infused throughout the other three?

- **A.** Map
- **B.** Govern
- **C.** Measure
- **D.** Manage

<details>
<summary>Show answer</summary>

**Answer: B.** The four AI RMF functions are Govern, Map, Measure and Manage. Govern is the foundation that runs through the others, while Map, Measure and Manage are applied in the context of specific AI systems and life-cycle stages.

- A: Map establishes the context and identifies risks for a specific AI system; it is not the cross-cutting function.
- B: Correct. Govern cultivates a risk management culture, policies and accountability, and applies across Map, Measure and Manage.
- C: Measure analyses, assesses and tracks identified risks; it builds on Map rather than spanning all functions.
- D: Manage prioritises and acts on risks; it depends on Govern, Map and Measure.

</details>

## Question 8

A team is about to start building an AI system that will prioritise patient appointment requests. When should the AI impact assessment be performed?

- **A.** After the model has been trained, when its accuracy is known
- **B.** Only if a regulator asks for it
- **C.** During design, before building starts, and revisited as the system changes through its life cycle
- **D.** Once, immediately before release into production

<details>
<summary>Show answer</summary>

**Answer: C.** Impact assessments are most effective when they influence design decisions. They should start at the design stage and be updated when the system, its data or its context changes significantly.

- A: Waiting until after training means design choices that create risk have already been made and are costly to change.
- B: Impact assessments are a governance tool to identify and reduce risk, not just a response to regulatory requests.
- C: Correct. Assessing early lets the findings shape requirements, data choices and controls, and revisiting it keeps it current.
- D: A single pre-release check misses the chance to design risk out and ignores changes after release.

</details>

## Question 9

During a review, the development team cannot show where parts of its training dataset came from or under which terms they were obtained. Which governance practice addresses this gap most directly?

- **A.** Increasing the size of the training dataset
- **B.** Establishing and documenting data lineage and provenance, including the source and lawful rights to use each dataset
- **C.** Encrypting the training dataset at rest
- **D.** Retraining the model more frequently

<details>
<summary>Show answer</summary>

**Answer: B.** Data governance for AI includes knowing the source of data, the rights to collect and use it, and how it has been processed. Lineage and provenance documentation supports legal compliance, quality assessment and accountability.

- A: More data does not explain where existing data came from and may add further data of unknown origin.
- B: Correct. Documented lineage and provenance show where data came from, how it was transformed and whether the organisation may use it for training.
- C: Encryption protects confidentiality but says nothing about origin or usage rights.
- D: Retraining frequency does not resolve uncertainty about the data the model is trained on.

</details>

## Question 10

Six months after release, a fraud detection model's precision has fallen steadily because customer behaviour has changed. Which governance control should have been in place to detect and address this?

- **A.** A one-time validation report signed off at release
- **B.** A larger test dataset before release
- **C.** Restricting access to the model to the fraud team
- **D.** Continuous monitoring against defined performance thresholds, with a schedule for maintenance and retraining

<details>
<summary>Show answer</summary>

**Answer: D.** Model performance can degrade when the data or environment changes after release. Governance therefore requires continuous monitoring, thresholds that trigger review and a regular schedule for maintenance and retraining.

- A: Release validation confirms performance at one point in time and cannot detect later changes.
- B: Better testing before release does not reveal changes in real-world data that occur afterwards.
- C: Access control is a security measure and does not detect performance degradation.
- D: Correct. Ongoing monitoring detects drift, and defined thresholds and a maintenance schedule ensure it leads to action.

</details>

## Question 11

A business unit asks the data science team to "build an AI model for customer churn". Before any model architecture is chosen, what should governance require?

- **A.** A documented business context and use case, including the intended purpose, affected stakeholders and success criteria
- **B.** A comparison of the accuracy of several candidate models
- **C.** A budget for cloud computing resources
- **D.** A press release announcing the AI initiative

<details>
<summary>Show answer</summary>

**Answer: A.** Governing design begins with understanding why the system is needed, whom it affects and what success looks like. These decisions drive the impact assessment, data requirements and testing criteria.

- A: Correct. Defining the business context and use case is the starting point for assessing risk, choosing data and setting acceptance criteria.
- B: Model comparison comes later; without a defined use case there are no criteria to compare against.
- C: Budgeting is a project task, not the governance foundation for design decisions.
- D: External communication is not a design-stage governance requirement.

</details>

## Question 12

A bank wants to use a large language model to summarise internal documents that contain confidential customer data. Contractual and regulatory requirements say the data must stay within infrastructure the bank controls. Which deployment option best fits these requirements?

- **A.** Hosting an open-weight model on the bank's own controlled infrastructure
- **B.** Using a public consumer chatbot through employees' personal accounts
- **C.** Calling a third-party model through a public API with default settings
- **D.** Fine-tuning a vendor-hosted model with the confidential data

<details>
<summary>Show answer</summary>

**Answer: A.** Deployment decisions depend on model type and deployment option as well as business goals. Where data must stay under the organisation's control, self-hosting is the option that meets the requirement, at the cost of operating the model itself.

- A: Correct. Self-hosting keeps data processing within infrastructure the bank controls, which matches the stated requirement.
- B: Consumer services offer the least control over data handling and may not meet contractual or regulatory obligations.
- C: A third-party API sends data to the provider's environment, which conflicts with the requirement unless specific contractual and technical safeguards are agreed.
- D: This sends the confidential data to the vendor's environment and embeds it in a model the bank does not control.

</details>

## Question 13

Your organisation is negotiating a licence for a vendor's AI writing assistant that staff will use with internal business documents. Which contract term is most important to review from an AI governance perspective?

- **A.** The number of user licences included
- **B.** The colour scheme and branding options
- **C.** The vendor's office locations
- **D.** Whether the vendor may use your inputs and outputs to train or improve its models

<details>
<summary>Show answer</summary>

**Answer: D.** Assessing a third-party AI system includes reviewing key terms and risks in vendor or licensing agreements. Data use for training, confidentiality, intellectual property, liability and audit rights are typical areas to examine.

- A: Licence volume is a commercial term with no direct bearing on AI risk.
- B: Branding options have no governance relevance.
- C: Office locations may matter little; where data is processed and stored is the relevant question.
- D: Correct. Use of customer data for model training affects confidentiality, intellectual property and privacy, and must be addressed in the contract.

</details>

## Question 14

A company deploys a high-risk AI system under the EU AI Act to support decisions about access to essential services. Which obligation does the AI Act place on the company as deployer regarding human oversight?

- **A.** Redesign the system so that it cannot produce automated outputs
- **B.** Assign human oversight to natural persons who have the necessary competence, training and authority, as well as the necessary support
- **C.** Delegate oversight entirely to the provider
- **D.** Obtain explicit consent from every affected person before each use

<details>
<summary>Show answer</summary>

**Answer: B.** The AI Act splits duties between provider and deployer. Providers design systems to allow effective oversight, while deployers must assign that oversight to people with the competence, training, authority and support to carry it out.

- A: Design obligations for human oversight sit with the provider; the deployer is not required to redesign the system.
- B: Correct. Deployers of high-risk AI systems must assign oversight to people who are competent, trained and empowered to act.
- C: The deployer uses the system in its own context and cannot hand over its oversight duty to the provider.
- D: The AI Act does not make consent a condition for using a high-risk system; human oversight is a separate obligation.

</details>

## Question 15

A retailer is about to launch an AI chatbot that answers customer questions on its website. As part of governing the deployment, what should the external communication plan include?

- **A.** Nothing: customer-facing communication is the vendor's responsibility
- **B.** Only a marketing announcement of the new feature
- **C.** Clear disclosure that customers are interacting with an AI system, its purpose and limitations, and how to reach a human or raise a concern
- **D.** The full technical documentation and model weights

<details>
<summary>Show answer</summary>

**Answer: C.** Establishing external communication plans is part of governing deployment. People interacting with an AI system should know that they are doing so, understand its purpose and limits, and have a route to a human or to raise a concern.

- A: The retailer deploys the chatbot to its own customers and is responsible for how it communicates about its use.
- B: Promotional messages do not tell customers what they need to know about interacting with an AI system.
- C: Correct. Transparent external communication covers the fact of AI use, what it is for, its limits and the channels for help, complaints or redress.
- D: Publishing technical internals is neither necessary nor useful for customers and may expose confidential information.

</details>

