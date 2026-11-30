# AWS Certified Machine Learning Engineer: Associate: free practice questions

15 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/aws-mla-c02/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/aws-mla-c02/

---

## Question 1

A team stores several terabytes of training data in Amazon S3 as CSV files with 300 columns. Most Amazon Athena queries and processing jobs read only 10–15 columns and filter on a few of them. Which change best reduces the amount of data scanned?

- **A.** Convert the files to JSON Lines
- **B.** Combine all CSV files into one large file
- **C.** Convert the data to Apache Parquet
- **D.** Compress the CSV files with gzip

<details>
<summary>Show answer</summary>

**Answer: C.** The exam guide asks you to choose data formats such as Parquet, JSON, CSV and ORC based on access patterns. When queries touch a few columns of wide tables, a columnar format like Parquet or ORC is the standard choice.

- A: JSON is a row-based text format. Every record still has to be read in full, and the field names repeated in each record add size.
- B: File consolidation can reduce overhead from many small files, but a single CSV file is still row-based and is scanned in full.
- C: Correct. Parquet is a columnar format with per-column compression, and block statistics allow engines such as Athena to skip data they do not need.
- D: Compression reduces storage, but a gzip CSV file still has to be decompressed and read row by row, including the unused columns.

</details>

## Question 2

A fraud model needs the latest customer features at inference time with low latency, and the data science team needs the full feature history to build training datasets. The team wants one managed service for both. What should you use?

- **A.** Amazon SageMaker Feature Store with both the online store and the offline store enabled
- **B.** Amazon SageMaker Feature Store with only the offline store enabled
- **C.** AWS Glue DataBrew recipes
- **D.** An Amazon S3 bucket queried with Amazon Athena at inference time

<details>
<summary>Show answer</summary>

**Answer: A.** Feature Store has two stores for two jobs: online for low-latency lookup of the latest values, offline for history used in training and batch inference. Ingesting into one feature group with both stores enabled helps keep training and serving features consistent.

- A: Correct. The online store serves the latest record for real-time lookup, the offline store keeps the full history in Amazon S3 for training, and by default each ingested record is written to both stores.
- B: The offline store is for cases where sub-second reads are not needed, such as training and batch inference. It does not meet the low-latency requirement.
- C: DataBrew prepares and cleans data. It does not serve features to models at inference time.
- D: Athena queries on S3 are not designed for low-latency lookups during real-time inference.

</details>

## Question 3

You are building an Amazon Bedrock knowledge base over long technical manuals. Retrieval must match on small, precise passages, but the model should then receive the wider surrounding section as context. Which chunking strategy fits best?

- **A.** No chunking
- **B.** Fixed-size chunking with a large overlap
- **C.** Default chunking
- **D.** Hierarchical chunking

<details>
<summary>Show answer</summary>

**Answer: D.** Preparing documents for RAG, including chunking strategies, is a named skill in the exam guide. Hierarchical chunking separates the unit used for matching (child) from the unit passed to the model (parent).

- A: Each document becomes a single chunk, so retrieval cannot match precise passages within long manuals.
- B: Overlap reduces the risk of cutting information at chunk boundaries, but every chunk is still one size, so you trade precision against context.
- C: Default chunking splits text into chunks of roughly 300 tokens. It does not return a larger parent section after matching.
- D: Correct. Hierarchical chunking creates parent and child chunks. Retrieval matches the small child chunks and replaces them with their parent chunks to give the model more context.

</details>

## Question 4

Before training a loan approval model, you must check whether one age group is heavily under-represented in the training data compared with another. No model exists yet. Which approach is most appropriate?

- **A.** Calculate SHAP values with SageMaker Clarify
- **B.** Run a SageMaker Clarify pre-training bias analysis and review the Class Imbalance (CI) metric for the age facet
- **C.** Deploy the model and compare predictions by age group
- **D.** Run AWS Glue Data Quality rules for completeness

<details>
<summary>Show answer</summary>

**Answer: B.** Clarify's pre-training metrics are model-agnostic and run on the data alone. A CI value near −1 or 1 signals strong imbalance between facets, which you may want to fix by rebalancing the sample before training.

