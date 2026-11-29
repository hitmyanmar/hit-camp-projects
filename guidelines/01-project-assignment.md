# Project Assignment Guidelines

**HiT Myanmar — 1-Year Software Developer Career Camp**  
**Individual Software Development Project — Phase I: Laravel Blade**

## 1. Assignment Overview

In this assignment, you will act as a software developer responsible for delivering a web application for a simulated client.

You will receive a business problem rather than a complete technical specification. Your responsibility is to understand the business, gather requirements, design a solution, develop the application, test it, and deliver a working product.

This is an individual project. You are responsible for your own implementation, documentation, decisions, and delivery.

| Item | Details |
| --- | --- |
| Project type | Individual |
| Duration | 4 weeks |
| Development approach | Software Development Life Cycle (SDLC) |
| Backend | Laravel 12 |
| Frontend | Blade, Tailwind CSS, JavaScript where necessary |
| Database | MySQL |
| Version control | Git and GitHub |
| Task management | GitHub Issues and GitHub Projects |
| Final delivery | Live application, source code, documentation, and presentation |

The instructor will announce the official start date, submission deadline, and review schedule. The weekly milestones below are relative to the project start date.

## 2. Project Allocation

Each student will be assigned one of the following projects. Project preferences may be submitted before allocation; the instructor will confirm the final assignments. No two students will work on the same project in this phase.

| Project ID | Project Name |
| --- | --- |
| PRJ-001 | Library Management System |
| PRJ-002 | Student Attendance & Leave Management System |
| PRJ-003 | Personal Finance Management System |
| PRJ-004 | Clinic Appointment Management System |
| PRJ-005 | Learning Management System |
| PRJ-006 | Hotel Reservation Management System |

Each student will receive a Client Project Brief containing the business background, current problems, objectives, and initial scope.

The brief is a starting point for requirement analysis, not a complete list of features. Do not assume that every feature found in similar applications is required by your client.

## 3. Roles and Responsibilities

### Client

The instructor acting as the client will explain the business problem, answer requirement questions, confirm business rules and priorities, approve the initial requirements, and review the delivered application.

### Technical Lead

The instructor acting as the technical lead will review system designs, provide technical guidance, review code and progress, and help identify risks and implementation problems.

### Software Developer (Student)

You are responsible for:

- Preparing and conducting client interviews.
- Documenting requirements, assumptions, and decisions.
- Designing the database, workflows, and user interfaces.
- Planning tasks and managing your progress.
- Implementing, testing, deploying, and documenting the application.
- Communicating blockers, risks, and scope changes early.
- Responding to feedback and explaining your technical decisions.

The client and technical lead may guide you, but they will not design or implement the application on your behalf.

## 4. Project Development Process

Follow the seven SDLC phases below. These phases are iterative: you may revisit earlier decisions when new information becomes available.

### 4.1 Planning

Read your project brief, understand the business problem, identify the expected users, and prepare an initial project scope and interview questions.

**Deliverables:** Initial scope, objectives, and client interview questions.

### 4.2 Requirement Analysis

Attend a client interview. Clarify user roles, business workflows, required data, permissions, rules, exceptions, reports, and priorities. Record unanswered questions and confirm them with the client.

Prepare a lightweight Software Requirements Specification (SRS) with functional and non-functional requirements, business rules, scope, assumptions, and measurable acceptance criteria. Give requirements unique IDs so they can be linked to development tasks and test cases.

**Deliverables:** Client interview notes and SRS.

**Checkpoint 1 — Requirements approval:** Obtain client approval of the initial scope and requirements before moving to detailed system design. Document any unresolved items and their agreed treatment.

### 4.3 System Design

Design the application based on the approved requirements. Consider the database structure, relationships, data integrity, workflows, permissions, and user interfaces. Break the work into manageable development tasks.

**Deliverables:**

- Entity Relationship Diagram (ERD), including key attributes and relationships.
- Workflow diagrams for important business processes, including exceptions.
- UI wireframes for key screens; high-fidelity designs are not required.
- Development task breakdown and GitHub project board.

**Checkpoint 2 — Technical design review:** Present your design to the technical lead. Address required feedback before starting full implementation. Small technical experiments are allowed earlier when needed to validate a design.

### 4.4 Development

Implement the approved requirements using the required technology stack. Work in small, testable increments, update your project board, commit meaningful changes, and demonstrate working features during progress reviews.

**Deliverables:** Source code, migrations, seeders, working features, and weekly progress reports.

### 4.5 Testing

