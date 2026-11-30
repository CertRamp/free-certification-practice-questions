# ISTQB Certified Tester Testing with Generative AI: free practice questions

15 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/istqb-ct-genai/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/istqb-ct-genai/

---

## Question 1

A test team needs a model that works through a complex business rule step by step, checking intermediate conclusions before deriving test conditions. Which type of LLM is designed for this kind of task?

- **A.** A foundation LLM
- **B.** An instruction-tuned LLM
- **C.** A small language model fine-tuned on test reports
- **D.** A reasoning LLM

<details>
<summary>Show answer</summary>

**Answer: D.** Foundation models are trained on broad data, instruction-tuned models are further trained on prompt–response pairs to follow instructions, and reasoning models add multi-step logical problem solving on top. Choose the type that matches the complexity of the test task.

- A: Foundation LLMs are general-purpose models trained on broad data and usually need further adaptation to follow instructions well.
- B: Instruction-tuned LLMs follow instructions better than foundation models, but are not specifically extended for multi-step reasoning.
- C: Fine-tuning adds domain knowledge; it does not by itself make a model suited to multi-step reasoning.
- D: Correct. Reasoning LLMs extend instruction-tuned models with logical inference and multi-step, chain-of-thought problem solving.

</details>

## Question 2

A tester pastes a very long requirements document into an LLM chat and notices that the answers ignore requirements from the beginning of the document. Which concept best explains this?

- **A.** The context window: the model can only consider a limited number of tokens at once
- **B.** Temperature: the model is set too high and becomes random
- **C.** Fine-tuning: the model has not been trained on requirements
- **D.** Multimodality: the model cannot read text documents

<details>
<summary>Show answer</summary>

**Answer: A.** LLMs split input into tokens and can only consider a limited amount of preceding text: the context window. Larger windows help with long documents but increase computational complexity and processing time, so splitting or summarising input is often necessary.

- A: Correct. Text beyond the context window, measured in tokens, cannot be taken into account by the model.
- B: Higher temperature increases variability, but it does not make the model lose earlier parts of the input.
- C: Lack of fine-tuning affects domain knowledge, not whether earlier input is considered.
- D: The model clearly processes text; multimodality concerns combining text with images or other data types.

</details>

## Question 3

A company wants GenAI to generate draft test cases automatically for every new user story in its backlog tool, using the same prompts and output format each time, for hundreds of stories per month. Which interaction model fits best?

- **A.** Individual testers using a public AI chatbot
- **B.** An LLM-powered testing application integrated through an API
- **C.** A vision-language model reviewing screenshots
- **D.** Manual prompting by the product owner in a chatbot

<details>
<summary>Show answer</summary>

**Answer: B.** AI chatbots offer direct, conversational interaction suited to routine and exploratory tasks. LLM-powered testing applications embed the model through APIs, which gives more customisation and scalability for well-defined tasks.

- A: Chatbots suit ad hoc and exploratory work, but they do not scale well to repeatable, automated generation for hundreds of stories.
- B: Correct. Integrating LLM capabilities through APIs into a testing application suits well-defined, automated and scalable tasks with consistent prompts.
- C: Vision-language models add image understanding; this does not address the integration need.
- D: Same limitation as any chatbot use, and it moves test design away from the testers.

</details>

## Question 4

A prompt reads: "You are an experienced test analyst. Our app is a hotel booking system. Derive test conditions from the user story below. Consider only the cancellation rules. Return a numbered list." The user story follows. Which prompt component has been placed in the sentence "Consider only the cancellation rules"?

- **A.** Role
- **B.** Output format
- **C.** Constraints
- **D.** Context

<details>
<summary>Show answer</summary>

**Answer: C.** A structured prompt for test tasks combines role, context, instruction, input data, constraints and output format. Recognising each component helps you spot what is missing when an LLM's output disappoints.

- A: The role is "You are an experienced test analyst".
- B: The output format is "Return a numbered list".
- C: Correct. Constraints set restrictions or special considerations the LLM must follow: here, only the cancellation rules.
- D: The context is the background information "Our app is a hotel booking system".

</details>

## Question 5

A team wants an LLM to write test cases in their company's specific Gherkin style, with fixed naming rules and step phrasing. Plain instructions have produced inconsistent results. Which prompting technique is most likely to help?

- **A.** Zero-shot prompting with a longer instruction
- **B.** Few-shot prompting with several examples of correctly written scenarios
- **C.** Raising the temperature
- **D.** Removing the role from the prompt

<details>
<summary>Show answer</summary>

**Answer: B.** Few-shot prompting includes several input–output examples in the prompt, so the model can follow a specific format or style. It is especially useful for generating test cases or scripts that must match existing conventions.

- A: Zero-shot prompts contain no examples, and the team has already seen that instructions alone give inconsistent style.
- B: Correct. Examples in the prompt show the model the exact style to imitate, which is the strength of few-shot prompting.
- C: A higher temperature increases variability, which makes style consistency worse.
- D: Removing a prompt component does not teach the model the required style.

