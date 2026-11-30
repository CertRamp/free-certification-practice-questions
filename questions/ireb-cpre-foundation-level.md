# Certified Professional for Requirements Engineering: free practice questions

30 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/ireb-cpre-foundation-level/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/ireb-cpre-foundation-level/

---

## Question 1

"The system shall display the search results within two seconds for 95% of all queries." Which kind of requirement is this?

- **A.** Quality requirement
- **B.** Functional requirement
- **C.** Constraint
- **D.** Glossary entry

<details>
<summary>Show answer</summary>

**Answer: A.** IREB distinguishes functional requirements, quality requirements and constraints. Response times, availability, security and usability are typical quality requirements.

- A: Correct. The statement describes a quality, here performance, that the system shall have.
- B: A functional requirement describes a result or behaviour the system provides, such as performing the search itself, not how fast it happens.
- C: A constraint restricts the solution space beyond what is needed for functional and quality requirements, for example a mandated technology or law.
- D: A glossary defines terms; this is a requirement.

</details>

## Question 2

Which list names the major tasks of requirements engineering according to the CPRE syllabus?

- **A.** Design, implementation, testing, deployment
- **B.** Planning, budgeting, staffing, controlling
- **C.** Coding, reviewing, merging, releasing
- **D.** Elicitation, documentation, validation, management

<details>
<summary>Show answer</summary>

**Answer: D.** Elicitation, documentation, validation and management are the major RE tasks. The syllabus stresses that there is no single RE process: it has to be tailored to the context.

- A: These are development activities, not the RE tasks.
- B: These are project management activities.
- C: These are software engineering activities.
- D: Correct. These are the four major RE tasks; the RE process must be tailored to perform them in a given situation.

</details>

## Question 3

In a project retrospective, the team lists several observations. Which one is a typical symptom of inadequate requirements engineering, rather than a cause, according to the CPRE syllabus?

- **A.** The team started building right away to meet the deadline.
- **B.** Nobody on the team had received any RE training.
- **C.** After implementation, requirements turned out to be missing, unclear or wrong.
- **D.** Everyone assumed the requirements were self-evident.

<details>
<summary>Show answer</summary>

**Answer: C.** The syllabus names missing, unclear and incorrect requirements as typical symptoms of inadequate RE. Typical causes are rushing into building, communication problems, assuming the requirements are self-evident, and inadequate RE education and skills.

- A: Rushing into building is named as a cause of inadequate RE, not as its symptom.
- B: Inadequate RE education and skills are a cause of poor RE, not a symptom.
- C: Correct. Missing, unclear and incorrect requirements are the typical symptoms of inadequate RE.
- D: Assuming that requirements are self-evident is a cause of inadequate RE, not a symptom.

</details>

## Question 4

Which of the following is NOT one of the nine principles of requirements engineering in the CPRE syllabus?

- **A.** Value-orientation
- **B.** Shared understanding
- **C.** Completeness before implementation
- **D.** Systematic and disciplined work

<details>
<summary>Show answer</summary>

**Answer: C.** The nine principles are value-orientation, stakeholders, shared understanding, context, problem, requirement, solution, validation, evolution, innovation, and systematic and disciplined work.

- A: This is principle 1: requirements are a means to an end, not an end in themselves.
- B: This is principle 3.
- C: Correct. This is not a principle. Requirements evolve (principle 7), and complete up-front specification is not required.
- D: This is principle 9.

</details>

## Question 5

In a project for an online shop, the payment provider's system will not be changed but provides an interface the shop uses. How is the payment provider's system classified?

- **A.** Inside the system boundary
- **B.** Part of the system context, between the system boundary and the context boundary
- **C.** Outside the context boundary (irrelevant environment)
- **D.** A stakeholder

<details>
<summary>Show answer</summary>

**Answer: B.** The system boundary separates the system from its context; the context boundary separates the RE-relevant part of the environment from the rest of the world. External systems the system interacts with lie between the two.

- A: Inside the system boundary are the parts that can be changed within the project; the payment system cannot.
- B: Correct. It is relevant to the system and interacts with it, but it is outside the system and cannot be changed in the project.
- C: It is relevant because the shop interacts with it, so it belongs to the context.
- D: A stakeholder is a person or organisation who influences the requirements or is impacted by the system. The question asks about the provider's system, which is a context element, not a stakeholder.

</details>

## Question 6

