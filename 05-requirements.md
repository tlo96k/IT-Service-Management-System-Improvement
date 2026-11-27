# Requirements Gathering

## Purpose

The purpose of this requirements analysis is to define the capabilities needed to address the gaps identified in the current IT service management processes.

The requirements were derived from the identified business problems, stakeholder needs, and pain points across IT support, remote support, asset management, purchasing, SLA management, reporting, and centralized IT operations.

---

## 1. IT Support and Ticket Management Requirements

### FR-01 — Centralized Request Submission
The solution should provide a centralized method for employees to submit IT service requests and report IT issues.

**Source Gap:** No centralized request management  
**Priority:** Must Have

### FR-02 — Request Categorization
The solution should allow IT requests to be categorized according to the type of service or issue being reported.

**Source Gap:** Informal and inconsistent request handling  
**Priority:** Must Have

### FR-03 — Request Assignment
The solution should allow IT requests to be assigned to the appropriate IT staff member or team.

**Source Gap:** Difficulty assigning and tracking responsibility  
**Priority:** Must Have

### FR-04 — Request Prioritization
The solution should allow IT staff to prioritize requests based on business impact and urgency.

**Source Gap:** Limited centralized prioritization  
**Priority:** Must Have

### FR-05 — Request Status Tracking
The solution should allow IT staff and employees to view the status of submitted requests.

**Source Gap:** Limited visibility into outstanding requests  
**Priority:** Must Have

### FR-06 — Request History
The solution should maintain a history of IT requests, activities, communications, and resolutions.

**Source Gap:** Limited historical visibility  
**Priority:** Should Have

### FR-07 — Notifications
The solution should provide notifications when requests are submitted, assigned, updated, or require action.

**Source Gap:** IT staff may not be immediately aware that action is required  
**Priority:** Must Have

### FR-08 — Request Escalation
The solution should support escalation of requests when additional attention or management intervention is required.

**Source Gap:** Manual follow-up and potential delays  
**Priority:** Should Have

---

## 2. Remote IT Support Requirements

### FR-09 — Remote Request Access
IT staff should be able to access and manage IT requests without being physically present at the main office.

**Source Gap:** Challenges supporting remote locations  
**Priority:** Must Have

### FR-10 — Remote Notifications
The solution should notify responsible IT staff when a remote-site request requires attention.

**Source Gap:** Dependence on phone calls and direct communication  
**Priority:** Must Have

### FR-11 — Remote Resolution Support
The solution should support processes that allow IT staff to resolve issues remotely where possible, reducing unnecessary travel.

**Source Gap:** Remote issues could require travel  
**Priority:** Should Have

---

## 3. IT Asset Management Requirements

### FR-12 — Centralized Asset Inventory
The solution should maintain a centralized record of organizational IT assets.

**Source Gap:** Limited centralized asset visibility  
**Priority:** Must Have

### FR-13 — Asset Ownership and Location
The solution should record the assigned user, department, and location of IT assets.

**Source Gap:** Difficulty determining asset ownership and location  
**Priority:** Must Have

### FR-14 — Asset Lifecycle Tracking
The solution should support tracking of assets throughout their lifecycle, including acquisition, assignment, maintenance, and replacement.

**Source Gap:** Limited lifecycle visibility  
**Priority:** Must Have

### FR-15 — Asset History
The solution should maintain relevant historical information about IT assets, including previous issues and service activity.

**Source Gap:** Limited asset history  
**Priority:** Should Have

### FR-16 — Asset-to-Request Relationship
The solution should allow IT support requests to be associated with affected IT assets.

**Source Gap:** Difficulty connecting support issues with specific equipment  
**Priority:** Should Have

---

## 4. IT Purchasing and Approval Requirements

### FR-17 — Purchase Request Submission
The solution should provide a centralized method for submitting IT purchase requests.

**Source Gap:** Paper-based purchasing process  
**Priority:** Must Have

### FR-18 — Multi-Level Approval Workflow
The solution should support routing purchase requests through the required approval levels.

**Current Process:** IT Manager → Finance Manager → Director

**Source Gap:** Manual paper-based approval  
**Priority:** Must Have

### FR-19 — Purchase Status Tracking
The solution should allow authorized users to determine the current status of a purchase request.

**Source Gap:** Difficulty tracking approval status  
**Priority:** Must Have

