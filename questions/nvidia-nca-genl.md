# NVIDIA-Certified Associate: Generative AI LLMs: free practice questions

15 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/nvidia-nca-genl/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/nvidia-nca-genl/

---

## Question 1

The paper "Attention Is All You Need" introduced the transformer architecture. What did the transformer replace in earlier sequence-to-sequence models?

- **A.** Attention mechanisms, which it replaced with recurrence
- **B.** Tokenisation, which it replaced with character-level input
- **C.** Recurrent and convolutional layers, which it replaced with attention
- **D.** Backpropagation, which it replaced with reinforcement learning

<details>
<summary>Show answer</summary>

**Answer: C.** Because self-attention relates every token to every other token directly, transformers process a sequence in parallel instead of step by step. This made much larger training runs practical and is the basis of today's LLMs.

- A: It is the other way round: the transformer keeps attention and removes recurrence.
- B: The transformer still works on tokens; the paper is about the network architecture, not the input encoding.
- C: Correct. The transformer relies solely on attention mechanisms and dispenses with recurrence and convolutions entirely.
- D: Transformers are trained with backpropagation and gradient descent like other neural networks.

</details>

## Question 2

A team embedded its document collection with embedding model X. To save cost, a developer embeds user queries with a different, smaller embedding model Y. Retrieval quality collapses. What is the most likely cause?

- **A.** The vector database cannot store vectors created on a GPU
- **B.** The LLM's context window is too small
- **C.** The documents should have been tokenised with a stemmer first
- **D.** Query and document vectors come from different embedding spaces, so similarity scores are not meaningful

<details>
<summary>Show answer</summary>

**Answer: D.** Each embedding model learns its own vector space, and often its own dimensionality. Comparing a query vector from one model with document vectors from another gives meaningless distances, so the same model must be used for indexing and querying.

- A: Vectors are just arrays of numbers; where they were computed does not matter.
- B: The problem occurs before the LLM is called: the wrong chunks are retrieved.
- C: Embedding models use their own tokenisers; stemming is not required and would not explain the collapse.
- D: Correct. Similarity search only works when queries and documents are embedded by the same model (or models trained to share a space).

</details>

## Question 3

You want an LLM to classify support tickets into three categories and return the label in a fixed format. You cannot change the model's weights. Which prompting technique most directly shows the model the expected behaviour?

- **A.** Zero-shot prompting with only the ticket text
- **B.** Few-shot prompting with several example tickets and their correct labels
- **C.** Raising the temperature to make the output more varied
- **D.** LoRA fine-tuning on the ticket history

<details>
<summary>Show answer</summary>

**Answer: B.** Few-shot prompting lets the model learn the task from examples inside the prompt. It is usually the first step before considering parameter-efficient tuning or full fine-tuning.

- A: Zero-shot gives no examples of the expected output, so format and labels are more likely to drift.
- B: Correct. A few worked examples in the prompt show the model the categories and the output format without any training.
- C: Higher temperature increases randomness, which works against a fixed label format.
- D: LoRA changes (adds) trainable weights, which the requirement rules out.

</details>

## Question 4

An internal assistant must answer questions about company policies that change every week, and each answer must point to the policy document it came from. Which approach fits best?

- **A.** Retrieval-augmented generation over an indexed copy of the policy documents
- **B.** Full fine-tuning of the LLM on the policies every week
- **C.** A longer system prompt telling the model to be accurate
- **D.** Lowering the temperature to zero

<details>
<summary>Show answer</summary>

**Answer: A.** RAG grounds answers in retrieved content, reduces hallucinations and lets the application show its sources. New documents only need to be embedded and added to the index.

- A: Correct. RAG retrieves the current documents at query time, so updates take effect without retraining and the sources can be cited.
- B: Weekly retraining is slow and expensive, and a fine-tuned model still cannot reliably cite which document an answer came from.
- C: Instructions alone do not give the model knowledge it does not have.
- D: Deterministic decoding makes output repeatable but does not add current facts.

</details>

## Question 5

You have a small labelled dataset and want a reliable estimate of how two classifiers will perform on unseen data. What does k-fold cross-validation give you?

- **A.** A larger dataset, because each record is duplicated k times
- **B.** An average score across k train/validation splits, so every record is used for validation exactly once
- **C.** A guarantee that the model will not overfit
- **D.** The optimal learning rate for each model

<details>
<summary>Show answer</summary>

**Answer: B.** Averaging over k folds gives a more stable performance estimate than one train/test split, which matters most with small datasets. It is a standard way to compare models fairly.

