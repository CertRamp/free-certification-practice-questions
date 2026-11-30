# Claude Certified Associate: Foundations: free practice questions

15 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/claude-certified-associate-ccao-f/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/claude-certified-associate-ccao-f/

---

## Question 1

A coordinator asks Claude: "Write an email about the new expense policy." The draft is generic and far too long. Which revised prompt is most likely to fix this in one attempt?

- **A.** "Write a better, more specific email about the new expense policy."
- **B.** Name the audience, the purpose, the three changes, a tone and a 150-word limit
- **C.** "You are an award-winning copywriter. Write an email about the new expense policy."
- **D.** "Do not write a long or generic email about the expense policy."

<details>
<summary>Show answer</summary>

**Answer: B.** Anthropic's test for a clear prompt is whether a colleague with minimal context could follow it. Explaining the context and motivation behind a request, plus concrete constraints such as length, leads to more targeted output than general demands for quality.

- A: Asking for "better" and "more specific" gives Claude no new information to be specific with.
- B: Correct. Audience (for example field sales staff), purpose (receipts due within 10 days), key facts and constraints give Claude what it needs; a colleague with no background could follow this prompt too.
- C: A role can shape tone, but the prompt still lacks the facts, audience and length the email needs.
- D: Anthropic recommends telling Claude what to do rather than what not to do, and this version still adds no content.

</details>

## Question 2

A project manager asked Claude in one prompt to read three vendor proposals, compare them against eight requirements and write a recommendation memo. The memo reads well, but she cannot tell whether the comparison behind it is correct. What is the best way to restructure the work?

- **A.** First a requirement-by-requirement table she checks, then the memo from it
- **B.** Run the same prompt several times and send the most persuasive memo
- **C.** Ask for a shorter memo with fewer details so that it is quicker to review
- **D.** Add "be careful, accurate and thorough" to the original all-in-one prompt

<details>
<summary>Show answer</summary>

**Answer: A.** Anthropic notes that explicit prompt chaining is still useful when you need to inspect intermediate outputs or enforce a specific pipeline structure. The most common pattern is draft, review against criteria, then refine.

- A: Correct. Breaking the task into steps creates intermediate results she can inspect and correct before the final memo is written.
- B: Comparing several runs can reveal inconsistencies, but picking the most persuasive memo does nothing to make the comparison checkable.
- C: A shorter memo hides the comparison even more; length is not the problem.
- D: A general appeal to accuracy does not produce anything she can verify.

</details>

## Question 3

Claude's draft of a market overview for a client states that "the segment grew 23% last year, according to a 2025 industry report". That report is not among the documents you gave Claude. What should you do before the draft goes out?

- **A.** Keep the sentence, because Claude has named its source
- **B.** Ask Claude whether it is sure and keep the figure if it confirms
- **C.** Delete the report's name but keep the 23% figure
- **D.** Check the figure against the primary source, or remove it

<details>
<summary>Show answer</summary>

**Answer: D.** Anthropic notes that its hallucination-reduction techniques reduce errors but do not remove them, and advises always validating critical information. Specific numbers with a citation that was not in the provided material are a classic warning sign.

- A: A named source can itself be invented or misattributed; naming it is not evidence that it exists or says this.
- B: Asking the same model to confirm itself is not independent verification.
- C: This hides the problem: the number is still unverified and now has no attribution at all.
- D: Correct. If the original source cannot be found and confirmed, the claim must be removed or replaced. Critical facts in client-facing material need to be checked against the original source before use.

</details>

## Question 4

You ask Claude to summarise a 60-page supplier contract and list your company's termination rights. You want to reduce the risk of invented or misread clauses. Which prompt technique does Anthropic recommend?

- **A.** Have Claude quote the relevant clauses first and support every point with a quote
- **B.** Ask for the answer as a table with one row per termination right and its clause number
- **C.** Begin the prompt with "You are a senior contract lawyer"
- **D.** Tell Claude to fill gaps from its general knowledge of standard supplier contracts

<details>
<summary>Show answer</summary>