In the first meeting, the head of sales says: "We need a mobile app for our field staff." Following the principle that problem, requirement and solution are intertwined, what should the Requirements Engineer do first?

- **A.** Explore which problem the app is meant to solve, for example what field staff cannot do today
- **B.** Document "mobile app" as a constraint and start specifying the screens
- **C.** Reject the request, because solutions must never be discussed in RE
- **D.** Ask the developers which app framework they prefer

<details>
<summary>Show answer</summary>

**Answer: A.** Principle 5 states that problem, requirement and solution form an inevitably intertwined triple. When a stakeholder names a solution, the Requirements Engineer works back to the problem and the requirements behind it before committing to that solution.

- A: Correct. Stakeholders often express their wishes as solutions. Uncovering the underlying problem and the actual requirements also leaves room for better solutions.
- B: This takes the proposed solution for granted without understanding the problem behind it.
- C: Solutions are not forbidden in RE. The principle says that problems, requirements and solutions cannot be fully separated.
- D: Choosing a technology is a design decision and does not help to understand the problem.

</details>

## Question 7

A team lead says: "Our job in RE is to write down exactly what the stakeholders ask for, nothing more." Which principle of RE does this attitude neglect most?

- **A.** Validation
- **B.** Systematic and disciplined work
- **C.** Context
- **D.** Innovation

<details>
<summary>Show answer</summary>

**Answer: D.** Principle 8 (innovation) reminds you that giving stakeholders only what they ask for rarely creates outstanding systems. RE should also aim for innovative ideas, which is why design and idea-generating techniques belong to the elicitation toolbox.

- A: Validation checks whether requirements meet the stakeholders' needs. The statement does not argue against validating.
- B: This principle concerns using suitable processes and practices. The statement is about the scope of what RE delivers, not about method.
- C: The context principle says requirements cannot be understood in isolation. The statement does not deny the context.
- D: Correct. The innovation principle says that more of the same is not enough: good RE also looks for new ideas that can delight stakeholders, not only their explicit wishes.

</details>

## Question 8

Which statement follows the user story template described by Cohn?

- **A.** The system shall export reports as PDF.
- **B.** When the user clicks Export, the system shall create a PDF.
- **C.** As a sales manager, I want to export reports as PDF so that I can send them to customers.
- **D.** Export: PDF, priority high, owner: sales.

<details>
<summary>Show answer</summary>

**Answer: C.** Phrase templates in the syllabus include EARS and the template by Rupp for individual requirements, and Cohn's template for user stories. Form templates are used for use cases.

- A: This is a classic 'shall' requirement, not a user story.
- B: This follows an EARS-like event-driven pattern, not the user story template.
- C: Correct. Role, goal and benefit: As a <role>, I want <requirement> so that <benefit>.
- D: These are attributes, not a user story.

</details>

## Question 9

"The app shall be fast and user-friendly." Which quality criterion for single requirements is most clearly violated?

- **A.** Verifiable (and unambiguous)
- **B.** Traceable
- **C.** Non-redundant
- **D.** Conformant

<details>
<summary>Show answer</summary>

**Answer: A.** Quality criteria for single requirements: adequate, necessary, unambiguous, complete (self-contained), understandable, verifiable. Criteria for work products: consistent, non-redundant, complete (no known relevant requirements missing), modifiable, traceable, conformant.

- A: Correct. 'Fast' and 'user-friendly' cannot be checked objectively and can be understood differently by different readers.
- B: Traceability is a quality criterion for work products as a whole, not the main problem of this single sentence.
- C: Redundancy concerns repeated content across a work product; nothing is repeated here.
- D: Conformance to a structure or template is a work product criterion; the main issue here is vague wording.

</details>

## Question 10

You want to specify the steps of a business process, including decisions and steps that run in parallel. Which model type is most suitable?

- **A.** UML class diagram
- **B.** Context diagram
- **C.** Glossary
- **D.** UML activity diagram

<details>
<summary>Show answer</summary>

**Answer: D.** Match the model to the aspect: structure and data → class diagram; function and flow → activity or process model; state and behaviour → state machine; context → context diagram.

- A: Class diagrams specify data and the objects in a domain with their relationships, not process steps.
- B: A context diagram shows the system in its environment and the interfaces, not the internal process flow.
- C: A glossary defines terms; it is not a model of a process.
- D: Correct. Activity diagrams model functions and business processes with actions, decisions and parallel flows.

