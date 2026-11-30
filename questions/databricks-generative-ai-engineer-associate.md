# Databricks Certified Generative AI Engineer Associate: free practice questions

15 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/databricks-generative-ai-engineer-associate/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/databricks-generative-ai-engineer-associate/

---

## Question 1

A company receives thousands of emails a day and wants each one assigned automatically to exactly one of five departments (billing, technical support, sales, returns, other) stored in a Delta table. Which model task fits this requirement?

- **A.** Summarization
- **B.** Named entity recognition
- **C.** Text classification into a fixed set of labels
- **D.** Open-ended text generation

<details>
<summary>Show answer</summary>

**Answer: C.** Mapping the business requirement to the right task is the first design step. A fixed label set points to classification, which is easier to evaluate and constrain than free-form generation.

- A: Summarization condenses text; it does not assign an email to one of a fixed set of departments.
- B: Entity recognition extracts items such as names or order numbers from text, which may help routing but does not choose the department.
- C: Correct. Assigning each input to one of a predefined set of labels is classification; on Databricks, ai_classify() does exactly this over table data.
- D: Free-form generation produces new text and makes it harder to guarantee one of the five valid labels.

</details>

## Question 2

A downstream job parses an LLM's answer into three columns: product, issue_type and severity. The current prompt asks the model to "describe the issue briefly" and the job fails on most responses. What is the most reliable fix on a Foundation Model APIs endpoint?

- **A.** Pass a JSON schema with the three fields as response_format
- **B.** Increase the temperature so the model explores more phrasings
- **C.** Increase max_tokens so the answer is never cut off
- **D.** Add "please be concise and use the same style every time" to the existing prompt

<details>
<summary>Show answer</summary>

**Answer: A.** When code consumes the output, specify the exact format rather than hoping for it. Databricks structured outputs accept a json_schema response_format; keep schemas flat, since deep nesting reduces quality.

- A: Correct. Structured outputs return JSON that follows the schema you define, which is designed for converting unstructured text into a fixed structure.
- B: Higher temperature increases variability, which makes parsing less reliable.
- C: Truncation is not the problem; the response has no predictable structure.
- D: A vague style instruction does not specify field names or a parseable format.

</details>

## Question 3

A team embeds chunks of about 1,500 tokens with an embedding model whose maximum input is 512 tokens. Retrieval often misses facts that appear late in a chunk. What is the most likely cause?

- **A.** The vector index uses the wrong similarity metric for long chunks
- **B.** Chunk overlap is too small
- **C.** The LLM's context window is too small to hold the retrieved chunks
- **D.** Text past the 512-token limit is truncated before embedding

<details>
<summary>Show answer</summary>

**Answer: D.** Every embedding model has a maximum token length, for example 512 tokens for bge-large-en-v1.5. Size chunks to fit it, and balance smaller chunks (precise detail) against larger ones (more context).

- A: The metric does not explain why content late in each chunk specifically goes missing.
- B: Overlap helps continuity between chunks but does not stop text beyond the token limit from being dropped.
- C: The problem appears at retrieval, before the LLM sees anything.
- D: Correct. Chunks that exceed the embedding model's maximum are truncated, so their later content cannot be found by similarity search. Chunk size should fit the model's limit.

</details>

## Question 4

Evaluation shows that the correct passage is usually among the top 50 results of a Vector Search query, but often not in the top 5 that are passed to the LLM. Which change addresses this most directly?

- **A.** Switch the index to Direct Vector Access so embeddings are written through the API
- **B.** Enable the reranker on the query
- **C.** Lower the LLM's temperature
- **D.** Increase num_results to 50 and send all of them to the LLM

<details>
<summary>Show answer</summary>

**Answer: B.** First-stage retrieval optimizes for recall at scale; a reranker improves precision at the top of the list. Databricks reports that the reranker typically adds under a second of latency.

- A: The index type controls how embeddings are updated, not how results are ordered.
- B: Correct. Reranking is a second pass over retrieved results that improves the order, so relevant passages move into the top results passed to the LLM.
- C: Temperature affects generation, not which passages are retrieved.
- D: This adds cost, latency and noise to the prompt instead of putting the right passage near the top.

</details>

## Question 5

A public-facing assistant occasionally produces unsafe content when users try to manipulate it. The team has already added rules to the system prompt. What should they add next?

- **A.** Input and output guardrails at the serving layer
- **B.** A longer system prompt that repeats the rules several times and warns the model about manipulation
- **C.** A larger model, since bigger models never produce unsafe content
- **D.** A higher rate limit so users can retry blocked requests

<details>
<summary>Show answer</summary>

**Answer: A.** Guardrails should not depend only on the model obeying instructions. Layer independent input and output checks on top of prompt design, and monitor what gets blocked.

- A: Correct. Guardrails applied to inputs and outputs, for example through gateway service policies, still work when a user talks the model out of its system prompt.
- B: More prompt text can still be overridden by manipulation; it is not an independent control.
- C: Model size does not guarantee safe output.
- D: Rate limits manage capacity and cost; raising them does nothing for content safety.

