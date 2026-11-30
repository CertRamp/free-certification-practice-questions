# AWS Certified AI Business Strategist: free practice questions

15 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/aws-aib-c01/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/aws-aib-c01/

---

## Question 1

A finance team wants to route every supplier invoice above 10,000 EUR to a manager for approval. The threshold and the routing never change, and every decision must be fully predictable for auditors. Which approach fits best?

- **A.** A machine learning model trained on past approvals
- **B.** A generative AI assistant that decides on each invoice
- **C.** Rule-based automation
- **D.** An AI agent that orchestrates several tools

<details>
<summary>Show answer</summary>

**Answer: C.** Rule-based automation is the right choice when the logic is known, stable and must be fully explainable. AI earns its place when patterns are too complex or variable to write down as rules, such as reading unstructured documents or predicting outcomes.

- A: Training a model on history adds cost and uncertainty to a decision that is already fully defined by a fixed rule.
- B: A generative model's output is not deterministic, which conflicts with the requirement for fully predictable decisions.
- C: Correct. The logic is explicit, stable and must be predictable, which is exactly what deterministic rules deliver at low cost.
- D: Agents suit open-ended, multi-step tasks; a single fixed threshold does not need autonomy or tool use.

</details>

## Question 2

A support organisation wants its generative AI assistant to answer questions using the company's product manuals, which are updated every week. Answers must reflect the latest version without retraining the model each time. Which technique should the business sponsor recommend?

- **A.** Fine-tune the model on the manuals every week
- **B.** Retrieval Augmented Generation (RAG) over the manuals
- **C.** Increase the model's temperature setting
- **D.** Write a longer system prompt describing the products

<details>
<summary>Show answer</summary>

**Answer: B.** RAG grounds answers in an external, up-to-date knowledge source at the moment of the question. Fine-tuning adapts a model's behaviour, tone or domain style through extra training, but it is a poor fit for knowledge that changes frequently.

- A: Weekly fine-tuning is costly and slow, and the model would still lag behind the latest content between training runs.
- B: Correct. RAG retrieves relevant passages from the current documents at query time and supplies them to the model, so updated manuals are reflected without retraining.
- C: Temperature controls randomness of the output; it gives the model no access to new information.
- D: A hand-written prompt cannot hold weekly-changing manuals at scale and is limited by the context window.

</details>

## Question 3

A legal team pastes a 600-page contract bundle into a generative AI chat and asks for a summary. The summary ignores clauses from large parts of the bundle. What is the most likely cause?

- **A.** The input exceeded the model's context window, so part of the text was not processed
- **B.** The model has drifted since it was trained
- **C.** The contract contains structured data the model cannot read
- **D.** The prompt did not specify an output format

<details>
<summary>Show answer</summary>

**Answer: A.** Tokens and context windows limit how much text a model can take in at once. For very long inputs, the business options are to split the content, summarise in stages, or retrieve only the relevant passages with RAG.

- A: Correct. A model can only consider a limited number of tokens at once; text beyond that limit is truncated or dropped.
- B: Model drift describes performance changes over time as real-world data changes; it does not explain missing parts of one long input.
- C: Contracts are unstructured text, which is precisely what language models process.
- D: A missing format instruction affects the shape of the answer, not whether whole sections of the input are considered.

</details>

## Question 4

Employees across several departments are using unapproved public AI chat tools to draft customer emails, sometimes pasting in customer data. Leadership does not want to stop AI use altogether. What is the most appropriate first step?

- **A.** Block all AI websites at the network level permanently
- **B.** Ask each department to choose its own tools freely
- **C.** Wait for an incident before acting
- **D.** Publish a transparent classification of AI tools as approved, blocked or under evaluation

<details>
<summary>Show answer</summary>

**Answer: D.** Shadow AI grows when people lack approved alternatives and clear guidance. A transparent tool classification, combined with an evaluation path for new tools, balances productivity with data protection.

- A: A blanket ban stops legitimate productivity gains and tends to push usage further out of sight.
- B: Uncoordinated choices are what created the shadow AI risk in the first place.
- C: Customer data is already being exposed; a reactive approach accepts avoidable risk.
- D: Correct. A clear, visible classification gives employees safe options and sets boundaries, reducing shadow AI without halting adoption.

</details>

## Question 5

A contact centre plans to roll out an AI assistant for agents next quarter and wants to prove its impact on average handling time to the board. What should the programme lead do before launch?

- **A.** Survey agents after launch about whether calls feel shorter
- **B.** Record current average handling time and related metrics as a baseline
- **C.** Set the ROI target only once the first results arrive
- **D.** Compare against a competitor's published handling times

<details>
<summary>Show answer</summary>

**Answer: B.** Baseline metrics captured before implementation are the reference point for measuring AI's effect. Define the KPIs and targets up front, then compare like for like after launch.

- A: Perception surveys after the fact are useful as an intangible indicator but cannot prove a change in handling time.
- B: Correct. Without a pre-launch baseline, there is nothing to compare post-launch results against.
- C: Defining success after seeing the data invites bias and weakens credibility with the board.
- D: External figures reflect different processes and customers; they cannot isolate the effect of your AI assistant.

