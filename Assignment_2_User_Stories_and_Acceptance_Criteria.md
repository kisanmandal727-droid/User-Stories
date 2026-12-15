# User Stories and Acceptance Criteria

## Student Activity Management System

## 1. Problem and scope

The college needs a system to share cultural and sports events with students. Students should be able to apply for events, and administrators should be able to approve or reject their requests. The college should also be able to check how many students are taking part.
This assignment covers student accounts, finding events, creating events, approving participation requests, checking request status, and viewing reports.

## 2. Stakeholders

| Stakeholder | Role and responsibility |
|---|---|
| Student | Creates an account, finds events, applies for them, and checks the status of requests. |
| Event administrator | Creates, updates, and publishes events. They also approve or reject student requests. |
| Faculty coordinator | Checks student participation in events and uses reports for planning. |
| Management | Views overall participation details to help with college planning. |
| Tester (QA) | Checks whether the system works correctly, including errors and access permissions. |

## 3. Prioritized user story backlog

| ID | User story | Priority | Depends on |
|---|---|---|---|
| US-01 | As a student, I want to create an account using my college details so that I can use the system. | Must | None |
| US-02 | As a student, I want to log in and log out safely so that only I can access my account. | Must | US-01 |
| US-03 | As a student, I want to see and filter upcoming events so that I can find events I like. | Must | US-05 |
| US-04 | As a student, I want to apply for an event so that the administrator can review my request. | Must | US-02, US-03, US-05 |
| US-05 | As an event administrator, I want to create and publish events so that students can see the event details. | Must | Administrator access |
| US-06 | As an event administrator, I want to approve or reject student requests so that event participation can be managed. | Must | US-04, US-05 |
| US-07 | As a student, I want to see my past participation and request status so that I know which events I can attend. | Should | US-04, US-06 |
| US-08 | As a faculty coordinator, I want to view participation reports so that I can track student involvement and plan events. | Should | US-05, US-06 |

## 4. Acceptance criteria (Given-When-Then)

### US-01: Student Account Registration

**Story:** As a student, I want to create an account using my college details so that I can use the system.

1. **Given** a visitor is on the registration page, **when** they fill in all required details with a valid college email that is not already used, **then** the system creates the account and shows a confirmation.
2. **Given** the email is already registered, **when** the visitor submits the form, **then** the system does not create another account and shows a message that the email is already in use.
3. **Given** a required detail is missing or incorrect, **when** the visitor submits the form, **then** the system shows the error and does not create the account.

### US-02: Login and Logout

**Story:** As a student, I want to log in and log out safely so that only I can access my account and participation details.

1. **Given** a student has an active account, **when** they enter the correct email and password, **then** the system logs them in and opens the student dashboard.
2. **Given** the email or password is wrong, **when** the student tries to log in, **then** the system shows a general error message and does not log them in.
3. **Given** a student is logged in, **when** they click logout, **then** their session ends and they must log in again to open protected pages.

### US-03: Browse and Filter Events

**Story:** As a student, I want to see and filter upcoming events so that I can find events I like.

1. **Given** a student is logged in, **when** they open the events page, **then** the system shows published events that are yet to start, including the title, category, date, time, venue, and registration status.
2. **Given** the events page is open, **when** the student searches by title or selects category and date filters, **then** the system shows only events that match those choices.
3. **Given** no events match the search or filters, **when** the results are shown, **then** the system displays a message and lets the student change or clear the filters.

### US-04: Apply for an Event

**Story:** As a student, I want to apply for an event so that the administrator can review my request.

1. **Given** a student is logged in and registration is open with available seats, **when** they apply for the event, **then** the system creates one `Pending` request, reserves a seat, and shows confirmation.
2. **Given** the student has already applied for the event, **when** they try to apply again, **then** the system does not create a duplicate request and shows the current status.
3. **Given** registration is closed or all seats are filled, **when** the student tries to apply, **then** the system stops the request, explains the reason, and does not change the event count.

### US-05: Create and Publish an Event

**Story:** As an event administrator, I want to create and publish events so that students can see the event details.

1. **Given** an authorized administrator fills in the title, category, description, start and end times, venue, registration deadline, and seat limit, **when** they publish an event with valid details and a future start time, **then** the event is saved as `Published` and appears on the student events page.
2. **Given** some required details are missing or invalid, such as a zero seat limit, past start time, incorrect time range, or registration deadline after the start time, **when** the administrator tries to publish, **then** the system stops publication and shows what needs to be corrected.
3. **Given** an administrator saves an event as a draft, **when** a student opens the events page, **then** the draft is not shown to the student and can still be edited by an authorized administrator.