</details>

## Question 6

Three candidate LLMs are being considered for a RAG app. How should the team choose between them?

- **A.** Pick the model with the largest parameter count
- **B.** Ask each model a handful of questions in the playground and choose the one whose answers feel best
- **C.** Compare MLflow evaluation results, latency and cost on one shared data set
- **D.** Pick the model with the most downloads in the model hub

<details>
<summary>Show answer</summary>

**Answer: C.** Model choice should be driven by measured results on representative data. MLflow evaluation runs make quality, cost and latency comparable across candidates.

- A: Size alone says nothing about quality on this task, and it usually raises cost and latency.
- B: Informal spot checks are useful early on but are not repeatable or measurable.
- C: Correct. Comparing experiment metrics on a shared data set gives an objective, repeatable basis for choosing a model.
- D: Popularity does not show how well the model performs on your data and requirements.

</details>

## Question 7

Which statement correctly contrasts evaluation and monitoring of a generative AI application?

- **A.** Monitoring happens before release; evaluation happens only after users report problems
- **B.** Evaluation and monitoring are the same activity with different names
- **C.** Monitoring needs ground truth for every request, while evaluation never uses it
- **D.** Evaluation uses curated data before release; monitoring uses live traffic

<details>
<summary>Show answer</summary>

**Answer: D.** Both phases matter: evaluation tells you whether a version is good enough to ship, monitoring tells you whether it stays that way. Databricks recommends running the same scorers on a sample of production traffic, which works for judges that do not need ground truth, such as Safety or RelevanceToQuery.

- A: This reverses the usual order: evaluation is done during development, monitoring after deployment.
- B: They use similar scorers but differ in data source and timing.
- C: Live traffic rarely has ground truth; curated evaluation data sets are where expected answers are usually available.
- D: Correct. Evaluation guides development decisions before release, and monitoring watches the deployed app, often reusing scorers that do not need ground truth.

</details>

## Question 8

A knowledge base consists of well-structured Markdown pages with headings. Fixed-size 300-token chunks score poorly in retrieval evaluation because answers are split across chunks mid-section. Which strategy should the team try next?

- **A.** Keep fixed-size chunks but remove all overlap
- **B.** Split on Markdown headings and re-run the evaluation
- **C.** Embed each complete page as a single chunk regardless of length, so no section is ever split
- **D.** Split the text into single sentences

<details>
<summary>Show answer</summary>

**Answer: B.** Databricks notes that fixed-size chunking rarely works for production applications. When documents have clear structure, use it for chunk boundaries and let evaluation results decide between strategies.

- A: Removing overlap makes split sections even harder to retrieve.
- B: Correct. Splitting on structural markers keeps each section together, and re-evaluating confirms whether retrieval actually improved.
- C: Long pages may exceed the embedding model's limit and dilute the embedding with unrelated content.
- D: Very small chunks lose surrounding context, which is the opposite of what the evaluation shows is missing.

</details>

## Question 9

A team has built an agent in a third-party framework and wants to log, evaluate, deploy and monitor it with MLflow on Databricks. Which approach does the Databricks documentation recommend for authoring it?

- **A.** Wrap the agent in the MLflow ResponsesAgent interface
- **B.** Rewrite the agent as a single SQL query using ai_query()
- **C.** Save the agent as a pickle file in a Unity Catalog volume and load it in each notebook
- **D.** Deploy the framework's own web server on a cluster and call it over HTTP

<details>
<summary>Show answer</summary>

**Answer: A.** The ResponsesAgent interface is the bridge between a framework-specific agent and Databricks tooling. It is compatible with the OpenAI Responses schema and supports streaming, tool calling and multi-agent patterns.

- A: Correct. Databricks recommends ResponsesAgent: agents from any framework can be wrapped, MLflow infers a compatible signature, and streaming and tracing are supported.
- B: ai_query() is for applying models to table data, not for hosting a multi-step agent.
- C: That bypasses the MLflow interface, signature and serving integration the tools rely on.
- D: A self-managed server would not integrate with Playground, evaluation and monitoring out of the box.

</details>

## Question 10

Every night, two million new product reviews land in a Delta table and each needs a sentiment label from an LLM. Which approach does Databricks recommend for this workload?

- **A.** A Python loop that calls a real-time serving endpoint once per row
- **B.** Provisioned throughput sized for the peak of the batch run
- **C.** ai_query() in a scheduled SQL or Lakeflow job, submitting the full data set in one query
- **D.** Send the reviews to an interactive chatbot built with Databricks Apps

<details>
<summary>Show answer</summary>

**Answer: C.** Batch inference over tables is the job ai_query() was built for. It runs from SQL, notebooks, Lakeflow pipelines and jobs, and keeps results in the lakehouse.

- A: Row-by-row calls to a real-time endpoint are slow to orchestrate and require you to handle parallelism and retries yourself.
- B: Capacity sizing is not the recommended pattern here: Databricks says its provisionless, Databricks-hosted model endpoints work best for batch processing with ai_query().
- C: Correct. AI Functions handle parallelization, retries and scaling, and Databricks recommends submitting the whole data set in one query.
- D: A user-facing app is meant for interactive use, not scheduled bulk processing.

