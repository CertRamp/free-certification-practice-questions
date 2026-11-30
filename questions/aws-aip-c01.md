# AWS Certified Generative AI Developer - Professional: free practice questions

16 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/aws-aip-c01/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/aws-aip-c01/

---

## Question 1

A company wants a chatbot that answers questions about its product manuals, which change every week. Answers must reflect the latest version without retraining models. Which approach fits best?

- **A.** Fine-tune a foundation model on the manuals every week
- **B.** Retrieval-augmented generation that retrieves relevant manual sections at query time
- **C.** Put all manuals into every prompt
- **D.** Train a new model from scratch each month

<details>
<summary>Show answer</summary>

**Answer: B.** RAG suits knowledge that changes often or must be cited. Fine-tuning is better for changing style, format or behavior than for adding fresh facts.

- A: Weekly fine-tuning is costly, slow and still lags behind the latest changes.
- B: Correct. RAG grounds answers in the current documents without retraining.
- C: This quickly exceeds context limits and makes every request expensive.
- D: Training from scratch is far more expensive and does not meet the weekly requirement.

</details>

## Question 2

A RAG application often returns incomplete answers because relevant information is split across many very small chunks, and retrieval misses the context around them. What should the developer try first?

- **A.** Switch to a larger foundation model
- **B.** Remove the vector store and rely on the model's knowledge
- **C.** Lower the model temperature to zero
- **D.** Adjust the chunking strategy, for example larger chunks with overlap or hierarchical chunking

<details>
<summary>Show answer</summary>

**Answer: D.** Retrieval quality is usually the first thing to check when RAG answers are incomplete. Metadata filters and the number of retrieved results also matter.

- A: A bigger model cannot use context that retrieval never returns.
- B: This removes grounding in company data entirely.
- C: Temperature affects randomness of generation, not retrieval completeness.
- D: Correct. Chunk size and overlap strongly influence whether retrieved passages carry enough context.

</details>

## Question 3

A team already runs Amazon Aurora PostgreSQL for its application and wants to add vector similarity search for RAG with minimal new infrastructure. Which option fits best?

- **A.** Use the pgvector extension in the existing Aurora PostgreSQL database
- **B.** Store embeddings as CSV files in Amazon S3 and scan them for every query
- **C.** Use Amazon Route 53 to store the embeddings
- **D.** Keep embeddings only in Lambda memory

<details>
<summary>Show answer</summary>

**Answer: A.** Other managed options include Amazon OpenSearch Service and OpenSearch Serverless vector search. The best choice depends on scale, existing skills and query features.

- A: Correct. pgvector adds vector storage and similarity search to PostgreSQL without a separate system.
- B: Scanning files for every query does not provide efficient similarity search.
- C: Route 53 is a DNS service.
- D: Lambda memory is temporary and not shared between invocations.

</details>

## Question 4

Several teams change prompts directly in application code, and nobody knows which prompt version produced which results. What improves governance most?

- **A.** Let each developer keep prompts in personal notes
- **B.** Stop using prompts altogether
- **C.** Manage prompts centrally as versioned templates, with review before changes go to production
- **D.** Increase the maximum output tokens

<details>
<summary>Show answer</summary>

**Answer: C.** Amazon Bedrock Prompt Management is one way to store and version prompts. Linking prompt versions to evaluation results makes regressions visible.

- A: This makes the problem worse.
- B: Prompts are required to use foundation models.
- C: Correct. Versioned, reviewed prompt templates make changes traceable and testable.
- D: Output length has nothing to do with prompt governance.

</details>

## Question 5

A classification task on short support tickets runs millions of times per day. A large model gives excellent results but is expensive and slow. What should the developer do?

- **A.** Keep the large model because quality is the only criterion
- **B.** Evaluate smaller, faster models on a representative test set and choose the cheapest one that meets the quality target
- **C.** Pick a model at random
- **D.** Double the prompt length to give the model more instructions

<details>
<summary>Show answer</summary>

**Answer: B.** For simple, high-volume tasks, smaller models often reach the required quality at a fraction of the cost. Measure before deciding.

- A: The scenario explicitly raises cost and latency as problems.
- B: Correct. Evaluation-driven model selection balances quality, cost and latency.
- C: Model choice should be based on measured results.
- D: Longer prompts increase cost and latency.

</details>

## Question 6

An assistant must look up order status in an internal system and create return requests when customers ask. Which design fits best?

