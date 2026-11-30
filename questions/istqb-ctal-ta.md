# ISTQB Certified Tester Advanced Level Test Analyst: free practice questions

15 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/istqb-ctal-ta/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/istqb-ctal-ta/

---

## Question 1

An agile team with experienced testers works on a product whose requirements change every sprint. Test cases must stay maintainable and leave room for the tester's judgement during execution. Which kind of test case suits this situation best?

- **A.** Low-level test cases with concrete input values and exact expected results
- **B.** High-level test cases without concrete values for inputs and expected results
- **C.** Test charters only, with no test cases at all
- **D.** Low-level test cases generated from the code

<details>
<summary>Show answer</summary>

**Answer: B.** High-level test cases describe what to test without fixing concrete data, so they need less rework when requirements change and use the tester's experience. Low-level test cases are preferred when reproducibility, auditability or automation matter more.

- A: Low-level test cases suit inexperienced testers, regulatory needs or automation, but they are costly to maintain when requirements change often.
- B: Correct. High-level (logical) test cases are easier to maintain under changing requirements and let experienced testers vary the data during execution.
- C: Charters support session-based testing, but the question asks which kind of test case fits; dropping test cases entirely is not implied by the scenario.
- D: Deriving test cases from code is a white-box approach and does not address maintainability under changing requirements.

</details>

## Question 2

A logistics system computes optimised delivery routes. For realistic inputs, nobody can calculate the correct optimal route by hand, so testers cannot write exact expected results. Which approach addresses this test oracle problem?

- **A.** Skip result checking and only verify that the system does not crash
- **B.** Ask the developers which output the code is supposed to produce
- **C.** Check relations between the results of related executions, for example that removing a delivery stop never makes the route longer
- **D.** Increase the number of test cases until a defect appears

<details>
<summary>Show answer</summary>

**Answer: C.** The test oracle problem arises when expected results are hard or impossible to determine. Partial oracles (such as relations between source and follow-up test results, plausibility checks or comparison with another implementation) let you detect failures without knowing the exact result.

- A: Crash-only checking avoids the oracle problem rather than solving it and misses incorrect results.
- B: Deriving expected results from the implementation risks confirming the defects in it; the developers face the same oracle problem.
- C: Correct. Checking properties that must hold between related test runs (as in metamorphic testing) is a recognised way to test when exact expected results are unavailable.
- D: More test cases do not help if you cannot decide whether an individual result is correct.

</details>

## Question 3

A keyword library contains: OpenApp, Login(user, password), VerifyMessage(text), VerifyPage(name) and Logout. Which keyword sequence tests that a registered user who enters a wrong password sees the error message "Invalid credentials" and stays on the login page?

- **A.** OpenApp, Login("anna", "wrong"), VerifyPage("Home"), Logout
- **B.** OpenApp, Login("anna", "correct"), VerifyMessage("Invalid credentials")
- **C.** Login("anna", "wrong"), Logout, VerifyMessage("Invalid credentials")
- **D.** OpenApp, Login("anna", "wrong"), VerifyMessage("Invalid credentials"), VerifyPage("Login")

<details>
<summary>Show answer</summary>

**Answer: D.** In keyword-driven testing, each keyword represents an action or check with its own data. A complete test script needs the setup, the action under test and verifications for every expected result.

- A: Checks that the user reaches the home page, which is the opposite of the expected behaviour.
- B: Uses a valid password, so the error message should not appear.
- C: Misses OpenApp, and Logout makes no sense for a user who never logged in.
- D: Correct. It starts the application, performs the invalid login and checks both the message and that the login page is still shown.

</details>

## Question 4

A shared tax calculation component is changed to support a new tax rate. The component is called by the invoicing and payroll modules; the reporting module only reads stored invoice totals. Time allows only part of the regression suite to be run. Which regression scope is most appropriate?

- **A.** Tests of the tax component plus the invoicing and payroll tests that exercise tax calculation, prioritised by risk
- **B.** Only the new tests for the new tax rate
- **C.** The reporting tests only, because reports show the final figures
- **D.** A random selection of tests from the whole suite

<details>
<summary>Show answer</summary>

**Answer: A.** Regression scope comes from analysing which parts of the system are affected by a change, directly or through dependencies. With limited time, the test analyst selects and prioritises the regression tests that cover the highest-risk impacted areas.

- A: Correct. Impact analysis follows the dependencies of the changed component, and risk-based prioritisation fits the limited time.
- B: Confirms the new behaviour but leaves unchanged functionality that depends on the component without regression testing.
- C: Reporting reads stored values and is only indirectly affected; it misses the directly dependent modules.
- D: Random selection ignores the impact analysis and may skip the most affected areas.

</details>

## Question 5

An integer input x is valid when x ≤ 100. Which set of test values achieves simplified domain coverage for this border?