**Answer: A.** For long documents Anthropic recommends extracting quotes before doing the task and verifying each claim with a citation. You can still review the cited passages yourself, which is far quicker than rereading the whole contract.

- A: Correct. Grounding the answer in word-for-word quotes and having Claude retract claims without a supporting quote makes the result auditable.
- B: A table changes the layout, not whether the content is grounded in the contract.
- C: A role focuses tone and approach, but it does not tie each statement to the text of this contract.
- D: This invites exactly the kind of invented content you want to avoid; Anthropic suggests restricting Claude to the provided documents.

</details>

## Question 5

Which of these Claude outputs most clearly needs careful human verification before it is used?

- **A.** A first list of brainstormed ideas for the agenda of next month's team offsite
- **B.** Five alternative subject lines for an internal newsletter
- **C.** Revenue figures and growth rates Claude calculated for a board report
- **D.** A friendlier rewrite of an announcement the author has already written

<details>
<summary>Show answer</summary>

**Answer: C.** The level of review should match the stakes and the cost of an error. Anthropic's guidance is to validate critical information especially for high-stakes decisions, while low-risk creative or stylistic outputs need only normal reading.

- A: Brainstormed ideas are a starting point; a wrong idea is simply not used.
- B: Low stakes: the author picks one and an imperfect option causes little harm.
- C: Correct. Numbers that drive decisions at board level are high stakes, and an error would be repeated in every decision based on them.
- D: The author knows the content and will read the rewrite anyway; the risk is mainly stylistic.

</details>

## Question 6

Each week a team must sort about 20,000 short customer comments into five fixed categories. The task is simple, and speed and cost matter most. Which model family fits best?

- **A.** Opus, because the most capable model always gives the best value
- **B.** Haiku, the fastest family, positioned for high-volume classification
- **C.** Sonnet, because it is the only family that supports classification
- **D.** Whichever model has the largest context window, so all comments fit into one chat

<details>
<summary>Show answer</summary>

**Answer: B.** Model choice balances cost, speed and quality against the task. Simple, repetitive, high-volume work usually suits the fastest model, while the most capable models are reserved for complex reasoning where their quality pays off.

- A: Opus is a strong default for demanding work, but for a simple, high-volume task its extra capability costs more and responds more slowly than needed.
- B: Correct. Anthropic describes Haiku as the fastest model and positions it for classification, extraction and routing at volume.
- C: All current Claude models handle tasks like classification; the choice is about cost, speed and quality, not capability gaps.
- D: Putting 20,000 comments into one conversation is not the deciding factor, and context size does not make simple sorting cheaper or faster.

</details>

## Question 7

After a very long chat about a project plan, Claude starts contradicting decisions that were agreed near the beginning. What is the most effective next step?

- **A.** Stay in the same chat and repeat the earlier decisions whenever Claude contradicts them
- **B.** Switch to a faster model and continue in the same chat
- **C.** Paste the complete transcript of the chat into a new chat
- **D.** Summarise the agreed decisions, check the summary and continue in a new chat

<details>
<summary>Show answer</summary>

**Answer: D.** Everything in a conversation accumulates in the context window, and Anthropic notes that accuracy and recall degrade as the token count grows (context rot). Summarising and restarting, or persisting key facts in a Project, keeps the essentials in focus.

- A: This keeps growing the same overloaded conversation, which is the source of the problem.
- B: A faster model does not make a long, crowded context easier to use accurately.
- C: This recreates the same long context in a new place instead of reducing it to what matters.
- D: Correct. A checked summary keeps what matters and drops the noise; for ongoing work it can also be stored as project knowledge.

</details>

## Question 8

An operations team spends several hours a week turning raw incident logs into a status report for management. They want to bring Claude into this workflow. What is the most sensible first step?

- **A.** Let Claude draft the summary, keep human approval and compare results for a few weeks
- **B.** Replace the whole process at once and stop producing the manual report immediately
- **C.** Give Claude access to every company system so it can find anything that might be relevant
- **D.** Wait until Claude can run the entire process without any errors before changing anything

<details>
<summary>Show answer</summary>

