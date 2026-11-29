# Software Development Process (SDLC)

**HiT Myanmar — 1-Year Software Developer Career Camp**  
**Individual Software Development Projects — Student Guide**

This guide explains how to develop a software application from an initial business problem to a working product. Use it alongside the [Project Assignment Guidelines](01-project-assignment.md), which define the mandatory rules, milestones, and submissions for Phase I.

## 1. What Is the Software Development Life Cycle?

The Software Development Life Cycle (SDLC) is a structured approach to planning, designing, developing, testing, delivering, and maintaining software.

Learning a framework such as Laravel teaches you how to build an application. Following a software development process helps you decide **what to build, why it is needed, how it should work, and how to verify that it solves the right problem**.

For these projects, we will use seven phases:

```mermaid
flowchart TD
    A[1. Planning] --> B[2. Requirement Analysis]
    B --> C[3. System Design]
    C --> D[4. Development]
    D --> E[5. Testing]
    E --> F[6. Deployment]
    F --> G[7. Maintenance]
    E -. Defects .-> D
    D -. Clarification .-> B
    G -. Approved changes .-> B
```

This is a learning framework, not a requirement to follow a rigid Waterfall methodology. In practice, requirements, design, development, and testing often overlap. You can revisit earlier phases when necessary, while respecting the project's approval checkpoints.

### Your role as a software developer

In this assignment, the client explains the business problem and confirms what the application should do. The technical lead reviews your technical decisions. You are responsible for investigating the problem, proposing a solution, implementing it, and delivering it.

Do not expect the client to provide a database schema, Laravel controllers, complete page designs, or step-by-step coding instructions. Those are part of your responsibilities.

## 2. Running Example: Repair Service Management System

Throughout this guide, we will use a fictional repair shop as an example. This is a teaching example, not one of the six assigned projects. Do not copy its business rules into your own project.

The client says:

> We operate a small electronics repair shop. We record customer devices and repair jobs in notebooks. Sometimes we cannot find a customer's repair record, and it is difficult to know which repairs are still in progress or ready for collection. We want a web application that helps our staff manage these activities.

This statement describes a business problem. It does not yet tell us the complete requirements, which users need access, or how repairs should be processed.

## 3. Phase 1 — Planning

**Main question: Why are we building this application, and what are we trying to achieve?**

Planning helps you understand the project before committing to features or technical decisions.

### What you should do

1. Read your Client Project Brief carefully.
2. Identify the business, current problems, intended users, and project objectives.
3. Propose an initial scope: what the application might cover and what may be outside it.
4. Identify uncertainties, risks, and constraints, including the four-week schedule and required technology stack.
5. Prepare questions for the client interview.

### Example

| Item | Initial understanding |
| --- | --- |
| Business problem | Repair records are difficult to find and track. |
| Objective | Help staff record and track repair jobs efficiently. |
| Intended users | Repair shop staff; other roles to be confirmed. |
| Proposed scope | Recording repair jobs, tracking progress, searching records. |
| Potentially out of scope | Online customer portal, online payments, spare-parts inventory; confirm with client. |
| Open question | Who is allowed to change repair statuses? |
| Constraint | Four-week project using Laravel, Blade, Tailwind CSS, and MySQL. |

Initial scope is a proposal, not an approved requirement. Do not treat your assumptions as client decisions.

### Expected deliverables

- Initial project objectives and scope.
- List of assumptions, risks, and open questions.
- Prepared client interview questions.

### Common mistakes

- Starting to code before understanding the business problem.
- Choosing features simply because another application has them.
- Promising too many features for the available time.

## 4. Phase 2 — Requirement Analysis

**Main question: What must the application do to solve the client's problem?**

Requirement analysis involves gathering, clarifying, documenting, prioritizing, and agreeing on requirements with the client.

### 4.1 Conduct a client interview

Ask questions about the business, existing process, users, data, permissions, rules, exceptions, reporting needs, and priorities.

For example:

| Developer asks | Client answers (fictional example) |
| --- | --- |
| How is a repair job created? | Staff record the customer, device, reported issue, and received date. |
| What statuses do repair jobs have? | Received, In Progress, Ready for Collection, Collected, and Cancelled. |
| Can any staff member change a job status? | Staff can update active jobs; only a manager can cancel one. |
| Can a device be marked as collected before the repair is ready? | No. It must first be Ready for Collection. |
| Can staff permanently delete a repair job? | No. We need to preserve its history. |
| What information is most important on the dashboard? | The number of active jobs and devices ready for collection. |

