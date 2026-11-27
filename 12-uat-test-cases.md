# User Acceptance Testing (UAT)

## Purpose

The purpose of User Acceptance Testing (UAT) is to verify that the proposed IT service management solution supports the business requirements identified during the analysis and requirements phases.

The test cases below represent the key business workflows that should be validated before full adoption of the solution.

**UAT Status:** Not Executed

> These are proposed portfolio UAT test cases based on the documented business requirements. They are not presented as tests that were actually executed during the original implementation unless execution evidence is available.

---

## UAT Test Cases

### UAT-01 — Submit IT Request

**Linked User Story:** US-01 — Submit IT Request  
**Scenario:** Verify that an employee can submit an IT support request through a centralized system.  
**Priority:** Must Have  
**Status:** Not Executed

**Preconditions:**
- Employee has access to the ITSM system.
- Employee has an issue or service request to report.

**Test Steps:**
1. Log in as an employee.
2. Open the IT request submission function.
3. Enter the issue/request details.
4. Submit the request.
5. Review the submitted request.

**Expected Result:**
- The request is successfully created.
- The request contains the information provided by the employee.
- A request record/reference is created.
- The employee receives confirmation that the request was submitted.

---

### UAT-02 — Categorize and Prioritize IT Request

**Linked User Stories:** US-02, US-04  
**Scenario:** Verify that IT staff can categorize and prioritize an incoming request.  
**Priority:** Must Have  
**Status:** Not Executed

**Preconditions:**
- An IT request has been submitted.
- IT staff can access the request.

**Test Steps:**
1. Open the submitted request.
2. Select the appropriate request category.
3. Assign an appropriate priority.
4. Save the changes.
5. Reopen the request.

**Expected Result:**
- The selected category is recorded.
- The selected priority is recorded.
- IT staff can identify the request's category and priority.

---

### UAT-03 — Assign and Notify IT Staff

**Linked User Stories:** US-03, US-06  
**Scenario:** Verify that an IT request can be assigned to the appropriate IT staff member and that the assigned person is notified.  
**Priority:** Must Have  
**Status:** Not Executed

**Preconditions:**
- An IT request exists.
- IT staff are available for assignment.

**Test Steps:**
1. Open the request.
2. Assign the request to an appropriate IT staff member.
3. Save the assignment.
4. Check the assigned user's notifications.
5. Open the request as the assigned user.

**Expected Result:**
- The request shows the correct assignee.
- The assigned IT staff member receives a notification.
- The assigned user can access the request and begin working on it.

---

### UAT-04 — Track Request Status

**Linked User Story:** US-05 — Track Request Status  
**Scenario:** Verify that an employee can see the current status of an IT request.  
**Priority:** Must Have  
**Status:** Not Executed

**Preconditions:**
- An employee has submitted an IT request.
- The request has been updated by IT staff.

**Test Steps:**
1. Log in as the employee.
2. Open the employee's submitted request.
3. Review the current request status.
4. Verify the status after an IT staff update.

**Expected Result:**
- The employee can view the request.
- The current status is displayed.
- Status changes are reflected in the request record.

---

### UAT-05 — Handle Remote-Site IT Request

**Linked User Story:** US-07 — Manage Remote-Site Requests  
**Scenario:** Verify that an IT request from a remote location can be received, assigned, and managed without requiring the employee to contact IT staff directly.  
**Priority:** Must Have  
**Status:** Not Executed

**Preconditions:**
- A remote-site employee has access to the ITSM system.
- IT staff can access requests remotely.

**Test Steps:**
1. Submit an IT request from a remote location.
2. Confirm that the request appears in the centralized request queue.
3. Assign the request to IT staff.
4. Update the request remotely.
5. Record the resolution or required follow-up.

**Expected Result:**
- The remote-site request is captured centrally.
- IT staff can access and manage the request remotely.
- Assignment and status updates are recorded.
- The resolution/follow-up is documented.

---

### UAT-06 — Manage IT Asset

**Linked User Stories:** US-09, US-10  
**Scenario:** Verify that an IT asset can be recorded and its lifecycle information maintained.  
**Priority:** Must Have  
**Status:** Not Executed

**Preconditions:**
- An IT asset is available for entry into the system.

**Test Steps:**
1. Create an asset record.
2. Enter the available asset information.
3. Record the asset's owner/location.
4. Update the asset information.
5. Review the asset record.

**Expected Result:**
- The asset is recorded.
- Ownership and location information can be maintained.
- Asset information can be updated.
- The asset record provides a centralized history/lifecycle record.

---

### UAT-07 — Link Asset to IT Request

**Linked User Story:** US-11 — Link Asset to IT Request  
**Scenario:** Verify that an IT request can be associated with the affected IT asset.  
**Priority:** Should Have  
**Status:** Not Executed

