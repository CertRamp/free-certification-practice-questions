# AWS Certified AI Practitioner: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/aws-aif-c01/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/aws-aif-c01/

---

## Question 1

A model is trained on emails labeled as spam or not spam. Which type of machine learning is this?

- **A.** Unsupervised learning
- **B.** Supervised learning
- **C.** Reinforcement learning
- **D.** Rule-based programming

<details>
<summary>Show answer</summary>

**Answer: B.** Classification and regression are typical supervised tasks.

- A: Unsupervised learning uses unlabeled data.
- B: Correct. The model learns from labeled examples.
- C: Reinforcement learning learns from rewards.
- D: Fixed rules are not machine learning.

</details>

## Question 2

A model performs very well on training data but poorly on new data. What is the most likely problem?

- **A.** Overfitting
- **B.** Underfitting
- **C.** Too much test data
- **D.** Encryption of the data

<details>
<summary>Show answer</summary>

**Answer: A.** More diverse data, regularization or a simpler model can reduce overfitting.

- A: Correct. The model has memorized the training data and generalizes poorly.
- B: Underfitting would show poor results on training data too.
- C: Test data size does not cause this pattern.
- D: Encryption does not affect model generalization.

</details>

## Question 3

What are tokens in the context of large language models?

- **A.** Passwords for model access
- **B.** Units of text, such as words or parts of words, that the model processes
- **C.** Hardware components
- **D.** Billing invoices

<details>
<summary>Show answer</summary>

**Answer: B.** Usage and context limits are often measured in tokens.

- A: Tokens here are not credentials.
- B: Correct. Models read and generate text as tokens.
- C: Tokens are not hardware.
- D: Tokens influence cost but are not invoices.

</details>

## Question 4

A team wants more varied, creative answers from a model. Which inference parameter should it increase?

- **A.** Temperature
- **B.** The number of training epochs
- **C.** The model's storage size
- **D.** The network bandwidth

<details>
<summary>Show answer</summary>

**Answer: A.** Lower temperature makes output more focused and predictable.

- A: Correct. Higher temperature increases randomness and variety.
- B: Epochs relate to training, not inference.
- C: Storage size does not affect output variety.
- D: Bandwidth does not change answers.

</details>

## Question 5

Why can a generative AI model produce confident but incorrect statements?

- **A.** Because it always searches the internet
- **B.** Because it is encrypted
- **C.** Because it generates likely text based on patterns, not verified facts, which can lead to hallucinations
- **D.** Because it has too few users

<details>
<summary>Show answer</summary>

**Answer: C.** Grounding with RAG and human review reduce the risk.

- A: Most models do not search the internet by default.
- B: Encryption does not cause wrong answers.
- C: Correct. Hallucinations are a known limitation.
- D: Usage does not cause hallucinations.

</details>

## Question 6

A company wants a chatbot that answers from its internal documents, which change often, without retraining a model. Which approach fits?

- **A.** Retrieval-augmented generation (RAG)
- **B.** Training a model from scratch
- **C.** Fine-tuning every day
- **D.** Using a larger GPU

<details>
<summary>Show answer</summary>

**Answer: A.** Amazon Bedrock Knowledge Bases provide managed RAG.

- A: Correct. RAG retrieves current documents at query time to ground answers.
- B: This is costly and slow.
- C: Frequent fine-tuning is expensive and still lags behind changes.
- D: Hardware does not add company knowledge.

</details>

## Question 7

Which AWS service gives access to foundation models from several providers through a single API?

- **A.** AWS Snowball
- **B.** Amazon EC2 Auto Scaling
- **C.** Amazon Bedrock
- **D.** Amazon Route 53

<details>
<summary>Show answer</summary>

**Answer: C.** Amazon SageMaker is used to build, train and deploy your own models.

- A: Snowball moves data physically.
- B: Auto Scaling adjusts instance capacity.
- C: Correct. Bedrock offers managed access to multiple foundation models.
- D: Route 53 is a DNS service.

</details>

## Question 8

Answers from a model are good but too long and not in the required format. What should be tried first?

- **A.** Fine-tune the model
- **B.** Switch to a different AWS Region
- **C.** Improve the prompt with clear format and length instructions and an example
- **D.** Add more storage

<details>
<summary>Show answer</summary>

**Answer: C.** Move to RAG or fine-tuning only if prompting is not enough.

- A: Fine-tuning is more expensive than adjusting the prompt.
- B: The Region does not change output format.
- C: Correct. Prompt engineering is the cheapest first step.
- D: Storage does not affect output.

</details>

## Question 9

A hiring model selects candidates from one group much more often than others with similar qualifications. Which responsible AI concern is this?

- **A.** Latency
- **B.** Bias and fairness
- **C.** Storage cost
- **D.** Availability

<details>
<summary>Show answer</summary>

**Answer: B.** Diverse training data, fairness metrics and human review help address bias.

- A: Speed is not the issue.
- B: Correct. The model treats similar candidates differently based on group.
- C: Cost is unrelated.
- D: The system is available; the outputs are unfair.

</details>

## Question 10

Why is explainability important for AI systems that make decisions about people?

- **A.** It makes the model faster
- **B.** It removes the need for testing
- **C.** It lowers storage costs
- **D.** It helps people understand and challenge how decisions are made

<details>
<summary>Show answer</summary>

**Answer: D.** Amazon SageMaker Clarify can help detect bias and explain model predictions.

- A: Explainability does not speed up models.
- B: Testing is still needed.
- C: Explainability is unrelated to storage.
- D: Correct. Explainability supports trust, accountability and compliance.

</details>

## Question 11

A company must block a generative AI application from returning harmful content or personal data. Which feature fits on Amazon Bedrock?

- **A.** AWS Snowball
- **B.** AWS Budgets
- **C.** Amazon CloudFront
- **D.** Amazon Bedrock Guardrails

<details>
<summary>Show answer</summary>

**Answer: D.** Guardrails work alongside IAM, encryption and logging.

- A: Snowball transfers data physically.
- B: Budgets track spending.
- C: CloudFront delivers content.
- D: Correct. Guardrails filter harmful content and can mask sensitive information.

</details>

## Question 12

Who is responsible for controlling which users can call a foundation model in a company's AWS account?

- **A.** AWS alone
- **B.** The model provider
- **C.** Nobody
- **D.** The customer, using IAM policies

<details>
<summary>Show answer</summary>

**Answer: D.** Apply least privilege and log model invocations for audit.

- A: AWS secures the service; the customer controls access in its account.
- B: Model providers do not manage the customer's IAM.
- C: Access must be controlled.
- D: Correct. Under shared responsibility, customers manage access to their resources.

</details>

