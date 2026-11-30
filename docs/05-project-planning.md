# Part D: Project Planning
## Application of a Hybrid Agile Process to MaizeCare AI

## 1. Introduction

This section presents the project planning approach for applying a tailored hybrid Agile process to our AI-Based Maize Disease Detection System (MaizeCare AI).

The project involves three interconnected technical components: AI-based maize disease diagnosis, a farmer-facing Progressive Web Application (PWA), and agricultural advisory and notification services.

Our team consists of three software engineering students with different technical responsibilities. Because these components have dependencies and require coordination, we will combine plan-driven project management with selected Agile practices.

The planning stage establishes the project scope, Work Breakdown Structure (WBS), four-sprint implementation schedule, risk register, and design approach.

## 2. Project Scope

### 2.1 Project Objective

The objective is to apply and evaluate a hybrid software development process while implementing, improving, and testing selected components of MaizeCare AI over four iterations.

The process combines:

- Plan-driven governance for project scope, architecture, milestones, and risk management.
- Scrum for sprint planning, progress communication, reviews, and retrospectives.
- Kanban for visualizing tasks and managing workflow.
- Extreme Programming (XP) practices for code reviews, testing, and continuous integration.

### 2.2 In-Scope Components

**Component 1: AI-Based Maize Disease Diagnosis**

This component enables users to submit maize leaf images and receive disease classification results.

Planned activities include:

- Review the existing maize image validation process.
- Review the disease classification model.
- Verify the four supported classification outcomes: Blight, Common Rust, Gray Leaf Spot, and Healthy.
- Test image validation and classification behavior.
- Improve identified problems where necessary.
- Verify communication between the AI model and the diagnosis interface or backend.

**Component 2: Farmer-Facing PWA and Offline Functionality**

This component provides a mobile-friendly interface that farmers can access through supported browsers and install as a Progressive Web Application.

Planned activities include:

- Review responsive farmer-facing interfaces.
- Verify PWA manifest and installation behavior.
- Test service-worker caching.
- Review offline access to supported application features.
- Test offline diagnosis or synchronization functionality where supported.
- Improve identified usability and connectivity problems.

**Component 3: Agricultural Advisory and Notifications**

This component provides agricultural guidance and communication to farmers.

Planned activities include:

- Review the existing agricultural advisory functionality.
- Verify the integration of weather-related information.
- Test advisory generation and presentation.
- Review in-app notification functionality.
- Verify notification status and delivery behavior where supported.
- Test integration between backend services and the farmer interface.

### 2.3 Out-of-Scope Activities

The following activities are outside the practical implementation scope of this assignment unless the team explicitly approves a change:

- Developing a completely new maize disease dataset from scratch.
- Replacing the entire existing technology stack.
- Rebuilding the complete MaizeCare AI application.
- Implementing an enterprise-level SAFe or LeSS organizational structure.
- Purchasing commercial project management software.
- Deploying unapproved production infrastructure.

### 2.4 Expected Deliverables

At the end of the four iterations, our team expects to produce:

1. A tested and documented AI diagnosis component.
2. A tested farmer-facing PWA with verified supported offline capabilities.
3. Tested agricultural advisory and notification functionality.
4. Integrated improvements across the three components.
5. GitHub issue, commit, pull-request, and sprint records.
6. Four sprint reviews and retrospective records.
7. Delivery metrics and evidence for the final evaluation.

All deliverables will be marked complete only after their acceptance criteria have been verified.

## 3. Work Breakdown Structure (WBS)

The Work Breakdown Structure divides the assignment implementation into manageable work packages.

| WBS ID | Work Package | Main Activities | Responsible Member |
|---|---|---|---|
| 1.0 | Project planning | Scope, architecture, backlog, and risks | Niigusu |
| 1.1 | Process setup | GitHub Projects, workflow, working agreement | Niigusu |
| 2.0 | AI diagnosis | Model assessment, validation, classification tests | Rediet |
| 2.1 | AI integration | Diagnosis API and frontend integration testing | Rediet and Niigusu |
| 3.0 | Farmer PWA | Responsive interface, manifest, installation testing | Samueal |
| 3.1 | Offline functionality | Caching, offline behavior, synchronization testing | Samueal and Niigusu |
| 4.0 | Advisory and notifications | Advisory, weather, and notification verification | Niigusu |
| 4.1 | Component integration | Cross-component integration and testing | All members |
| 5.0 | Quality assurance | Functional tests, defect correction, regression testing | All members |
| 6.0 | Evaluation | Velocity, cycle time, burndown, cumulative flow, retrospectives | All members |
| 7.0 | Final documentation | Report, appendices, slides, and demonstration | All members |

The WBS responsibilities identify task ownership. They do not prevent other members from reviewing, testing, or assisting with tasks.

