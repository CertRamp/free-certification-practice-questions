# Google Cloud Certified Professional Agentic Architect: free practice questions

30 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/google-cloud-agentic-architect/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/google-cloud-agentic-architect/

---

## Question 1

A finance team without developers wants to create its own agent in the Gemini Enterprise web app. The agent should run a recurring multi-step process, pull data through connectors that administrators have approved, and wait for a manager's approval before the final step. What should the team use?

- **A.** A custom ADK agent written by contractors and deployed to Google Kubernetes Engine
- **B.** A fine-tuned model from Model Garden
- **C.** Workflow Builder in Gemini Enterprise (formerly Agent Designer)
- **D.** A Vector Search index

<details>
<summary>Show answer</summary>

**Answer: C.** When business users need to build their own agents, start with the low-code tools. Workflow Builder combines AI steps with human approvals and recurring schedules, while administrator policies limit which connectors and tools those agents can use.

- A: This works technically, but it depends on outside developers and cluster operations, which the team wants to avoid.
- B: Fine-tuning changes model behaviour; it does not provide scheduling, connectors or approval steps.
- C: Correct. Workflow Builder is the no-code, low-code way to build chat agents and workflows in the Gemini Enterprise web app, with recurring schedules, steps that combine AI automation with human intervention, and connectors governed by administrative policies.
- D: Vector Search stores and queries embeddings; it is a building block, not an agent-building tool.

</details>

## Question 2

A product manager prototyped an agent in Agent Studio on Gemini Enterprise Agent Platform. Developers now want to continue the work in their own editor, under version control, and add custom logic. What is the most efficient next step?

- **A.** Use Get code in Agent Studio and continue from the generated code
- **B.** Rebuild the agent from scratch with the same instructions copied by hand
- **C.** Upload the prototype's instructions as a reference file to a new agent
- **D.** Deploy the prototype as an A2A asset and edit it in Agent Registry

<details>
<summary>Show answer</summary>

**Answer: A.** Low-code and code-first tools are meant to work together. Prototype quickly in a visual tool, then export the generated code when the agent needs custom logic, testing and a normal development workflow.

- A: Correct. Agent Studio can generate the agent's Python code so developers can carry the prototype into their own tooling.
- B: This throws away work that Agent Studio can export directly.
- C: Reference files ground an agent with knowledge; they do not turn a prototype into code.
- D: Deploying makes the agent available to callers, but Agent Registry is a catalogue, not a code editor.

</details>

## Question 3

A customer service agent in CX Agent Studio handles open-ended questions well. Compliance now requires that identity verification always collects the account number first, validates it, and only then asks for the PIN, with no deviation. The rest of the conversation should stay flexible. What is the recommended design?

- **A.** Describe the required verification order step by step in the agent's instructions and add few-shot examples of correct conversations
- **B.** Move all routing into a Dialogflow CX flow that classifies every user intent
- **C.** Use a flow-based agent for the greeting and other canned responses
- **D.** Import a flow-based agent for verification, called by the CX Agent Studio agent, with input and output variable mappings

<details>
<summary>Show answer</summary>

**Answer: D.** Combine generative and state-based behaviour: the agent routes and converses, and a flow runs a strict sequence until it ends and hands control back. Treat the flow as a black box and pass data in and out through explicit variable mappings, because session parameters are global by default.

- A: Better instructions make the order more likely, but an LLM following instructions is not deterministic, which the compliance rule requires.
- B: The guidance is to let the LLM-based agent handle intent classification and routing, and to use flows only for self-contained deterministic logic.
- C: Canned responses are better handled with agent callbacks; this leaves the verification order unenforced.
- D: Correct. Flow-based agents suit highly deterministic logic such as sequential data collection, validation and authentication, while the CX Agent Studio agent stays the routing layer.

</details>

## Question 4

Employees should be able to search a third-party document system from Gemini Enterprise. The data owner does not allow the content to be copied into the Gemini Enterprise index, and the team accepts that search quality may be somewhat lower as a result. The connector supports both methods. Which one should you choose?

- **A.** Data ingestion with a daily full sync
- **B.** Federated search, which retrieves results directly from the source at query time
- **C.** Export the documents to Cloud Storage on a schedule and ingest them into a Gemini Enterprise data store
- **D.** Store the documents in Agent Platform Memory Bank

