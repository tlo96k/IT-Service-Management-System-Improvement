# User Stories & Backlog

## Purpose

The purpose of this backlog is to translate the prioritized business and system requirements into user stories that represent the needs of the primary users of the IT service management solution.

The stories are organized around the major ITSM capabilities identified during the analysis.

---

## Epic 1 — IT Request Management

### US-01 — Submit IT Request

**As an employee,**  
I want to submit an IT request through a centralized system,  
**so that** I can report an issue or request assistance without relying on informal communication.

**Priority:** Must Have

**Related Requirement:** FR-01

**Acceptance Criteria:**
- Employee can submit an IT request.
- Employee can provide information describing the issue or request.
- A request record is created after submission.
- The employee can receive confirmation that the request was submitted.

---

### US-02 — Categorize IT Request

**As an IT support staff member,**  
I want to categorize IT requests,  
**so that** requests can be organized and routed appropriately.

**Priority:** Must Have

**Related Requirement:** FR-02

**Acceptance Criteria:**
- IT staff can assign a category to a request.
- Categories are available during request processing.
- The selected category is stored with the request.

---

### US-03 — Assign IT Request

**As an IT manager,**  
I want to assign requests to appropriate IT staff,  
**so that** each request has clear ownership.

**Priority:** Must Have

**Related Requirement:** FR-03

**Acceptance Criteria:**
- A request can be assigned to an IT staff member or team.
- The assigned person/team is visible on the request.
- The assigned IT staff member can access the request.

---

### US-04 — Prioritize IT Request

**As an IT support staff member,**  
I want to assign a priority to an IT request,  
**so that** urgent and business-critical issues can be addressed appropriately.

**Priority:** Must Have

**Related Requirement:** FR-04

**Acceptance Criteria:**
- IT staff can assign a priority.
- Priority is visible on the request.
- Higher-priority requests can be identified for follow-up.

---

### US-05 — Track Request Status

**As an employee,**  
I want to see the status of my IT request,  
**so that** I know whether my issue is being worked on.

**Priority:** Must Have

**Related Requirement:** FR-05

**Acceptance Criteria:**
- A submitted request has a status.
- Status can be updated as work progresses.
- The employee can view the current status.

---

### US-06 — Notify IT Staff

**As an IT support staff member,**  
I want to receive notifications when a request requires my attention,  
**so that** I can respond without relying on someone to contact me directly.

**Priority:** Must Have

**Related Requirement:** FR-07

**Acceptance Criteria:**
- Assigned IT staff receives an appropriate notification.
- Notification identifies the request requiring attention.
- Request information can be accessed from the notification or ITSM system.

---

## Epic 2 — Remote IT Support

### US-07 — Manage Remote-Site Requests

**As an IT support staff member,**  
I want to access and manage requests from remote locations,  
**so that** I can support employees without needing to be physically present at their location.

**Priority:** Must Have

**Related Requirement:** FR-09 / FR-10

**Acceptance Criteria:**
- Remote-site requests enter the centralized system.
- IT staff can access the request remotely.
- Requests can be assigned and updated remotely.

---

### US-08 — Resolve Issues Remotely

**As an IT support staff member,**  
I want to identify requests that can be resolved remotely,  
**so that** unnecessary travel can be reduced.

**Priority:** Should Have

**Related Requirement:** FR-11

**Acceptance Criteria:**
- IT staff can determine whether an issue can be resolved remotely.
- Remote resolution activity can be documented.
- The request can be closed after resolution.

---

## Epic 3 — IT Asset Management

### US-09 — Manage IT Assets

**As an IT staff member,**  
I want to maintain centralized IT asset records,  
**so that** I can quickly determine what equipment the organization owns and how it is being used.

**Priority:** Must Have

**Related Requirement:** FR-12 / FR-13

**Acceptance Criteria:**
- IT assets can be recorded.
- Asset ownership can be recorded.
- Asset location can be recorded.
- Asset information can be updated.

---

### US-10 — Track Asset Lifecycle

**As an IT manager,**  
I want to track the lifecycle of IT assets,  
**so that** I can plan maintenance, replacement, and budgeting activities.

**Priority:** Must Have

**Related Requirement:** FR-14

**Acceptance Criteria:**
- Asset acquisition information can be recorded.
- Asset assignment can be recorded.
- Maintenance or service information can be recorded.
- Asset replacement or retirement can be tracked.

---

### US-11 — Link Asset to IT Request

**As an IT support staff member,**  
I want to associate an IT request with an affected asset,  
**so that** I can review relevant asset information when resolving an issue.

**Priority:** Should Have

**Related Requirement:** FR-16

**Acceptance Criteria:**
- A request can be associated with an asset.
- IT staff can view the related asset.
- Relevant asset history can be reviewed during support.