Follow up when an answer is unclear. Record unanswered questions, and confirm your understanding with the client. Do not let AI invent missing business rules.

### 4.2 Identify the types of requirements

| Type | Meaning | Example |
| --- | --- | --- |
| Functional requirement | What the system must do. | Staff can create a repair job. |
| Non-functional requirement | A quality or operational condition the system must meet. | Essential forms must remain usable at a 375px viewport width without horizontal page scrolling. |
| Business rule | A policy or condition that governs business activities. | Only managers may cancel repair jobs. |
| Constraint | A restriction on how the project is delivered. | Use Laravel Blade rather than Vue or Inertia.js in Phase I. |
| Assumption | Something believed to be true but not yet verified. | Staff will use their own individual accounts; confirm with client. |

Requirements describe the expected behavior, rather than prescribing unnecessary implementation details. For example, “Staff can search repair jobs by customer name or job number” is a requirement; “Create a `RepairJobController` with a search method” is a technical decision.

### 4.3 Document requirements and acceptance criteria

Use unique IDs so requirements can be referenced in your development tasks and tests.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-001 | Staff shall be able to register a repair job. | Must have |
| FR-002 | Staff shall be able to search repair jobs by customer name or job number. | Must have |
| FR-003 | Staff shall be able to mark a ready repair job as collected. | Must have |
| FR-004 | Managers shall be able to cancel an active repair job. | Must have |
| BR-001 | A repair job may be marked Collected only from Ready for Collection. | Must have |
| NFR-001 | Essential forms shall remain usable at a 375px viewport width. | Must have |

Acceptance criteria describe observable conditions that must be met before a requirement can be accepted. They should cover relevant successful and unsuccessful scenarios.

**Example: FR-003 — Mark a repair job as collected**

- Given a staff member and a job in Ready for Collection status, when the staff member marks it as collected, then the status becomes Collected and the collection time is recorded.
- Given a job in Received or In Progress status, when a staff member attempts to mark it as collected, then the system rejects the request and leaves the job unchanged.

The collection time in this example is assumed to have been confirmed with the fictional client during follow-up discussion. In your own project, confirm details like this before treating them as requirements.

### 4.4 Prioritize and confirm scope

Separate essential features from optional improvements. A simple priority scheme is:

- **Must have:** Essential for the agreed release.
- **Should have:** Valuable, but may be deferred with client approval if time is limited.
- **Could have:** Optional improvement after the core scope is complete.
- **Out of scope:** Explicitly excluded from the current release.

Write a lightweight Software Requirements Specification (SRS) that includes the project overview, scope, user roles, requirements, business rules, workflows, acceptance criteria, constraints, and assumptions.

### Expected deliverables

- Client interview notes and confirmed decisions.
- SRS with requirement IDs, priorities, and acceptance criteria.
- Record of unresolved questions and agreed handling.

**Checkpoint 1 — Client approval:** Present your SRS to the client and obtain approval of the initial requirements before proceeding to detailed system design. Record approval and any agreed exclusions.

### Common mistakes

- Asking only what features the client wants without understanding the current business workflow.
- Writing vague requirements such as “The system should be user-friendly.”
- Forgetting invalid inputs, exceptions, and permissions.
- Adding features that the client never requested.

## 5. Phase 3 — System Design

**Main question: How will we build a solution that satisfies the approved requirements?**

System design translates business requirements into a technical plan.

### 5.1 Database design

Identify the entities, attributes, relationships, keys, and constraints needed for your application. Prepare an Entity Relationship Diagram (ERD).

A simplified example of the repair system:

```mermaid
erDiagram
    CUSTOMER ||--o{ REPAIR_JOB : has
    USER ||--o{ REPAIR_JOB : registers
    REPAIR_JOB ||--o{ STATUS_HISTORY : records
    USER ||--o{ STATUS_HISTORY : changes
```

This example illustrates relationships only. A submitted ERD should also include key attributes, primary keys, foreign keys, and relevant constraints. Decide how your own design will preserve data integrity and support the agreed workflows. Do not design tables based only on the appearance of forms.

### 5.2 Workflow design

Use workflow diagrams to explain important business operations, including decisions and exceptions.

