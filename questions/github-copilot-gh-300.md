# GitHub Copilot Certification: free practice questions

15 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/github-copilot-gh-300/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/github-copilot-gh-300/

---

## Question 1

A team lead reminds developers that the team, not the tool, answers for any Copilot-generated code that ships, and that they must keep monitoring how it behaves in production. Which of Microsoft and GitHub's six responsible AI principles does this reflect most directly?

- **A.** Privacy and security
- **B.** Fairness
- **C.** Accountability
- **D.** Transparency

<details>
<summary>Show answer</summary>

**Answer: C.** The six principles are fairness, reliability and safety, privacy and security, inclusiveness, transparency and accountability. Accountability keeps humans responsible for what an AI-assisted system does, which for Copilot means owning the code you accept.

- A: Privacy and security is about AI systems being secure and respecting privacy, not about who answers for outcomes.
- B: Fairness is about treating all people fairly, for example by avoiding biased outcomes.
- C: Correct. The accountability principle says people should be accountable for AI systems and that those who build and deploy them must monitor performance and mitigate risks.
- D: Transparency is about AI systems being understandable, for example through logging and auditability. It supports accountability but is not the principle described.

</details>

## Question 2

Copilot suggests a database helper that compiles cleanly and looks correct. What does GitHub's responsible use guidance expect the developer to do before relying on it?

- **A.** Review and test it carefully, especially security-sensitive parts such as query building
- **B.** Accept it, because Copilot filters every suggestion for security vulnerabilities before showing it
- **C.** Regenerate the suggestion until two versions are identical
- **D.** Ask Copilot Chat whether the code is correct and accept it if the answer is yes

<details>
<summary>Show answer</summary>

**Answer: A.** Generated code is a starting point, not a final answer. Review it against your design, follow secure coding practices and run tests, because a suggestion can be syntactically valid but semantically wrong.

- A: Correct. GitHub warns that suggestions can look valid without doing what you intended and can introduce weaknesses such as SQL injection, so users must review and test them.
- B: Copilot's filters reduce some risks but do not guarantee secure or correct code; GitHub says users assume the risks of generated code.
- C: Consistency between generations is not evidence of correctness.
- D: Asking the same AI to confirm its own output does not replace human review and testing.

</details>

## Question 3

A developer wants to run Copilot CLI without approval prompts but is worried about destructive commands. Which approach is the most responsible?

- **A.** Launch it from the home directory with --allow-all-tools so it can reach every project
- **B.** Use --allow-all-tools together with --allow-tool 'shell(rm)' to make the rule explicit
- **C.** Rely on trusted directories alone, since GitHub guarantees files outside them are protected
- **D.** Start it in the project directory with --allow-all-tools and --deny-tool 'shell(rm)'

<details>
<summary>Show answer</summary>

**Answer: D.** With automatic approval, Copilot CLI can run any shell command you can run, which raises the risk of data loss. Limiting the working directory and denying specific dangerous tools keeps the convenience while reducing that risk.

- A: GitHub advises against launching Copilot CLI from your home directory, and allowing all tools there maximises the potential damage.
- B: This explicitly allows rm rather than blocking it, which is the opposite of what is wanted.
- C: GitHub states that it does not guarantee that all files outside trusted directories will be protected.
- D: Correct. --deny-tool takes precedence over --allow-tool and --allow-all-tools, so the combination allows routine work while blocking the risky command, scoped to the project.

</details>

## Question 4

A developer whose Copilot seat comes from her organization installs Copilot CLI with npm install -g @github/copilot on Node.js 22, but cannot use it. Her seat is active. What is the most likely cause?

- **A.** Copilot CLI is only available with a Copilot Enterprise plan
- **B.** Her organization has disabled the Copilot CLI policy
- **C.** The npm package requires Node.js 24 or later to run
- **D.** Copilot CLI can only be installed through Homebrew

<details>
<summary>Show answer</summary>