**Preconditions:**
- An IT asset exists.
- An IT request exists.

**Test Steps:**
1. Open the IT request.
2. Associate the relevant asset with the request.
3. Save the request.
4. Review the request and asset records.

**Expected Result:**
- The asset is associated with the request.
- The relationship can be viewed from the relevant records.
- The relationship provides additional history for future support and analysis.

---

### UAT-08 — Submit and Approve Purchase Request

**Linked User Stories:** US-12, US-13  
**Scenario:** Verify that an IT purchase request can move through the required approval process.  
**Priority:** Must Have  
**Status:** Not Executed

**Preconditions:**
- An authorized user can submit a purchase request.
- Required approvers are available.

**Test Steps:**
1. Submit an IT purchase request.
2. Enter the required purchase information.
3. Submit the request for approval.
4. Review the request as the IT Manager.
5. Review the request as the Finance Manager.
6. Review the request as the Director.
7. Record the approval decision at each stage.

**Expected Result:**
- The purchase request is recorded.
- The request follows the defined approval sequence.
- Each approval/rejection decision is recorded.
- The request moves to the appropriate next stage.

---

### UAT-09 — Track Purchase Status

**Linked User Story:** US-14 — Track Purchase Status  
**Scenario:** Verify that the status and approval history of a purchase request can be viewed.  
**Priority:** Must Have  
**Status:** Not Executed

**Preconditions:**
- A purchase request exists.

**Test Steps:**
1. Open the purchase request.
2. Review its current status.
3. Review the approval history.
4. Update the request to the next stage.
5. Review the request again.

**Expected Result:**
- The current purchase status is visible.
- Pending approval or action is identifiable.
- Approval activity/history is recorded.
- Status updates are retained.

---

### UAT-10 — Monitor SLA and Receive Alert

**Linked User Stories:** US-15, US-16  
**Scenario:** Verify that an SLA can be associated with a service request and monitored for required action.  
**Priority:** Should Have  
**Status:** Not Executed

**Preconditions:**
- An SLA record or applicable SLA configuration exists.
- A service request is available.

**Test Steps:**
1. Associate the applicable SLA with the request.
2. Review the SLA information.
3. Monitor the request against the SLA.
4. Trigger or simulate an SLA action/threshold where appropriate.
5. Review the resulting alert or follow-up requirement.

**Expected Result:**
- The SLA is recorded against the appropriate request.
- SLA information can be monitored.
- Required alerts or follow-up actions are identified.
- SLA activity can be reviewed.

---

### UAT-11 — View IT Service and Asset Reports

**Linked User Stories:** US-17, US-18  
**Scenario:** Verify that management can obtain information about IT requests and assets for operational review.  
**Priority:** Must Have  
**Status:** Not Executed

**Preconditions:**
- IT request and asset records exist.
- Authorized management user has reporting access.

**Test Steps:**
1. Log in as an authorized management user.
2. Open the available IT service reporting functions.
3. Review request volume/status information.
4. Open the available asset reporting functions.
5. Review asset information and lifecycle-related data.

**Expected Result:**
- Authorized users can access appropriate reports.
- Request information can be reviewed for management purposes.
- Asset information can be reviewed for operational/planning purposes.

---

### UAT-12 — Verify User Access and Permissions

**Linked User Story:** US-19 — Manage User Access  
**Scenario:** Verify that users receive appropriate access based on their assigned roles.  
**Priority:** Must Have  
**Status:** Not Executed

**Preconditions:**
- Appropriate user roles have been configured.
- Test accounts are available.

**Test Steps:**
1. Log in using an employee account.
2. Review available functions.
3. Log in using an IT staff account.
4. Review available functions.
5. Log in using an administrative/management account.
6. Compare access between the roles.

**Expected Result:**
- Users can access functions appropriate to their roles.
- Restricted administrative functions are not available to unauthorized users.
- Role-based access is enforced consistently.

---

## UAT Summary

| ID | Area | Priority | Status |
|---|---|---|---|
| UAT-01 | IT Request Submission | Must | Not Executed |
| UAT-02 | Categorization & Prioritization | Must | Not Executed |
| UAT-03 | Assignment & Notification | Must | Not Executed |
| UAT-04 | Request Status | Must | Not Executed |
| UAT-05 | Remote-Site Support | Must | Not Executed |
| UAT-06 | Asset Management | Must | Not Executed |
| UAT-07 | Asset-Request Link | Should | Not Executed |
| UAT-08 | Purchase Approval | Must | Not Executed |
| UAT-09 | Purchase Tracking | Must | Not Executed |
| UAT-10 | SLA Monitoring | Should | Not Executed |
| UAT-11 | Reporting | Must | Not Executed |
| UAT-12 | Access & Permissions | Must | Not Executed |

## UAT Acceptance Approach

The solution should be considered ready for broader adoption only after the required