<details>
<summary>Show answer</summary>

**Answer: B.** Gemini Enterprise connectors either ingest (index) data, which usually improves search quality but uses storage and sync time, or federate queries to the source. With federation, the query string is sent to the enabled third-party backends, which is worth noting in a privacy review.

- A: Ingestion copies the data into the Gemini Enterprise index, which the data owner does not allow.
- B: Correct. Federation does not copy data into the index, so there is no storage to plan for, at the cost of possibly lower search quality.
- C: This still copies the content into Google Cloud and into the index, so it breaks the same rule.
- D: Memory Bank keeps facts extracted from user conversations; it is not a connector to enterprise content.

</details>

## Question 5

Developers connect their coding agents to Google Cloud remote MCP servers so the agents can inspect project resources. Security requires that, in this project, no MCP tool that creates, modifies or deletes resources can be called, while read-only tools keep working. What should you configure?

- **A.** Remove the MCP Tool User role from all developers
- **B.** An IAM deny policy on MCP tool calls with a condition that matches tools that are not read-only
- **C.** An instruction in each coding agent's rules file telling it never to create, modify or delete resources
- **D.** A Model Armor template on the agent's prompts

<details>
<summary>Show answer</summary>

**Answer: B.** Calling a Google Cloud MCP tool needs both the mcp.tools.call permission and access to the underlying resource. IAM deny policies can then narrow MCP use by service, tool, OAuth client or whether a tool is read-only.

- A: Without the mcp.tools.call permission no MCP tool can be called at all, so the read-only tools would stop working too.
- B: Correct. IAM deny policies for Google Cloud MCP servers can use the tool.isReadOnly attribute to block every tool that is not read-only.
- C: Rules guide the agent's behaviour, but they are not an enforcement control.
- D: Model Armor screens content such as prompt injection and sensitive data; it does not decide which MCP tools may be called.

</details>

## Question 6

Your team wants every developer's Antigravity agent to follow the company's release-notes procedure, including a helper script, whenever someone asks it to prepare a release. The procedure must be versioned with the repository and shared with the team. What should you create?

- **A.** A global skill with the same SKILL.md and script in each developer's ~/.gemini/config/skills folder
- **B.** A long paragraph pasted into each conversation
- **C.** A new MCP server that returns the procedure as text
- **D.** A workspace skill in .agents/skills with a SKILL.md and the script

<details>
<summary>Show answer</summary>

**Answer: D.** Antigravity skills are folders with a required SKILL.md and optional scripts and resources. The agent first sees only each skill's name and description and reads the full instructions when the description looks relevant, so a clear description is what makes the skill trigger.

- A: Global skills are available across all projects on one workstation, but they are not versioned with the repository or automatically shared.
- B: This is manual, easy to forget and cannot bundle the helper script.
- C: MCP servers expose tools and data; a skill is the intended way to package task instructions and scripts for the agent.
- D: Correct. Workspace skills live in the repository and are committed to version control, and the agent loads a skill when the description in its SKILL.md matches the task.

</details>

## Question 7

Developers want their Antigravity agent to run build and test commands without approving each one. Security requires that these commands cannot write outside the project, cannot read files such as ~/.ssh, and can reach only the company's package registry on the network. What should you configure?

- **A.** The Turbo permission preset, so commands run without prompts
- **B.** An always_on rule in AGENTS.md telling the agent never to write outside the project folder, read credential files or use the network
- **C.** The terminal sandbox (Default or Auto preset), with only the registry domain allowed under read_url
- **D.** The Request Review preset, so a developer reviews each command

<details>
<summary>Show answer</summary>

**Answer: C.** Coding agents become safer to run autonomously when their commands execute in an operating-system sandbox. In Antigravity the sandbox has no network by default and grants outbound access per domain, so you allow only what builds need.

- A: Turbo removes the prompts but turns the terminal sandbox off, so nothing limits file or network access.
- B: A rule guides the model's behaviour; it does not enforce limits on what a command can do.
- C: Correct. Sandboxed commands can write only to the project, temp folders and build caches, sensitive files such as ~/.ssh and .env are blocked, and network access is off except for domains allowed under read_url.
- D: This turns the sandbox off and requires manual review, which is exactly what the developers want to avoid.

</details>

## Question 8

