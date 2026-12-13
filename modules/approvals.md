# Approvals Module

## Document Status

| Item | Value |
|---|---|
| Module | Approvals |
| Review status | Entry-point and selected subpage review completed |
| Review date | 13 December 2026 |
| Environment | Production |
| Account role | ADMIN |
| Institution | NEW GREENLAND PUBLIC SCHOOL |
| Production safety | Read-only; no request was approved or rejected |

## Purpose

The Approvals module is a central work queue for requests that require administrative review before they are accepted or rejected.

It brings requests from different school operations into one module so an authorized administrator can:

- Identify pending requests
- Open a request category
- Review request details
- Approve an acceptable request
- Reject an unacceptable request
- Review approved and rejected history

The module is a **control and decision workflow**, not a data-entry module. Requests normally originate from another application workflow or user action before they appear here.

## When to Use This Module

Use the Approvals module when:

- A parent account request needs activation review
- A transport or hostel request needs approval
- A student transfer or reactivation request needs review
- A new admission application needs approval
- A student enrollment or promotion request needs review
- A subject-enrollment request needs review
- An examination publication request needs approval

Do not use this module to create the original request. The request should already exist in the related source workflow.

## Entry Point

The Approvals module is available from:

- **Primary Navigation → Approvals**
- **Modules → Core Academic & Admin → Approvals**
- Direct URL:

`https://app.educian.com/newgreenland/approvals/?secController=approvalsList&action=allapprovalsListView`

The reviewed account displayed an Approvals badge with **1** pending item.

## What the Module Does

```mermaid
flowchart LR
    A[Request originates in another workflow] --> B[Request appears in Approvals]
    B --> C[Administrator opens request category]
    C --> D[Review request details]
    D --> E{Decision}
    E -->|Acceptable| F[Approve]
    E -->|Not acceptable| G[Reject]
    F --> H[Approved Requests history]
    G --> I[Rejected Requests history]
    H --> J[Related module or record updates]
    I --> J
```

The exact downstream update depends on the request type and was not executed during this review.

## Approval Categories

The Approvals entry page contains three main groups.

### 1. Parents & Students

| Request Type | Purpose |
|---|---|
| Parent Account Application | Open the parent account application workflow |
| Parent Account Requests | Review requests for parent portal account activation |
| Transport Requests | Review transport allotment or transport-related requests |
| Hostel Requests | Review hostel allotment or hostel-related requests |
| Transfer/Reactivate Requests | Review student transfer or reactivation requests |

The entry page displayed:

- Parent Account Requests: **1**
- Transfer/Reactivate Requests: **7**

No count was displayed for the other links.

### 2. Registration & Enrollment

| Request Type | Purpose |
|---|---|
| New Application Requests | Review new student admission applications |
| Enrollment & Promotion Requests | Review student enrollment or promotion changes |
| Subject Enrollment Requests | Review requests to add or change subject enrollment |

### 3. Examination

| Request Type | Purpose |
|---|---|
| Examination Requests | Review examination publication requests |

## Module Structure

```mermaid
flowchart TB
    A[Approvals Module]

    A --> B[Parents & Students]
    A --> C[Registration & Enrollment]
    A --> D[Examination]

    B --> B1[Parent Account Application]
    B --> B2[Parent Account Requests]
    B --> B3[Transport Requests]
    B --> B4[Hostel Requests]
    B --> B5[Transfer / Reactivate Requests]

    C --> C1[New Application Requests]
    C --> C2[Enrollment & Promotion Requests]
    C --> C3[Subject Enrollment Requests]

    D --> D1[Examination Requests]
```

## Common Workflow

Most approval subpages use the same high-level pattern.

```mermaid
sequenceDiagram
    actor Admin as Authorized Administrator
    participant Approvals as Approvals Module
    participant Queue as Request Queue
    participant Request as Request Details
    participant Result as Approved or Rejected History

    Admin->>Approvals: Open Approvals module
    Approvals-->>Admin: Show approval categories
    Admin->>Approvals: Select request type
    Approvals->>Queue: Open matching request queue
    Queue-->>Admin: Show New, Approved, and Rejected tabs
    Admin->>Queue: Select New Requests
    Queue-->>Admin: Display request table
    Admin->>Request: Open request details
    Request-->>Admin: Show submitted information
    Admin->>Request: Review request
    alt Request is acceptable
        Admin->>Request: Approve
        Request-->>Result: Move to Approved Requests
    else Request is not acceptable
        Admin->>Request: Reject
        Request-->>Result: Move to Rejected Requests
    end
```

The actual approval and rejection actions were not executed in production.

## Common Page Controls

The inspected approval subpages generally provide:

