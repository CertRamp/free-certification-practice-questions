# ServiceNow Certified System Administrator: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/servicenow-csa/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/servicenow-csa/

---

## Question 1

Where can an administrator quickly find modules and applications by typing their name in the Next Experience interface?

- **A.** The CMDB
- **B.** The update set picker
- **C.** The system log
- **D.** The All menu with its filter

<details>
<summary>Show answer</summary>

**Answer: D.** Favorites and History menus also speed up navigation.

- A: The CMDB stores configuration items.
- B: This selects update sets.
- C: Logs show events.
- D: Correct. The All menu lets you filter and open modules.

</details>

## Question 2

How is a new ServiceNow application or plugin typically added to an instance?

- **A.** By editing the database directly
- **B.** Through the application manager or plugin installation in the instance
- **C.** By emailing ServiceNow support every time
- **D.** By importing a spreadsheet

<details>
<summary>Show answer</summary>

**Answer: B.** Some plugins require activation by ServiceNow.

- A: Direct database editing is not supported.
- B: Correct. Applications and plugins are installed from the instance.
- C: Most installations are self-service.
- D: Spreadsheets import data, not applications.

</details>

## Question 3

An administrator wants to add a field to a form for all users. What should be used?

- **A.** Personalize the form for themselves only
- **B.** A business rule
- **C.** Form Layout or Form Builder to configure the form
- **D.** An import set

<details>
<summary>Show answer</summary>

**Answer: C.** Form views can show different layouts to different groups.

- A: Personal changes affect only that user.
- B: Business rules run server-side logic.
- C: Correct. Form configuration changes the form for everyone.
- D: Import sets load data.

</details>

## Question 4

Users should receive an email when an incident assigned to them is updated. What should be configured?

- **A.** A notification with conditions and recipients
- **B.** A UI policy
- **C.** An access control rule
- **D.** A Knowledge article

<details>
<summary>Show answer</summary>

**Answer: A.** Users can manage notification preferences.

- A: Correct. Notifications send messages when conditions are met.
- B: UI policies control form behavior.
- C: ACLs control data access.
- D: Articles share information.

</details>

## Question 5

Employees should request a new laptop through a self-service form with options and approvals. What should the administrator create?

- **A.** A dashboard
- **B.** A business rule only
- **C.** An import set
- **D.** A catalog item with variables and a fulfillment flow

<details>
<summary>Show answer</summary>

**Answer: D.** Record producers create task records from a catalog-style form.

- A: Dashboards show data.
- B: This does not provide a request form.
- C: This loads data.
- D: Correct. Catalog items offer requestable services.

</details>

## Question 6

Which tool should be used to automate a process such as approvals and task creation with a low-code designer?

- **A.** Workflow Studio (Flow Designer)
- **B.** Update sets
- **C.** The CMDB
- **D.** System dictionary

<details>
<summary>Show answer</summary>

**Answer: A.** Flows can be triggered by record changes or schedules.

- A: Correct. Workflow Studio provides low-code flow automation.
- B: These move configuration.
- C: The CMDB stores configuration items.
- D: This defines fields.

</details>

## Question 7

Where are articles stored that help users solve common problems themselves?

- **A.** In the system log
- **B.** In a knowledge base
- **C.** In update sets
- **D.** In the dictionary

<details>
<summary>Show answer</summary>

**Answer: B.** Articles can follow a review and publishing workflow.

- A: Logs record events.
- B: Correct. Knowledge bases store articles for self-service.
- C: These hold configuration changes.
- D: The dictionary defines fields.

</details>

## Question 8

Only members of the HR group should be able to read records in a custom HR table. What should be configured?

- **A.** A UI policy hiding the form
- **B.** A client script
- **C.** Access control rules requiring a role assigned to the HR group
- **D.** A notification

<details>
<summary>Show answer</summary>

**Answer: C.** Assign roles to groups rather than individual users.

- A: UI policies are not security controls.
- B: Client-side controls can be bypassed.
- C: Correct. ACLs enforce data access on the server.
- D: Notifications send messages.

</details>

## Question 9

A custom table extends the Task table. What does it inherit?

- **A.** Nothing
- **B.** Only the table name
- **C.** Only access controls of unrelated tables
- **D.** The fields of the Task table, such as number, state and assigned to

<details>
<summary>Show answer</summary>

**Answer: D.** Schema maps show table relationships.

- A: Extended tables inherit from parents.
- B: Names are not inherited.
- C: This is incorrect.
- D: Correct. Child tables inherit parent fields.

</details>

## Question 10

An administrator imports user data from a spreadsheet and needs to map columns to fields in the target table. What is used?

- **A.** A transform map on an import set
- **B.** A UI action
- **C.** A CMDB health dashboard
- **D.** A notification

<details>
<summary>Show answer</summary>

**Answer: A.** Coalesce fields prevent duplicate records.

- A: Correct. Transform maps define how import set data maps to target fields.
- B: UI actions are buttons and links.
- C: This shows CMDB quality.
- D: Notifications send messages.

</details>

## Question 11

A field should become mandatory on a form when Priority is set to 1. What is the simplest way without scripting?

- **A.** A business rule
- **B.** A UI policy with a condition on Priority
- **C.** An ACL
- **D.** A transform map

<details>
<summary>Show answer</summary>

**Answer: B.** Data policies enforce mandatory rules also for imports and integrations.

- A: Business rules run on the server and do not change form behavior directly.
- B: Correct. UI policies change field behavior on forms without code.
- C: ACLs control access, not mandatory fields.
- D: This is for imports.

</details>

## Question 12

Configuration changes made in a development instance must be moved to production. What is used?

- **A.** Export each table manually as CSV
- **B.** Recreate everything by hand
- **C.** Update sets captured in development, then retrieved, previewed and committed in production
- **D.** A notification

<details>
<summary>Show answer</summary>

**Answer: C.** Data records are generally not captured in update sets.

- A: This does not capture configuration properly.
- B: This is error-prone.
- C: Correct. Update sets move customizations between instances.
- D: This sends messages.

</details>