- A: SHAP values explain how features influence a trained model's predictions, so they require a model.
- B: Correct. Pre-training bias metrics are computed on the raw dataset, and CI measures whether one facet has fewer samples than another.
- C: This measures post-training bias and requires a trained model, which does not exist yet.
- D: Completeness checks find missing values. They do not measure the representation of one group relative to another.

</details>

## Question 5

An insurer receives thousands of scanned claim forms each day and needs to extract form fields and tables into a structured format. The team has no labelled data and wants the least development effort. What should you use?

- **A.** Amazon Textract
- **B.** Amazon Comprehend
- **C.** Amazon Rekognition
- **D.** A custom computer vision model trained with SageMaker AI

<details>
<summary>Show answer</summary>

**Answer: A.** The exam guide expects you to apply AWS AI services to specific business problems and to weigh managed services against custom models. When a managed service already does the job, it is usually the lowest-effort answer.

- A: Correct. Textract is a managed AI service that detects typed and handwritten text and extracts forms and tables from documents, without training a model.
- B: Comprehend analyses text, for example for entities or sentiment. It does not extract form fields and tables from scanned images.
- C: Rekognition analyses images and video, such as objects and faces. It is not designed for structured document extraction.
- D: This is possible but requires labelled data and much more effort than a managed service built for the task.

</details>

## Question 6

A training job runs for about 10 hours each week. It is not time-critical and the team wants to reduce training cost significantly. The training script can save its state. What should you configure?

- **A.** A larger instance type so the job finishes sooner
- **B.** A real-time endpoint that stays running between training runs
- **C.** Managed spot training with checkpointing to Amazon S3
- **D.** Managed spot training without checkpointing and with MaxWaitTimeInSeconds equal to MaxRuntimeInSeconds

<details>
<summary>Show answer</summary>

**Answer: C.** Spot training trades guaranteed capacity for lower cost, which suits jobs that are not time-critical. Managed spot training does not fall back to on-demand instances, so checkpointing and a sensible wait time are essential.

- A: A larger instance may shorten the job, but it does not necessarily reduce cost, and it ignores the cheapest compute option available.
- B: Endpoints serve inference. Keeping one running adds cost and does not train the model.
- C: Correct. Managed spot training uses Spot capacity, which AWS says can cut training costs by up to 90% compared with on-demand. Checkpoints let an interrupted job resume instead of restarting.
- D: Without checkpoints, every Spot interruption restarts the 10-hour job from the beginning, and a wait time equal to the runtime leaves no time to wait for Spot capacity or to recover from interruptions.

</details>

## Question 7

During training, the training loss keeps falling, but after epoch 12 the validation loss starts to rise steadily. What is happening, and what is a suitable response?

- **A.** The model is underfitting; add more epochs
- **B.** The model is overfitting; use early stopping or add regularisation
- **C.** The learning rate is too low; increase it sharply
- **D.** The validation set is too large; remove most of it

<details>
<summary>Show answer</summary>

**Answer: B.** Preventing overfitting and underfitting is a named skill, and early stopping is listed as a training time reduction technique. Watch the gap between training and validation metrics, not the training loss alone.

- A: Underfitting shows as high loss on both training and validation data. More epochs would make the observed problem worse.
- B: Correct. A falling training loss with a rising validation loss means the model is memorising the training data. Early stopping, regularisation, dropout or more data help.
- C: A learning rate that is too low slows both losses down. It does not explain diverging training and validation losses.
- D: Shrinking the validation set only hides the problem and makes the evaluation less reliable.

</details>

## Question 8

A team wants to compare two foundation models on 500 of its own prompts, scoring each response for quality with explanations. It does not have reference answers and cannot staff a human review team. Which approach fits best?

- **A.** Calculate ROUGE scores
- **B.** Amazon Bedrock model evaluation jobs with a human work team
- **C.** Compare the CloudWatch invocation latency of both models
- **D.** Amazon Bedrock model evaluation jobs that use a model as a judge, one for each model

<details>
<summary>Show answer</summary>

**Answer: D.** The exam guide names LLM-as-a-judge frameworks, human-in-the-loop evaluation and NLP metrics such as BLEU and ROUGE. Pick the method that fits what you have: references, reviewers or neither.