Your platform team wants to guarantee that no developer's Antigravity agent can ever run "terraform apply", even if the model decides it should. The control must be deterministic and shared through the repository. What should you add?

- **A.** A PreToolUse hook in .agents/hooks.json that returns "deny" for terraform apply
- **B.** A PostToolUse hook that reports terraform apply commands
- **C.** A model_decision rule in .agents/rules that describes the change management policy and forbids terraform apply
- **D.** A SessionStart hook that adds a warning to every session

<details>
<summary>Show answer</summary>

**Answer: A.** Rules and skills shape what the agent tries to do, while hooks run your own scripts at fixed points in the execution loop. Use a blocking hook when a policy must hold regardless of what the model decides.

- A: Correct. PreToolUse hooks run before a tool executes, can match tools by name, and a "deny" decision hard-blocks the call.
- B: PostToolUse runs after the tool has completed, so the infrastructure change has already happened.
- C: The agent reads the rule only when it judges it relevant, and even then a rule is guidance rather than enforcement.
- D: SessionStart hooks run once before the first model call and can only inject steps; they cannot block a later tool call.

</details>

## Question 9

Your developers use coding agents to build ADK agents. You want each coding agent to know how to scaffold, evaluate, deploy and observe agents on Google Cloud with Google's toolchain, so developers can simply ask for it in plain language. What is the most direct way to set this up?

- **A.** Start the ADK web UI with adk web on each workstation
- **B.** Write an AGENTS.md file in every repository that explains ADK scaffolding, evaluation and deployment from scratch
- **C.** Connect the coding agents to the Cloud Logging MCP server
- **D.** Run the Agents CLI setup to install agents-cli and its skills into the coding agents

<details>
<summary>Show answer</summary>

**Answer: D.** Agents CLI packages the agent development lifecycle (scaffolding, evaluation, deployment, publishing and observability) as skills that coding agents load. After setup, a developer can ask the coding agent to write evals or deploy to Cloud Run instead of looking up each command.

- A: The web UI is a local tool for running and debugging agents; it does not teach a coding agent the build and deploy workflow.
- B: This is possible, but it is manual work that duplicates the maintained skills and goes stale as the tools change.
- C: Log access helps with troubleshooting but covers none of scaffolding, evaluation or deployment.
- D: Correct. Agents CLI is a command-line tool plus skills for building, evaluating and deploying agents on Google Cloud; setup installs the skills into the coding agents so they know how to use the CLI and ADK.

</details>

## Question 10

For data-residency reasons, an ADK agent must use an open-weight model that your team serves itself with vLLM, instead of a Gemini model. How do you configure the agent?

- **A.** This is not possible, because ADK agents only work with Gemini models
- **B.** Pass a LiteLlm connector for the vLLM endpoint as the LlmAgent's model
- **C.** Wrap the vLLM server in an AgentTool and add it to the agent's tools list
- **D.** Fine-tune Gemini on the open model's outputs

<details>
<summary>Show answer</summary>

**Answer: B.** Model choice (open or proprietary, self-hosted or managed) is part of designing agents in code. ADK resolves Gemini and Agent Platform endpoint models from a string, and uses connectors such as LiteLlm for other providers and self-hosted servers.

- A: ADK is model-agnostic; it supports Gemini by name and other models through connectors.
- B: Correct. For models outside Google's direct integrations, ADK uses model connectors; vLLM models are used through LiteLlm with api_base set to the vLLM endpoint.
- C: AgentTool wraps another agent as a tool; it does not set the model that powers the agent's reasoning.
- D: This changes nothing about where inference runs and does not meet the requirement to use the self-hosted model.

</details>

## Question 11

A shopping assistant built with ADK should remember a returning customer's dietary preferences in future conversations without replaying every past conversation. Which service fits best?

- **A.** Agent Platform Sessions only
- **B.** A larger context window
- **C.** Agent Platform Memory Bank, scoped to the customer's user ID
- **D.** Cloud Trace

<details>
<summary>Show answer</summary>

**Answer: C.** Sessions are short-term memory for one conversation; Memory Bank is long-term memory across conversations. Relevant memories can be retrieved by similarity search and inserted into the prompt.

