# Dashboard Module

## Document Status

| Item | Value |
|---|---|
| Module | Dashboard |
| Review status | Reviewed at entry point |
| Review date | 13 December 2026 |
| Environment | Production |
| Account role | ADMIN |
| Institution | NEW GREENLAND PUBLIC SCHOOL |
| Academic session | 2026-2027 |
| Production safety | Read-only; no data was changed |

## Purpose

The Dashboard is the authenticated entry point for the New Greenland application. It provides a school-level operational overview and links to frequently used approval, attendance, fee, and module functions.

## Entry Point

The Dashboard is available from:

- The application entry URL after successful authentication
- The **Dashboard** link in primary navigation
- The Educian application logo

The reviewed URL was:

`https://app.educian.com/newgreenland/dashboards/?secController=managerDashboards&action=managerDashboardView&id=67dba60691cd9cd7b40290e2`

## Page Overview

The Dashboard contains:

- Header and institution identity
- Global search and filters
- Quick links and portals
- Academic-session indicator
- Operational summary cards
- Enrollment summary
- Approvals queue
- Absentee summary
- Fee operation links
- SMS gateway balance
- Primary navigation
- Module catalog

## Dashboard Information Flow

```mermaid
flowchart LR
    A[Authenticated Administrator] --> B[School Operations Dashboard]

    B --> C[School Identity]
    C --> C1[Institution]
    C --> C2[Role]
    C --> C3[Academic Session]

    B --> D[Operational Summary]
    D --> D1[Students]
    D --> D2[Employees]
    D --> D3[Classes]
    D --> D4[Staff Attendance]

    B --> E[Enrollment Summary]
    E --> E1[Primary Wing]
    E --> E2[Middle Wing]
    E --> E3[Secondary+]
    E --> E4[Cohort Distribution]

    B --> F[Action Queues]
    F --> F1[Approvals]
    F --> F2[Absentee and Leave]
    F --> F3[Fee Reports]

    B --> G[System Indicators]
    G --> G1[SMS Gateway Balance]
    G --> G2[Notifications]

    B --> H[Navigation]
    H --> H1[Dashboard]
    H --> H2[Approvals]
    H --> H3[Attendance]
    H --> H4[Reports]
    H --> H5[Modules]
```

The dashboard is primarily a read-only overview. Its links can lead to operational modules where authorized users may perform data-changing actions.

## Header

The header provides:

- Educian application link
- Notifications
- Current user menu
- Institution name
- Current role
- Search for students, roll numbers, or modules
- Filters
- Navigation menu

The reviewed account displayed:

- Institution: **NEW GREENLAND PUBLIC SCHOOL**
- Role: **ADMIN**
- Academic session: **2026-2027**

## Dashboard Summary Cards

| Card | Visible Information |
|---|---|
| Students | 1,140 enrolled; 655 male and 485 female |
| Employees | 66 active; 54 male and 11 female |
| Classes | 19 active classes offered |
| Staff Attendance | 0 of 0 marked today; Take Roll link available |

The dashboard also provides:

- Quick Links / Portals: 2 portals
- Current date
- Print action
- Academic-session indicator

## Classes Enrollment Summary

The enrollment summary displayed:

- Total students: **1,140**
- Peak cohort: **9th with 128 students**
- Primary Wing: **408 students / 36%**
- Middle Wing: **274 students / 24%**
- Secondary+: **458 students / 40%**

### Cohort Distribution

| Cohort | Students |
|---|---:|
| Nursery | 3 |
| LKG | 33 |
| UKG | 44 |
| Ist | 64 |
| 2nd | 58 |
| 3rd | 73 |
| 4th | 69 |
| 5th | 64 |
| 6th | 89 |
| 7th | 89 |
| 8th | 96 |
| 9th | 128 |
| 10th | 122 |
| 11th Medical | 54 |
| 11th Non-Medical | 0 |
| 11th Arts | 16 |
| 12th Medical | 101 |
| 12th Arts | 37 |
| 12th Temp | 0 |

The **Class Section Details** link opens the section configuration page.

