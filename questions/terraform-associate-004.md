# HashiCorp Certified: Terraform Associate (004): free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/terraform-associate-004/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/terraform-associate-004/

---

## Question 1

What is a key benefit of managing infrastructure as code with Terraform?

- **A.** It only works on one cloud platform
- **B.** It removes the need for any cloud provider
- **C.** It makes manual console changes impossible
- **D.** Infrastructure changes become versioned, reviewable and repeatable

<details>
<summary>Show answer</summary>

**Answer: D.** Declarative configuration describes the desired end state.

- A: Terraform supports many platforms via providers.
- B: Terraform uses providers to manage platforms.
- C: Terraform does not block console access.
- D: Correct. Code can be stored in version control and applied consistently.

</details>

## Question 2

Terraform configuration is described as declarative. What does that mean?

- **A.** You write step-by-step commands in order
- **B.** You describe the desired end state and Terraform determines the actions
- **C.** Terraform can only read infrastructure
- **D.** Resources must be created manually first

<details>
<summary>Show answer</summary>

**Answer: B.** Terraform builds a dependency graph to order operations.

- A: That describes imperative scripting.
- B: Correct. Terraform plans the changes needed to reach the declared state.
- C: Terraform creates and changes infrastructure.
- D: Terraform creates resources itself.

</details>

## Question 3

What does terraform init do?

- **A.** Applies all changes
- **B.** Deletes all resources
- **C.** Initializes the working directory, downloads providers and modules, and configures the backend
- **D.** Formats the code

<details>
<summary>Show answer</summary>

**Answer: C.** Run init again after adding providers, modules or changing the backend.

- A: That is terraform apply.
- B: That is terraform destroy.
- C: Correct. init prepares the directory for other commands.
- D: That is terraform fmt.

</details>

## Question 4

Which command shows the changes Terraform would make without applying them?

- **A.** terraform output
- **B.** terraform fmt
- **C.** terraform validate
- **D.** terraform plan

<details>
<summary>Show answer</summary>

**Answer: D.** A saved plan file can be applied exactly with terraform apply <file>.

- A: This shows output values.
- B: This formats code.
- C: This checks syntax and consistency only.
- D: Correct. plan creates an execution plan to review.

</details>

## Question 5

A team wants to check that configuration files are syntactically valid and internally consistent in CI, without accessing remote state or providers' APIs. Which command fits best?

- **A.** terraform validate
- **B.** terraform apply -auto-approve
- **C.** terraform destroy
- **D.** terraform state rm

<details>
<summary>Show answer</summary>

**Answer: A.** Combine with terraform fmt -check for style checks.

- A: Correct. validate checks configuration without contacting remote services.
- B: This changes infrastructure.
- C: This removes resources.
- D: This changes state.

</details>

## Question 6

You need to create one storage bucket per entry in a map of names to settings, and keep resources stable when entries are removed. What should you use?

- **A.** count with the length of the map
- **B.** for_each over the map
- **C.** A separate resource block for every bucket
- **D.** depends_on

<details>
<summary>Show answer</summary>

**Answer: B.** Reference instances as aws_s3_bucket.example["key"].

- A: Index-based count can shift resources when items are removed.
- B: Correct. for_each keys resources by map key, keeping addresses stable.
- C: This does not scale.
- D: depends_on controls ordering, not repetition.

</details>

## Question 7

A variable holds a database password. How can you prevent Terraform from showing its value in plan output?

- **A.** Name the variable secret_password
- **B.** Use a local value
- **C.** Mark the variable as sensitive = true
- **D.** Put it in the README

<details>
<summary>Show answer</summary>

**Answer: C.** Sensitive values can still be stored in state, so protect the state too. Newer features like ephemeral values reduce this.

- A: Names do not change behavior.
- B: Locals are shown like other values.
- C: Correct. Sensitive values are redacted in output.
- D: This exposes it.

</details>

## Question 8

How do you pass a value from a root module into a child module?

- **A.** Declare an input variable in the child module and set it in the module block
- **B.** Edit the child's state file
- **C.** Use terraform import
- **D.** Set an environment variable named after the module

<details>
<summary>Show answer</summary>

**Answer: A.** Child modules return values with output blocks.

- A: Correct. Module blocks pass arguments to the child's variables.
- B: State is not used for passing inputs.
- C: Import brings existing resources into state.
- D: This is not how module inputs work.

</details>

## Question 9

Several team members run Terraform against the same infrastructure. What prevents two applies from changing state at the same time?

- **A.** Local state on each laptop
- **B.** Running terraform fmt first
- **C.** Using more providers
- **D.** A remote backend that supports state locking

<details>
<summary>Show answer</summary>

**Answer: D.** HCP Terraform and many backends support locking.

- A: Local state is not shared and has no team locking.
- B: Formatting does not lock state.
- C: Providers do not lock state.
- D: Correct. Locking blocks concurrent writes to state.

</details>

## Question 10

A resource was renamed in configuration, and you want Terraform to keep the existing infrastructure instead of destroying and recreating it. What is the recommended approach in current Terraform?

- **A.** Delete the state file
- **B.** Add a moved block from the old address to the new address
- **C.** Run terraform destroy first
- **D.** Change the provider version

<details>
<summary>Show answer</summary>

**Answer: B.** terraform state mv is the CLI alternative.

- A: This loses track of all resources.
- B: Correct. moved blocks record the refactor in configuration.
- C: This destroys the resource.
- D: This does not rename addresses.

</details>

## Question 11

An existing cloud resource was created manually and should now be managed by Terraform. What should you use?

- **A.** terraform taint
- **B.** terraform output
- **C.** An import block or terraform import, plus matching configuration
- **D.** terraform fmt

<details>
<summary>Show answer</summary>

**Answer: C.** Plan after import to check that configuration matches the real resource.

- A: Taint marks resources for replacement.
- B: This shows outputs.
- C: Correct. Import brings existing resources under Terraform management.
- D: This formats code.

</details>

## Question 12

What does HCP Terraform provide in addition to the Terraform CLI?

- **A.** Remote runs, shared state, workspaces and team collaboration features
- **B.** A replacement for all cloud providers
- **C.** Automatic writing of configuration without code
- **D.** A local text editor

<details>
<summary>Show answer</summary>

**Answer: A.** Policies and private registries are additional features.

- A: Correct. HCP Terraform manages runs and state for teams.
- B: It uses the same providers.
- C: Configuration is still written as code.
- D: It is not an editor.

</details>