- A: Sessions store the chronological history of a single interaction; on their own they do not carry distilled facts across sessions.
- B: This still requires replaying old conversations and does not persist anything between sessions.
- C: Correct. Memory Bank uses an LLM to extract and consolidate facts from conversations and makes them available across sessions, scoped to a user.
- D: Cloud Trace records request traces for observability, not user preferences.

</details>

## Question 12

An ADK travel agent asks each user once for their preferred currency. The value must be available in every future session of that same user, but must not be visible to other users. The app uses a persistent session service. Which state key should the agent write?

- **A.** temp:preferred_currency
- **B.** app:preferred_currency
- **C.** user:preferred_currency
- **D.** preferred_currency, with no prefix

<details>
<summary>Show answer</summary>

**Answer: C.** ADK state prefixes set the scope of a value: none for the session, user: for one user across sessions, app: for the whole app and temp: for one invocation. Write user: or app: values through state_delta, because output_key saves only the agent's final text response under a single key.

- A: temp: state is discarded when the current invocation completes, so it would not even survive to the next turn.
- B: app: state is shared by all users and sessions of the application, so one user's choice would overwrite everyone's.
- C: Correct. user: state is shared across all sessions of the same user_id within the same app, and is persisted by the database or Agent Platform session services.
- D: Keys without a prefix belong to the current session only and are not available in the user's next session.

</details>

## Question 13

A multi-agent system receives millions of support tickets per day. A router agent only has to assign each ticket to one of six specialist agents; the specialists do the complex reasoning. The router currently uses the same large model as the specialists, and costs are too high. What is the best change?

- **A.** Keep the large model for the router and lower its maximum output tokens and temperature to cut the cost per request
- **B.** Use a cost-efficient, high-throughput model such as Gemini 3.1 Flash-Lite for the router
- **C.** Self-host a large open model on GKE for the router
- **D.** Remove the router and send every ticket to all six specialists

<details>
<summary>Show answer</summary>

**Answer: B.** Model selection is a per-agent decision. Simple, high-volume steps such as routing and classification usually fit a small, cheap model, while larger models are reserved for agents that need deeper reasoning; evaluate the router's accuracy after the switch.

- A: The router already produces a short label, and every ticket would still be processed at the large model's price, so the cost problem remains.
- B: Correct. Matching model size to the task keeps a capable model where reasoning is needed and puts a cheap, high-throughput model on the simple, high-volume step.
- C: This adds cluster and GPU operations for a simple classification step without addressing the mismatch between task and model size.
- D: This multiplies the expensive calls instead of reducing them.

</details>

## Question 14

An HR agent must answer questions from several thousand internal policy documents in Cloud Storage. The documents change every week, and answers must be grounded in the current versions to reduce hallucinations. Which approach fits best?

- **A.** Fine-tune a Gemini model on the full set of policy documents once a month
- **B.** Paste the full text of all policy documents into the agent's system instruction
- **C.** Ground answers with a RAG Engine corpus built from the documents
- **D.** Store the documents in Agent Platform Memory Bank

<details>
<summary>Show answer</summary>

**Answer: C.** Retrieval-augmented generation adds private knowledge to the model's context at query time. The pipeline is ingestion, chunking, embedding, indexing and retrieval, and you can choose the vector database behind the corpus.

- A: Fine-tuning is slow to refresh, would lag behind weekly changes and does not ground answers in retrieved sources.
- B: Thousands of documents will not fit sensibly into a prompt, and every request would pay for all of them.
- C: Correct. RAG Engine ingests data such as Cloud Storage files, chunks and embeds it into an indexed corpus, and retrieves relevant information to ground the model's answer.
- D: Memory Bank holds facts distilled from user conversations, scoped to users; it is not a document knowledge base.

</details>

## Question 15

Testing a RAG Engine corpus shows that the chunk containing the right answer is usually retrieved, but often ranked below less relevant chunks, so the agent answers from the wrong context. The agent has a strict latency budget, and reranking may add at most about 100 ms. What should you configure?

- **A.** An LLM reranker that sends the retrieved chunks to a Gemini model to judge each chunk's relevance
- **B.** A much higher top_k so more chunks reach the model
- **C.** A new corpus with smaller chunks and no other change
- **D.** The Agent Platform ranking API as the ranker in the retrieval configuration

<details>
<summary>Show answer</summary>

