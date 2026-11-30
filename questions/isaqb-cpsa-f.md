# iSAQB Certified Professional for Software Architecture, Foundation Level (CPSA-F): free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/isaqb-cpsa-f/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/isaqb-cpsa-f/

---

## Question 1

Which statement best captures what most definitions of software architecture have in common?

- **A.** It is the choice of programming language
- **B.** It is the complete source code
- **C.** It covers a system's building blocks, their relationships and interfaces, and the principles for its design and evolution
- **D.** It is the project management of a software project

<details>
<summary>Show answer</summary>

**Answer: C.** Definitions emphasize building blocks, relationships, interfaces and fundamental decisions that are hard to change.

- A: A language can be an architecture decision, but it is not the architecture.
- B: Architecture abstracts from code.
- C: Correct. Structure, relationships and guiding principles are the common core.
- D: Project management plans time and resources, not system structure.

</details>

## Question 2

Which activity is NOT a typical core task of a software architect?

- **A.** Clarifying and questioning requirements and constraints
- **B.** Accompanying implementation and evaluating the architecture
- **C.** Communicating and documenting the architecture
- **D.** Preparing the team's payroll

<details>
<summary>Show answer</summary>

**Answer: D.** The curriculum lists clarifying requirements, designing structures, defining cross-cutting concepts, communicating and evaluating.

- A: This is a core task.
- B: This is also a core task.
- C: Communication is central.
- D: Correct. This is an HR task, not architecture work.

</details>

## Question 3

The company requires all new systems to run on its existing Java platform in its own data center. What is this from an architecture perspective?

- **A.** A functional requirement
- **B.** A constraint
- **C.** A quality attribute
- **D.** An architecture pattern

<details>
<summary>Show answer</summary>

**Answer: B.** Constraints can be technical, organizational or legal.

- A: Functional requirements describe what the system does.
- B: Correct. Constraints limit the solution space and are usually not negotiable.
- C: Quality attributes describe how well the system does something.
- D: A pattern is a proven solution, not a company requirement.

</details>

## Question 4

Which statement is best suited as a quality requirement?

- **A.** The system should be fast
- **B.** With 500 concurrent users in normal operation, search returns 95% of results in under one second
- **C.** Search should use modern technologies
- **D.** The system should be user-friendly and secure

<details>
<summary>Show answer</summary>

**Answer: B.** Quality scenarios make quality requirements concrete and testable.

- A: This is not measurable.
- B: Correct. The scenario names the stimulus, environment and a measurable response.
- C: This describes a solution, not a quality.
- D: Too vague to verify.

</details>

## Question 5

Which combination is usually the goal when designing building blocks?

- **A.** Tight coupling and low cohesion
- **B.** Tight coupling and high cohesion
- **C.** Loose coupling and low cohesion
- **D.** Loose coupling and high cohesion

<details>
<summary>Show answer</summary>

**Answer: D.** Coupling describes dependencies between building blocks; cohesion describes unity within one.

- A: This makes change harder.
- B: Tight coupling spreads changes across building blocks.
- C: Low cohesion mixes unrelated responsibilities.
- D: Correct. Building blocks are internally consistent and depend little on each other.

</details>

## Question 6

The domain logic must not depend directly on a specific database library. Which approach helps?

- **A.** The domain logic defines an interface that a database adapter implements (dependency inversion)
- **B.** The domain logic calls the library everywhere
- **C.** The library is copied into every building block
- **D.** The domain logic moves into the database

<details>
<summary>Show answer</summary>

**Answer: A.** Dependency inversion underpins patterns such as ports and adapters.

- A: Correct. The dependency then points from technology to domain, not the other way round.
- B: This creates the unwanted dependency.
- C: This multiplies the dependency.
- D: This strengthens the coupling to the database.

</details>

## Question 7

Measurement data is processed in independent steps: read, filter, convert, store. The steps should be easy to exchange. Which pattern fits?

- **A.** Model-View-Controller
- **B.** Pipes and filters
- **C.** Singleton
- **D.** Blackboard

<details>
<summary>Show answer</summary>

**Answer: B.** Pipes and filters support reuse and exchangeability; error handling across the chain can be harder.

- A: MVC separates presentation, control and data in interactive applications.
- B: Correct. Each filter processes data and passes it through a pipe to the next one.
- C: Singleton is a design pattern for a single instance.
- D: Blackboard suits problems without a fixed solution path.

</details>

## Question 8

Which of these is a typical cross-cutting concern?

- **A.** The discount calculation in one domain building block
- **B.** The name of a single database column
- **C.** Logging, error handling or security that affect many building blocks
- **D.** The color of a button

<details>
<summary>Show answer</summary>

**Answer: C.** Other cross-cutting concerns include persistence, transactions, internationalization and configuration.

- A: That is domain logic of one building block.
- B: That is a detail.
- C: Correct. Cross-cutting concerns span many building blocks and need a uniform concept.
- D: That is a design question.

</details>

## Question 9

Which view shows the system as a black box with its users and neighboring systems?

- **A.** The context view
- **B.** The runtime view
- **C.** The deployment view
- **D.** The building block view at its lowest level

<details>
<summary>Show answer</summary>

**Answer: A.** Business and technical context are often distinguished.

- A: Correct. It shows what the system communicates with, without its internals.
- B: This shows how building blocks interact at run time.
- C: This maps the system to technical infrastructure.
- D: This shows the inside of the system.

</details>

## Question 10

What should the documentation of an architecture decision, for example an ADR, contain at minimum?

- **A.** Only the result in one sentence
- **B.** The complete source code of the solution
- **C.** The names of all team members
- **D.** Context and problem, considered alternatives, the decision with its rationale, and the consequences

<details>
<summary>Show answer</summary>

**Answer: D.** Documented decisions prevent repeating the same discussions and help new team members.

- A: Without reasons, the decision cannot be understood later.
- B: Code is not decision documentation.
- C: This does not explain the decision.
- D: Correct. Rationale and alternatives make decisions traceable.

</details>

## Question 11

Operations wants to know on which servers and containers the building blocks run. Which view answers this?

- **A.** The building block view
- **B.** The runtime view
- **C.** The deployment view
- **D.** The context view

<details>
<summary>Show answer</summary>

**Answer: C.** The deployment view matters for operations, security and assessing availability.

- A: This shows the static structure of the code.
- B: This shows interactions, not infrastructure.
- C: Correct. It maps building blocks to infrastructure such as servers, containers and networks.
- D: This shows neighboring systems.

</details>

## Question 12

Architects and stakeholders walk through concrete quality scenarios and check how the architecture responds. What kind of assessment is this?

- **A.** A qualitative, scenario-based architecture assessment, for example following ATAM
- **B.** A pure code metrics analysis
- **C.** A load test in production
- **D.** A code review of individual methods

<details>
<summary>Show answer</summary>

**Answer: A.** Typical results are risks, non-risks, sensitivity points and trade-offs.

- A: Correct. Scenarios make quality requirements assessable and reveal risks and trade-offs.
- B: Metrics measure code properties without scenarios.
- C: This measures a running system.
- D: This looks at details, not the architecture.

</details>