```mermaid
flowchart TD
    A[Staff requests collection] --> B{Authorized?}
    B -- No --> C[Reject request]
    B -- Yes --> D{Ready for Collection?}
    D -- No --> E[Show error and keep current status]
    D -- Yes --> F[Record collection and status history]
    F --> G[Show confirmation]
```

Consider how changes in status affect other records. If several database writes must succeed together, plan for a database transaction.

### 5.3 User interface design

Prepare low-fidelity wireframes of the key screens before spending time on styling.

For the repair example, these might include a job list, registration form, job details page, and dashboard. For each screen, consider the user's goal, necessary information, actions, validation feedback, empty states, and mobile layout.

The client should be able to understand what the proposed interface will allow users to do. High-fidelity mockups are not required for this assignment.

### 5.4 Permissions and application structure

Plan which actions each role is allowed to perform. For example:

| Action | Staff | Manager |
| --- | --- | --- |
| View and register jobs | Yes | Yes |
| Mark ready jobs as collected | Yes | Yes |
| Cancel an active job | No | Yes |

This table is illustrative; in a real project, confirm all permissions with the client. Enforce authorization on the Laravel server, not just by hiding buttons.

Plan the major application modules and consider how routes, controllers, Form Requests, models, policies, Blade views, and business logic will work together. Avoid unnecessary complexity. Use the simplest maintainable design that meets the requirements.

### 5.5 Break the project into development tasks

Create GitHub Issues and organize them in GitHub Projects. Each task should have a clear outcome and, where applicable, a reference to the approved requirement.

| Task | Related requirement | Definition of done |
| --- | --- | --- |
| Create repair job registration form | FR-001 | Valid jobs are saved; invalid data is rejected. |
| Implement repair job search | FR-002 | Results match customer name or job number. |
| Implement collection workflow | FR-003, BR-001 | Valid transitions succeed; invalid transitions are rejected; tests pass. |
| Implement cancellation authorization | FR-004 | Only permitted managers can cancel active jobs; tests pass. |

Use a simple board with To Do, In Progress, and Done columns. A task is not done merely because its code has been written.

### Expected deliverables

- ERD with key attributes and relationships.
- Workflow diagrams for important business processes.
- UI wireframes for key screens.
- Permission and application design decisions where relevant.
- Development task breakdown and GitHub project board.

**Checkpoint 2 — Technical design review:** Explain how your proposed design supports the approved requirements. Obtain the technical lead's review and address required feedback before full implementation. Small experiments are allowed earlier to validate technical decisions.

### Common mistakes

- Designing the database before understanding the business rules.
- Creating an ERD that does not match the migrations or application behavior.
- Spending too much time on visual design while ignoring workflows and exceptions.
- Creating broad tasks such as “Build entire project” instead of manageable issues.

## 6. Phase 4 — Development

**Main question: How do we turn our design into a working application?**

Implement the approved requirements using the assigned technology stack. In Phase I, use Laravel 12, Blade, Tailwind CSS, JavaScript where needed, and MySQL. Vue.js and Inertia.js are reserved for Phase II.

### What you should do

1. Set up your Laravel project, GitHub repository, environment configuration, and database.
2. Implement migrations, models, relationships, factories or seeders, and authentication where required.
3. Develop the core modules in small increments.
4. Implement business rules, server-side validation, permissions, and error handling.
5. Write and run relevant automated tests as features are developed.
6. Commit meaningful changes and keep your GitHub project board updated.
7. Demonstrate working features and discuss blockers during weekly reviews.

For example, implement repair job registration first, then job search, then the status workflow. Complete the main business process before optional dashboard enhancements.

### Definition of done

Before marking a task Done, verify that:

- It satisfies the linked requirement and acceptance criteria.
- Relevant validation and authorization are implemented.
- Successful and unsuccessful scenarios have been checked.
- Relevant automated tests pass.
- The code has been committed and the project board updated.
- Any affected documentation has been updated.

### Working with AI

You may use AI for planning, coding, debugging, and testing. However, generated code is a proposal, not proof that a requirement is satisfied. Review it, test it, and be able to explain or modify it yourself. Never share secrets or private customer data with AI tools.

### Expected deliverables

- Working application features and source code in GitHub.
- Migrations, seeders, and relevant automated tests.
- Updated task board and weekly progress reports.

### Common mistakes

- Implementing only CRUD pages without the core business workflows.
- Enforcing rules only in JavaScript or Blade rather than on the server.
- Committing all changes at the end instead of recording meaningful progress.
- Treating AI-generated code as finished without reviewing it.