Test normal workflows, invalid inputs, boundary conditions, permissions, and important business rules. Fix identified defects and retest affected features.

Write automated Laravel Feature Tests for critical workflows, including relevant success and failure scenarios. Maintain a record of manual test cases and results.

**Deliverables:** Automated tests, manual test cases, test results, and defect records.

### 4.6 Deployment

Deploy your application to an instructor-approved live hosting environment. Configure production settings securely, prepare demonstration data, and verify the deployed application.

Conduct User Acceptance Testing (UAT) with the client using the approved requirements and acceptance criteria. Record passed and failed items, fix blocking defects, and obtain the client's final acceptance or conditional acceptance.

**Deliverables:** Live application URL, deployment instructions, UAT results, and client acceptance record.

**Checkpoint 3 — Client acceptance:** Demonstrate that the delivered application satisfies the agreed requirements. Any incomplete items must be disclosed and recorded.

### 4.7 Maintenance

Respond to client feedback, fix defects, and implement agreed minor changes. Record what changed and retest the affected functionality.

The instructor may assign a small maintenance task during the final week or after the final presentation.

**Deliverables:** Change records, updated source code, and retest results, when applicable.

## 5. Project Timeline and Milestones

The project is planned for four weeks alongside your ongoing camp lessons. Focus on the approved core features before optional improvements. Report scheduling or scope risks as early as possible.

| Week | Main activities | Required milestone |
| --- | --- | --- |
| Week 1 | Planning, client interview, requirement analysis, system design | Approved SRS, reviewed ERD, workflows, wireframes, and task breakdown |
| Week 2 | Application setup, database implementation, authentication where required, core modules | Demonstration of working core features |
| Week 3 | Main business workflows, business rules, permissions, reports where required, ongoing testing | Agreed core scope implemented and ready for acceptance testing |
| Week 4 | Final testing, bug fixes, deployment, UAT, documentation, presentation | Live application and final submission |

Testing and documentation should take place throughout the project, not only in the final week.

## 6. Technical Requirements

### Required Technology Stack

- Laravel 12 and PHP compatible with the framework and course environment.
- Blade templates and reusable Blade layouts or components.
- Tailwind CSS for styling and responsive layouts.
- JavaScript where necessary for client-side interactions.
- MySQL for persistent application data.
- Git and GitHub for version control.

Do not use Vue.js, Inertia.js, React, or another SPA framework for this assignment. Do not replace the Laravel Blade application with an alternative application framework. Any additional dependency that significantly changes the application architecture must be approved by the technical lead.

### Implementation Standards

- Use Laravel conventions for routes, controllers, models, migrations, and views.
- Define appropriate Eloquent relationships and database constraints.
- Validate all relevant user input on the server; use Form Requests where appropriate.
- Implement authentication and authorization according to the agreed user roles and requirements. Enforce permissions on the server, not only in the interface.
- Protect against common vulnerabilities, including CSRF, unauthorized access, unsafe output, and insecure file uploads where applicable.
- Use database transactions for related writes that must succeed or fail together.
- Keep business rules understandable, maintainable, and testable.
- Provide useful validation messages, feedback, and error handling.
- Implement search, filtering, pagination, dashboard summaries, and reports where they support approved requirements.
- Ensure essential workflows are usable on desktop and mobile devices.
- Use seeders or factories to provide fictional demonstration data.

A collection of CRUD screens alone is not sufficient. Your application must implement the key business workflows and rules agreed with the client.

## 7. GitHub and Project Management

Create an individual GitHub repository for your application using a clear project-based name, such as `library-management-system`.

- Give your instructors access to the repository and project board.
- Use GitHub Issues to track features, bugs, and other tasks.
- Use a GitHub Projects board with at least **To Do**, **In Progress**, and **Done** columns.
- Keep issues small enough to review and link them to requirement IDs where applicable.
- Commit regularly with meaningful commit messages.
- Keep your main branch in a working state; use feature branches where appropriate.
- Maintain an up-to-date `README.md` with setup and usage instructions.
- Never commit `.env`, passwords, API keys, real client information, or other secrets.
- Provide a safe `.env.example` with placeholder configuration values.

A suggested structure for project-specific documentation is:

```text
your-project/
├── README.md
├── docs/
│   ├── requirements/
│   │   ├── client-interview-notes.md
│   │   └── srs.md
│   ├── design/
│   │   ├── erd.png
│   │   ├── workflows/
│   │   └── wireframes/
│   ├── progress/
│   ├── testing/
│   ├── deployment.md
│   └── change-log.md
└── ... (Laravel application files)
```