</details>

## Question 6

A tester wants to use an LLM to analyse a complex epic: first identify ambiguities, then propose acceptance criteria, then derive prioritised test conditions. Each intermediate result must be checked by the tester before it is used. Which technique fits best?

- **A.** Meta prompting
- **B.** One single prompt that asks for all three results at once
- **C.** One-shot prompting with one example epic
- **D.** Prompt chaining

<details>
<summary>Show answer</summary>

**Answer: D.** Prompt chaining suits complex test tasks that break down naturally into stages, because the tester can verify each intermediate result. This human verification between steps also reduces the impact of hallucinations and reasoning errors.

- A: Meta prompting lets the LLM generate or improve prompts; it does not structure a task into verified intermediate steps.
- B: A single large prompt gives no opportunity to verify intermediate results and increases the risk of compounding errors.
- C: One example may help with format, but it does not provide step-by-step verification.
- D: Correct. Prompt chaining splits the task into steps, and each output is checked or refined before it becomes the input to the next prompt.

</details>

## Question 7

An LLM generates 50 automated test scripts. The team measures that 42 of them run successfully in the CI pipeline without manual changes. Which evaluation metric are they measuring?

- **A.** Execution success rate
- **B.** Recall
- **C.** Diversity
- **D.** Time efficiency

<details>
<summary>Show answer</summary>

**Answer: A.** GenAI results for test tasks can be evaluated with metrics such as accuracy, precision, recall, relevance and contextual fit, diversity, execution success rate and time efficiency. Because LLM output is non-deterministic, these metrics should be based on enough runs to be meaningful.

- A: Correct. This metric is the share of generated tests or scripts that execute successfully: here 84%.
- B: Recall is about finding all relevant instances, such as covering every equivalence partition, not about scripts running.
- C: Diversity measures how varied the generated inputs and scenarios are.
- D: Time efficiency compares the time needed with GenAI against manual creation.

</details>

## Question 8

Asked to derive test cases from a user story about password reset, an LLM adds a test for "reset via SMS code". Neither the user story nor any other input mentions SMS, and the product has no SMS feature. What kind of problem is this?

- **A.** A reasoning error
- **B.** A bias
- **C.** A hallucination
- **D.** Non-deterministic behaviour

<details>
<summary>Show answer</summary>

**Answer: C.** Hallucinations are outputs that look plausible but are incorrect or irrelevant to the task. Testers must check generated test artefacts against the test basis, because hallucinated test cases waste effort and can create false expectations.

- A: A reasoning error is a flaw in logical steps, such as a wrong calculation or conclusion; here content has been invented.
- B: Bias means systematically favouring certain information or assumptions; a single invented feature is better described otherwise.
- C: Correct. The output contains content that is factually incorrect or not grounded in the input: a hallucination.
- D: Non-determinism means the output varies between runs; it does not describe invented content.

</details>

## Question 9

A team uses an LLM in its pipeline to classify failed test results, but the same input sometimes gets a different classification. Which measure reduces this variability?

- **A.** Increasing the temperature
- **B.** Lowering the temperature and setting a fixed random seed where the model supports it
- **C.** Switching to a larger context window
- **D.** Adding more examples with different classifications

<details>
<summary>Show answer</summary>

**Answer: B.** LLM output is non-deterministic by nature. Lowering the temperature and fixing seeds reduce variation, but because reproducibility cannot be fully guaranteed, automated verification of outputs is still recommended.

- A: A higher temperature makes the output more random, not less.
- B: Correct. A lower temperature reduces randomness, and a fixed seed improves reproducibility, although full reproducibility is not guaranteed.
- C: A larger context window lets the model consider more text; it does not make the output deterministic.
- D: More varied examples may even increase variation; it does not address non-determinism directly.

</details>

## Question 10

Testers want to use a third-party LLM service to analyse failed transactions that contain real customer names and account numbers. Which measure most directly reduces the data privacy risk?

- **A.** Asking the LLM in the prompt not to store the data
- **B.** Using a reasoning LLM instead of an instruction-tuned LLM
- **C.** Increasing the number of human reviewers of the output
- **D.** Anonymising or pseudonymising the data and sending only what the task needs

<details>
<summary>Show answer</summary>

**Answer: D.** Key privacy risks of GenAI in testing include unintended data exposure and loss of control over how data is used, with compliance consequences such as under the GDPR. Mitigations include data minimisation, anonymisation or pseudonymisation, secure storage and transmission, and regular security audits.

- A: A prompt instruction does not control how the provider processes or retains data.
- B: The model type does not change what personal data leaves the organisation.
- C: Output review helps with quality, but the personal data has already been sent to the service.
- D: Correct. Data minimisation and anonymisation or pseudonymisation limit what personal data is exposed in the first place.

</details>

## Question 11

A team's nightly pipeline calls a large LLM to regenerate all 5,000 test cases from scratch, even though only a few requirements change each day. Which change would most reduce the energy consumption of this GenAI use?