- **New Requests** tab
- **Approved Requests** tab
- **Rejected Requests** tab
- Records-per-page selector
- Search field
- Request table
- Pagination
- Approve action
- Reject action

The Approve and Reject controls may be disabled until one or more requests are selected.

## Major Features and System Impact

This section explains the major capabilities visible in the Approvals module and the system impact of each action.

The impact assessment is conservative:

- **Verified:** the control or page behavior was visible on the live website.
- **Logical / unverified:** the downstream effect is expected but was not proven by executing an approval or rejection.
- **Production safety:** no approval or rejection action was executed.

### Major Features

| Major Feature | What It Enables | Production Impact |
|---|---|---|
| Approval category list | Navigate to a request type | Read-only |
| New Requests tab | Review requests waiting for a decision | Read-only |
| Approved Requests tab | Review previously approved requests | Read-only |
| Rejected Requests tab | Review previously rejected requests | Read-only |
| Search and paging | Find and navigate request records | Read-only |
| Request table | Review submitted information and request state | Read-only |
| Open request details | Inspect the request before a decision | Read-only; details not fully inspected |
| Select request rows | Mark one or more requests for a decision | Potentially data-changing |
| Approve | Accept one or more requests | Data-changing; high impact |
| Reject | Decline one or more requests | Data-changing; high impact |

### Action-to-System-Impact Matrix

| Action | Direct System Effect | Possible Side Effects | Impact Level | Verification Status |
|---|---|---|---|---|
| Open Approvals module | Reads approval categories and counts | No direct change | Low | Verified |
| Open a request category | Opens a request queue | No direct change | Low | Verified |
| Switch status tabs | Displays new, approved, or rejected requests | No direct change | Low | Verified |
| Search or change rows per page | Filters or changes display | No direct change | Low | Visible control; behavior not tested |
| Open request details | Reads submitted request information | May load related student, parent, transport, hostel, or examination data | Low to Medium | Not fully tested |
| Select request rows | Marks rows for decision | No direct change until Approve or Reject is submitted | Low | Visible control; selection not tested |
| Approve request | Changes request status to approved | May update the related record, activate an account, enroll/promote a student, allot transport/hostel, or publish examination data | High | Not executed |
| Reject request | Changes request status to rejected | May leave the source record unchanged, record rejection history, or notify the requestor | High | Not executed |
| Approve multiple requests | Applies approval to several records | Repeats the downstream impact of individual approvals; risk is multiplied | Very High | Not executed |
| Reject multiple requests | Applies rejection to several records | Repeats the downstream impact of individual rejections; risk is multiplied | Very High | Not executed |

### Side-Effect Chain

```mermaid
flowchart LR
    A[Approval Decision] --> B[Request Status Changes]
    B --> C[Approved or Rejected History]
    B --> D[Related Source Record]

    D --> D1[Parent Account or User]
    D --> D2[Student Enrollment or Promotion]
    D --> D3[Transport or Hostel Allotment]
    D --> D4[Subject Enrollment]
    D --> D5[Examination Publication]

    C --> E[Audit and Review History]
    D --> F[Reports and Dashboard Counts]
    D --> G[Notifications or User Communication]
    D --> H[Related Module Availability]
```

The diagram shows **possible** downstream paths. The exact update performed by each approval type requires separate workflow confirmation.

### Why This Section Is Valuable

This impact analysis helps management and system owners:

- Understand which approval actions can change multiple business records
- Identify the operational area affected by an approval or rejection
- Plan maker-checker and role-based authorization
- Assess the risk of batch approval or rejection
- Determine whether a change requires formal authorization, a test environment, or rollback planning
- Explain the reason for approval decisions to higher authority

For a higher-authority report, this section should be treated as a **decision-impact and change-control assessment**, not as proof that every listed side effect occurs automatically.

## Request-Type Details

### Parent Account Requests

The page heading was **Parent Account Approvals**.

The page description was:

**Approve User Accounts**

It provides:

- New Requests
- Approved Requests
- Rejected Requests

The reviewed page did not show request counts in the tabs.

### Transfer / Reactivate Requests

The page heading was **Transfer/Reactivate Approval**.

The page description states that it shows:

- New Requests
- Approved Requests
- Rejected Requests

These requests relate to student transfers.

Visible table columns:

- Request Type
- Request Submitted By
- Request Date
- Name
- Registration Number
- Class
- Action

The reviewed page showed:

- New Requests: 0
- Approved Requests: 0
- Rejected Requests: 0
- Showing 0 to 0 of 0 entries

### New Student Requests

The page heading was **New Student Approvals**.

Visible table columns:

- Request Submitted By
- Request Date
- Form Number
- Student Name
- Email
- Mobile Number
- Action