</details>

## Question 11

"The order is checked and released." Which rule for writing natural-language requirements does this statement mainly break?

- **A.** Use universal quantifiers such as "all" or "never" with care
- **B.** Use passive voice with care
- **C.** Write short sentences
- **D.** Use nominalisations with care

<details>
<summary>Show answer</summary>

**Answer: B.** The syllabus asks for short, well-structured sentences and defined terms, avoiding vague wording and incomplete descriptions, and using passive voice, universal quantifiers and nominalisations with care. Rewriting in active voice, for example "The system shall check…", makes the actor explicit.

- A: The statement contains no universal quantifier.
- B: Correct. The passive voice hides who performs the action: it is unclear whether the system, a clerk or a supervisor checks and releases the order.
- C: The sentence is already short.
- D: The sentence uses verbs, not nominalisations such as "the checking". Its main problem is the missing actor.

</details>

## Question 12

In a project, "customer" means a contract partner for the sales team but any registered app user for the IT team. How should this be handled?

- **A.** Leave the term out of the glossary, because everyone knows the word
- **B.** Let each team keep its own glossary with its own definition
- **C.** Agree on definitions with the stakeholders, resolve the homonym, for example with separate terms, and make the glossary binding
- **D.** Define the term only in comments in the source code

<details>
<summary>Show answer</summary>

**Answer: C.** A glossary defines the terms of the domain so that all stakeholders understand them the same way. Manage it centrally with a clear owner, agree on terms with the stakeholders, make it accessible and mandatory, mark synonyms and avoid or mark homonyms.

- A: Everyday words with context-specific meanings are exactly what a glossary needs to clarify.
- B: Separate glossaries keep the misunderstanding alive. A glossary should be managed centrally for the whole project.
- C: Correct. The glossary creates shared understanding when terms are agreed with stakeholders, homonyms are avoided or marked, and its use is mandatory.
- D: Code comments are not accessible to all stakeholders and are not a glossary.

</details>

## Question 13

Early in a project, you want to discuss the rough screen layout of a new app with users in a workshop, using quick sketches that are thrown away afterwards. Which kind of prototype fits best?

- **A.** Wireframe (low-fidelity exploratory prototype)
- **B.** Native prototype
- **C.** Evolutionary prototype
- **D.** Pilot system

<details>
<summary>Show answer</summary>

**Answer: A.** Exploratory prototypes are discarded after use and come as wireframes (low fidelity), mock-ups (medium fidelity) or native prototypes (high fidelity). Evolutionary prototypes, or pilot systems, grow into the final system.

- A: Correct. Wireframes are quick, low-fidelity sketches used to explore and discuss ideas, and they are discarded after use.
- B: Native prototypes are high-fidelity prototypes built with the target technology, far too costly for discussing rough layout ideas.
- C: An evolutionary prototype is developed further into the final system; it is not thrown away.
- D: A pilot system is an evolutionary prototype that forms the core of the real system, not a quick sketch.

</details>

## Question 14

Customers of a banking app take it for granted that they can see their account balance. They would never mention it, but would be very dissatisfied without it. In the Kano model, this is a…

- **A.** Delighter
- **B.** Dissatisfier
- **C.** Satisfier
- **D.** Constraint

<details>
<summary>Show answer</summary>

**Answer: B.** The Kano model helps you find requirements stakeholders will not mention: gathering techniques help elicit satisfiers and dissatisfiers, while design and idea-generating techniques often lead to delighters.

- A: Delighters are unexpected features that create enthusiasm; their absence does not cause dissatisfaction.
- B: Correct. Dissatisfiers (subconscious requirements, basic factors) are taken for granted, so stakeholders rarely mention them, but missing them causes strong dissatisfaction.
- C: Satisfiers (conscious requirements, performance factors) are explicitly demanded; the more of them, the higher the satisfaction.
- D: This is a category of requirements, not a Kano category.

</details>

## Question 15

Warehouse staff have performed their picking process for years. They find it hard to explain the details because many steps have become routine. Which elicitation approach is most suitable?

- **A.** A questionnaire sent by email
- **B.** Brainstorming new features
- **C.** Observation of the staff at work
- **D.** Reading the marketing brochure

<details>
<summary>Show answer</summary>