**Answer: D.** Vector retrieval optimises recall; a reranker then scores the retrieved candidates against the query for precision. RAG Engine supports the ranking API (billed per request, very low latency) and an LLM reranker (billed on tokens, higher latency, Gemini models only).

- A: An LLM reranker can work well, but it typically adds 1 to 2 seconds, which breaks the latency budget.
- B: More chunks add noise and tokens without putting the relevant chunk first.
- C: Chunk size affects what is retrieved, but the relevant chunk is already retrieved; the problem is its rank.
- D: Correct. The ranking API is a standalone semantic reranker with very low latency (under 100 ms) that reorders retrieved chunks by relevance.

</details>

## Question 16

Another team runs a remote MCP server over Streamable HTTP that exposes 40 tools for your company's inventory system. Your ADK agent should use only three read-only lookup tools from it, and the model should not even see the others. How should you integrate it?

- **A.** Add an McpToolset with StreamableHTTPConnectionParams to the agent's tools and set tool_filter to the three tool names
- **B.** Reimplement the three tools as Python FunctionTools that call the inventory database directly
- **C.** Wrap the MCP server in an AgentTool
- **D.** Fetch the MCP server's Agent Card and call it through A2A

<details>
<summary>Show answer</summary>

**Answer: A.** MCP lets an agent reuse existing tool integrations instead of rebuilding them. Filtering the toolset keeps the agent's options small and safe, which also improves tool selection; pair it with least-privilege credentials on the server side.

- A: Correct. McpToolset discovers the server's tools and makes them available to the agent, and tool_filter limits which tools are exposed to the LLM.
- B: This duplicates the other team's integration and bypasses the MCP server they maintain.
- C: AgentTool wraps another agent so it can be called as a tool; it is not how ADK connects to MCP servers.
- D: Agent Cards belong to the A2A protocol for agent-to-agent calls; MCP servers expose tools through MCP.

</details>

## Question 17

Your ADK agent must call a partner's agent through the Agent2Agent (A2A) protocol. Before sending a request, it needs to know the remote agent's skills, service endpoint and required authentication. Where does it get this information?

- **A.** From the remote agent's Agent Card, typically served at /.well-known/agent-card.json
- **B.** From the remote agent's system prompt
- **C.** From a Cloud Storage bucket shared by the partner
- **D.** From the remote agent's Model Armor template

<details>
<summary>Show answer</summary>

**Answer: A.** A2A discovery starts with the Agent Card. A client fetches it, checks whether the agent's skills fit the task, and uses the endpoint and security schemes it declares to send the request.

- A: Correct. The Agent Card is a JSON document describing the agent's identity, service endpoint, capabilities, security schemes and skills.
- B: System prompts are internal to the remote agent and are not published for discovery.
- C: A2A defines the Agent Card for discovery; an ad hoc bucket is not part of the protocol.
- D: Model Armor templates configure content screening, not agent discovery.

</details>

## Question 18

In ADK, a writer agent drafts a document and a critic agent reviews it. The pair should repeat until the critic approves the draft, but never more than five rounds. Which design meets this requirement reliably?

- **A.** A ParallelAgent containing the writer and the critic
- **B.** One LlmAgent whose instruction says "revise up to five times"
- **C.** A LoopAgent with max_iterations=5, where the critic calls a tool that sets escalate to end the loop on approval
- **D.** A SequentialAgent with five copies of the writer and critic

<details>
<summary>Show answer</summary>

**Answer: C.** Workflow agents give deterministic control flow, but a LoopAgent does not decide by itself when to stop. Combine a hard iteration limit with an explicit termination signal from a sub-agent; ADK 2.0 adds graph-based workflows for more complex routing.

- A: A ParallelAgent runs sub-agents at the same time; the critic would not review the writer's latest draft in turn.
- B: An instruction is not a guaranteed limit; the model may stop early or keep going.
- C: Correct. A LoopAgent stops after max_iterations, and a sub-agent can end it early by escalating, for example through an exit tool.
- D: This always runs all five rounds and cannot stop when the draft is approved.

</details>

## Question 19

Three independent research agents (market, competitors, regulation) should run at the same time to save latency, and a fourth agent should then write one report from all three results. How do you build this with ADK workflow agents?

