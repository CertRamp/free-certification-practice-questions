# Salesforce Certified Agentforce Specialist: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/salesforce-ai-201/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/salesforce-ai-201/

---

## Question 1

An agent must handle order status requests and return requests differently, each with its own instructions and actions. How should this be organized?

- **A.** Put everything into one long instruction without structure
- **B.** Create separate topics for order status and returns, each with its own instructions and actions
- **C.** Create a separate org for each request type
- **D.** Use a report for each request type

<details>
<summary>Show answer</summary>

**Answer: B.** Clear topic descriptions help the agent decide which topic fits a user request.

- A: Unstructured instructions make it harder for the agent to choose the right behavior.
- B: Correct. Topics group related instructions and actions so the agent can route requests correctly.
- C: Separate orgs are not needed to separate agent behavior.
- D: Reports display data; they do not define agent behavior.

</details>

## Question 2

An agent should be able to update a case's status in Salesforce when a customer confirms that the issue is solved. What does the agent need?

- **A.** A dashboard
- **B.** A longer greeting message
- **C.** An action, for example based on a flow, that updates the case and is assigned to the relevant topic
- **D.** A new user license for the customer

<details>
<summary>Show answer</summary>

**Answer: C.** Actions can be based on flows, Apex or prompt templates. Their inputs and descriptions should be clear so the agent uses them correctly.

- A: Dashboards display data and cannot perform updates.
- B: The greeting has nothing to do with updating records.
- C: Correct. Actions let agents perform tasks such as updating records.
- D: Licensing does not give the agent the ability to act.

</details>

## Question 3

An agent often chooses the wrong action for a request. What should the specialist check first?

- **A.** The descriptions and instructions of the topics and actions
- **B.** The org's theme colors
- **C.** The number of users in the org
- **D.** The email signature of the admin

<details>
<summary>Show answer</summary>

**Answer: A.** Precise, non-overlapping descriptions reduce wrong routing. Testing helps confirm the fix.

- A: Correct. The agent relies on these descriptions to decide what to do.
- B: Colors have no effect on agent reasoning.
- C: User numbers do not affect action selection.
- D: This is unrelated to agent behavior.

</details>

## Question 4

Before an agent goes live, the business wants it to hand over to a human when a customer is upset or the request is out of scope. How should this be handled?

- **A.** Let the agent answer every request no matter what
- **B.** Turn off the agent for upset customers manually
- **C.** Delete the out-of-scope topics after go-live
- **D.** Configure instructions and an escalation path that transfers the conversation to a human agent

<details>
<summary>Show answer</summary>

**Answer: D.** Clear guardrails on scope and escalation are part of a responsible agent design.

- A: This ignores the business requirement and can harm customer experience.
- B: Manual monitoring of every conversation does not scale.
- C: Removing topics does not create a handover.
- D: Correct. Escalation keeps humans in the loop for sensitive or unsupported cases.

</details>

## Question 5

A sales team wants AI-generated follow-up emails that include details from the related opportunity record. What should the specialist create?

- **A.** A prompt template grounded with merge fields from the opportunity record
- **B.** A generic prompt without any record data
- **C.** A validation rule
- **D.** A static email template without AI

<details>
<summary>Show answer</summary>

**Answer: A.** Prompt templates combine instructions with record data, related lists or retrieved knowledge.

- A: Correct. Grounding with record data makes the output specific and accurate.
- B: Without grounding, the email cannot include opportunity details.
- C: Validation rules check data entry; they do not generate text.
- D: A static template cannot adapt content dynamically.

</details>

## Question 6

Generated summaries are too long and inconsistent in structure. What is the best improvement to the prompt template?

- **A.** Remove all instructions
- **B.** Add clear instructions on length, structure and tone, with an example of the desired output
- **C.** Add more unrelated record fields
- **D.** Change the user's language setting

<details>
<summary>Show answer</summary>

**Answer: B.** Iterate on prompts using test records and compare responses before activating the template.