Equivalent document formats or external design links are acceptable if they are organized, accessible to instructors, and referenced from your project repository.

## 8. Weekly Progress Reviews

Attend a weekly progress review with the technical lead. Before each review, update your project board and prepare a short progress report containing:

- Completed work and a demonstration of working features.
- Work currently in progress.
- Blockers, defects, and decisions requiring clarification.
- Changes to requirements or scope, if any.
- Planned tasks for the next week.

Be prepared to explain your database design, business logic, implementation decisions, and test results. Report problems honestly rather than hiding unfinished work.

## 9. Requirement Changes and Communication

The approved SRS is the baseline for the project, not an unchangeable contract.

When a requirement is unclear, ask the client instead of inventing a business rule. If a new request or discovery changes the agreed scope, document the proposed change, its reason, and its impact on time and implementation. Obtain client approval and discuss technical impact with the technical lead before committing to significant changes.

Prioritize essential requirements. Optional features may be deferred with client agreement so that the core application can be delivered on time.

## 10. Use of AI Tools and Individual Work

AI tools are allowed for requirement analysis support, planning, coding, debugging, testing, and documentation.

You must:

- Understand, review, and test every AI-generated solution you include.
- Verify that generated code and documentation match the actual approved requirements.
- Be able to explain, debug, and modify your implementation independently.
- Avoid sharing secrets, personal information, or confidential data with AI tools.
- Acknowledge significant third-party code, libraries, or resources where appropriate and respect their licenses.

You may discuss concepts with classmates and seek instructor guidance, but you must not submit another student's work or present a copied application as your own.

During a review, the instructor may ask you to explain a selected feature or make a small modification to demonstrate your understanding.

## 11. Final Submission Checklist

Submit the following by the announced deadline. Include links to the deliverables in your project README or final submission message.

### Requirements and Design

- [ ] Client interview notes.
- [ ] Approved SRS, including any agreed changes.
- [ ] ERD, workflow diagrams, and UI wireframes.
- [ ] Reviewed task breakdown and GitHub project board.

### Application and Development

- [ ] GitHub repository URL and instructor access.
- [ ] Completed application with migrations and seeders.
- [ ] Weekly progress reports and meaningful Git commit history.
- [ ] Project README with setup instructions, features, and test instructions.

### Testing and Delivery

- [ ] Manual test cases and recorded results.
- [ ] Automated Feature Tests for critical business rules.
- [ ] UAT results, acceptance record, and disclosed outstanding issues.
- [ ] Live application URL and deployment documentation.
- [ ] Demo account access provided privately to instructors, if required.
- [ ] Final presentation materials.
- [ ] Maintenance or change records, if assigned before submission.

Use fictional demonstration data, particularly for financial, student, and patient records. Do not publish real personal information or expose privileged demo accounts publicly.

## 12. Final Presentation

Each student will have approximately 20–30 minutes, including questions and answers, to present the project.

Cover the business problem and objectives, agreed requirements, database and system design, live application demonstration, important technical decisions, testing and UAT results, known limitations, and possible improvements.

Demonstrate at least one complete core business workflow, not just individual CRUD screens. Be prepared to explain selected code and answer both client and technical questions.

## 13. Project Assessment

The project will be evaluated on the following criteria. Detailed scoring descriptions will be provided in the separate assessment rubric.

| Assessment criterion | Weight |
| --- | ---: |
| Requirement analysis and database/system design | 15% |
| Code quality and architecture | 20% |
| Feature completeness | 25% |
| Business logic implementation | 15% |
| UI/UX and responsiveness | 10% |
| Testing and security | 5% |
| Git, documentation, and deployment | 5% |
| Final project presentation | 5% |
| **Total** | **100%** |

Features will be assessed against the approved requirements and acceptance criteria, not against unrequested features. The instructor will consider both the delivered software and your ability to demonstrate an effective development process and understanding of your own work.

## 14. Getting Started

1. Read this document and the repository README.
2. Receive and study your assigned Client Project Brief.
3. Prepare an initial scope and questions for the client.
4. Attend your client interview and document the findings.
5. Prepare your SRS and submit it for client approval.
6. Complete the system design and attend the technical design review.
7. Begin full development after the required reviews.

**Your responsibility is to deliver a solution to the client's business problem, not simply to write code.**

---

**HiT Myanmar**  
1-Year Software Developer Career Camp  
https://hitmyanmar.com