- **A.** A ParallelAgent containing all four agents
- **B.** A SequentialAgent: a ParallelAgent of the researchers sharing one output_key, then the writer
- **C.** A SequentialAgent: a ParallelAgent of the researchers (distinct output_keys), then the writer
- **D.** A LoopAgent that runs the three researchers and the writer in turn until the report is complete

<details>
<summary>Show answer</summary>

**Answer: C.** Parallel branches do not share conversation history or state automatically while they run, so results are passed through distinct state keys and combined in a later step. For more complex routing, ADK 2.0 adds graph-based workflows.

- A: The report writer would start at the same time as the researchers, before their results exist.
- B: The parallel branches write the same key and overwrite each other, so the writer would see only one result.
- C: Correct. This is the fan-out and gather pattern: the parallel step stores each result under a distinct key, and the writer reads those keys from session state in its instruction.
- D: A loop repeats sub-agents in sequence; it neither runs the researchers concurrently nor fits a single pass.

</details>

## Question 20

A support agent gives good final answers in tests, but in production it sometimes calls the refund tool when it should only look up an order. You want to catch this before release across realistic multi-turn conversations. What should you add?

- **A.** A multi-turn evaluation with user simulation that scores tool use quality
- **B.** An exact-match comparison of each conversation's final answer against a reference answer
- **C.** A load test that measures requests per second
- **D.** An alert on the agent's CPU utilisation

<details>
<summary>Show answer</summary>

**Answer: A.** Agents must be evaluated on how they reach an answer, not only on the answer itself. Multi-turn evaluation of tool use catches wrong or unsafe tool calls that final-response checks miss.

- A: Correct. Agent Platform evaluation can generate scenarios with user simulation and score traces with multi-turn metrics such as task success and tool use quality.
- B: The final answers already look fine; the problem is in the tool calls.
- C: Throughput says nothing about whether the agent chooses the right tools.
- D: Infrastructure metrics do not reveal wrong tool choices.

</details>

## Question 21

You maintain a set of golden conversations for an ADK agent, each with the exact tool calls the agent should make and a reference answer. Every pull request should fail automatically if a change alters the tool calls for these conversations. What should you set up?

- **A.** A Cloud Monitoring alert on the production agent's error rate
- **B.** An ADK evalset with the expected tool trajectories, run in CI with adk eval or pytest, using tool_trajectory_avg_score
- **C.** A user-simulation evalset scored with tool_trajectory_avg_score
- **D.** A manual review of a few chats in the ADK web UI before each release

<details>
<summary>Show answer</summary>

**Answer: B.** Golden datasets with expected trajectories turn agent behaviour into regression tests. ADK can run them from the CLI, from pytest or in the web UI, and adds response_match_score for the final answer, with a default threshold of 0.8.

- A: This only reacts after a change is live and does not compare tool calls with the golden data.
- B: Correct. Evalsets store expected tool use and reference responses per turn, and tool_trajectory_avg_score checks for an exact trajectory match, with a default threshold of 1.0.
- C: Simulated users produce new conversations, and ADK does not allow tool_trajectory_avg_score to be combined with user simulation.
- D: Manual checks are useful for exploration, but they are not an automatic gate on every pull request.

</details>

## Question 22

A marketing agent must follow the company's tone-of-voice guide and must never promise delivery dates. There are no reference answers to compare against, and you need a score for each response from this one agent. Which evaluation approach fits best with the Gen AI evaluation service?

- **A.** The rouge metric, computed against last quarter's approved marketing texts
- **B.** The exact_match metric
- **C.** A pairwise model-based metric
- **D.** A custom pointwise model-based metric with your own criteria and rubric

<details>
<summary>Show answer</summary>

**Answer: D.** Use computation-based metrics when you have ground truth and want fast, cheap scoring, and model-based metrics (autoraters) for qualitative, company-specific criteria. Check a sample of the judge's ratings against human judgement before relying on it.

- A: ROUGE measures word overlap with a reference; it cannot judge tone or detect a promised delivery date in new content.
- B: Exact match needs a ground-truth answer and fails any legitimately different wording.
- C: Pairwise metrics compare two models' or prompts' responses and pick the better one; they do not give this agent its own score.
- D: Correct. Model-based metrics use a judge model to score output against descriptive criteria, do not require ground truth, and can be defined as custom pointwise metrics.

</details>

## Question 23

