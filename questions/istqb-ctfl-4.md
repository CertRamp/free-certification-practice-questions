# ISTQB Certified Tester Foundation Level: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/istqb-ctfl-4/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/istqb-ctfl-4/

---

## Question 1

A developer makes a mistake in the code, which leads to a defect. When the code runs, the system shows a wrong result. What is the wrong result called?

- **A.** An error
- **B.** A defect
- **C.** A failure
- **D.** A test basis

<details>
<summary>Show answer</summary>

**Answer: C.** Errors cause defects, and defects can cause failures when executed.

- A: An error is the human mistake.
- B: The defect is the flaw in the code.
- C: Correct. A failure is the observable deviation when a defect is executed.
- D: The test basis is the source for test design.

</details>

## Question 2

A team runs the same regression tests for months, and they no longer find new defects. Which testing principle describes this?

- **A.** Exhaustive testing is impossible
- **B.** Tests wear out
- **C.** Defects cluster together
- **D.** Testing shows the presence, not the absence of defects

<details>
<summary>Show answer</summary>

**Answer: B.** Tests should be reviewed and new tests added to keep finding defects.

- A: This principle is about the impossibility of testing everything.
- B: Correct. Repeating the same tests becomes less effective at finding new defects.
- C: This principle is about defect distribution.
- D: This principle is about what testing can prove.

</details>

## Question 3

Which test level focuses on the interactions between components or systems?

- **A.** Component testing
- **B.** Static testing
- **C.** Acceptance testing
- **D.** Integration testing

<details>
<summary>Show answer</summary>

**Answer: D.** Component integration and system integration testing are two forms of integration testing.

- A: Component testing checks individual components in isolation.
- B: Static testing is not a test level.
- C: Acceptance testing checks readiness for use by the business or users.
- D: Correct. Integration testing focuses on interfaces and interactions.

</details>

## Question 4

After a bug fix, the team checks that the fix works and that nothing else broke. Which two test types are these?

- **A.** Confirmation testing and regression testing
- **B.** Performance testing and usability testing
- **C.** Component testing and acceptance testing
- **D.** Static testing and reviews

<details>
<summary>Show answer</summary>

**Answer: A.** Regression tests are good candidates for automation.

- A: Correct. Confirmation testing checks the fix; regression testing checks for side effects.
- B: These are non-functional test types.
- C: These are test levels.
- D: These do not execute the fixed code.

</details>

## Question 5

Which statement about static testing is correct?

- **A.** It requires executing the software
- **B.** It can find defects early, for example in requirements, before code exists
- **C.** It only applies to source code
- **D.** It replaces dynamic testing completely

<details>
<summary>Show answer</summary>

**Answer: B.** Defects found early are usually much cheaper to fix.

- A: Static testing examines work products without execution.
- B: Correct. Reviews and static analysis find defects early and cheaply.
- C: It applies to many work products, such as requirements and test cases.
- D: Static and dynamic testing complement each other.

</details>

## Question 6

An input field accepts whole numbers from 1 to 100. Using two-value boundary value analysis, which values should be tested?

- **A.** 1, 50, 100
- **B.** 1 and 100 only
- **C.** -1, 0, 101, 102
- **D.** 0, 1, 100, 101

<details>
<summary>Show answer</summary>

**Answer: D.** Three-value boundary value analysis also tests the value on the other side of each boundary, such as 2 and 99.

- A: 50 is a middle value, not a boundary value.
- B: The invalid neighbors 0 and 101 are missing.
- C: These miss the valid boundaries 1 and 100.
- D: Correct. Each boundary and its closest invalid neighbor are tested.

</details>

## Question 7

An age field divides users into children (0–12), teenagers (13–17) and adults (18 and older). What is the minimum number of valid test values to cover all valid equivalence partitions?

- **A.** One
- **B.** Two
- **C.** Three
- **D.** Eighteen

<details>
<summary>Show answer</summary>

**Answer: C.** Invalid partitions, such as negative ages, need additional tests.

- A: One value covers only one partition.
- B: Two values leave one partition untested.
- C: Correct. One value from each valid partition is enough.
- D: Equivalence partitioning does not require testing every value.

</details>

## Question 8

A discount depends on two conditions: membership (yes/no) and order value above 100 (yes/no). Which technique systematically covers all combinations?

- **A.** Decision table testing
- **B.** Boundary value analysis
- **C.** Statement coverage
- **D.** Error guessing

<details>
<summary>Show answer</summary>

**Answer: A.** With two binary conditions, a full decision table has four combinations.

- A: Correct. Decision tables show combinations of conditions and the resulting actions.
- B: This focuses on boundaries of ranges.
- C: This is a white-box coverage measure.
- D: Error guessing is experience-based, not systematic.

</details>

## Question 9

Which technique uses the tester's knowledge and experience to anticipate likely defects?

- **A.** Equivalence partitioning
- **B.** State transition testing
- **C.** Branch testing
- **D.** Error guessing

<details>
<summary>Show answer</summary>

**Answer: D.** Exploratory testing and checklist-based testing are other experience-based techniques.

- A: This is a black-box technique based on partitions.
- B: This is based on states and transitions.
- C: This is a white-box technique.
- D: Correct. Error guessing is an experience-based technique.

</details>

## Question 10

Two features have equal effort, but a failure in feature A would cause much higher financial damage. How should testing be prioritized under risk-based testing?

- **A.** Test feature A more thoroughly and earlier
- **B.** Test both equally regardless of risk
- **C.** Test feature B first because it is easier
- **D.** Do not test feature A because it is risky

<details>
<summary>Show answer</summary>

**Answer: A.** Risk level combines likelihood and impact.

- A: Correct. Higher risk means higher test priority.
- B: This ignores risk.
- C: Ease is not the main criterion.
- D: Risky areas need more testing, not less.

</details>

## Question 11

Which information is most important in a defect report so that developers can reproduce the problem?

- **A.** The tester's opinion of the developer
- **B.** Steps to reproduce, expected and actual results, and the test environment
- **C.** Only the date
- **D.** Only the severity

<details>
<summary>Show answer</summary>

**Answer: B.** Good defect reports are clear, objective and complete.

- A: Opinions are not useful for reproduction.
- B: Correct. These details make the defect reproducible.
- C: A date alone does not help reproduce the defect.
- D: Severity helps prioritization but not reproduction.

</details>

## Question 12

What is a typical benefit of test automation?

- **A.** It removes the need for any manual testing
- **B.** It requires no maintenance
- **C.** It allows repetitive tests such as regression tests to be run faster and more consistently
- **D.** It guarantees that the software has no defects

<details>
<summary>Show answer</summary>

**Answer: C.** Risks include unrealistic expectations and underestimating maintenance effort.

- A: Some testing, such as exploratory testing, still needs people.
- B: Automated tests need maintenance as the system changes.
- C: Correct. Automation reduces repetitive manual work.
- D: No testing can guarantee that.

</details>