**Answer: B.** Installing the CLI is only half the picture: organization and enterprise policies decide whether members may use it. On first launch the user signs in with the /login slash command, or authenticates with a fine-grained token that has the Copilot Requests permission.

- A: Copilot CLI is included with all Copilot plans.
- B: Correct. When Copilot comes through an organization, the Copilot CLI policy must be enabled; if an owner or enterprise admin disables it, the CLI cannot be used even with an active seat.
- C: The documented npm requirement is Node.js 22 or later, which she meets.
- D: npm, WinGet, Homebrew, an install script and direct download are all documented install methods.

</details>

## Question 5

In VS Code, a developer wants Copilot to research a refactoring with read-only tools and produce an implementation plan she can approve before any file changes. Which option in the chat agents dropdown fits?

- **A.** Ask
- **B.** Agent
- **C.** Plan
- **D.** A subagent started with the runSubagent tool

<details>
<summary>Show answer</summary>

**Answer: C.** Copilot Chat in the IDE offers Ask for questions, Plan for read-only research and planning, and Agent for autonomous multi-file changes. After approving a plan you can start implementation or open the plan as a Markdown file.

- A: Ask answers questions and makes no code changes, but it is not designed to research the task and draft an approvable implementation plan.
- B: Agent decides which files to change, proposes edits and terminal commands and iterates until the task is done, which goes beyond planning first.
- C: Correct. Plan researches the task with read-only tools and drafts an implementation plan, making no code changes until the plan is approved.
- D: Subagents run delegated tasks in an isolated context window from Agent mode; they are not the review-before-change workflow.

</details>

## Question 6

A repository's branch rules require one approving review. A developer requests a review from Copilot on a pull request, with Copilot approvals left at their default setting. What happens?

- **A.** Copilot leaves a Comment review that does not count as an approval
- **B.** Copilot approves the pull request if it finds no issues, satisfying the rule
- **C.** Copilot's review blocks merging until a human resolves every comment
- **D.** Copilot automatically re-reviews after every new push

<details>
<summary>Show answer</summary>

**Answer: A.** Copilot code review adds feedback but, by default, leaves required approvals to humans. Its behaviour can be guided with .github/copilot-instructions.md, path-specific instruction files and AGENTS.md, which it reads from the pull request's head branch.

- A: Correct. By default Copilot submits a Comment review, so it does not satisfy required approvals; Copilot approvals are off by default and must be enabled separately.
- B: Copilot can only submit approving reviews once approvals have been enabled at the enterprise, organization or repository level.
- C: Copilot's default review is comment-only; resolving its comments is not a merge requirement by default.
- D: Copilot only reviews new pushes when automatic review with Review new pushes is configured in a ruleset.

</details>

## Question 7

An organization owner calls DELETE /orgs/{org}/copilot/billing/selected_users to remove a user's Copilot seat. When does the user lose access?

- **A.** Immediately, as soon as the API call returns a success status code
- **B.** After a fixed 30 days, regardless of when the billing cycle ends
- **C.** At the end of the billing cycle, unless a team still grants a seat
- **D.** Never, because seats can only be removed in the web interface

<details>
<summary>Show answer</summary>

**Answer: C.** Seat objects carry a pending_cancellation_date so admins can see which seats are ending. If a user's seat was assigned through a team, removing the user directly fails with a 422 error and the team assignment must be changed instead.

- A: Removal does not end access immediately; the seat is set to pending cancellation.
- B: The timing follows the billing cycle, not a fixed 30-day window.
- C: Correct. The seat is marked pending cancellation and access ends at the end of the billing cycle; a user who also gets a seat through another team keeps access.
- D: The REST API provides endpoints to add and remove seats for users and teams.

</details>

## Question 8

In the Copilot prompt flow described on Microsoft Learn, what is the role of the proxy server in GitHub's Azure tenant before the prompt reaches the model?

- **A.** It stores every prompt permanently so that suggestions can be audited later
- **B.** It filters traffic and blocks attempts to manipulate the prompt or system
- **C.** It compiles the code around the cursor to check it for syntax errors
- **D.** It chooses which of the open editor tabs to include as context