You have built an agent with ADK in Python and want a fully managed runtime to deploy, operate and scale it, without running clusters or virtual machines yourself. Which option fits best?

- **A.** A self-managed Compute Engine instance group
- **B.** Agent Runtime on Gemini Enterprise Agent Platform
- **C.** A Google Kubernetes Engine Standard cluster
- **D.** Model Garden

<details>
<summary>Show answer</summary>

**Answer: B.** ADK agents can run locally, on Agent Runtime, on Cloud Run or on GKE. When the requirement is a managed, agent-specific runtime with minimal operations, Agent Runtime is the intended choice.

- A: You would manage the virtual machines, operating systems and scaling yourself.
- B: Correct. Agent Runtime (formerly Agent Engine) is a fully managed runtime for deploying, operating and scaling agents, with full ADK integration.
- C: GKE can run ADK agents, but you operate the cluster, which the requirement rules out.
- D: Model Garden gives access to models; it does not host your agent code.

</details>

## Question 24

A company's platform team already operates Kubernetes. It wants to run an ADK agent next to a self-hosted open model, and needs full control over the deployment, including node configuration and Kubernetes network policies. Which runtime fits best?

- **A.** Agent Runtime on Gemini Enterprise Agent Platform
- **B.** Cloud Run
- **C.** Google Kubernetes Engine
- **D.** Running the agent with adk web on a Compute Engine VM

<details>
<summary>Show answer</summary>

**Answer: C.** Choose the runtime from the requirements: Agent Runtime for a fully managed agent service, Cloud Run for managed containers, and GKE when the team needs control and already runs Kubernetes. More control means more operational work, so it should be a deliberate choice.

- A: Agent Runtime is the managed choice with the least operations, but it does not give the team control over nodes and Kubernetes policies.
- B: Cloud Run runs the agent as a managed, auto-scaling container, but it abstracts away the nodes and Kubernetes objects the team wants to control.
- C: Correct. The ADK documentation describes GKE as a good option when you need more control over the deployment, and as a fit for running open models.
- D: adk web is a development UI, not a production serving setup, and a single VM gives no managed scaling.

</details>

## Question 25

Users report that a production agent sometimes takes minutes to answer and burns many tokens. You suspect it gets stuck in a reasoning loop, calling the same tool again and again. What is the best first diagnostic step?

- **A.** Increase the maximum number of instances so that long sessions do not block others
- **B.** Raise the model's temperature
- **C.** Clear the agent's Memory Bank
- **D.** Inspect the affected sessions' traces in the agent's Observability tab

<details>
<summary>Show answer</summary>

**Answer: D.** Troubleshooting reasoning loops starts with evidence from traces, logs and metrics. Once you see the repeated step, fix it with clearer tool descriptions, a termination condition or a deterministic workflow.

- A: More capacity does not change what a single session does and would only spread the cost.
- B: This makes behaviour less predictable and does not tell you why the loop happens.
- C: Deleting memories removes data without any evidence that memory causes the problem.
- D: Correct. The Traces tab shows the step-by-step execution of a session as spans with each step's inputs and outputs, so you can see which tool is called repeatedly, and the Observability views add token and latency metrics.

</details>

## Question 26

An ADK agent has a tool that reads files from each user's own Google Drive. Each user must only ever reach the files they personally have access to. How should the tool authenticate?

- **A.** With the agent's own service account, granted access to every user's files
- **B.** With an API key stored in the agent's code
- **C.** By asking users for their password and storing it in session state
- **D.** With OAuth 2.0 on the tool, so each call runs with the user's own token

<details>
<summary>Show answer</summary>

**Answer: D.** Choose between agent auth and user auth deliberately. When access must follow the individual user's permissions, use OAuth 2.0, and keep scopes as narrow as the tool allows, because delegated scopes are often broader than the agent needs.

- A: With agent auth, all users share the agent's access, so one user could reach another user's files.
- B: An API key does not represent the individual user and is easy to leak.
- C: Collecting passwords is insecure and not how delegated access works.
- D: Correct. With user auth over OAuth 2.0, the agent acts with the user's identity: ADK pauses and signals the client with an adk_request_credential event, the user gives consent, and ADK retries the tool call after the token exchange.

</details>

## Question 27