**Answer: C.** The syllabus groups gathering techniques into questioning, collaboration, observation and artifact-based techniques. Observation is a good fit when stakeholders cannot easily put routine, implicit knowledge into words.

- A: Questionnaires capture what people can articulate; routine, implicit knowledge is often missed.
- B: Brainstorming generates new ideas; it does not reveal how the current process actually works.
- C: Correct. Observation techniques reveal implicit, routine knowledge that people cannot easily put into words.
- D: Brochures rarely describe the real operational process.

</details>

## Question 16

Which of the following is one of the four important aspects of requirements validation in the CPRE syllabus?

- **A.** Separating the identification of defects from their correction
- **B.** Validating only once, at the end of the project
- **C.** Letting the author validate their own requirements alone
- **D.** Validating only from the developer's point of view

<details>
<summary>Show answer</summary>

**Answer: A.** The four aspects are: involving the right stakeholders, separating the identification and correction of defects, validating from different views, and repeated validation.

- A: Correct. Finding defects and fixing them are separate activities, so validation stays focused and thorough.
- B: The syllabus calls for repeated validation, not a single check at the end.
- C: Validation should involve the right stakeholders and different views, not only the author.
- D: Validation should take different views into account.

</details>

## Question 17

A team is replacing a legacy claims system. Which approach makes use of all three types of requirements sources named in the CPRE syllabus?

- **A.** Interviewing as many claims handlers as possible
- **B.** Reading the relevant regulations and process descriptions
- **C.** Analysing the screens and functions of the legacy system
- **D.** Combining stakeholders, documents such as regulations, and existing systems such as the legacy system

<details>
<summary>Show answer</summary>

**Answer: D.** The syllabus names three types of requirements sources: stakeholders, documents and systems. Laws, standards and process documents as well as existing or legacy systems often reveal requirements that stakeholders forget to mention.

- A: This uses only one type of source: stakeholders.
- B: This uses only documents as a source.
- C: This uses only systems as a source.
- D: Correct. Stakeholders, documents and systems are the three types of requirements sources.

</details>

## Question 18

A product team wants new feature ideas that could delight the users of a fitness app. Which of these is a design and idea-generating technique rather than a gathering technique?

- **A.** A structured interview with existing users
- **B.** The analogy technique, transferring ideas from another domain such as gaming
- **C.** Field observation of users at the gym
- **D.** Analysis of existing app store reviews

<details>
<summary>Show answer</summary>

**Answer: B.** Gathering techniques (questioning, collaboration, observation and artifact-based techniques) collect what stakeholders know or do. Design and idea-generating techniques such as brainstorming, analogies, prototyping, scenarios and storyboards create new ideas and often lead to delighters.

- A: Interviews are questioning techniques and belong to the gathering techniques.
- B: Correct. Analogies create new ideas by transferring concepts from another domain, which is typical of design and idea-generating techniques.
- C: Field observation is an observation technique and belongs to the gathering techniques.
- D: Analysing existing documents is an artifact-based technique and belongs to the gathering techniques.

</details>

## Question 19

Two department heads disagree about the required capacity of a new booking system. One cites 2,000 bookings per day from last year's report, the other 5,000 from a market forecast. Which type of conflict is this primarily?

- **A.** Value conflict
- **B.** Relationship conflict
- **C.** Data conflict
- **D.** Structural conflict

<details>
<summary>Show answer</summary>

**Answer: C.** The syllabus distinguishes subject matter, data, interest, value, relationship and structural conflicts. Knowing the type helps you choose a resolution: data conflicts can often be resolved by clarifying the facts and agreeing on a reliable source.

- A: Value conflicts arise from different beliefs or principles, such as privacy versus transparency. Here the disagreement is about figures.
- B: Relationship conflicts stem from personal tensions or negative experiences between people, which are not described here.
- C: Correct. The parties rely on different information and sources, which is typical of a data conflict.
- D: Structural conflicts are caused by structures such as hierarchies, responsibilities or the distribution of resources and power.

</details>

## Question 20

Accountants want the invoice screen to show all details, while field staff want a minimal view on their phones. Both needs are legitimate, and the budget allows building both. Which conflict resolution technique fits best?

- **A.** Definition of variants
- **B.** Overruling
- **C.** Voting
- **D.** Compromise

<details>
<summary>Show answer</summary>