## 4. Four-Sprint Implementation Schedule

The practical implementation will use four one-week iterations during Weeks 2–5 of the six-week assignment.

### 4.1 Sprint 1: Baseline Assessment and AI Diagnosis

**Duration:** Week 2

**Sprint objective:** Establish the project baseline and verify the existing AI-based maize disease diagnosis functionality.

Planned activities:

- Create the initial product backlog.
- Review the existing AI model and image validation process.
- Verify the four disease classification outcomes.
- Test valid maize images and unrelated images.
- Review diagnosis API integration.
- Record existing defects and technical limitations.

Main responsibility:

- Rediet: AI model assessment and testing.
- Niigusu: API and integration verification.
- Samueal: Diagnosis interface assessment.

Expected deliverables:

- Documented AI diagnosis baseline.
- Test cases and test results.
- Identified defects and improvement tasks.
- Sprint review and retrospective records.

Acceptance criteria:

- The four supported diagnosis classes are documented.
- Valid and invalid image behavior is tested.
- Test results are recorded.
- Identified defects are entered into the project backlog.

### 4.2 Sprint 2: Farmer Interface and PWA

**Duration:** Week 3

**Sprint objective:** Verify and improve the farmer-facing interface and PWA behavior.

Planned activities:

- Review responsive interface behavior.
- Verify application manifest configuration.
- Test PWA installation.
- Inspect service-worker registration.
- Test supported offline application behavior.
- Review farmer usability and navigation.

Main responsibility:

- Samueal: Frontend and PWA assessment and implementation.
- Niigusu: Authentication and backend integration.
- Rediet: Diagnosis interface and AI integration testing.

Expected deliverables:

- Tested responsive farmer interface.
- Verified PWA installation behavior.
- Offline functionality test results.
- Documented defects and improvements.

Acceptance criteria:

- The interface is tested on supported mobile and desktop screen sizes.
- PWA installation behavior is verified on a supported browser.
- Offline behavior is tested and documented.
- No duplicate service-worker registration is introduced.

### 4.3 Sprint 3: Agricultural Advisory and Integration

**Duration:** Week 4

**Sprint objective:** Verify agricultural advisory, weather-related information, notifications, and integration between project components.

Planned activities:

- Review agricultural advisory functionality.
- Test weather data integration.
- Verify advisory presentation.
- Test in-app notification behavior.
- Review backend and frontend communication.
- Perform cross-component integration testing.

Main responsibility:

- Niigusu: Backend, advisory, and integration.
- Samueal: Advisory and notification interface.
- Rediet: Diagnosis and AI integration verification.

Expected deliverables:

- Advisory functionality test results.
- Weather integration test results.
- Notification test results.
- Cross-component integration evidence.

Acceptance criteria:

- Advisory functionality is tested using documented scenarios.
- Weather-related behavior is tested where the external service is available.
- Notification behavior is verified.
- Integration defects are documented and prioritized.

### 4.4 Sprint 4: Quality Improvement and Final Demonstration

**Duration:** Week 5

**Sprint objective:** Improve overall quality, resolve prioritized defects, and prepare a reproducible project demonstration.

Planned activities:

- Resolve high-priority defects.
- Perform regression testing.
- Review code quality and pull requests.
- Verify integrated diagnosis, PWA, and advisory functionality.
- Collect final sprint metrics.
- Complete the final retrospective.
- Prepare a reproducible demonstration.

Main responsibility:

- All members participate in testing, review, and integration.

Expected deliverables:

- Integrated and tested application components.
- Regression test results.
- Final sprint review.
- Final retrospective and improvement records.
- Demonstration instructions and evidence.

Acceptance criteria:

- All critical defects identified for the assignment are either resolved or explicitly documented.
- Regression tests are executed and results recorded.
- All three components are demonstrated or their limitations are explained.
- Required sprint records and metrics are collected.

## 5. Risk Register

Risk management is necessary because the project contains interconnected AI, backend, frontend, and external-service components.

The following register identifies potential risks, their impact, and planned mitigation actions.