- **A.** Fine-tune the model on last year's orders
- **B.** Paste the whole order database into the system prompt
- **C.** Let the model generate SQL and run it directly with administrator rights
- **D.** An agent with defined tools (for example API calls through AWS Lambda) for order lookup and return creation, each with least-privilege permissions

<details>
<summary>Show answer</summary>

**Answer: D.** Amazon Bedrock Agents use action groups to call APIs. Sensitive actions can require user confirmation, and each tool should only have the permissions it needs.

- A: Training data cannot reflect live order status or perform actions.
- B: This is impractical, insecure and outdated immediately.
- C: Unrestricted database access by a model is a serious security risk.
- D: Correct. Tools let the agent act on live systems in a controlled way.

</details>

## Question 7

Users of a chat application complain that they wait several seconds before seeing any part of long answers. What improves the perceived responsiveness most directly?

- **A.** Use the streaming response API so tokens appear as they are generated
- **B.** Increase the maximum output tokens
- **C.** Switch from on-demand to batch inference
- **D.** Add more retrieved documents to every prompt

<details>
<summary>Show answer</summary>

**Answer: A.** Streaming reduces time to first token. Total generation time can additionally be reduced with a smaller model or shorter outputs.

- A: Correct. Streaming shows the beginning of the answer while the rest is still being generated.
- B: Allowing longer answers makes waiting longer, not shorter.
- C: Batch inference is for asynchronous jobs, not interactive chat.
- D: More context usually increases latency.

</details>

## Question 8

A production application has a high, steady volume of requests to a custom fine-tuned model and needs guaranteed capacity. Which Amazon Bedrock option fits best?

- **A.** Batch inference jobs
- **B.** On-demand invocations with no capacity reservation
- **C.** Provisioned Throughput for the custom model
- **D.** Running the model in a local notebook

<details>
<summary>Show answer</summary>

**Answer: C.** Provisioned Throughput is billed for the reserved capacity, so it suits steady, predictable workloads. Spiky or low-volume traffic is usually cheaper on demand where available.

- A: Batch inference is asynchronous and does not serve interactive production traffic.
- B: On-demand does not guarantee dedicated capacity for a custom model under high load.
- C: Correct. Provisioned Throughput reserves model capacity, which is generally needed to serve custom models in production.
- D: A notebook is not a production deployment.

</details>

## Question 9

Every night, 200,000 documents must be summarized for a report that is read the next morning. Latency per document does not matter, but cost does. Which approach fits best?

- **A.** Call the model synchronously from a web page for each document
- **B.** Use batch inference with input in Amazon S3 and results written back to S3
- **C.** Buy Provisioned Throughput for the whole year
- **D.** Process one document per day

<details>
<summary>Show answer</summary>

**Answer: B.** Match the invocation mode to the workload: real-time for interactive use, batch for large offline jobs.

- A: Synchronous web calls are fragile and inefficient for large nightly jobs.
- B: Correct. Batch inference processes large volumes asynchronously and can be cheaper than on-demand calls.
- C: Reserving capacity all year for a nightly job is usually more expensive.
- D: This would not meet the nightly requirement.

</details>

## Question 10

A customer-facing assistant must refuse requests about a set of forbidden topics and mask credit card numbers in its answers. Which feature addresses both most directly?

- **A.** Amazon Bedrock Guardrails with denied topics and sensitive information filters
- **B.** Amazon CloudFront caching
- **C.** AWS Cost Explorer
- **D.** A larger context window

<details>
<summary>Show answer</summary>

**Answer: A.** Guardrails apply to both user input and model output. They complement application-level checks and access controls.

- A: Correct. Guardrails can block defined topics and detect or mask sensitive data such as card numbers.
- B: Caching improves delivery speed and does not filter content.
- C: Cost Explorer analyzes spending.
- D: Context size does not enforce content rules.

</details>

## Question 11

A RAG assistant for all employees retrieves from a knowledge base that includes HR documents only some employees may see. How should access be enforced?

- **A.** Tell the model in the prompt not to reveal HR documents
- **B.** Remove all HR documents from the company
- **C.** Filter retrieval by the user's permissions, for example with metadata filters or separate knowledge bases per access level
- **D.** Encrypt the documents and give the key to everyone

<details>
<summary>Show answer</summary>