### FR-20 — Approval History
The solution should maintain a record of approvals and related actions.

**Source Gap:** Limited centralized approval history  
**Priority:** Should Have

### FR-21 — Purchase Records
The solution should maintain centralized records of IT purchases for future reference and reporting.

**Source Gap:** Limited centralized purchase history  
**Priority:** Should Have

---

## 5. SLA Management Requirements

### FR-22 — SLA Recording
The solution should allow relevant service-level agreements and associated information to be recorded and managed.

**Source Gap:** SLA information was not sufficiently centralized  
**Priority:** Must Have

### FR-23 — SLA Monitoring
The solution should allow IT management to monitor SLA-related commitments and performance.

**Source Gap:** Limited centralized SLA visibility  
**Priority:** Should Have

### FR-24 — SLA Alerts and Reminders
The solution should provide alerts or reminders for important SLA dates and activities.

**Source Gap:** Risk of missed renewals and manual follow-up  
**Priority:** Should Have

### FR-25 — SLA Reporting
The solution should provide information that supports monitoring and reporting of SLA performance.

**Source Gap:** Limited SLA reporting  
**Priority:** Could Have

---

## 6. Reporting and Management Visibility Requirements

### FR-26 — IT Service Reporting
The solution should provide reports on IT requests, including volume, status, categories, and resolution activity.

**Source Gap:** Limited centralized reporting  
**Priority:** Must Have

### FR-27 — SLA Reporting
The solution should provide information about SLA performance and potential breaches.

**Source Gap:** Limited SLA visibility  
**Priority:** Should Have

### FR-28 — Asset Reporting
The solution should provide reports on IT assets, including inventory, location, age, and lifecycle information.

**Source Gap:** Limited asset visibility  
**Priority:** Should Have

### FR-29 — Purchase Reporting
The solution should provide visibility into IT purchase requests, approvals, and status.

**Source Gap:** Limited purchase tracking  
**Priority:** Should Have

### FR-30 — Recurring Issue Reporting
The solution should support identification of recurring IT issues and patterns.

**Source Gap:** Limited historical visibility  
**Priority:** Could Have

---

## 7. Security and Access Requirements

### FR-31 — Role-Based Access
The solution should provide appropriate access permissions based on user roles and responsibilities.

**Source Gap:** Need for controlled access to IT information  
**Priority:** Must Have

### FR-32 — Audit History
The solution should maintain a record of relevant changes and actions performed within the system.

**Source Gap:** Need for accountability and centralized records  
**Priority:** Should Have

### FR-33 — Controlled Administrative Access
Administrative and configuration capabilities should be restricted to authorized personnel.

**Source Gap:** Need for appropriate system control  
**Priority:** Must Have

---

# Non-Functional Requirements

## NFR-01 — Usability
The solution should be sufficiently easy for employees and IT staff to use without extensive training.

**Priority:** Must Have

## NFR-02 — Security
The solution should protect IT service, asset, purchasing, and user information from unauthorized access.

**Priority:** Must Have

## NFR-03 — Availability
The solution should be available when employees and IT staff need to submit or respond to service requests.

**Priority:** Must Have

## NFR-04 — Reliability
The solution should reliably record and maintain service requests, asset information, purchasing records, and related activities.

**Priority:** Must Have

## NFR-05 — Performance
The solution should respond within a reasonable time when users submit requests, search records, or perform routine IT service activities.

**Priority:** Should Have

## NFR-06 — Scalability
The solution should support the organization's future growth in users, IT assets, service requests, and locations.

**Priority:** Should Have

## NFR-07 — Maintainability
The solution should allow authorized IT personnel to manage workflows, users, categories, and configurations without excessive administrative effort.

**Priority:** Should Have

## NFR-08 — Auditability
The solution should maintain sufficient records to support accountability, troubleshooting, and review of important activities.

**Priority:** Should Have

---

## Requirements Summary

The requirements define the capabilities needed for a centralized IT service management solution.

The highest-priority requirements focus on:

- centralized IT request submission and management
- request assignment and prioritization
- notifications and status visibility
- remote-site support
- centralized asset management
- electronic purchase approval
- SLA management
- IT service reporting
- role-based access
- security and system reliability

These requirements will be used in the next stages of the analysis to prioritize capabilities, evaluate potential solutions, compare alternatives, and support the final solution recommendation.