---

## Epic 4 — IT Purchasing

### US-12 — Submit Purchase Request

**As an IT staff member,**  
I want to submit an IT purchase request through a centralized workflow,  
**so that** the request can be reviewed and approved efficiently.

**Priority:** Must Have

**Related Requirement:** FR-17

**Acceptance Criteria:**
- An authorized user can submit a purchase request.
- Required purchase information can be recorded.
- The request is stored for review.

---

### US-13 — Approve Purchase Request

**As an authorized approver,**  
I want to review and approve or reject IT purchase requests,  
**so that** purchases follow the organization's approval process.

**Priority:** Must Have

**Related Requirement:** FR-18

**Acceptance Criteria:**
- Purchase requests are routed to the appropriate approver.
- The approver can approve or reject the request.
- Approval activity is recorded.
- The request moves to the next required approval stage.

---

### US-14 — Track Purchase Status

**As an IT manager,**  
I want to view the status of purchase requests,  
**so that** I can identify pending approvals and follow up when necessary.

**Priority:** Must Have

**Related Requirement:** FR-19

**Acceptance Criteria:**
- Current purchase status is visible.
- Pending approval can be identified.
- Approval history is available.

---

## Epic 5 — SLA Management

### US-15 — Monitor SLA

**As an IT manager,**  
I want to monitor service-level commitments,  
**so that** I can identify potential SLA issues and take action when necessary.

**Priority:** Should Have

**Related Requirement:** FR-22 / FR-23

**Acceptance Criteria:**
- SLA information can be recorded.
- SLA information can be associated with appropriate services or requests.
- SLA status can be monitored.

---

### US-16 — Receive SLA Alerts

**As an IT manager,**  
I want to receive alerts or reminders about important SLA dates or activities,  
**so that** I can take action before an important deadline is missed.

**Priority:** Should Have

**Related Requirement:** FR-24

**Acceptance Criteria:**
- Important SLA dates can be configured.
- Alerts or reminders can be generated.
- Responsible users can identify the required follow-up.

---

## Epic 6 — Reporting & Management Visibility

### US-17 — View IT Service Reports

**As an IT manager,**  
I want to view reports about IT requests and service activity,  
**so that** I can understand workload, performance, and recurring issues.

**Priority:** Must Have

**Related Requirement:** FR-26

**Acceptance Criteria:**
- IT request information can be reported.
- Request status and volume can be analyzed.
- Reports can support management review.

---

### US-18 — View Asset Reports

**As an IT manager,**  
I want to view asset information and lifecycle data,  
**so that** I can support equipment planning and replacement decisions.

**Priority:** Should Have

**Related Requirement:** FR-28

**Acceptance Criteria:**
- Asset information can be reported.
- Asset location and lifecycle information can be reviewed.
- Reports can support planning.

---

## Epic 7 — Security & Access

### US-19 — Manage User Access

**As an IT administrator,**  
I want to control access based on user roles,  
**so that** users only have access to the information and functions appropriate to their responsibilities.

**Priority:** Must Have

**Related Requirement:** FR-31 / FR-33

**Acceptance Criteria:**
- Users can be assigned appropriate roles.
- Access permissions can be controlled.
- Administrative functions are restricted to authorized users.

---

# Backlog Summary

| ID | Epic | User Story | Priority |
|---|---|---|---|
| US-01 | IT Request Management | Submit IT Request | Must |
| US-02 | IT Request Management | Categorize IT Request | Must |
| US-03 | IT Request Management | Assign IT Request | Must |
| US-04 | IT Request Management | Prioritize IT Request | Must |
| US-05 | IT Request Management | Track Request Status | Must |
| US-06 | IT Request Management | Notify IT Staff | Must |
| US-07 | Remote IT Support | Manage Remote-Site Requests | Must |
| US-08 | Remote IT Support | Resolve Issues Remotely | Should |
| US-09 | Asset Management | Manage IT Assets | Must |
| US-10 | Asset Management | Track Asset Lifecycle | Must |
| US-11 | Asset Management | Link Asset to IT Request | Should |
| US-12 | IT Purchasing | Submit Purchase Request | Must |
| US-13 | IT Purchasing | Approve Purchase Request | Must |
| US-14 | IT Purchasing | Track Purchase Status | Must |
| US-15 | SLA Management | Monitor SLA | Should |
| US-16 | SLA Management | Receive SLA Alerts | Should |
| US-17 | Reporting | View IT Service Reports | Must |
| US-18 | Reporting | View Asset Reports | Should |
| US-19 | Security & Access | Manage User Access | Must |

## Backlog Purpose

These user stories translate the documented requirements into actionable work items that can be managed, prioritized, and tested during implementation.

The acceptance criteria provide a basis for future user acceptance testing.