<details>
<summary>Show answer</summary>

**Answer: B.** The inbound flow is secure transmission and context gathering, proxy filtering, toxicity filtering and then model generation. On the way back, post-processing checks the response again and truncates or discards anything that fails.

- A: The proxy's described role is filtering traffic, not long-term storage.
- B: Correct. The proxy filters traffic and blocks prompt manipulation attempts before the prompt is passed on.
- C: Context gathering collects surrounding code, but the proxy does not compile it.
- D: Context such as adjacent open tabs is gathered in the first step, together with secure transmission, before the proxy is involved.

</details>

## Question 9

A developer assumes that if Copilot shows no code reference for an accepted suggestion, the code cannot match any existing code anywhere. Why is that assumption wrong?

- **A.** Code referencing only runs for Copilot Chat responses, never for inline suggestions
- **B.** Code referencing checks only suggestions that were rejected
- **C.** References are shown only to enterprise owners
- **D.** The index excludes private and non-GitHub code and is refreshed only periodically

<details>
<summary>Show answer</summary>

**Answer: D.** Code referencing compares a suggestion and about 150 characters of surrounding code with an index of public GitHub code. It is a useful signal for licensing review, but it has a limited scope like any detection mechanism.

- A: Code referencing covers IDE inline suggestions as well as chat responses on GitHub and agent session logs.
- B: It is accepted, unchanged suggestions that are checked, not rejected ones.
- C: References are shown to the user who receives the matching suggestion, where the policy allows it.
- D: Correct. The public-code index does not include private repositories or code hosted outside GitHub, and it is refreshed periodically, so no reference does not prove the code is unique.

</details>

## Question 10

Inline suggestions in a service file keep using the wrong data model. The correct model is defined in another file that is not open, while several unrelated files are open. What should the developer try first?

- **A.** Open the file with the correct model and close the unrelated files
- **B.** Rename the service file so that Copilot treats it as a brand-new file
- **C.** Turn off inline suggestions and use only Copilot CLI
- **D.** Add more unrelated files so Copilot has a larger context

<details>
<summary>Show answer</summary>

**Answer: A.** Copilot uses the open files to understand what you are working on, and the Microsoft Learn prompt flow lists adjacent open tabs among the context it gathers. Steering that context is one of the easiest ways to improve suggestions.

- A: Correct. Copilot gathers context such as adjacent open tabs, and GitHub's prompt engineering guidance is to open relevant files and close irrelevant ones.
- B: The file name is part of the context, but renaming does not supply the missing model definition.
- C: Switching tools does not fix the missing context.
- D: Irrelevant context dilutes the useful signal rather than helping.

</details>

## Question 11

A developer asks Copilot Chat to convert log lines into a JSON structure, but the field names come out differently each time. Which prompt change applies few-shot prompting?

- **A.** Repeat the same request in a new thread until the output matches
- **B.** Shorten the request to a single sentence so that it is less ambiguous
- **C.** Include sample log lines, each with the exact JSON output expected
- **D.** Ask Copilot to be more careful

<details>
<summary>Show answer</summary>

**Answer: C.** A zero-shot prompt describes the task with no examples; a few-shot prompt adds worked examples. Examples are one of the most reliable ways to pin down a precise output format.

- A: Starting fresh helps when history is irrelevant, but repeating the same prompt gives Copilot no new information.
- B: Shorter is not the same as clearer, and it still provides no examples.
- C: Correct. Few-shot prompting gives the model examples of inputs and outputs; GitHub's guidance recommends providing example input, output and implementations.
- D: A vague instruction adds no concrete guidance about the expected format.

</details>

## Question 12

A developer wants Copilot Chat in VS Code to write unit tests for a CalculateDiscount method, cover negative and zero values, and fix obvious failures before handing back. Which approach best fits the Microsoft Learn guidance?