**Answer: C.** Enforce existing access rights at retrieval time. Model-level instructions are useful for tone and behavior, not as a security boundary.

- A: Prompt instructions can be bypassed and are not an access control.
- B: This is not a realistic solution.
- C: Correct. Documents a user may not see should never reach the model's context for that user.
- D: Sharing the key with everyone removes the protection.

</details>

## Question 12

Auditors require a record of prompts and responses for a regulated generative AI application. What should the developer enable?

- **A.** Amazon Bedrock model invocation logging to Amazon S3 or CloudWatch Logs, with restricted access and a retention policy
- **B.** Nothing; responses are stored by default in the user's browser
- **C.** Screenshots taken by users
- **D.** AWS Trusted Advisor

<details>
<summary>Show answer</summary>

**Answer: A.** Logs may contain personal data, so they need encryption, least-privilege access and retention rules aligned with policy.

- A: Correct. Invocation logging records requests and responses for audit and analysis.
- B: Browser storage is not a reliable or auditable record.
- C: Manual screenshots are incomplete and unreliable.
- D: Trusted Advisor gives best-practice checks; it does not log model interactions.

</details>

## Question 13

Token costs of a RAG application are high. Analysis shows every request includes 20 retrieved passages, but answers rarely use more than three. What is the most effective first step?

- **A.** Switch to a model with a larger context window
- **B.** Add more passages to improve quality
- **C.** Disable retrieval
- **D.** Reduce the number of retrieved passages and consider reranking, then confirm quality with an evaluation

<details>
<summary>Show answer</summary>

**Answer: D.** Input tokens often dominate RAG costs. Tune retrieval settings with measured quality, not guesswork.

- A: A larger window allows even more tokens and does not reduce cost.
- B: This increases cost further without evidence of better answers.
- C: Answers would no longer be grounded in company data.
- D: Correct. Fewer, better passages lower input tokens while keeping answer quality.

</details>

## Question 14

Before switching the production model to a new version, the team wants evidence that answer quality does not get worse. What should it do?

- **A.** Ask one developer to try a few questions
- **B.** Run both models against the same representative evaluation dataset and compare metrics such as correctness and faithfulness
- **C.** Switch immediately and wait for complaints
- **D.** Compare only response length

<details>
<summary>Show answer</summary>

**Answer: B.** Automated evaluation (including LLM-as-a-judge) and human review can be combined. Amazon Bedrock offers model evaluation features for this purpose.

- A: A handful of ad-hoc questions is not reliable evidence.
- B: Correct. A consistent evaluation set makes regressions measurable.
- C: This puts users at risk and delays detection of problems.
- D: Length says little about correctness or usefulness.

</details>

## Question 15

The operations team wants to be alerted when the generative AI application's model latency or throttling errors rise above normal levels. What should the developer set up?

- **A.** A weekly manual review of user feedback
- **B.** AWS Config rules for every Lambda function
- **C.** Amazon CloudWatch metrics for the model invocations with alarms on latency and throttling thresholds
- **D.** An increase in the prompt length

<details>
<summary>Show answer</summary>

**Answer: C.** Good GenAI monitoring combines technical metrics (latency, errors, token usage) with quality signals such as user feedback and evaluation scores.

- A: A weekly review is too slow and does not measure latency or throttling.
- B: Config evaluates resource configuration, not runtime latency.
- C: Correct. CloudWatch provides invocation metrics and alarms that notify the team automatically.
- D: Prompt length does not create monitoring.

</details>

## Question 16

A RAG assistant sometimes gives confident answers that are not supported by any document. Logs show that for these questions the retrieval step returned unrelated passages. What should the developer investigate first?

- **A.** The browser used by the users
- **B.** The AWS Region of the S3 bucket
- **C.** The size of the CloudWatch log group
- **D.** Retrieval quality, such as embeddings, chunking, metadata filters and whether the documents contain the answer at all, and an instruction to say when no answer is found

<details>
<summary>Show answer</summary>

**Answer: D.** Trace each step of the pipeline. If retrieval is wrong, prompt changes alone will not fix the problem. Contextual grounding checks in guardrails can add another safety net.

- A: The browser does not influence which passages are retrieved.
- B: The Region does not explain irrelevant retrieval results.
- C: Log storage does not affect answer quality.
- D: Correct. Poor retrieval leads the model to fill gaps; improving retrieval and allowing a 'not found' answer reduces unsupported answers.

</details>

