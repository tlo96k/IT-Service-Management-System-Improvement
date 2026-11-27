# Defect Log

## Purpose

The defect log provides a structured way to document, prioritize, assign, and track issues identified during testing of the IT service management solution.

For this portfolio case study, the examples below represent **illustrative defects that could be identified during UAT**. They are not presented as defects that were actually discovered during the original implementation.

---

## Defect Management Process

When a potential defect is identified:

1. Record the issue.
2. Assign a unique defect ID.
3. Document the affected requirement or user story.
4. Record the expected and actual results.
5. Assign a severity and priority.
6. Assign the defect to the appropriate owner.
7. Investigate the root cause.
8. Correct the issue.
9. Retest the affected workflow.
10. Close the defect when the expected result is confirmed.

---

## Defect Severity

| Severity | Description |
|---|---|
| Critical | Prevents a major business process from operating and requires immediate attention. |
| High | Significantly affects an important business process but does not completely prevent system use. |
| Medium | Affects part of a workflow but a workaround may exist. |
| Low | Minor issue with limited operational impact. |

---

## Defect Priority

| Priority | Description |
|---|---|
| High | Should be addressed before broader adoption. |
| Medium | Should be addressed but may not block adoption. |
| Low | Can be addressed during normal refinement or a future update. |

---

## Illustrative Defects

### DEF-001 — IT Request Assignment Notification Not Received

**Linked User Story:** US-03 / US-06  
**Area:** IT Request Management  
**Severity:** High  
**Priority:** High  
**Status:** Example — Not Executed

**Description:**  
An IT request is successfully assigned to an IT staff member, but the assigned staff member does not receive the expected notification.

**Expected Result:**  
The assigned IT staff member receives a notification identifying the request and providing access to the request.

**Actual Result:**  
Notification is not received by the assigned staff member.

**Potential Impact:**  
The request may remain unattended, increasing response time and potentially affecting service levels.

**Suggested Investigation:**  
Review notification configuration, user notification settings, assignment workflow, and communication settings.

**Resolution:**  
To be determined following investigation.

---

### DEF-002 — Purchase Request Does Not Advance to Next Approval Stage

**Linked User Story:** US-13  
**Area:** IT Purchasing  
**Severity:** High  
**Priority:** High  
**Status:** Example — Not Executed

**Description:**  
A purchase request receives approval from one approver but does not move to the next required approval stage.

**Expected Result:**  
After an approval is recorded, the request is routed to the next designated approver.

**Actual Result:**  
The request remains at the previous approval stage.

**Potential Impact:**  
Purchase approvals may be delayed and require manual follow-up.

**Suggested Investigation:**  
Review approval workflow configuration, approver routing, and workflow transition rules.

**Resolution:**  
To be determined following investigation.

---

### DEF-003 — Asset Information Missing From IT Request

**Linked User Story:** US-11  
**Area:** Asset Management  
**Severity:** Medium  
**Priority:** Medium  
**Status:** Example — Not Executed

**Description:**  
An IT request involving a specific device cannot be associated with the corresponding asset record.

**Expected Result:**  
The relevant asset can be linked to the IT request and viewed from the related records.

**Actual Result:**  
The asset cannot be associated with the request.

**Potential Impact:**  
IT staff may have limited visibility into the affected asset's history and previous support issues.

**Suggested Investigation:**  
Review asset configuration, request configuration, user permissions, and asset-request relationship settings.

**Resolution:**  
To be determined following investigation.

---

### DEF-004 — SLA Alert Not Triggered

**Linked User Story:** US-16  
**Area:** SLA Management  
**Severity:** High  
**Priority:** High  
**Status:** Example — Not Executed

**Description:**  
An SLA reaches a defined threshold, but the expected alert or follow-up notification is not generated.

**Expected Result:**  
The responsible IT staff member receives an alert when the configured SLA condition is reached.

**Actual Result:**  
No alert is generated.

**Potential Impact:**  
IT staff may fail to take timely action, increasing the risk of SLA breaches.

**Suggested Investigation:**  
Review SLA configuration, alert thresholds, notification settings, and workflow rules.

**Resolution:**  
To be determined following investigation.

---

## Defect Tracking Summary

| Defect ID | Area | Severity | Priority | Status |
|---|---|---|---|---|
| DEF-001 | Request Notification | High | High | Example — Not Executed |
| DEF-002 | Purchase Approval | High | High | Example — Not Executed |
| DEF-003 | Asset-Request Link | Medium | Medium | Example — Not Executed |
| DEF-004 | SLA Alert | High | High | Example — Not Executed |

## Defect Closure Criteria

A defect should only be marked as resolved after:

- The underlying issue has been addressed.
- The affected workflow has been retested.
- The expected result has been confirmed.
- Any required regression testing has been completed.
- The defect record has been updated with the resolution and final status.

**Portfolio Note:**  
The defects above are illustrative examples used to demonstrate the defect-management process. They should not be represented as actual defects discovered during the original implementation without supporting evidence.