- **A.** Use Ask mode and paste the generated tests into the project by hand without running them
- **B.** Use Agent mode, name the method and edge cases, and ask it to run the tests
- **C.** Type /setupTests and accept whatever it produces
- **D.** Rely on ghost text alone, since generated tests always cover every scenario

<details>
<summary>Show answer</summary>

**Answer: B.** Specific prompts that name the framework, the target and the conditions produce more useful tests. Even then, review the diff, run the tests and check coverage yourself before keeping them.

- A: Ask mode does not edit files or run tests, and skipping the test run leaves failures undetected.
- B: Correct. The module recommends naming the target and cases, and notes that asking the agent to run the tests lets it catch and fix obvious failures.
- C: /setupTests helps configure a test framework in a project; it does not target specific edge cases for a method.
- D: Learn warns that generated test cases might not cover every scenario, so they still need review.

</details>

## Question 13

A team wants every developer's Copilot to follow the same test conventions (framework, naming, Arrange-Act-Assert) whenever it works on test files, without repeating them in each prompt. What should they do?

- **A.** Ask each developer to paste the conventions into their first chat message every day
- **B.** Add the conventions to a content exclusion rule
- **C.** Put the conventions in each developer's local editor settings
- **D.** Commit a *.instructions.md file with applyTo: tests/**

<details>
<summary>Show answer</summary>

**Answer: D.** Custom instructions turn team conventions into persistent context. Repository-wide guidance goes in .github/copilot-instructions.md, while path-specific files under .github/instructions use applyTo globs to target parts of the codebase.

- A: This works for one conversation but is repetitive and inconsistent across the team.
- B: Content exclusions stop Copilot from using files as context; they do not provide instructions.
- C: Local settings are not shared through source control, so the team would drift apart.
- D: Correct. Learn recommends storing test preferences in an instructions file scoped to test files with applyTo and committing it so the whole team shares it.

</details>

## Question 14

An organization owner adds a content exclusion for "**/.env". A developer with VS Code already open still gets suggestions that seem to use values from a .env file. What is the best next step?

- **A.** Run Developer: Reload Window, since changes can take up to 30 minutes to reach open IDEs
- **B.** Ask the developer to upgrade to Copilot Pro so that exclusions apply
- **C.** Move the rule to the repository level, because organization rules do not apply to .env files
- **D.** Delete the .env file, because exclusions never work in VS Code

<details>
<summary>Show answer</summary>

**Answer: A.** Content exclusion stops excluded files from being used for inline suggestions and chat context. Remember it is not a replacement for operating system permissions or other access controls, and agents may not detect indirect file access.

- A: Correct. GitHub notes the delay of up to 30 minutes and says reloading the VS Code window applies the change sooner.
- B: Content exclusion is a Copilot Business and Enterprise feature configured by the organization; the developer's own plan is not the issue.
- C: Organization-level rules can target .env files with a pattern like "**/.env", including files outside Git repositories.
- D: VS Code is a supported IDE for content exclusion; deleting files is unnecessary.

</details>

## Question 15

A legal team wants to minimise the chance that developers accept suggestions that closely match public code on GitHub. Which safeguard addresses this directly?

- **A.** Configure content exclusion for the repository's source folders
- **B.** Enable audit log streaming to a SIEM
- **C.** Set the policy for suggestions matching public code to Blocked
- **D.** Turn on Copilot code review for all pull requests

<details>
<summary>Show answer</summary>

**Answer: C.** Copilot compares suggestions and about 150 characters of surrounding code with an index of public GitHub code. Admins can block matching suggestions, or allow them and use code referencing to see the source repositories and licences.

- A: Content exclusion controls what Copilot may read as context; it does not filter suggestions that match public code.
- B: Audit logs record plan, policy and seat events; they do not filter suggestions.
- C: Correct. Depending on policy, suggestions that match public code are either blocked or shown with information about the matching code and its licence.
- D: Code review comments on changes; it is not a filter for public code matches in suggestions.

</details>