**Answer: A.** Integrating Claude well means analysing the existing process, choosing where to augment it, and keeping humans in the loop where judgement matters. Comparing results against the old process gives evidence for further rollout.

- A: Correct. Mapping the workflow, starting with the step where Claude clearly adds value (drafting from the logs), keeping review in place and measuring results is a controlled way to augment a workflow.
- B: Switching everything at once removes the baseline and the safety net before anyone knows how well the new process works.
- C: Broad access raises data and governance risks without being needed for this report.
- D: No tool is error-free; waiting for perfection means the team never gains the time savings.

</details>

## Question 9

A sales director wants Claude to answer customer questions about contract terms automatically, with nobody checking the answers, because "AI is always right now". How should you respond?

- **A.** Agree, since hallucinations are no longer an issue in current models
- **B.** Refuse to use Claude for anything related to contracts, since the risk is too high
- **C.** Explain the value and the remaining error risk, and propose a reviewed pilot
- **D.** Agree, provided the most capable model available is used for every single answer

<details>
<summary>Show answer</summary>

**Answer: C.** Stakeholders need a balanced picture: speed and quality gains on one side, residual error and the need for validation on the other. Proposing a grounded, reviewed pilot turns that message into a concrete plan.

- A: Anthropic states that its techniques reduce hallucinations but do not eliminate them.
- B: This ignores real value: Claude can draft accurate answers quickly when grounded in the contract documents.
- C: Correct. Claude can draft answers quickly from the contract documents but can still make mistakes; a pilot with grounded answers checked by a person states both honestly and offers a measured way forward.
- D: A more capable model makes fewer mistakes, but it still makes some; capability does not replace review.

</details>

## Question 10

A communications team does all its annual report work in Claude. Every chat should use the current brand style guide and always write in British English with a formal tone. Which setup fits best?

- **A.** Create a Project: style guide as knowledge, standing rules as instructions
- **B.** Paste the full style guide and the rules at the start of every new chat
- **C.** Do all annual report work in one very long chat so the guide only has to be pasted once
- **D.** Store the style guide in a shared folder and mention the folder name in each chat

<details>
<summary>Show answer</summary>

**Answer: A.** Projects are self-contained workspaces with their own chat histories and knowledge bases, and each Project can have instructions that tailor Claude's responses. On Team and Enterprise plans a Project can also be shared with colleagues.

- A: Correct. Project knowledge supplies reference documents for the chats in that Project, and project instructions tailor Claude's responses there.
- B: This can work, but it is repetitive and easy to forget or do inconsistently across the team.
- C: A single ever-growing chat runs into context limits and loses accuracy over time.
- D: Mentioning a folder name does not give Claude the file's content unless it is uploaded or made available through a connector.

</details>

## Question 11

A Project's instructions read: "Do not use bullet points. Do not be too long. Do not use jargon." The responses still vary widely in format and length. Which rewrite follows Anthropic's prompting guidance?

- **A.** Add more prohibitions, for example "Do not use headings either."
- **B.** Repeat the same rules in capital letters so they stand out
- **C.** "Write flowing prose of at most 200 words in plain language."
- **D.** Move the same three rules into each user message instead of the instructions

<details>
<summary>Show answer</summary>

**Answer: C.** Anthropic's formatting advice starts with telling Claude what to do instead of what not to do. Positive, specific instructions with measurable limits make outputs more consistent than lists of prohibitions.

- A: More prohibitions still leave Claude guessing what the desired output looks like.
- B: Emphasis does not tell Claude what to produce instead, and the vague "too long" remains undefined.
- C: Correct. It describes the target format, a concrete length and the reading level, which is what Anthropic recommends.
- D: Changing where the rules sit does not fix the way they are written.

</details>

## Question 12

An HR coordinator wants Claude's help with a staffing plan and is about to paste a spreadsheet with employees' names, home addresses and sick-leave records. The company has an AI policy and an approved Claude workspace. The plan only needs headcounts per team and week. What should the coordinator do?