| ID | Risk | Probability | Impact | Mitigation Strategy | Owner |
|---|---|---|---|---|---|
| R1 | Delayed collaboration because team members do not accept repository invitations | Medium | High | Send reminders and provide clear responsibilities and onboarding instructions | Niigusu |
| R2 | AI model produces incorrect disease predictions | Medium | High | Test representative images, record errors, and review model limitations | Rediet |
| R3 | Integration problems between AI, backend, and frontend | High | High | Use defined API contracts, regular integration, and shared testing | Niigusu |
| R4 | PWA offline functionality does not work consistently | Medium | High | Test supported browsers, inspect service-worker caching, and document limitations | Samueal |
| R5 | External weather service becomes unavailable | Medium | Medium | Handle API failures, use test scenarios, and distinguish live data from test data | Niigusu |
| R6 | Notification delivery failures | Medium | Medium | Test notification permissions, backend responses, and delivery logs | Niigusu |
| R7 | Sprint tasks exceed available time | Medium | High | Prioritize backlog items and use realistic sprint commitments | All members |
| R8 | Unequal participation among team members | Medium | High | Assign visible tasks, review individual contributions, and record meeting decisions | All members |
| R9 | Incomplete or unreliable sprint metrics | Medium | High | Maintain accurate issue status, timestamps, and sprint records | Niigusu |
| R10 | Regression defects appear after integration | Medium | High | Run automated and manual regression tests before accepting changes | All members |

Probability and impact values are initial planning estimates. They will be reviewed and updated during sprint retrospectives.

## 6. Design Approach

### 6.1 Selected Hybrid Process

Our team will use a hybrid software development process that combines plan-driven and Agile practices.

The plan-driven component establishes the project scope, initial architecture, major milestones, technical dependencies, and risk register.

The Agile component allows the team to develop and verify improvements incrementally through four one-week iterations.

The selected practices are:

| Practice | Purpose | Application |
|---|---|---|
| Plan-driven governance | Provide project control | Scope, WBS, milestones, and risk register |
| Scrum | Organize iterative delivery | Sprint planning, reviews, and retrospectives |
| Kanban | Visualize and manage workflow | GitHub Projects board and task statuses |
| XP | Improve engineering quality | Code reviews, testing, and continuous integration |

### 6.2 Proposed System Architecture

MaizeCare AI follows a modular architecture consisting of a farmer-facing frontend, backend services, an AI diagnosis component, a database, and external services.

The main components are:

1. **Frontend/PWA:** Provides farmer authentication, image submission, diagnosis results, advisory information, and notifications.
2. **Backend API:** Handles authentication, application business logic, diagnosis requests, advisory operations, and notification management.
3. **AI/ML component:** Validates maize images and classifies supported disease categories.
4. **Database:** Stores application users, diagnosis history, and other required application records.
5. **External services:** Provide weather information and notification delivery capabilities where configured.

The frontend communicates with backend services through APIs. The backend coordinates diagnosis operations and communicates with the AI component. Application data is stored in the database, while external services provide additional functionality.

### 6.3 Proposed Development Workflow

The team will use the following workflow:

**Product Backlog → Sprint Planning → In Progress → Code Review → Testing → Done**

GitHub Projects will be used to track tasks and their status.

Each implementation task should have:

- A clear description.
- An assigned owner.
- Acceptance criteria.
- A priority.
- A sprint assignment.
- Relevant pull requests or testing evidence.

### 6.4 Quality Assurance Approach

Quality assurance will be performed throughout all four iterations rather than postponed until the end.

Our testing activities will include:

- Unit testing for individual functions and modules.
- Integration testing for communication between components.
- Functional testing for user-visible requirements.
- Regression testing after changes.
- Responsive interface testing.
- Offline behavior testing.
- AI model validation and classification testing.

The team will record test results and distinguish passed, failed, blocked, and untested cases.

### 6.5 Definition of Done

A task can be marked Done only when:

1. Its acceptance criteria have been satisfied.
2. The implementation or documentation is complete.
3. Relevant tests have been executed.
4. Test results have been recorded.
5. Code changes have been reviewed where applicable.
6. The change has been integrated into the appropriate branch.
7. Relevant documentation has been updated.

### 6.6 Measurement and Process Improvement

We will collect project-management evidence through GitHub Projects and repository history.

The following metrics will be used:

- **Velocity:** Number of completed estimation points per sprint.
- **Cycle Time:** Time between starting and completing a task.
- **Burndown:** Remaining estimated work throughout a sprint.
- **Cumulative Flow:** Distribution of work across workflow states over time.
- **Retrospective Actions:** Improvements agreed upon and their completion status.

Metrics will be collected from actual task histories and sprint records. We will not create estimated historical performance values and present them as actual results.

At the end of each sprint, the team will review its progress and select practical improvement actions for the following iteration.

## 7. Conclusion

This project plan provides a structured approach for applying a hybrid Agile process to MaizeCare AI.

The Work Breakdown Structure distributes responsibilities across the three team members. The four-sprint schedule organizes practical implementation around AI diagnosis, farmer-facing PWA functionality, agricultural advisory, and final quality improvement.

The risk register identifies possible technical and coordination problems, while the design approach defines how plan-driven governance, Scrum, Kanban, and XP will work together.

The team will use this plan as the baseline for implementation and evaluation. Any approved changes will be documented so that the final evaluation reflects the actual work completed.
