# User Stories and Acceptance Criteria

## Student Activity Management System

**Course:** CS-371 VSC-P - Agile Process Lab  
**Prepared:** 15 December 2026

## 1. Problem and scope

An educational institution needs a consistent way to publish cultural and sports events, accept student participation requests, approve or reject those requests, and monitor participation. This backlog defines the main user needs and testable conditions for a first release. It covers student accounts, event discovery, event administration, participation approval, student status tracking, and participation reporting.

## 2. Stakeholders

| Stakeholder | Role and responsibility |
|---|---|
| Student | Creates an account, discovers events, requests participation, and checks the status of each request. |
| Event administrator | Creates, edits, and publishes events; reviews and decides participation requests. |
| Faculty coordinator | Monitors participation for assigned events and uses reports to coordinate student involvement. |
| Management | Reviews institution-level participation summaries to support planning and oversight. |
| System tester (QA) | Validates each story against its acceptance criteria, including errors, permissions, and boundary cases. |

## 3. Prioritized user story backlog

| ID | User story | Priority | Depends on |
|---|---|---|---|
| US-01 | As a student, I want to create an account with my institutional details, so that I can use the activity system. | Must | None |
| US-02 | As a student, I want to sign in and out securely, so that only I can access my account and participation details. | Must | US-01 |
| US-03 | As a student, I want to browse and filter upcoming events, so that I can find activities that interest me. | Must | US-05 |
| US-04 | As a student, I want to request a place at an event, so that the administrator can record and review my participation. | Must | US-02, US-03, US-05 |
| US-05 | As an event administrator, I want to create and publish events, so that students can see accurate event information. | Must | Administrator access |
| US-06 | As an event administrator, I want to approve or reject pending participation requests, so that event attendance is controlled and communicated. | Must | US-04, US-05 |
| US-07 | As a student, I want to view my participation history and request statuses, so that I know which events I am attending. | Should | US-04, US-06 |
| US-08 | As a faculty coordinator, I want to view participation reports, so that I can monitor involvement and support event planning. | Should | US-05, US-06 |

## 4. Acceptance criteria (Given-When-Then)

### US-01: Student account registration

**Story:** As a student, I want to create an account with my institutional details, so that I can use the activity system.

1. **Given** a visitor is on the registration form, **when** they submit all required fields with a valid, unused institutional email address, **then** the system creates one student account and displays a confirmation.
2. **Given** an account already uses the submitted email address, **when** the visitor submits the form, **then** the system does not create a duplicate and explains that the email is already registered.
3. **Given** a required field is missing or invalid, **when** the visitor submits the form, **then** the system identifies the field error and creates no account.

### US-02: Secure sign-in and sign-out

**Story:** As a student, I want to sign in and out securely, so that only I can access my account and participation details.

1. **Given** a student has an active account, **when** they submit the correct email and password, **then** the system creates an authenticated session and opens the student dashboard.
2. **Given** the submitted credentials are incorrect, **when** the student attempts to sign in, **then** the system shows a generic error, creates no session, and does not reveal which credential was wrong.
3. **Given** a student is signed in, **when** they choose to sign out, **then** the current session is invalidated and protected pages require sign-in again.

### US-03: Browse and filter upcoming events

**Story:** As a student, I want to browse and filter upcoming events, so that I can find activities that interest me.

1. **Given** a student is signed in, **when** they open the events page, **then** the system lists published events with a future start time and shows each event's title, category, date and time, venue, and registration status.
2. **Given** the events page is open, **when** the student searches by title or applies category and date filters, **then** every displayed event matches the entered search and all selected filters.
3. **Given** no published upcoming event matches the search or filters, **when** the results are displayed, **then** the system shows a clear empty-state message and allows the student to change or clear the filters.

### US-04: Request event participation

**Story:** As a student, I want to request a place at an event, so that the administrator can record and review my participation.

1. **Given** a signed-in student opens a published event whose registration window is open and whose capacity has not been reached, **when** they submit a participation request, **then** the system creates one `Pending` request, reserves one place, and displays a confirmation.
2. **Given** the student already has a request for the event, **when** they try to register again, **then** the system keeps the existing request, creates no duplicate, and displays its current status.
3. **Given** registration is closed or capacity has been reached, **when** the student attempts to request a place, **then** the system prevents submission, explains why, and leaves event counts unchanged.

### US-05: Create and publish an event

**Story:** As an event administrator, I want to create and publish events, so that students can see accurate event information.

1. **Given** an authorized administrator enters a title, category, description, start and end time, venue, registration deadline, and positive capacity, **when** the event is published with a future start time and a valid time range, **then** it is saved as `Published` and appears in the student event list.
2. **Given** required information is missing, capacity is not positive, the start time is not in the future, the end time is not after the start, or the registration deadline is after the start, **when** the administrator attempts to publish, **then** the system blocks publication and identifies the invalid field or rule.
3. **Given** an administrator saves an event as a draft, **when** a student views the events page, **then** the draft is not visible to the student and remains editable by an authorized administrator.