- A: ROUGE compares generated text with reference text. Without reference answers it cannot be calculated.
- B: Human evaluation is valuable, but the team cannot staff reviewers.
- C: Latency is a useful operational metric, but it says nothing about response quality.
- D: Correct. In LLM-as-a-judge evaluation, an evaluator model scores each prompt and response pair against the selected metrics and explains its scores. Each job evaluates one generator model, so you run one job per model and compare the results.

</details>

## Question 9

A model processes uploaded audio files of up to 500 MB. Each request takes 10–20 minutes, requests arrive irregularly with long idle periods, and users can wait for the result. Which SageMaker AI inference option fits best?

- **A.** Asynchronous inference
- **B.** Real-time inference
- **C.** Serverless inference
- **D.** Batch transform scheduled once a month

<details>
<summary>Show answer</summary>

**Answer: A.** Choosing between real-time, serverless, asynchronous and batch inference is a core deployment decision. Large payloads, long processing and near-real-time expectations point to asynchronous inference.

- A: Correct. Asynchronous inference queues requests, supports payloads up to 1 GB stored in Amazon S3 and processing times up to one hour, and can scale to zero instances when idle.
- B: Real-time endpoints are designed for low-latency, interactive requests, not for large payloads that take many minutes to process.
- C: Serverless inference suits intermittent traffic with small, quick requests. It is not designed for 500 MB payloads and 20-minute processing.
- D: Batch transform processes whole datasets offline. A monthly schedule would leave users waiting far too long.

</details>

## Question 10

A team fine-tuned a Llama 3.1 model outside AWS and wants to call it through the same Amazon Bedrock APIs it uses for other models, without managing inference instances. What should it do?

- **A.** Upload the model to an Amazon Bedrock knowledge base
- **B.** Package the model as a Bedrock agent action group
- **C.** Store the weights in Hugging Face format (including .safetensors files) in Amazon S3 and create an Amazon Bedrock Custom Model Import job
- **D.** Convert the model with SageMaker Neo and deploy it to an edge device

<details>
<summary>Show answer</summary>

**Answer: C.** The exam guide names Amazon Bedrock Custom Model Import for deploying models built outside AWS. Check the supported architectures and file requirements, and remember that SageMaker AI is the alternative when you need full control of hosting.

- A: Knowledge bases store and retrieve documents for RAG. They do not host models.
- B: Action groups define the actions an agent can call. They do not host a foundation model.
- C: Correct. Custom Model Import imports supported architectures such as Llama from Amazon S3 and lets you invoke the model with InvokeModel, with on-demand throughput.
- D: Neo optimises models for edge targets. That does not make the model callable through Amazon Bedrock.

</details>

## Question 11

A travel booking agent runs on Amazon Bedrock AgentCore. It must remember the context within a conversation and also recall user preferences, such as a preferred seat, in later sessions, without the team building its own storage layer. What should you use?

- **A.** A larger context window on the model
- **B.** AgentCore Memory with short-term and long-term memory
- **C.** Amazon Bedrock Prompt Management
- **D.** CloudWatch Logs Insights queries on past conversations

<details>
<summary>Show answer</summary>

**Answer: B.** Implementing agent state management systems is a new skill in MLA-C02. AgentCore Memory provides managed short-term and long-term memory, so agents are not stateless between interactions.

- A: A larger context window helps within one request, but it does not persist preferences across separate sessions.
- B: Correct. Short-term memory keeps turn-by-turn context within a session, and long-term memory extracts and stores insights such as user preferences across sessions.
- C: Prompt Management stores and versions prompts. It does not keep per-user conversation state.
- D: Logs support troubleshooting and analysis. They are not a memory store the agent uses at runtime.

</details>

## Question 12

A SageMaker AI pipeline retrains a model weekly. A reviewer must sign off each new model version before deployment, and the decision must be recorded for audits. Deployment should then start automatically. Which design fits best?

- **A.** Deploy every new model to production and roll back if complaints arrive
- **B.** Email the model artefact location to the reviewer and deploy manually after a reply
- **C.** Store each model in a new S3 prefix and let the reviewer rename the folder
- **D.** Register each version in SageMaker Model Registry with the status PendingManualApproval, and let a change to Approved start the CI/CD deployment