- A: Fewer instructions usually make output less predictable.
- B: Correct. Specific instructions and examples improve consistency.
- C: Irrelevant data adds noise.
- D: Language settings do not fix structure or length.

</details>

## Question 7

Users should be able to refine a generated draft before it is sent to a customer. Why is this important?

- **A.** It removes the need for any testing
- **B.** It makes the AI model faster
- **C.** It keeps a human in the loop to catch errors before content reaches customers
- **D.** It is required by every database

<details>
<summary>Show answer</summary>

**Answer: C.** Human oversight is especially important for customer-facing communication.

- A: Human review complements testing, it does not replace it.
- B: Review does not change model speed.
- C: Correct. Human review is a key trust practice for generated content.
- D: Databases have no such requirement.

</details>

## Question 8

An agent should answer product questions using the company's knowledge articles and manuals. What enables this?

- **A.** Hard-coding all answers in the agent instructions
- **B.** Giving the agent access to every record in the org
- **C.** Asking customers to upload the manuals themselves
- **D.** Grounding the agent with retrieved content from the indexed knowledge sources

<details>
<summary>Show answer</summary>

**Answer: D.** Grounding quality depends on well-maintained, relevant source content.

- A: Hard-coded answers are hard to maintain and quickly outdated.
- B: Broad access is unnecessary and risky.
- C: This is not a realistic grounding approach.
- D: Correct. Retrieval-based grounding lets the agent answer from current company content.

</details>

## Question 9

Customer data is spread across several systems, and the agent should use a unified view of each customer. What is the purpose of unifying the data first?

- **A.** To combine records from different sources into a single, consistent customer profile that can be used for grounding
- **B.** To delete data from the source systems
- **C.** To make reports load slower
- **D.** To avoid the need for permissions

<details>
<summary>Show answer</summary>

**Answer: A.** Identity resolution and harmonized data models are the basis for reliable AI grounding.

- A: Correct. Unified profiles give the agent consistent, complete context.
- B: Unification does not require deleting source data.
- C: This is not a goal.
- D: Permissions still apply to unified data.

</details>

## Question 10

Before deploying a new version of an agent, the team wants to check it against many realistic user requests. What should it do?

- **A.** Deploy and ask customers for feedback
- **B.** Run batch tests with a set of test utterances and expected outcomes
- **C.** Test only one question manually
- **D.** Skip testing for small changes

<details>
<summary>Show answer</summary>

**Answer: B.** Keep the test set and rerun it after each change to detect regressions.

- A: Testing in production risks poor customer experiences.
- B: Correct. Batch testing shows how the agent handles many scenarios before deployment.
- C: A single test is not representative.
- D: Small changes can still change agent behavior.

</details>

## Question 11

Compliance requires that sensitive customer data is protected when prompts are sent to a large language model and that AI interactions can be reviewed later. Which capabilities address this?

- **A.** A larger sandbox
- **B.** Removing all permission sets
- **C.** Trust layer controls such as data masking and audit or monitoring of AI interactions
- **D.** Changing the org's default currency

<details>
<summary>Show answer</summary>

**Answer: C.** Governance for agents combines access control, data protection, monitoring and review processes.

- A: Sandbox size does not protect prompts.
- B: This would break access control.
- C: Correct. Masking protects sensitive data and audit data supports review.
- D: Currency settings are unrelated.

</details>

## Question 12

A company has separate specialized agents for billing and technical support. Customers often ask questions that involve both. What is the benefit of orchestrating the agents?

- **A.** Each agent must answer every question alone
- **B.** Orchestration removes the need for testing
- **C.** Orchestration lets customers talk to all agents at once without coordination
- **D.** A coordinating layer can route each part of the request to the right specialized agent and combine the results

<details>
<summary>Show answer</summary>

**Answer: D.** Clear responsibilities for each agent and well-defined handoffs make orchestration reliable.

- A: This removes the benefit of specialization.
- B: Multi-agent setups need more testing, not less.
- C: Uncoordinated agents would confuse customers.
- D: Correct. Orchestration uses specialization while giving the customer one coherent experience.

</details>