### US-06: Approve or reject participation

**Story:** As an event administrator, I want to approve or reject pending participation requests, so that event attendance is controlled and communicated.

1. **Given** an authorized administrator opens a `Pending` request, **when** they approve it, **then** the request changes to `Approved`, the decision and time are recorded, and the student is notified.
2. **Given** an authorized administrator opens a `Pending` request, **when** they reject it with a reason, **then** the request changes to `Rejected`, the reason is recorded and shown to the student, the reserved place is released, and the student is notified.
3. **Given** another administrator has already decided the request, **when** a stale approval or rejection is submitted, **then** the system makes no second change and shows the request's current status.

### US-07: View personal participation status

**Story:** As a student, I want to view my participation history and request statuses, so that I know which events I am attending.

1. **Given** a student is signed in, **when** they open `My Participation`, **then** the system lists only that student's requests with event title, date, venue, and current status.
2. **Given** an administrator has approved or rejected one of the student's requests, **when** the student next loads or refreshes `My Participation`, **then** the updated status and any rejection reason are displayed.
3. **Given** the student has no participation requests, **when** they open `My Participation`, **then** the system displays a helpful empty state and a link to browse events.

### US-08: Review participation reports

**Story:** As a faculty coordinator, I want to view participation reports, so that I can monitor involvement and support event planning.

1. **Given** a faculty coordinator or management user has reporting permission, **when** they select an event or date range, **then** the system displays participation totals by event, including `Pending`, `Approved`, and `Rejected` requests.
2. **Given** a report is displayed, **when** its totals are compared with the requests for the selected events and period, **then** each status count matches the underlying records and the report excludes records outside the selected period.
3. **Given** a user without reporting permission requests the report, **when** the system checks access, **then** access is denied and no participation data is disclosed.

## 5. Definition of Ready (DoR)

A story may move from the backlog into `To Do` only when all applicable checks pass:

- [ ] The story has one clear user, goal, and value statement in the agreed format.
- [ ] The scope and business value are understood, and a product representative has prioritized it.
- [ ] Acceptance criteria are written in testable Given-When-Then language and cover normal behavior and important failure cases.
- [ ] Dependencies, affected roles, required data, and external services are identified; blocking dependencies are resolved or scheduled.
- [ ] Any required screen flow, field definitions, or content rules are available to the team.
- [ ] The team has estimated the work and agrees that it can be completed within an iteration.
- [ ] Privacy, authorization, and security considerations have been reviewed for the story.

## 6. Definition of Done (DoD)

A story is complete only when all applicable checks pass:

- [ ] The implementation satisfies every approved acceptance criterion.
- [ ] Code is reviewed and merged into the shared branch.
- [ ] Unit and integration tests pass; acceptance checks pass for the story's normal and edge cases.
- [ ] Role permissions, input validation, and privacy protections behave as specified.
- [ ] Relevant accessibility and supported-browser checks are complete.
- [ ] No unresolved critical or high-severity defect remains; any accepted lower-severity issue is recorded.
- [ ] User and technical documentation are updated where the change affects them.
- [ ] The build is deployed to the test environment, passes a smoke check, and is accepted by the product representative.

## 7. Agile board mapping

The diagram is a proposed initial planning snapshot. `US-01` through `US-06` are placed in `To Do` as the first-release Must stories; `US-07` and `US-08` remain in `Backlog` as Should stories. No story is shown as in progress, under review, or done, so the diagram does not claim that application features have been implemented.

![Agile board mapping for the Student Activity Management System](Assignment_2_Agile_Board.svg)

| Backlog | To Do | In Progress | Review | Done |
|---|---|---|---|---|
| US-07: Participation status; US-08: Reports | US-01: Registration; US-02: Sign-in; US-03: Browse events; US-04: Request a place; US-05: Publish events; US-06: Review requests | No stories yet | No stories yet | No stories yet |

## 8. Assumptions and business rules

- Only published events with a future start time appear to students; drafts remain private to administrators.
- A pending request reserves one place. Pending and approved requests count toward capacity; rejecting a request releases its place.
- Each student may have at most one request for a given event.
- Event times use the institution's configured time zone, and the registration deadline must be no later than the event start.
- Students can view only their own participation records. Faculty coordinators and management need an authorized reporting role to view reports.
- Rejection reasons are visible to the affected student; reports show status totals and are limited to the selected event or date range.

---

**Deliverables included:** stakeholder register, eight prioritized user stories, Given-When-Then acceptance criteria for all eight stories, DoR and DoD checklists, and an Agile board diagram.