### US-06: Approve or Reject Participation Requests

**Story:** As an event administrator, I want to approve or reject student requests so that event participation can be managed.

1. **Given** an authorized administrator opens a `Pending` request, **when** they approve it, **then** the request changes to `Approved`, the decision and time are saved, and the student is notified.
2. **Given** an authorized administrator opens a `Pending` request, **when** they reject it and provide a reason, **then** the request changes to `Rejected`, the reason is saved and shown to the student, the reserved seat is released, and the student is notified.
3. **Given** another administrator has already made a decision, **when** someone tries to approve or reject the same request again, **then** the system does not make another change and shows the current status.

### US-07: Check Personal Participation Status

**Story:** As a student, I want to see my participation history and request status so that I know which events I can attend.

1. **Given** a student is logged in, **when** they open `My Participation`, **then** the system shows only their requests, with the event title, date, venue, and status.
2. **Given** an administrator has approved or rejected a request, **when** the student opens or refreshes `My Participation`, **then** the latest status and any rejection reason are shown.
3. **Given** a student has not applied for any event, **when** they open `My Participation`, **then** the system shows a helpful message and a link to browse events.

### US-08: View Participation Reports

**Story:** As a faculty coordinator, I want to view participation reports so that I can track student involvement and plan events.

1. **Given** a faculty coordinator or management user has permission, **when** they select an event or date range, **then** the system shows the number of `Pending`, `Approved`, and `Rejected` requests for each event.
2. **Given** a report is shown, **when** its totals are checked against the requests for the selected events and dates, **then** the counts match and requests outside the selected period are not included.
3. **Given** a user does not have permission to view reports, **when** they try to open one, **then** the system denies access and does not show participation details.

## 5. Definition of Ready (DoR)

A user story can be moved from `Backlog` to `To Do` when these points are checked:

- [ ] The story clearly says who needs something, what they need, and why.
- [ ] The team understands the work and its value, and its priority is decided.
- [ ] Acceptance criteria are clear and testable, including normal situations and possible errors.
- [ ] Dependencies, roles, data, and any outside services are identified. Important dependencies are planned or resolved.
- [ ] Any required screen design, field details, or rules are available.
- [ ] The team has estimated the work and believes it can be completed in one iteration.
- [ ] Privacy, access permissions, and security have been considered.

## 6. Definition of Done (DoD)

A user story is considered complete when these points are checked:

- [ ] All approved acceptance criteria are met.
- [ ] The code is reviewed and merged into the shared branch.
- [ ] Unit, integration, and acceptance tests pass, including important edge cases.
- [ ] User permissions, input checks, and privacy protections work correctly.
- [ ] Accessibility and supported-browser checks are completed where needed.
- [ ] No critical or high-priority bugs are left open. Any accepted minor issue is recorded.
- [ ] User and technical documentation are updated if needed.
- [ ] The build is deployed to the test environment, checked, and accepted by the product representative.

## 7. Agile Board Mapping

This board shows the planned starting point. The Must stories (US-01 to US-06) are placed in `To Do`. The Should stories (US-07 and US-08) are kept in `Backlog`. No stories are marked as in progress, under review, or completed because the features have not been shown as implemented.

![Agile board mapping for the Student Activity Management System](Assignment_2_Agile_Board.svg)

| Backlog | To Do | In Progress | Review | Done |
|---|---|---|---|---|
| US-07: Participation status; US-08: Reports | US-01: Registration; US-02: Login; US-03: Browse events; US-04: Apply for an event; US-05: Publish events; US-06: Review requests | No stories yet | No stories yet | No stories yet |

## 8. Assumptions and Business Rules

- Students can see only published events that have not started. Draft events are visible only to administrators.
- A pending request holds one seat. Pending and approved requests count toward the seat limit. If a request is rejected, the seat becomes available again.
- A student can apply only once for the same event.
- Event times follow the college's time zone. The registration deadline must be on or before the event start time.
- Students can see only their own participation details. Faculty coordinators and management must have permission to view reports.
- Rejection reasons are shown to the student. Reports show totals for the selected events or date range.

---

**Deliverables included:** Stakeholders, eight user stories with priorities, acceptance criteria for all eight stories, DoR and DoD checklists, and an Agile board mapping.