- A: Cross-validation does not create new data; it re-uses the existing data in different splits.
- B: Correct. The data is split into k folds; each fold serves once as the validation set while the others are used for training.
- C: Cross-validation helps detect overfitting; it does not prevent it.
- D: It can be used inside hyperparameter search, but by itself it only estimates performance.

</details>

## Question 6

A regression model predicting GPU inference latency has an R² of 0.82 on the test set. What does this mean?

- **A.** 82% of predictions are exactly correct
- **B.** The model explains about 82% of the variance in latency
- **C.** The mean squared error is 0.18
- **D.** The model is 82% likely to generalise

<details>
<summary>Show answer</summary>

**Answer: B.** R² compares the model's errors with those of simply predicting the mean. A value of 1 is a perfect fit, 0 is no better than the mean, and it can be negative for a model that is worse than the mean.

- A: R² is not an accuracy rate; regression predictions are rarely exactly correct.
- B: Correct. R² (the coefficient of determination) is the proportion of variance in the target explained by the model.
- C: R² is relative to the variance of the target; it cannot be converted to MSE without knowing that variance.
- D: R² describes fit on the evaluated data, not a probability of generalisation.

</details>

## Question 7

You plot training and validation loss per epoch for a fine-tuning run. Training loss keeps falling, but validation loss starts rising after epoch 3. What does this trend indicate?

- **A.** The learning rate is too low
- **B.** The model is underfitting
- **C.** The validation set is too large
- **D.** The model has started to overfit the training data

<details>
<summary>Show answer</summary>

**Answer: D.** Plotting both curves is the quickest way to spot overfitting. Typical responses are early stopping at the best validation checkpoint, more or more varied data, or stronger regularisation.

- A: A too-low learning rate typically makes both losses fall slowly, not diverge.
- B: Underfitting shows as high training loss; here the training loss keeps improving.
- C: A larger validation set gives a more reliable estimate; it does not cause loss to rise.
- D: Correct. Diverging curves mean the model is memorising training data instead of generalising.

</details>

## Question 8

Why do most LLMs use subword tokenisation (for example byte-pair encoding) rather than a fixed vocabulary of whole words?

- **A.** It guarantees that every word becomes exactly one token
- **B.** It removes the need for an embedding layer
- **C.** Rare or unseen words can be represented from smaller known pieces, keeping the vocabulary a manageable size
- **D.** It makes token counts identical across all languages

<details>
<summary>Show answer</summary>

**Answer: C.** Subword tokenisers balance vocabulary size against sequence length. Because token counts drive context limits and cost, the tokeniser matters when you prepare datasets and estimate training or inference budgets.

- A: The opposite: rare words are split into several subword tokens.
- B: Tokens are still mapped to embedding vectors; subword tokenisation only changes what a token is.
- C: Correct. Subword vocabularies avoid out-of-vocabulary failures while keeping common words as single tokens.
- D: Token counts vary considerably between languages and scripts with the same tokeniser.

</details>

## Question 9

In reinforcement learning from human feedback (RLHF), what data do human annotators typically provide to train the reward model?

- **A.** Rankings or pairwise comparisons of several model responses to the same prompt
- **B.** The model's weights adjusted by hand
- **C.** Tokenised pretraining text scraped from the web
- **D.** Labelled validation loss curves

<details>
<summary>Show answer</summary>

**Answer: A.** RLHF trains a reward model on human preferences and then optimises the LLM against it with reinforcement learning, commonly PPO with a KL penalty that keeps it close to the original model. Collecting this data involves human subjects, which raises consent and quality considerations.

- A: Correct. Relative judgements are more consistent between annotators than absolute scores and are turned into a scalar reward.
- B: Humans never edit weights directly; the reward model and the RL step do the learning.
- C: That is pretraining data, not human preference data.
- D: Loss curves are training diagnostics, not feedback on response quality.

</details>

## Question 10

Your team must adapt a large pretrained LLM to a specialist domain on limited GPU memory and wants no extra inference latency after deployment. Which approach fits best?

- **A.** Full fine-tuning of all weights with the Adam optimiser
- **B.** Training a new model from scratch on the domain data
- **C.** Adding adapter layers that run in sequence at inference
- **D.** LoRA, which freezes the pretrained weights and trains small low-rank matrices

<details>
<summary>Show answer</summary>

**Answer: D.** LoRA is a parameter-efficient fine-tuning (PEFT) method. Its paper reports about 10,000 times fewer trainable parameters and about three times less GPU memory than full fine-tuning of GPT-3 175B, with no additional inference latency.

- A: Updating every weight needs the most GPU memory, because gradients and optimiser states are kept for all parameters.
- B: Pretraining from scratch needs far more data and compute than adaptation.
- C: Classic adapter layers add computation to the forward pass, which adds inference latency.
- D: Correct. LoRA trains a tiny fraction of the parameters, and the learned matrices can be merged into the weights so inference is no slower.