<details>
<summary>Show answer</summary>

**Answer: D.** The exam guide lists managing model versions for repeatability and audits, for example with SageMaker Model Registry. The approval status becomes the gate between training and deployment.

- A: This skips the required sign-off and leaves no approval record.
- B: This is manual, error-prone and leaves no structured record linked to the model version.
- C: S3 prefixes do not provide versioned approval status or deployment integration.
- D: Correct. Model Registry tracks versions with an approval status, and with a SageMaker AI project template, approving a version initiates CI/CD deployment.

</details>

## Question 13

You want to send 10% of live traffic to a new model version on an existing SageMaker AI real-time endpoint, compare it with the current model, and then gradually shift traffic without redeploying the endpoint. What should you do?

- **A.** Add the new model as a second production variant with a lower weight, compare per-variant metrics, then adjust weights with UpdateEndpointWeightsAndCapacities
- **B.** Deploy the new model to a separate endpoint and switch DNS once a week
- **C.** Run both models in a batch transform job each night
- **D.** Set TargetVariant on every request to the new model

<details>
<summary>Show answer</summary>

**Answer: A.** Monitoring model performance in production with A/B testing is a named skill. Weighted production variants give you a controlled split, and per-variant CloudWatch metrics show how each version behaves.

- A: Correct. Production variant weights control the traffic split, and UpdateEndpointWeightsAndCapacities changes them without updating the endpoint.
- B: This creates an all-or-nothing switch and gives no controlled, weighted split on one endpoint.
- C: Batch transform does not test the model on live traffic.
- D: TargetVariant forces each request to one variant. Setting it on every request would send all traffic to the new model, not 10%.

</details>

## Question 14

A small CPU-based model behind an internal tool receives a few hundred requests per day, mostly during office hours, and is idle overnight and at weekends. An always-on ml.m5.large endpoint is costing more than the tool is worth. Occasional cold-start latency is acceptable. What should you do?

- **A.** Move the model to a GPU instance
- **B.** Deploy the model with SageMaker Serverless Inference
- **C.** Add a second instance to the existing endpoint for availability
- **D.** Use Provisioned Concurrency for 24 hours a day

<details>
<summary>Show answer</summary>

**Answer: B.** Matching capacity to the traffic pattern is a core cost skill. Intermittent, unpredictable traffic with tolerance for cold starts points to serverless inference; predictable bursts may justify Provisioned Concurrency.

- A: A GPU instance costs more and the CPU-based model does not need it.
- B: Correct. Serverless Inference is pay-per-use, scales the endpoint down to zero when there are no requests and suits intermittent traffic where cold starts are acceptable.
- C: This doubles the cost of an endpoint that is already underused.
- D: Provisioned Concurrency keeps capacity warm and is billed for it, which removes most of the saving for a mostly idle endpoint.

</details>

## Question 15

A customer support assistant built on Amazon Bedrock must never show email addresses or phone numbers in its responses. Responses should still be returned, with the personal data replaced by a placeholder. What should you configure?

- **A.** A denied topic for personal data in Amazon Bedrock Guardrails
- **B.** Encrypt the model invocation logs with an AWS KMS key
- **C.** An Amazon Bedrock guardrail with a sensitive information filter that masks EMAIL and PHONE in outputs
- **D.** An IAM policy that denies bedrock:InvokeModel for responses containing PII

<details>
<summary>Show answer</summary>

**Answer: C.** The exam guide names Amazon Bedrock Guardrails for safeguards and sensitive data protection. Choose mask when the response should still be delivered, and block when any detection should stop the response.

- A: Denied topics block whole subjects of conversation. They do not replace individual pieces of personal data inside an otherwise valid response.
- B: Encryption protects stored logs. It does not change what the model returns to the user.
- C: Correct. Sensitive information filters can block or mask PII. Masking replaces the detected value with its type, such as {EMAIL}, and can be set separately for inputs and outputs.
- D: IAM controls who may call an API. It cannot inspect or alter the content of a model response.

</details>