</details>

## Question 11

An agent deployed on Model Serving queries a Vector Search index and a Unity Catalog function. All users should get the same results, and the team wants to avoid managing long-lived credentials. How should access be configured?

- **A.** Store a personal access token in the agent code
- **B.** Declare both as resources when logging the agent
- **C.** Use on-behalf-of-user authentication for all resources so each request runs as the end user
- **D.** Grant ALL PRIVILEGES on the catalog to all account users

<details>
<summary>Show answer</summary>

**Answer: B.** Automatic authentication passthrough is the simplest secure option for Databricks-managed resources. Choose on-behalf-of-user when results must reflect each user's permissions, and manual authentication with secrets for resources that passthrough does not support.

- A: Hard-coded long-lived tokens are a security risk and must be rotated manually.
- B: Correct. With declared resources, Databricks provisions a service principal with access to them and injects and rotates short-lived OAuth tokens.
- C: On-behalf-of-user is for per-user permissions and auditing; it is not needed when every user should see the same data.
- D: This violates least privilege and does not by itself give the endpoint credentials.

</details>

## Question 12

Chunked text is stored in a Delta table in Unity Catalog. The team wants Databricks to compute the embeddings and keep the index in step with the table as rows change, without writing embedding code. Which index type should they create?

- **A.** Direct Vector Access index
- **B.** Delta Sync index with self-managed embeddings
- **C.** Full-text index
- **D.** Delta Sync index with Databricks-managed embeddings

<details>
<summary>Show answer</summary>

**Answer: D.** Index type follows from who computes embeddings and how updates arrive. Managed embeddings give the least code; a self-managed index cannot later be converted to managed embeddings without rebuilding it.

- A: With Direct Vector Access you write and update vectors yourself through the API; there is no automatic sync from a table.
- B: Self-managed embeddings require the source table to already contain the vectors you computed.
- C: A full-text index uses keyword scoring without embeddings, so it does not meet the requirement for semantic vectors.
- D: Correct. Databricks generates embeddings from a text column using the embedding model you choose and keeps the index synced with the source Delta table.

</details>

## Question 13

Support tickets contain customer names and email addresses. Before the text is chunked and indexed for a RAG app, these values must be replaced, while the rest of the text stays usable. Which Databricks SQL function fits?

- **A.** ai_mask(content, array('person', 'email'))
- **B.** ai_classify(content, '["person", "email"]')
- **C.** A row filter on the tickets table
- **D.** ai_query() with a prompt asking for a summary of each ticket

<details>
<summary>Show answer</summary>

**Answer: A.** Masking sensitive entities before indexing keeps personal data out of the vector store and out of prompts. Because detection is model-based, spot-check the results.

- A: Correct. ai_mask uses an AI model to detect the listed entity types and replaces each match with [MASKED], leaving the rest of the text intact.
- B: ai_classify assigns labels to the text; it does not remove anything from it.
- C: Row filters hide whole rows from some users; they do not redact values inside the text.
- D: A summary may still contain personal data and loses detail the RAG app needs.

</details>

## Question 14

A team wants to score production traces, which have no expected answers. Which built-in MLflow judge can they NOT use in this setting because it requires ground truth?

- **A.** Safety
- **B.** RelevanceToQuery
- **C.** Correctness
- **D.** RetrievalGroundedness

<details>
<summary>Show answer</summary>

**Answer: C.** Judges such as Correctness and RetrievalSufficiency need expectations, so they fit curated evaluation data sets. Judges that do not, such as Safety, RelevanceToQuery and RetrievalGroundedness, can also run on live traffic.

- A: Safety checks for harmful or toxic content and does not need expectations.
- B: RelevanceToQuery judges whether the response addresses the request, without ground truth.
- C: Correct. Correctness compares the response with provided ground truth in expectations, so it needs expected answers or facts.
- D: RetrievalGroundedness checks whether the response is supported by the retrieved context, which does not require ground truth.

</details>

## Question 15

A platform team needs to cap how much one department can consume from a shared LLM endpoint and keep an auditable record of request and response payloads. Which combination of features meets both needs?

- **A.** MLflow tracing in development notebooks and a weekly cost report
- **B.** Rate limits on the endpoint and inference tables that log payloads to Unity Catalog Delta tables
- **C.** Provisioned throughput and a larger embedding model
- **D.** Continuous sync on the Vector Search index

<details>
<summary>Show answer</summary>

**Answer: B.** Gateway features give central control over deployed models: rate limits and budgets for consumption, usage tracking in system tables, and inference tables for payload logging.

- A: Development traces do not cover production payloads, and a report does not enforce a cap.
- B: Correct. Rate limits cap consumption, and inference tables record requests and responses for auditing, debugging and monitoring.
- C: Provisioned throughput guarantees capacity rather than limiting a consumer, and the embedding model is unrelated.
- D: Index sync keeps retrieval data current; it neither limits usage nor logs payloads.

</details>