</details>

## Question 11

A team must serve a PyTorch model, an ONNX model and a TensorRT-LLM engine from one inference service, exposed over HTTP and gRPC. Which NVIDIA component is designed for this?

- **A.** RAPIDS cuDF
- **B.** Triton Inference Server
- **C.** NeMo Guardrails
- **D.** spaCy

<details>
<summary>Show answer</summary>

**Answer: B.** Triton loads models from a model repository and supports backends such as PyTorch, ONNX Runtime, TensorRT, TensorRT-LLM and Python. One server can host many models behind standard HTTP and gRPC APIs.

- A: cuDF is a GPU DataFrame library for data processing, not a model server.
- B: Correct. Triton serves models from a model repository through multiple framework backends and exposes HTTP and gRPC endpoints.
- C: NeMo Guardrails adds safety and topic controls to LLM applications; it does not host models.
- D: spaCy is a Python NLP library, not an inference server.

</details>

## Question 12

A model's weights fit comfortably in GPU memory, but the service runs out of memory when many users send long conversations at the same time. Which part of LLM inference grows with batch size and sequence length and most likely explains this?

- **A.** The tokeniser vocabulary
- **B.** The model weights
- **C.** The key-value (KV) cache
- **D.** The softmax output of the final token only

<details>
<summary>Show answer</summary>

**Answer: C.** KV caching avoids recomputing attention for earlier tokens during decoding, but the cache scales with layers, hidden size, batch size and sequence length. Capacity planning must include it, not just the weights.

- A: The vocabulary is fixed in size and does not grow with traffic.
- B: Weights are loaded once and shared across requests; their size does not depend on the number of users.
- C: Correct. The keys and values of previous tokens are cached for every layer and every sequence, so memory grows with batch size and context length.
- D: A single output distribution per step is small compared with the cached attention state.

</details>

## Question 13

The weights of a 7-billion-parameter model need about 14 GB of GPU memory in FP16. Roughly how much memory do the weights need after quantisation to 8-bit integers (ignoring KV cache and runtime overhead)?

- **A.** About 28 GB
- **B.** About 14 GB
- **C.** About 1.75 GB
- **D.** About 7 GB

<details>
<summary>Show answer</summary>

**Answer: D.** Weight memory is roughly parameters × bytes per parameter: FP16 uses 2 bytes, INT8 uses 1. Quantisation lets larger models fit on the same hardware, usually with a small accuracy trade-off that should be measured.

- A: That would be 4 bytes per parameter (FP32), which is larger, not smaller.
- B: That is the FP16 size; quantisation reduces the bytes per parameter.
- C: That would correspond to 2 bits per parameter, not 8.
- D: Correct. 8 bits is 1 byte per parameter, so 7 billion parameters need about 7 GB, half the FP16 size.

</details>

## Question 14

Before indexing documents for a RAG system, you want to extract organisation and place names from the text with a lightweight, traditional NLP pipeline in Python. Which package is designed for this?

- **A.** spaCy, using its named entity recognition component
- **B.** NumPy
- **C.** Matplotlib
- **D.** A vector database such as Milvus

<details>
<summary>Show answer</summary>

**Answer: A.** Traditional NLP tools such as spaCy are still useful in LLM pipelines, for example to extract metadata, clean text or split sentences before chunking and embedding.

- A: Correct. spaCy pipelines include tokenisation, part-of-speech tagging and named entity recognition.
- B: NumPy provides numerical arrays and maths, not language processing.
- C: Matplotlib creates charts and plots; it does not analyse text.
- D: A vector database stores and searches embeddings; it does not extract entities from text.

</details>

## Question 15

A customer-service chatbot must refuse off-topic requests and check its responses before they reach the user, without retraining the underlying LLM. Which NVIDIA technology is designed for this?

- **A.** TensorRT-LLM
- **B.** RAPIDS cuML
- **C.** NeMo Guardrails
- **D.** Triton Inference Server

<details>
<summary>Show answer</summary>

**Answer: C.** Guardrails sit between the user, the application and the LLM, so policies can be changed without retraining the model. They complement other trustworthy AI measures such as bias evaluation, privacy controls and human oversight.

- A: TensorRT-LLM optimises inference performance; it does not enforce conversation policies.
- B: cuML provides GPU-accelerated classical machine learning algorithms, not chatbot safety controls.
- C: Correct. NeMo Guardrails adds programmable rails, such as input, output, dialog and topical rails, around an LLM application.
- D: Triton serves models efficiently but does not decide which topics a chatbot may discuss.

</details>