## Approvals Queue

The Dashboard displayed the following approval counts:

| Approval Type | Pending |
|---|---:|
| Parent Account Approvals | 1 |
| Hostel Approvals | 0 |
| Transport Approvals | 0 |
| New Students Approvals | 0 |
| Enrollment & Promotion | 0 |
| Subject Enrollment | 0 |
| Examination Approvals | 0 |

The **Batch Review** link opens the parent account approvals list.

No approval action was performed during the review.

## Absentee Summary

The reviewed dashboard showed:

- Date: Sunday, 13 December 2026
- Absentees today: 0
- Accounted for: 1,140 of 1,140
- Attendance rate: 100%
- Active classes: 19

Available links:

- **Manage** leave requests
- **View Logs**
- **Record Leave**

These links were inspected only. No attendance or leave record was changed.

## Fee Operations

The Dashboard provides:

- **Today's Daily Collection Report**
- **Today's Daily Consolidated Report**

These links open the corresponding fee reports. No fee transaction was performed.

## SMS Gateway Balance

The dashboard displayed:

- Available credits: 8,920
- Used credits: 1,080
- Total pack: 10,000
- Usage: 11%
- Status: Running low
- Warning: SMS pack expires soon and should be upgraded

## Primary Navigation

The primary navigation contains:

- Dashboard
- Approvals
- Attendance
- Reports
- Modules

The **Modules** control exposes the application module catalog.

## Module Catalog

The reviewed administrator account displayed 24 modules.

### Core Academic & Admin

- Students
- Admissions
- Employees
- Approvals
- Fee
- Examination
- Certificates
- Concern

### Operations & Campus

- Hostel
- Transport
- Health
- Incidents
- Expense Pro

### Learning & Communication

- LMS
- Library
- PTM
- CRM
- Notifications

### Analytics & Settings

- SAT Reports
- Reports Hub
- Scheduler
- Data Utility
- Users
- Settings

## Read-Only Workflow

```mermaid
sequenceDiagram
    actor Reviewer as Documentation Reviewer
    participant Auth as GSF Authentication
    participant Dashboard as School Operations Dashboard
    participant Module as Linked Module

    Reviewer->>Auth: Open application URL
    Auth-->>Reviewer: Request credentials
    Reviewer->>Auth: Sign in with authorized account
    Auth-->>Dashboard: Successful authentication
    Dashboard-->>Reviewer: Display school metrics and navigation
    Reviewer->>Dashboard: Review visible metrics and links
    Dashboard-->>Reviewer: Show enrollment, approvals, attendance, fee, and SMS data
    Reviewer->>Module: Inspect only read-only entry points
    Module-->>Reviewer: Display visible workflow and controls
    Note over Reviewer,Module: No production data was created or changed
```

The dashboard review was performed as follows:

1. Open the application URL.
2. Authenticate with the administrator account.
3. Confirm the institution, role, and academic session.
4. Review dashboard summary cards.
5. Review enrollment and cohort distribution.
6. Review approval counts.
7. Review absentee and attendance summary.
8. Review fee-operation links.
9. Review SMS gateway balance.
10. Inspect primary navigation and module catalog.

No data-changing action was executed.

## Data-Changing Actions Not Executed

The following dashboard links lead to workflows that may change data:

- Take Roll
- Manage Leave Requests
- Record Leave
- Batch Review
- Approval actions
- Fee transaction actions
- Module administration actions

These actions were not executed in the production environment.

## Data and Access Notes

- Dashboard counts are specific to the reviewed school and academic session.
- Counts may change as records are added or updated.
- Module availability depends on account permissions.
- The reviewed account displayed 24 modules.
- Dashboard data should be revalidated before final approval.

## Known Limitations

- The dashboard is not a substitute for module-specific workflow review.
- Approval and attendance details require separate module documents.
- Permission differences across roles were not tested.
- Dashboard refresh timing and session behavior were not tested.
- Any use of links that changes data requires separate authorized testing.

## Related Documents

- [Main README](../README.md)
- Additional module documents will be linked here as they are completed.