The reviewed page showed:

- New Requests: 0
- Approved Requests: 0
- Rejected Requests: 0
- No data available in table
- Approve and Reject disabled

### Enrollment & Promotion Requests

The page heading was **Enrollment & Promotion Approvals**.

Visible table columns:

- Request Submitted By
- Request Date
- Request Type
- Registration Number
- Student Name
- Email
- Mobile Number
- Action

The reviewed page showed:

- New Requests: 0
- Approved Requests: 0
- Rejected Requests: 0
- No data available in table
- Approve and Reject disabled

### Subject Enrollment Requests

The page heading was **Subject Enrollment Approvals**.

Visible table columns:

- Request Submitted By
- Request Date
- Subject
- Class
- Registration Number
- Student Name
- Email
- Mobile Number
- Action

The reviewed page showed:

- New Requests: 0
- Approved Requests: 0
- Rejected Requests: 0
- No data available in table
- Approve and Reject disabled

### Examination Requests

The page heading was **Examination Approvals**.

Visible table columns:

- Request Submitted By
- Request Date
- Class
- Examination Name
- Type

The reviewed page showed:

- New Requests: 0
- Approved Requests: 0
- Rejected Requests: 0
- No data available in table
- Approve and Reject disabled

### Transport Requests

The page heading was **Transport Approvals**.

Visible table columns:

- Request Submitted By
- Request Date
- User Type
- Name
- PID
- Route
- Stop
- Vehicle
- Request Type
- Action

The reviewed page showed:

- New Requests: 0
- Approved Requests: 0
- Rejected Requests: 2
- No data available in the active table

### Hostel Requests

The page heading was **Hostel Approvals**.

Visible table columns:

- Request Submitted By
- Request Date
- User Type
- Name
- PID
- Hostel
- Room Type
- Request Type
- Action

The reviewed page showed:

- New Requests: 0
- Approved Requests: 0
- Rejected Requests: 0
- No data available in table

## How to Use the Module

### Read-Only Review Steps

1. Open the application and authenticate.
2. Open **Approvals** from primary navigation or Modules.
3. Review the approval categories.
4. Select the request type to review.
5. Open the **New Requests** tab.
6. Review the request table.
7. Use search or records-per-page controls if needed.
8. Open a request to review its details.
9. Confirm whether the request is acceptable.
10. For an authorized operational workflow, approve or reject the request.
11. Confirm that the request moves to the appropriate history tab.

For this documentation review, steps 10 and 11 were not executed.

## Decision Rules

The specific decision rules were not visible on the approval entry pages.

Before approving or rejecting a request, an authorized administrator should verify:

- Requestor identity
- Student or user identity
- Requested change
- Date and submission source
- Supporting information
- Applicable school policy
- Required role permission
- Any downstream impact

These rules require separate business-owner confirmation.

## Production-Safety Boundary

The following actions were not executed:

- Approve
- Reject
- Select request rows
- Submit a decision
- Change request status
- Update the related student, parent, transport, hostel, or examination record

The approval pages were inspected only. No production request was changed.

## Count and Status Notes

- The Approvals badge displayed **1** on the primary navigation.
- The entry page displayed **1** Parent Account Request.
- The entry page displayed **7** Transfer/Reactivate Requests.
- The Transfer/Reactivate subpage displayed zero requests in all three tabs.
- The Transport subpage displayed two rejected requests.
- Several subpages showed zero new, approved, and rejected requests.

These differences may be caused by count timing, page-state loading, or different counters. They require reconciliation before final approval.

## Related Modules

The Approvals module is related to:

- Admissions
- Students
- Users
- Transport
- Hostel
- Examination
- Parent account management

Exact downstream relationships require separate workflow review.

## Known Limitations

- Approval decision rules were not verified.
- Request-detail pages were not executed.
- Approve and Reject actions were not tested.
- Role-based approval permissions were not tested.
- Some count values differ across entry and subpages.
- Parent Account tab counts were blank during review.
- The exact downstream record update was not verified.
- No request was changed in production.
- Exact side effects of approval and rejection were not executed or verified.

## Review Outcome

The Approvals module is a central review queue for:

- Parent account requests
- Transport requests
- Hostel requests
- Transfer/reactivate requests
- New applications
- Enrollment/promotion requests
- Subject-enrollment requests
- Examination requests

The module provides a consistent request-status pattern:

- New Requests
- Approved Requests
- Rejected Requests

The module is intended for authorized administrative review. Its data-changing approval and rejection actions require separate authorized testing and must not be executed in the production environment.

## Related Documents

- [Main README](../README.md)
- [Dashboard](./dashboard.md)
- [Employees](./employees.md)
