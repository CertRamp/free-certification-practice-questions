# ISTQB Certified Tester AI Testing (CT-AI) v2.0: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/istqb-ct-ai/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/istqb-ct-ai/

---

## Question 1

A system recognizes traffic signs very reliably but can do nothing else. Which type of AI is it?

- **A.** General AI
- **B.** Narrow AI
- **C.** Super AI
- **D.** A rule-based expert system

<details>
<summary>Show answer</summary>

**Answer: B.** The syllabus distinguishes narrow, general and super AI.

- A: General AI could solve many different tasks like a human.
- B: Correct. Narrow AI is specialized in a limited task; all current systems are narrow AI.
- C: Super AI would exceed human abilities in all areas and does not exist.
- D: Recognition at this quality relies on learned models, not handwritten rules.

</details>

## Question 2

A bank must be able to explain to customers why an AI model rejected their loan application. Which quality characteristic matters most?

- **A.** Efficiency
- **B.** Portability
- **C.** Explainability
- **D.** Flexibility

<details>
<summary>Show answer</summary>

**Answer: C.** AI-specific characteristics also include transparency, freedom from bias, autonomy and adaptability.

- A: Efficiency concerns resource use.
- B: Portability concerns moving between environments.
- C: Correct. Explainability means making clear how the system reached a decision.
- D: Flexibility concerns adapting to new situations.

</details>

## Question 3

A fraud model produces 40 true positives, 10 false positives, 20 false negatives and 930 true negatives. What is its precision?

- **A.** 0.67
- **B.** 0.97
- **C.** 0.73
- **D.** 0.80

<details>
<summary>Show answer</summary>

**Answer: D.** Precision measures how many positive predictions are correct; recall measures how many actual positives are found.

- A: This is recall: 40 / (40 + 20).
- B: This is accuracy: (40 + 930) / 1000.
- C: This is roughly the F1 score.
- D: Correct. Precision = TP / (TP + FP) = 40 / 50 = 0.80.

</details>

## Question 4

Only 1% of transactions are fraud. A model always predicts 'no fraud' and reaches 99% accuracy. What follows?

- **A.** Accuracy is misleading with imbalanced classes; recall and precision for the fraud class matter more
- **B.** The model is excellent
- **C.** Accuracy is always the most important metric
- **D.** The precision is 99%

<details>
<summary>Show answer</summary>

**Answer: A.** Choose metrics based on the cost of each type of error.

- A: Correct. The model finds no fraud at all; its recall is 0.
- B: It never detects fraud.
- C: The right metric depends on the use case.
- D: With no positive predictions, precision is not meaningful.

</details>

## Question 5

A data scientist tunes hyperparameters until the model performs best on the test data set. What is the problem?

- **A.** Nothing; this is what test data is for
- **B.** The test data indirectly influences the model, so measured performance is too optimistic; validation data should be used for tuning
- **C.** Hyperparameters must never be tuned
- **D.** Test data sets are always too small

<details>
<summary>Show answer</summary>

**Answer: B.** Training data is for learning, validation data for tuning and test data for final evaluation.

- A: Test data should stay independent.
- B: Correct. Test data is for the final, independent evaluation.
- C: Tuning is part of training.
- D: Size is not the core problem.

</details>

## Question 6

A company wants an LLM to answer questions about current internal policies without retraining. Which approach fits?

- **A.** Training a model from scratch
- **B.** Increasing temperature
- **C.** Retrieval-augmented generation, which retrieves relevant documents at run time
- **D.** Deleting the base model's training data

<details>
<summary>Show answer</summary>

**Answer: C.** When testing RAG, retrieval quality and faithfulness to sources also matter.

- A: This is costly and unnecessary.
- B: Temperature affects randomness, not knowledge.
- C: Correct. RAG adds current knowledge without changing model weights.
- D: This is neither possible nor useful.

</details>

## Question 7

A recommender keeps learning from user clicks in production. What does this mean for testing?

- **A.** It only needs testing once before release
- **B.** It cannot be tested
- **C.** It must be tested like a conventional system
- **D.** As an adaptive system, it needs ongoing testing and monitoring in production

<details>
<summary>Show answer</summary>

**Answer: D.** Regression tests and monitoring of metrics in production help detect degradation or manipulation.

- A: Its behavior keeps changing after release.
- B: It can be tested, but continuously.
- C: Adaptive behavior requires additional measures.
- D: Correct. Locked systems do not change after release; adaptive ones do.

</details>

## Question 8

A team deliberately tries to make a chatbot produce harmful answers, for example through clever rephrasing and role play. What is this called?

- **A.** Red teaming
- **B.** Back-to-back testing
- **C.** Load testing
- **D.** Component testing

<details>
<summary>Show answer</summary>

**Answer: A.** Red teaming is important for generative AI to find prompt injection, jailbreaks and data leakage.

- A: Correct. Red teaming looks for weaknesses and unwanted behavior like an attacker.
- B: This compares two systems with the same inputs.
- C: This checks behavior under high load.
- D: This checks individual building blocks.

</details>

## Question 9

A face recognition model performs much worse for one demographic group. What is a likely cause, and how is it tested?

- **A.** Slow hardware; a performance test reveals it
- **B.** Imbalanced training data; compare metrics separately for each group
- **C.** The model is too large
- **D.** The test data is too new

<details>
<summary>Show answer</summary>

**Answer: B.** Bias can come from sampling, historical data or labeling.

- A: Speed does not explain group-specific differences.
- B: Correct. Bias in data leads to bias in the model and shows in group comparisons.
- C: Model size is not the typical cause.
- D: Data age does not explain group differences.

</details>

## Question 10

An image classifier should still recognize a cat when the image is slightly rotated. Which test technique uses this relationship?

- **A.** A/B testing
- **B.** Load testing
- **C.** Metamorphic testing
- **D.** Back-to-back testing

<details>
<summary>Show answer</summary>

**Answer: C.** Metamorphic testing helps when no complete test oracle is available.

- A: A/B testing compares variants with real users.
- B: This concerns performance under load.
- C: Correct. Follow-up inputs are derived from a source input with a known relationship between outputs.
- D: This compares two systems.

</details>

## Question 11

A model reaches 99% accuracy on training data but only 70% on new test data. What is most likely happening?

- **A.** Underfitting
- **B.** Concept drift
- **C.** A perfectly tuned model
- **D.** Overfitting

<details>
<summary>Show answer</summary>

**Answer: D.** More diverse data, regularization or early stopping help against overfitting.

- A: Underfitting would show weak training performance too.
- B: Drift describes changes over time in production.
- C: The large gap contradicts this.
- D: Correct. The model memorized the training data and generalizes poorly.

</details>

## Question 12

A model performs well in development but much worse after deployment to production. What should deployment testing check?

- **A.** Whether production uses the same model version and the same data preprocessing as training
- **B.** Only the user interface colors
- **C.** Whether the model was good in development
- **D.** Whether the developers were on holiday

<details>
<summary>Show answer</summary>

**Answer: A.** Deployment tests also cover dependencies, interfaces, response time and resource use.

- A: Correct. Differences in version, preprocessing or environment are common causes.
- B: Colors do not explain worse model results.
- C: This is already known.
- D: This is not a technical cause.

</details>