- **A.** Use a personal Claude account so the data stays out of company systems
- **B.** Use the approved workspace and share only aggregated headcounts
- **C.** Paste the full spreadsheet, since the data is only being used internally
- **D.** Paste the full spreadsheet and ask Claude to forget the data afterwards

<details>
<summary>Show answer</summary>

**Answer: B.** Responsible use means following organisational AI policy and applying data sensitivity and privacy considerations before anything is shared. Sharing only the data a task requires is the simplest and strongest safeguard.

- A: Moving sensitive company data into a personal account bypasses the organisation's policy and controls.
- B: Correct. Following the AI policy, leaving out names, addresses and health data, and working in the approved, governed environment meets the task's needs without exposing sensitive personal data.
- C: Internal use does not remove privacy obligations, and health data is especially sensitive.
- D: An instruction to the model is not a data protection control, and the sensitive data was never needed.

</details>

## Question 13

Under Anthropic's Usage Policy, which of these planned uses is a high-risk area where a qualified person must meaningfully review Claude's recommendation before it is used, and affected people must be told that AI was involved?

- **A.** Drafting agendas for internal team meetings
- **B.** Summarising public news articles for an internal newsletter
- **C.** Translating the FAQ page of a product website
- **D.** Ranking job applicants and recommending rejections

<details>
<summary>Show answer</summary>

**Answer: D.** Anthropic's Usage Policy names high-risk areas such as legal, medical, finance, insurance, employment, housing, and education and credentials. For these, a qualified person with authority to change the recommendation must review it, and the people affected must be told AI was used.

- A: An ordinary productivity use with no decision about an individual's rights or opportunities.
- B: A low-risk summarisation task that the policy does not list as a high-risk area.
- C: A routine content task; translation quality matters, but it is not a high-risk decision about a person.
- D: Correct. Screening, ranking, advancing or rejecting candidates is listed under employment as a high-risk area, with human review and disclosure requirements.

</details>

## Question 14

Your prompt for product descriptions includes three examples. All three describe kitchen gadgets, open with a question and are about 50 words long. Now every new description, even for office chairs, opens with a question and mentions cooking. What is the best fix?

- **A.** Remove all examples and describe the style in words only
- **B.** Add three more kitchen-gadget examples in the same style
- **C.** Use 3 to 5 relevant but varied examples, wrapped in example tags
- **D.** Keep the examples and add "ignore the examples" at the end of the prompt

<details>
<summary>Show answer</summary>

**Answer: C.** Claude picks up patterns from examples, including ones you did not intend. Varying the examples and separating them clearly from the instructions keeps the useful signal while removing accidental features.

- A: Examples are one of the most reliable ways to steer output; dropping them throws away a useful tool instead of fixing it.
- B: More of the same examples strengthens the unwanted pattern.
- C: Correct. Varying products, openings and lengths removes the accidental pattern; Anthropic recommends relevant, diverse examples that cover edge cases without unintended patterns, structured with example tags.
- D: This contradicts the rest of the prompt and leaves the misleading examples in place.

</details>

## Question 15

A sales team's Claude Project keeps quoting last year's prices. Its project knowledge contains both "Price list 2025.pdf" and "Price list 2026.pdf". What should the project owner do?

- **A.** Ask every team member to remind Claude in each chat to use the 2026 file
- **B.** Remove the 2025 file and name the authoritative price list in the instructions
- **C.** Switch the Project to a more capable model so it picks the right file
- **D.** Upload the 2026 price list a second time so it outweighs the old one

<details>
<summary>Show answer</summary>

**Answer: B.** Claude uses project knowledge as background for the chats in a Project, so outdated or conflicting files lead directly to wrong answers. Diagnosing the source of a poor output, then correcting the knowledge and instructions, is more durable than per-chat workarounds.

- A: This depends on every user remembering and treats the symptom, while the conflicting file stays in place.
- B: Correct. Removing the conflicting source fixes the cause, and the instruction prevents the same confusion when files are updated in future.
- C: A different model still sees two conflicting price lists; the knowledge itself needs fixing.
- D: Duplicates add clutter and leave the outdated information available to Claude.

</details>