- **A.** 99 and 100
- **B.** 100 and 101
- **C.** 100 only
- **D.** 99 and 101

<details>
<summary>Show answer</summary>

**Answer: B.** Domain testing uses ON, OFF, IN and OUT points. For a border defined with ≤, the ON point is the border value and the OFF point the closest value outside the domain; simplified domain coverage requires one of each.

- A: Both values are inside the domain; there is no OFF point.
- B: Correct. For a closed border (≤), the ON point lies on the border (100) and the OFF point just outside it (101).
- C: Simplified domain coverage needs one ON and one OFF point for a ≤ border.
- D: 99 is an IN point, not an ON point; the border value itself is not tested.

</details>

## Question 6

A web shop must be tested with three configuration parameters, each with two values: browser (Chrome, Firefox), payment (card, invoice) and language (EN, DE). What is the minimum number of test cases that achieves pairwise coverage?

- **A.** 2
- **B.** 3
- **C.** 4
- **D.** 8

<details>
<summary>Show answer</summary>

**Answer: C.** Pairwise coverage requires every value of each parameter to be combined with every value of every other parameter at least once. The lower bound is the product of the two largest parameter value counts, here 2 × 2 = 4, compared with 8 for all combinations.

- A: Two test cases cannot cover all four value pairs of any two parameters.
- B: Each pair of parameters has 2 × 2 = 4 value pairs, so at least 4 test cases are needed.
- C: Correct. Four test cases can cover all four value pairs of every two parameters, for example C-card-EN, C-invoice-DE, F-card-DE, F-invoice-EN.
- D: Eight is the number of all combinations (2 × 2 × 2), which pairwise testing is designed to reduce.

</details>

## Question 7

A risk assessment requires that every sequence of two consecutive valid transitions in a state model is exercised by the tests. Which coverage criterion fulfils this requirement?

- **A.** 1-switch coverage
- **B.** 0-switch coverage
- **C.** All states coverage
- **D.** Round-trip coverage

<details>
<summary>Show answer</summary>

**Answer: A.** 0-switch coverage exercises each valid transition once; 1-switch coverage exercises every sequence of two consecutive valid transitions. Higher N-switch levels grow quickly in size and are usually reserved for high-risk components.

- A: Correct. N-switch coverage covers sequences of N+1 consecutive transitions, so 1-switch coverage covers all sequences of two transitions.
- B: 0-switch coverage (valid transitions coverage) covers each single transition, not sequences of two.
- C: Visiting every state does not guarantee that every transition, let alone every pair of transitions, is exercised.
- D: Round-trip coverage targets loops that start and end in the same state, not all pairs of consecutive transitions.

</details>

## Question 8

A full decision table with three Boolean conditions has eight columns. Two of the columns describe combinations that can never occur. The current tests exercise three of the remaining columns. What is the decision table coverage?

- **A.** 37.5%
- **B.** 60%
- **C.** 75%
- **D.** 50%

<details>
<summary>Show answer</summary>

**Answer: D.** Decision table coverage counts only feasible columns, because infeasible combinations cannot be tested. Identify and remove infeasible columns first, then measure coverage against what remains.

- A: Divides by all eight columns; infeasible columns are excluded from the coverage calculation.
- B: This is 3 / 5. Only two of the eight columns are infeasible, so six feasible columns remain.
- C: Divides three by four, which would be the count after removing four columns, not two.
- D: Correct. Coverage is the number of exercised feasible columns divided by all feasible columns: 3 / 6 = 50%.

</details>

## Question 9

Testers of a product search have no way to know the correct number of results for any query against the live catalogue. Which statement is a valid metamorphic relation they can use?

- **A.** The search for "shoes" must return exactly 1,250 results
- **B.** Every search must complete within two seconds
- **C.** Adding a further filter to a search must never return more results than the original search
- **D.** The search must return at least one result for every query

<details>
<summary>Show answer</summary>

**Answer: C.** A metamorphic relation describes how a change to the input of a source test case should affect the result of the follow-up test case. It lets testers find failures where no test oracle for individual results exists.

- A: This is an exact expected result, which is precisely what the testers cannot determine.
- B: This is a performance requirement, not a relation between source and follow-up test results.
- C: Correct. It relates the result of a follow-up test (filtered search) to the result of the source test without needing the exact count.
- D: This is not true in general and does not relate two executions to each other.

</details>

## Question 10

While checking a CRUD matrix, a test analyst notices that no function in the system ever deletes a "Customer" entity, although data protection rules require it. Which part of CRUD testing has revealed this problem?

- **A.** Completeness testing
- **B.** Consistency testing
- **C.** Random testing
- **D.** Scenario-based testing

<details>
<summary>Show answer</summary>

**Answer: A.** CRUD testing verifies the life cycle of data entities. Its static part checks the matrix for missing operations; its dynamic part executes tests to check that the operations work together consistently.