Agents in the project sales-agents run with agent identities. Security wants a guardrail so these agents can only ever access resources inside the sales organization folder, even if someone later grants them a role on a resource elsewhere by mistake. What should you configure?

- **A.** Remove all role bindings for the agent identities outside the folder
- **B.** A Principal Access Boundary policy bound to the agent identities' principal set that lists the folder as the eligible resources
- **C.** IAM deny policies attached to every project and resource outside the sales folder that deny all permissions to the agent identities
- **D.** A Model Armor template on the agents' prompts

<details>
<summary>Show answer</summary>

**Answer: B.** Allow and deny policies say who can access a resource; Principal Access Boundary policies say what a set of principals can access. They never grant access on their own, so the agents still need allow policies inside the folder.

- A: This fixes today's state but does nothing to stop a mistaken grant tomorrow.
- B: Correct. Principal Access Boundary policies are attached to principal sets, including agent identities, and limit which resources those principals are eligible to access regardless of the roles they are granted.
- C: Deny policies are attached to resources, so you would need one on every other resource, including ones created later.
- D: Model Armor screens content; it does not control which resources an identity can reach.

</details>

## Question 28

An agent reads web pages and customer emails through its tools. Security wants prompts and tool responses screened for prompt injection, jailbreak attempts and sensitive data such as credit card numbers. Which service is designed for this?

- **A.** Model Armor, with templates applied to prompts and responses
- **B.** VPC Service Controls
- **C.** Cloud Armor
- **D.** IAM Conditions

<details>
<summary>Show answer</summary>

**Answer: A.** Indirect prompt injection often arrives through tool output, so screen both directions. Model Armor templates can run in inspect-only mode for testing before you switch them to inspect and block.

- A: Correct. Model Armor screens prompts and responses for prompt injection and jailbreaks, sensitive data, harmful content and malicious URLs, and integrates with Agent Gateway and Agent Platform.
- B: A service perimeter reduces data exfiltration through Google APIs, but it does not inspect prompt content.
- C: Cloud Armor protects web applications at the load balancer; it is not built to analyse LLM prompts and tool responses.
- D: IAM Conditions decide who can access resources; they do not inspect content.

</details>

## Question 29

An ADK agent uses a third-party database tool that you cannot modify. The agent must only ever run read-only SELECT queries. Which control enforces this before the query reaches the database?

- **A.** An instruction in the agent's prompt saying "only run SELECT queries"
- **B.** A before_tool_callback that inspects the query and returns an error dictionary for anything other than SELECT
- **C.** An after_tool_callback that checks the query once it has run
- **D.** Lowering the model's temperature

<details>
<summary>Show answer</summary>

**Answer: B.** Deterministic guardrails belong in code, not in the prompt. When you cannot change a tool, a before_tool_callback can validate its parameters; combine it with least-privilege database credentials for defence in depth.

- A: Prompt instructions guide the model but can be ignored or overridden, for example by prompt injection.
- B: Correct. If a before_tool_callback returns a dictionary, the tool does not run and that dictionary is returned instead, so disallowed queries never execute.
- C: By then the write has already happened; this is too late to prevent it.
- D: Lower temperature makes output less random but gives no guarantee about which queries are run.

</details>

## Question 30

An ADK agent has a refund tool. Refunds up to 1,000 should run automatically, but any larger refund must be approved by a person before the tool executes. Which approach implements this human-in-the-loop step?

- **A.** A FunctionTool whose require_confirmation is a function that checks whether the amount exceeds 1,000
- **B.** Set require_confirmation=True on the tool
- **C.** An instruction telling the agent to always ask the user in the chat for explicit approval before it issues any refund above 1,000
- **D.** An after_tool_callback that flags refunds over 1,000 for review

<details>
<summary>Show answer</summary>

**Answer: A.** Human-in-the-loop controls belong at the point of action and should trigger only where risk justifies the interruption. ADK tool confirmation (experimental) pauses the tool until a client sends an adk_request_confirmation response; check its documented session service limitations before relying on it in production.

- A: Correct. ADK tool confirmation accepts a function that receives the tool's arguments and decides whether confirmation is needed, so only large refunds pause for approval.
- B: This pauses for approval on every refund, including the small ones that should run automatically.
- C: The model may skip the question, and the user asking for the refund is not an independent approver.
- D: The callback runs after the refund has been issued, so the approval comes too late.

</details>