## 7. Phase 5 — Testing

**Main question: Does the application behave correctly and satisfy its requirements?**

Testing is not a one-time activity at the end of development. Test features as you build them, and perform broader verification before delivery.

### 7.1 Types of testing

| Type | Purpose |
| --- | --- |
| Unit testing | Verify isolated calculations or logic. |
| Feature testing | Verify Laravel application behavior, such as HTTP requests, authorization, validation, and database changes. |
| Manual testing | Check user workflows, interface behavior, responsiveness, and scenarios not covered by automated tests. |
| Regression testing | Verify that a change has not broken previously working features. |
| User Acceptance Testing (UAT) | Confirm with the client that the delivered application meets the agreed requirements. |

UAT is distinct from developer testing. For this assignment, formal client UAT takes place during the deployment and delivery phase.

### 7.2 Prepare test cases

A useful test case identifies the related requirement, preconditions, action, expected result, actual result, and status.

| Test ID | Requirement | Scenario | Expected result | Status |
| --- | --- | --- | --- | --- |
| TC-001 | FR-001 | Register a job with valid required data. | Job is saved and confirmation is shown. | Not run |
| TC-002 | FR-001 | Register a job with required data missing. | Validation error; no job is created. | Not run |
| TC-003 | FR-003, BR-001 | Mark a ready job as collected. | Status becomes Collected and collection time is recorded. | Not run |
| TC-004 | FR-003, BR-001 | Mark an in-progress job as collected. | Request rejected; status remains unchanged. | Not run |
| TC-005 | FR-004 | Staff attempts cancellation directly through the server endpoint. | Access denied; job remains unchanged. | Not run |

These are example test cases, not completed test results. Record what actually happened when you run each test. Test normal cases, invalid inputs, relevant boundary conditions, permissions, and business rule violations.

### 7.3 Automated Laravel Feature Tests

Write automated tests for critical business workflows, including both successful and unsuccessful scenarios. Use a separate test database or isolated testing configuration with fictional data. Verify relevant HTTP responses and database state; do not rely only on a successful response code.

Run your Laravel test suite using:

```bash
php artisan test
```

### 7.4 Record defects and retest

A defect report should include a short title, steps to reproduce, expected behavior, actual behavior, severity, and status. Fix the defect, rerun the affected tests, and check for regressions.

### Expected deliverables

- Automated Laravel Feature Tests for critical workflows.
- Manual test cases and actual test results.
- Defect records and retest results.

### Common mistakes

- Testing only successful scenarios.
- Claiming all tests passed without running them.
- Testing authorization only by checking whether buttons are visible.
- Running destructive tests against the live application database.

## 8. Phase 6 — Deployment

**Main question: Can the client access and use the application in a suitable live environment?**

Deployment makes the application available outside your local development machine. An application that works locally is not automatically ready for delivery.

### 8.1 Prepare the live application

Use an instructor-approved hosting environment. Prepare the deployment configuration, required PHP dependencies, database, built frontend assets, and storage access according to your project needs.

Before delivery, verify that:

- The application is accessible using its live URL and HTTPS.
- Production environment variables are configured securely and debug mode is disabled.
- Database migrations have been applied safely and fictional demonstration data is available.
- Authentication, permissions, key workflows, assets, and uploads (if applicable) work in the deployed environment.
- Credentials, application keys, and private data are not committed to GitHub.
- Deployment and installation instructions are documented.

Do not execute destructive database reset commands against a live database. Back up existing data before potentially disruptive changes.

### 8.2 Conduct User Acceptance Testing (UAT)

Present the deployed application to the client and verify it against the approved SRS and acceptance criteria.

Example acceptance record:

| Requirement | Client checks | Result |
| --- | --- | --- |
| FR-001 | Register a new repair job. | Pending |
| FR-003, BR-001 | Collect a ready job; reject collection of a job that is not ready. | Pending |
| FR-004 | Verify that only a manager can cancel an active job. | Pending |

Record actual results, feedback, and any incomplete requirements. Fix blocking defects and repeat the relevant UAT checks before requesting acceptance. New feature requests should be documented as proposed changes rather than silently treated as defects.

### Expected deliverables

- Live application URL and deployment documentation.
- UAT results and client feedback.
- Client acceptance or conditional acceptance record with any outstanding items.
- Final source code and project README.