</details>

## Question 6

A mid-sized insurer with no in-house ML team needs AI-assisted document extraction for claims within four months. Several mature commercial products already cover its claim types. Which option best fits a build-buy-partner evaluation?

- **A.** Build a custom model from scratch to keep full control
- **B.** Delay the project until an internal ML team has been hired
- **C.** Buy a proven solution, for example via AWS Marketplace, after checking compliance and data handling
- **D.** Fine-tune a large language model internally on all historical claims

<details>
<summary>Show answer</summary>

**Answer: C.** Build-buy-partner decisions weigh budget, timelines, internal capabilities, vendor proposals and regulatory requirements. When mature solutions exist and internal skills are thin, buying or partnering usually delivers value faster and with less risk.

- A: Without an ML team and with a four-month deadline, building from scratch is high risk and unlikely to beat mature products.
- B: Delay misses the business timeline when suitable solutions already exist.
- C: Correct. Limited internal capability, a short timeline and mature market options point to buying, with due diligence on regulatory and data requirements.
- D: Fine-tuning still needs specialist skills and data preparation the insurer lacks, and it adds compliance work.

</details>

## Question 7

A retailer proposes an AI model to forecast demand for a product line that sells about 20 units a year, with no recorded sales history before last year. The forecast would feed a decision worth a few hundred euros. What is the best recommendation?

- **A.** Do not use AI here; use a simple manual or rule-based approach
- **B.** Proceed with a custom model to build AI experience
- **C.** Use a generative AI model to invent synthetic sales history
- **D.** Fine-tune a foundation model on the single year of data

<details>
<summary>Show answer</summary>

**Answer: A.** Recognising when AI is not the right tool is part of good AI strategy. Insufficient data, low business value or a problem that simple logic can handle are all signals to choose a non-AI solution.

- A: Correct. Too little data and too little value at stake mean AI cannot be trained reliably or justify its cost.
- B: Building skills is a valid aim, but not on a use case that cannot produce reliable results or business value.
- C: Synthetic data does not fix the absence of real demand signals and adds a risk of misleading forecasts.
- D: One year of sparse data is not enough to adapt a model meaningfully, and the cost outweighs the decision's value.

</details>

## Question 8

An AI steering committee reviews four pilots. Which pilot is the strongest candidate to pause or terminate?

- **A.** A pilot meeting its KPIs that now needs budget to scale
- **B.** A pilot slightly behind schedule but with strong early adoption by users
- **C.** A pilot with high strategic alignment that is waiting on a data-sharing agreement
- **D.** A pilot with no defined business owner, low user adoption and no measurable link to strategic goals

<details>
<summary>Show answer</summary>

**Answer: D.** AI initiatives should be prioritised on business value, feasibility, sustainability and strategic alignment. Leading indicators such as adoption and clear ownership help decide whether to scale, pause or terminate.

- A: Meeting KPIs is a reason to consider scaling, not stopping.
- B: Strong adoption is a positive leading indicator; a small delay alone does not justify stopping.
- C: The blocker is specific and solvable; pausing may be needed briefly, but the strategic case remains strong.
- D: Correct. It lacks accountability, value evidence and strategic alignment, the main criteria for continuing an initiative.

</details>

## Question 9

A bank wants to use a generative AI assistant to draft responses to customer complaints about loan decisions. Which safeguard is most appropriate before responses reach customers?

- **A.** Send AI drafts automatically to speed up response times
- **B.** Guardrails on the output plus human review, with clear criteria for escalation
- **C.** Disable logging so customer data is not stored
- **D.** Rely on the model provider's general content filters only

<details>
<summary>Show answer</summary>

**Answer: B.** Human oversight is needed where AI outputs can significantly affect people or carry regulatory risk. Guardrails (such as those in Amazon Bedrock) reduce harmful outputs, but a human reviewer and escalation criteria remain the key control for high-stakes decisions.

- A: Fully automated replies on sensitive financial matters risk inaccurate or harmful statements reaching customers.
- B: Correct. High-impact customer communication calls for guardrails, hallucination checks and a human in the loop with defined escalation rules.
- C: Removing logs undermines auditability and does nothing to prevent incorrect responses.
- D: Generic filters do not cover business-specific accuracy, tone or regulatory requirements.

</details>

## Question 10

A company is setting up an AI governance board to approve high-risk AI use cases. Which composition best supports clear accountability and balanced decisions?

- **A.** Business leads, technical experts, legal, compliance and risk, with a named accountable executive
- **B.** Data scientists only, because they understand the models best
- **C.** The external AI vendor, which knows its product's risks
- **D.** An informal group that meets when someone raises a concern

<details>
<summary>Show answer</summary>

**Answer: A.** Effective AI governance needs cross-functional membership and clear accountability. Each high-risk decision should have an identifiable owner and documented criteria for approval.