**Answer: A.** The main conflict resolution techniques are agreement, compromise, voting, overruling and definition of variants, supported by consider-all-facts, plus-minus-interesting and the decision matrix. Variants suit situations where different needs can coexist at acceptable cost.

- A: Correct. Both needs can coexist, for example as role-specific views, and the effort is acceptable.
- B: Letting a higher authority decide is unnecessary here and would leave one group dissatisfied.
- C: A vote leaves the minority dissatisfied, although both needs could be served.
- D: A middle-ground screen would satisfy neither group fully, although both can be satisfied completely.

</details>

## Question 21

A company develops a product for an anonymous mass market, works iteratively and explores the requirements step by step. Which RE process configuration fits best?

- **A.** Contractual RE process
- **B.** Participatory RE process
- **C.** No RE process is needed
- **D.** Product-oriented RE process

<details>
<summary>Show answer</summary>

**Answer: D.** The facets time (linear/iterative), purpose (prescriptive/explorative) and target (customer-specific/market-oriented) lead to typical configurations: participatory, contractual and product-oriented.

- A: Contractual configurations suit customer-specific development where a specification forms the basis of a contract.
- B: Participatory configurations suit customer-specific development with close, continuous collaboration with known stakeholders.
- C: Every development needs RE; only its configuration differs.
- D: Correct. A market-oriented, iterative and explorative setting points to a product-oriented configuration.

</details>

## Question 22

A team specifies the software for an infusion pump, a safety-critical medical device that must be approved by an authority. How do these influencing factors most likely affect the RE process?

- **A.** RE can be skipped because the authority defines all requirements
- **B.** Requirements should only be discussed verbally to stay flexible
- **C.** Criticality has no influence; only time and budget matter
- **D.** Requirements need to be more explicit and thoroughly documented and validated

<details>
<summary>Show answer</summary>

**Answer: D.** Factors that influence an RE process include the overall development process, the development context, stakeholder capability and availability, shared understanding, complexity and criticality, constraints, time and budget, volatility and experience. Safety-critical, regulated systems push the process towards explicit, prescriptive documentation.

- A: Regulations add constraints, but they do not define all requirements of the system.
- B: High criticality and approval demand documented, verifiable requirements, not only conversations.
- C: System criticality and constraints are among the important factors that influence an RE process.
- D: Correct. High criticality and regulatory constraints call for a more prescriptive process with carefully documented and validated requirements.

</details>

## Question 23

You are configuring the RE process for a new project. According to the CPRE syllabus, what is the first step?

- **A.** Select the appropriate practices
- **B.** Analyse the influencing factors
- **C.** Determine the work products
- **D.** Assess the facet criteria

<details>
<summary>Show answer</summary>

**Answer: B.** The steps are: analyse the influencing factors, assess the facet criteria (time, purpose, target), configure the process, determine the work products and select appropriate practices.

- A: Selecting practices is the last step, once the configuration and the work products are clear.
- B: Correct. The influencing factors come first, because they determine how the facets are assessed.
- C: The work products are determined after the process has been configured.
- D: Assessing the facets is the second step and is based on the influencing factors.

</details>

## Question 24

A law changes, and the team must quickly find out which requirements, design elements and test cases are affected. Which practice makes this possible?

- **A.** Prioritisation
- **B.** Traceability
- **C.** Versioning only
- **D.** A glossary

<details>
<summary>Show answer</summary>

**Answer: B.** Backward traceability to the origin (here the law) and forward traceability to design and tests let you assess the impact of a change. Explicit traces can be documented as links, matrices, tables or graphs.

- A: Prioritisation ranks requirements; it does not show what is affected by a change.
- B: Correct. Traceability links requirements to their origin and to later work products, which enables impact analysis.
- C: Versions show how a requirement changed, but not which other work products depend on it.
- D: A glossary defines terms, not dependencies between work products.

</details>

## Question 25

Before a release, the team freezes a stable, approved set of requirements in specific versions as the basis for planning and contracts. What is this called?

- **A.** A view
- **B.** A baseline
- **C.** An attribute
- **D.** A persona

<details>
<summary>Show answer</summary>

**Answer: B.** A requirements configuration is a consistent set of work products that contain requirements; a baseline is a stable, change-controlled configuration that serves as a reference, for example for release planning.

- A: Views show selected or aggregated parts of the requirements; they do not freeze an approved state.
- B: Correct. A baseline is a stable, change-controlled configuration of work products, used for example for release planning or other delivery milestones.
- C: Attributes describe properties of individual requirements, such as status or priority.
- D: Personas describe fictional stakeholder types.