**Checkpoint 3 — Client acceptance:** Demonstrate that the application meets the agreed requirements. Record the client's decision and disclose any incomplete or deferred work.

### Common mistakes

- Deploying for the first time immediately before the presentation.
- Leaving debug mode enabled or exposing credentials.
- Assuming that successful deployment means the client has accepted the application.

## 9. Phase 7 — Maintenance

**Main question: How do we keep the application working and respond to changes after delivery?**

Software development does not end when an application is deployed. Maintenance includes correcting defects, responding to feedback, improving reliability, and implementing agreed changes.

### Example

After acceptance, the repair shop requests a new filter that displays jobs received within a selected date range.

1. Record the request and clarify the expected behavior.
2. Check its impact on the existing design, tests, and schedule.
3. Obtain approval before implementing the scope change.
4. Implement the filter, add relevant tests, and check existing search behavior.
5. Deploy the update safely and record the change.

A defect occurs when the application fails to meet an existing agreed requirement. A change request introduces or modifies a requirement. Handle both transparently, but do not confuse them.

### Expected deliverables (when assigned)

- Bug reports or change requests and recorded decisions.
- Updated source code and documentation.
- Retest results and change records.

### Common mistakes

- Making unapproved changes to previously accepted behavior.
- Fixing a problem without testing affected features.
- Changing the live environment without preserving existing data.

## 10. How the Phases Connect

Requirements, design, development, and testing should remain connected throughout the project. This is called **requirements traceability**.

For example:

| Artifact | Example reference |
| --- | --- |
| Approved requirement | FR-003 — Staff can mark a ready repair job as collected. |
| Business rule | BR-001 — Collection is allowed only from Ready for Collection. |
| System design | Collection workflow diagram and repair job status data. |
| Development task | GitHub Issue: Implement collection workflow (FR-003, BR-001). |
| Test cases | TC-003 and TC-004. |
| Client acceptance | Demonstrate successful collection and rejected invalid transition. |

When a requirement changes, review the affected design, tasks, implementation, and tests. Use the same requirement IDs to keep the relationship clear. You do not need a complicated enterprise traceability tool.

## 11. Project Milestones and Approval Checkpoints

Follow the schedule in the [Project Assignment Guidelines](01-project-assignment.md). The following is a practical summary for the four-week Phase I project.

| Week | Main work | Expected outcome |
| --- | --- | --- |
| Week 1 | Planning, interview, requirements, design | Approved SRS and reviewed system design. |
| Week 2 | Application setup and core modules | Working core features and progress demonstration. |
| Week 3 | Main business workflows, rules, permissions, and ongoing testing | Agreed core scope implemented and ready for UAT. |
| Week 4 | Final testing, deployment, UAT, documentation, presentation | Live application, acceptance record, and final submission. |

Maintenance activities may take place during the final week or after presentation when assigned. Test and document throughout all four weeks.

```mermaid
flowchart TD
    A[Planning and requirements] --> B{Client approval}
    B -- Revise --> A
    B -- Approved --> C[System design]
    C --> D{Technical design review}
    D -- Revise --> C
    D -- Reviewed --> E[Development and testing]
    E --> F[Deployment and UAT]
    F --> G{Client acceptance}
    G -- Blocking defects --> E
    G -- Accepted or conditionally accepted --> H[Final delivery and maintenance]
```

The approval checkpoints provide feedback and reduce avoidable rework. They do not mean that all requirements or designs are permanently frozen. Record and agree on significant changes when necessary.

## 12. Getting Started With Your Assigned Project

Use this checklist immediately after receiving your Client Project Brief.

- [ ] Read the project assignment guidelines and your client brief.
- [ ] Write down the business problem, initial objectives, and expected users in your own words.
- [ ] Identify assumptions, risks, and questions that require clarification.
- [ ] Prepare your own client interview questions.
- [ ] Attend the interview and record the client's answers and decisions.
- [ ] Prepare and present your SRS for client approval.
- [ ] Prepare your ERD, workflows, wireframes, and task breakdown.
- [ ] Attend the technical design review and address feedback.
- [ ] Begin full implementation after the required review.

Remember: a successful software developer does not simply deliver code. A successful software developer understands the problem, builds a suitable solution, verifies its behavior, communicates clearly, and takes responsibility for the software delivered.

---

[Back to project overview](../README.md) · [Project Assignment Guidelines](01-project-assignment.md)