- A: Correct. Cross-functional representation brings all relevant perspectives, and a named owner makes accountability clear.
- B: Technical expertise alone misses legal, ethical and business considerations.
- C: A vendor cannot own the customer's accountability and has a commercial interest in approval.
- D: Ad hoc arrangements lack defined decision rights and consistent oversight.

</details>

## Question 11

A governance team must decide where to focus limited review capacity across 40 proposed AI use cases, ranging from internal meeting summaries to automated screening of job applicants. What should it apply?

- **A.** Review use cases in the order they were submitted
- **B.** Apply the same full review to every use case
- **C.** An AI risk classification framework that sets review depth by risk tier
- **D.** Approve all internal use cases automatically and review only customer-facing ones

<details>
<summary>Show answer</summary>

**Answer: C.** Risk classification prioritises governance and compliance effort across the AI lifecycle. Use cases that affect people's rights, safety or access to opportunities warrant stronger controls than low-impact productivity tools.

- A: Submission order has nothing to do with the potential for harm or regulatory exposure.
- B: Equal treatment wastes scarce capacity on low-risk cases and delays the high-risk ones.
- C: Correct. Classifying use cases by impact and regulatory exposure lets the team apply proportionate controls, with the deepest scrutiny on cases such as candidate screening.
- D: Internal does not mean low-risk: applicant screening is internal but affects people significantly.

</details>

## Question 12

A credit-scoring model passed a fairness review at launch. A year later, the customer base has shifted towards younger applicants. What should the business owner ensure?

- **A.** No action is needed because the model passed its fairness review
- **B.** Ongoing monitoring of model outcomes for bias drift across groups, with defined actions if thresholds are breached
- **C.** Remove age from the input data and assume the problem is solved
- **D.** Replace the model with a larger one

<details>
<summary>Show answer</summary>

**Answer: B.** Bias is not fixed at launch: data shifts can introduce or amplify it over time. Production AI systems need risk controls and monitoring that track fairness alongside accuracy.

- A: A one-time check cannot detect bias that emerges as the population and data change.
- B: Correct. Bias can arise at any stage of the AI lifecycle, including in production as data shifts, so continuous monitoring is needed.
- C: Removing a feature does not eliminate bias from proxy variables and does not replace monitoring.
- D: Model size does not address shifts in the population or fairness of outcomes.

</details>

## Question 13

A manufacturer wants AI-driven predictive maintenance, but sensor data sits in plant-level systems, maintenance records are in a separate tool and no one owns the combined data set. What should leadership address first?

- **A.** Purchase the most capable AI model available
- **B.** Launch the AI pilot at every plant at once
- **C.** Hire additional data scientists to work around the gaps
- **D.** A data strategy with clear data ownership and sharing agreements to break down the silos

<details>
<summary>Show answer</summary>

**Answer: D.** Data readiness (quality, accessibility and the effect of silos) often decides whether an AI initiative can succeed. Data strategy, ownership and sharing frameworks come before model choice.

- A: A better model cannot compensate for data that is fragmented, inaccessible and unowned.
- B: Scaling before the data foundation exists multiplies the problem.
- C: Extra staff help, but without data ownership and sharing rules they will keep hitting the same barriers.
- D: Correct. Accessible, owned, quality data is the foundation that the AI use case depends on.

</details>

## Question 14

After an AI document-processing tool is announced, back-office staff fear job losses and adoption stalls. Which leadership action best addresses this?

- **A.** Transparent communication about timelines, expected outcomes and how roles will change, backed by training
- **B.** Make the tool mandatory and track usage per employee
- **C.** Postpone communication until the tool is fully deployed
- **D.** Limit information about the project to the IT department

<details>
<summary>Show answer</summary>

**Answer: A.** Cultural barriers such as fear and resistance to change are a common reason AI initiatives stall. Clear communication about workforce effects, combined with AI literacy and role transition plans, builds trust and momentum.

- A: Correct. Addressing workforce concerns openly and building skills reduces resistance and supports adoption.
- B: Compulsion without addressing fears tends to deepen resistance and damage trust.
- C: Silence fuels speculation and fear; concerns grow rather than disappear.
- D: Excluding affected staff removes the people whose adoption determines success.

</details>

## Question 15

A company has five successful but isolated AI pilots, each built by a different team with its own tools, standards and governance approach. It now wants to scale AI across the enterprise. What is the most effective next step?

- **A.** Let each team scale its own pilot independently
- **B.** Establish an AI centre of excellence to share standards, reusable components and governance across teams
- **C.** Stop all pilots and restart with a single enterprise-wide programme
- **D.** Move all five pilots into production unchanged at the same time

<details>
<summary>Show answer</summary>

**Answer: B.** Scaling AI works best iteratively, building on short-term wins. A centre of excellence and cross-functional mechanisms help standardise governance, reuse what works and address the operational requirements of production.

- A: Independent scaling multiplies inconsistent standards, duplicated costs and governance gaps.
- B: Correct. A COE provides the cross-functional collaboration, common practices and governance that let pilots move to production-grade, enterprise-wide deployment.
- C: Discarding proven short-term wins wastes value and momentum.
- D: Pilots typically lack the governance and operational requirements needed for production-grade use.

</details>