</details>

## Question 26

In an agile project, who typically decides how a requested change to the requirements is handled?

- **A.** A Change Control Board that meets monthly
- **B.** Each developer individually
- **C.** Nobody: requirements cannot change in agile projects
- **D.** The product owner, by updating and reprioritising the backlog

<details>
<summary>Show answer</summary>

**Answer: D.** The syllabus contrasts change handling: Change Control Boards with defined procedures in linear approaches, and backlog management by the product owner in agile approaches.

- A: A formal Change Control Board is typical of linear, plan-driven approaches.
- B: Uncoordinated changes by individual developers are not a change management approach.
- C: Agile approaches explicitly embrace change.
- D: Correct. In agile approaches, changes are handled through the backlog, which the product owner maintains and prioritises.

</details>

## Question 27

A product owner wants to rank 60 backlog items for the next release and immediately asks the team to vote on them. Which step of prioritisation has been skipped?

- **A.** Archiving all low-priority requirements
- **B.** Creating a baseline of all 60 items
- **C.** Defining the assessment criteria, such as business value, urgency, effort or dependencies
- **D.** Writing test cases for all items

<details>
<summary>Show answer</summary>

**Answer: C.** The steps are: define the goals and constraints, define the assessment criteria, identify the stakeholders and the requirements to be prioritised, select a technique and perform the prioritisation. Prioritisation techniques fall into ad-hoc and analytical categories.

- A: Archiving is not a step of prioritisation.
- B: A baseline is a stable configuration for planning, not a step of prioritisation.
- C: Correct. Without agreed criteria, the ranking reflects personal preferences instead of the project's goals.
- D: Writing test cases is not part of prioritisation.

</details>

## Question 28

A tester wants to see only the requirements that are assigned to release 2.1 and have the status "approved". All attributes may remain visible. Which kind of view is this?

- **A.** Selective view
- **B.** Projective view
- **C.** Aggregating view
- **D.** Baseline

<details>
<summary>Show answer</summary>

**Answer: A.** Views show the parts of the requirements a specific reader needs. Selective views filter requirements, projective views show only selected attributes, and aggregating views summarise; most reports combine these kinds.

- A: Correct. A selective view shows only the requirements that meet given criteria, here release and status.
- B: A projective view shows only certain attributes or information of the requirements; here all attributes stay visible.
- C: An aggregating view condenses information, for example the number of requirements per status.
- D: A baseline is a stable, change-controlled configuration, not a view.

</details>

## Question 29

Which approach is most advisable when introducing a new requirements management tool in an organisation?

- **A.** Clarify the RE process and needs first, consider all costs and try the tool in a pilot before broad rollout
- **B.** Buy the tool with the most features and roll it out to everyone at once
- **C.** Let each team choose its own tool without coordination
- **D.** Introduce the tool first and define the process later

<details>
<summary>Show answer</summary>

**Answer: A.** When introducing RE tools, think about the process the tool should support, the full costs, training, a step-by-step introduction and evaluating the tool in practice.

- A: Correct. A tool should support a defined process; costs beyond licences (training, administration) and a pilot reduce the risk of a bad fit.
- B: Feature count does not guarantee fit, and a big-bang rollout without preparation is risky.
- C: This undermines shared work products, traceability and reporting.
- D: A tool cannot fix an undefined process; the process should come first.

</details>

## Question 30

A team needs a tool to manage requirement attributes, versions and configurations, trace links and change requests. Which type of RE tool covers these tasks?

- **A.** A tool for managing the RE process, such as measuring and reporting on process quality
- **B.** A requirements management tool
- **C.** A test automation framework
- **D.** A tool for documenting requirements knowledge, such as a modelling or collaboration tool

<details>
<summary>Show answer</summary>

**Answer: B.** The syllabus distinguishes tools for managing requirements, tools for managing the RE process and tools for documenting knowledge about requirements. Tools support RE work but do not replace a defined process.

- A: RE process management tools support workflows and measurement of the process, not the requirements themselves.
- B: Correct. Requirements management tools support attributes, prioritisation, versions and configurations, traceability and change management.
- C: Test automation supports testing, not the management of requirements.
- D: These tools support documenting requirements and building shared understanding, not managing attributes, versions and trace links.

</details>