- **A.** Only send the changed requirements to the LLM and avoid unnecessary model interactions
- **B.** Run the same pipeline at night when energy is cheaper
- **C.** Lower the temperature
- **D.** Ask the LLM to produce longer, more detailed test cases

<details>
<summary>Show answer</summary>

**Answer: A.** The energy use of GenAI depends on task complexity, the model used and how often it is called, and it adds up across many users and runs. Choosing an appropriately sized model and avoiding unnecessary interactions are the most direct levers.

- A: Correct. Energy consumption rises with usage volume and task complexity, so limiting unnecessary interactions reduces it directly.
- B: The time of day changes the cost, not the amount of energy the model interactions consume.
- C: Temperature controls output randomness, not the computational effort of the requests.
- D: Longer outputs need more tokens to be generated, which increases rather than reduces consumption.

</details>

## Question 12

A team wants an LLM to answer questions about its own, frequently updated test documentation without retraining the model each time the documents change. Which approach fits best?

- **A.** Retrieval-augmented generation (RAG): retrieve relevant document chunks from a vector database and add them to the prompt
- **B.** Fine-tuning the LLM after every documentation change
- **C.** Raising the temperature to make the model more creative
- **D.** Switching to a model with a smaller context window

<details>
<summary>Show answer</summary>

**Answer: A.** RAG splits documents into chunks, stores them as embeddings in a vector database, retrieves the most relevant chunks for each query and passes them to the LLM as context. This keeps answers grounded in up-to-date project knowledge.

- A: Correct. RAG grounds the response in retrieved, current content at run time, without changing the model itself.
- B: Fine-tuning changes the model by further training; repeating it after every change is costly and slow.
- C: Creativity does not give the model access to the team's documents.
- D: A smaller context window makes it harder, not easier, to provide relevant documentation.

</details>

## Question 13

Which statement about LLM-powered agents in test automation is correct?

- **A.** Agents eliminate hallucinations because they call external tools
- **B.** Agents can only answer questions and cannot perform actions
- **C.** Agents can process instructions, retrieve context and invoke predefined tools, and several agents can be coordinated through orchestration
- **D.** Agents should always run fully autonomously, even for critical test tasks

<details>
<summary>Show answer</summary>

**Answer: C.** LLM-powered agents combine an LLM with context retrieval and tool use to carry out multi-step test tasks. Because they inherit LLM risks, critical work needs verification, for example through semi-autonomous operation.

- A: Agents are built on LLMs and carry the same risks of hallucinations, reasoning errors and bias.
- B: Agents can invoke predefined tools to perform actions, which distinguishes them from a plain chat interaction.
- C: Correct. This describes semi-autonomous or autonomous agents and multi-agent systems.
- D: For critical tasks, semi-autonomous agents with human or automated verification are a recommended mitigation.

</details>

## Question 14

Before any official GenAI strategy exists, several testers paste requirements and test data into personal accounts of public AI chatbots. What is the main risk of this "shadow AI" use?

- **A.** The test cases will be generated too slowly
- **B.** Confidential data may leave the organisation without control, creating security and compliance risks
- **C.** Public chatbots cannot process requirements written in natural language
- **D.** The testers will need a Foundation Level certificate first

<details>
<summary>Show answer</summary>

**Answer: B.** Shadow AI is staff using personal or unapproved GenAI tools outside the organisation's policies. It risks data exposure, compliance breaches and intellectual-property disputes, which is why a GenAI strategy defines approved tools and rules for sensitive data.

- A: Speed is not the concern with unapproved tool use.
- B: Correct. Unapproved GenAI use bypasses the organisation's data protection, security and compliance controls.
- C: Public chatbots can process natural language; the issue is control, not capability.
- D: Certification is unrelated to the risk of uncontrolled tool use.

</details>

## Question 15

A test organisation has selected an approved LLM-powered tool. Several experienced testers are sceptical and keep working the old way. Which action best supports the change?

- **A.** Make the tool mandatory immediately and measure each tester's usage
- **B.** Wait until the sceptical testers leave the team
- **C.** Replace manual test design entirely so the old way is no longer possible
- **D.** Build skills through hands-on practice with the tool on real test tasks, guided learning, and a community of practice that shares prompts and lessons learned

<details>
<summary>Show answer</summary>

**Answer: D.** Adopting GenAI changes testers' tasks and responsibilities; without structured change management, tools are underused, misused or resisted. Capability grows from basic prompting to reusable, test-specific prompt patterns, while testers stay accountable for reviewing GenAI output.

- A: Enforcement without building skills and trust tends to increase resistance rather than adoption.
- B: Ignoring resistance does not manage the change and loses experienced staff.
- C: Removing human test design ignores the need for human verification of GenAI output.
- D: Correct. The syllabus recommends building GenAI capability through hands-on practice, guided learning, communities of practice and shared prompt libraries, not through theory or mandates alone.

</details>