- A: Correct. Completeness testing is a static check that each of the create, read, update and delete operations occurs for every entity.
- B: Consistency testing is dynamic and checks that functions interact correctly on entities, for example reading an entity that was never created.
- C: Random testing selects inputs at random and is not based on a CRUD matrix.
- D: Scenario-based testing uses sequences of interactions; it is not the check for missing operations in a CRUD matrix.

</details>

## Question 11

Which mission statement is written in the recommended format for a test charter in session-based testing?

- **A.** Test the checkout and log all defects found
- **B.** Execute test cases TC-101 to TC-140 on the checkout page
- **C.** Checkout must accept all valid card numbers
- **D.** Explore the checkout with expired and blocked cards to discover how payment errors are handled

<details>
<summary>Show answer</summary>

**Answer: D.** A test charter's mission names the target, the resources and the information the session should discover. Further charter content, such as duration, scope, risks and historical defects, is optional and depends on the context.

- A: It names an area but no resources and no information to be discovered.
- B: This describes scripted test execution, not an exploratory mission.
- C: This is a requirement, not a mission for an exploratory session.
- D: Correct. It follows the format Explore [target] with [resources] to discover [information].

</details>

## Question 12

A business application must run without changes on three different cloud service platforms. The test analyst identifies the target environments and designs tests for combinations of them. Which quality (sub-)characteristic is being tested?

- **A.** Interoperability
- **B.** Adaptability
- **C.** Functional correctness
- **D.** Learnability

<details>
<summary>Show answer</summary>

**Answer: B.** Adaptability testing checks that the product works in its intended target environments, such as different platforms, operating systems or browsers. The test analyst identifies those environments and covers relevant combinations.

- A: Interoperability concerns exchanging information with other systems and using it, not running in different environments.
- B: Correct. Adaptability, part of flexibility, is about how well a product can be adapted to different environments such as platforms.
- C: Functional correctness is about whether functions produce correct results, independent of the platform.
- D: Learnability is part of usability and concerns how easily users learn the product.

</details>

## Question 13

A team wants to evaluate how easily first-time customers can complete an online loan application. Which approach is most appropriate?

- **A.** Testers who know the application well complete the form as quickly as possible
- **B.** A developer guides customers through each step and answers their questions
- **C.** Representative users perform realistic tasks while being observed without help
- **D.** An automated script measures the response time of each page

<details>
<summary>Show answer</summary>

**Answer: C.** Usability testing tells you how real users experience a product. It relies on representative participants, realistic tasks and unobtrusive observation, so that difficulties appear as they would in real use.

- A: Experienced testers do not represent first-time customers and will not show their difficulties.
- B: Guiding participants hides the very problems the test is supposed to find.
- C: Correct. Usability testing needs representative users performing realistic tasks, observed rather than guided.
- D: Response time is a performance characteristic, not usability.

</details>

## Question 14

During system testing, 40 defects were found. Later, 10 further defects that system testing should have detected were found in acceptance testing and production. What is the defect detection percentage (DDP) of system testing, and what does it tell you?

- **A.** 80%: system testing contained most, but not all, of the defects it was responsible for
- **B.** 25%: the escaped defects are a quarter of the defects found
- **C.** 75%: system testing found three in four defects
- **D.** 100%, all 40 defects found in system testing were fixed

<details>
<summary>Show answer</summary>

**Answer: A.** DDP per phase shows how well a test level catches the defects it should find. Analysing it, together with where defects cluster, helps the test analyst decide where to strengthen detection.

- A: Correct. DDP = defects found in the phase / (found + escaped) = 40 / (40 + 10) = 80%, a measure of phase containment.
- B: 10 / 40 is the ratio of escaped to found defects, not DDP.
- C: This is (40 − 10) / 40. DDP divides the defects found in the phase by the sum of found and escaped defects.
- D: Fixing defects does not change how many escaped; DDP measures detection, not correction.

</details>

## Question 15

Reviewers of a banking app's requirements each take on a specific persona (a first-time customer, a branch employee and a customer with impaired vision) and evaluate the requirements from that viewpoint. Which review technique is being applied?

- **A.** Ad hoc review
- **B.** Checklist-based review
- **C.** Scenario-based review
- **D.** Role-based review

<details>
<summary>Show answer</summary>

**Answer: D.** Review techniques help find defects in the test basis early, supporting phase containment. Role-based reviews add value by making reviewers look at the work product from distinct user and stakeholder viewpoints.

- A: Ad hoc reviews have no structure or assigned viewpoints, which often leads to duplicate findings.
- B: Checklist-based reviews work through predefined questions, not assigned personas.
- C: Scenario-based reviews use dry runs of expected use; they are not defined by reviewers taking on user roles.
- D: Correct. In role-based reviews, reviewers evaluate the work product from the perspective of individual stakeholder roles, often described as personas.

</details>

