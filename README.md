# Educian — New Greenland Application Documentation

## Document Control

| Item | Value |
|---|---|
| Document title | Educian — New Greenland Application Documentation |
| Application | New Greenland Public School |
| Application URL | https://app.educian.com/newgreenland |
| Prepared for | Higher Authority |
| Version | 1.0 |
| Review date | 13 December 2026 |
| Review status | Draft |
| Production safety | Read-only review; no production data was changed |

## Purpose

This documentation describes the Educian application used by New Greenland Public School. It is organized as a management overview with separate documents for individual modules and workflows.

The documentation is intended to support:

- Management review
- Operational understanding
- User training
- Access and role review
- Future approval and sign-off

## Scope

The current review covers:

- Public authentication and account-recovery entry points
- Authenticated administrator dashboard
- Visible module catalog
- Entry-point behavior for selected modules

The review was conducted in the production environment. No records were created, modified, approved, rejected, deleted, or submitted.

## Application Overview

- **Institution:** NEW GREENLAND PUBLIC SCHOOL
- **Role reviewed:** ADMIN
- **Academic session:** 2026-2027
- **Authentication provider:** GSF / Educian
- **Application type:** School operations and campus ERP
- **Modules visible to the reviewed account:** 24

The application entry URL redirects to the GSF authentication page. Successful authentication opens the School Operations Dashboard.

## Application and Navigation Overview

```mermaid
flowchart TD
    A[Application URL] --> B[GSF Authentication]
    B -->|Successful sign-in| C[School Operations Dashboard]
    B -->|Forgot username| D[Username Recovery]
    B -->|Forgot password| E[Password Recovery]
    D --> B
    E --> B

    C --> F[Primary Navigation]
    F --> F1[Dashboard]
    F --> F2[Approvals]
    F --> F3[Attendance]
    F --> F4[Reports]
    F --> F5[Modules]

    F5 --> G[Core Academic & Admin]
    F5 --> H[Operations & Campus]
    F5 --> I[Learning & Communication]
    F5 --> J[Analytics & Settings]

    G --> G1[Students]
    G --> G2[Admissions]
    G --> G3[Employees]
    G --> G4[Fee]
    G --> G5[Examination]

    H --> H1[Hostel]
    H --> H2[Transport]
    H --> H3[Health]

    I --> I1[LMS]
    I --> I2[Library]
    I --> I3[Notifications]

    J --> J1[Reports Hub]
    J --> J2[Scheduler]
    J --> J3[Settings]
```

The diagram shows the logical access path from authentication to the dashboard, primary navigation, module categories, and representative module entries.

## Authentication Summary

The public authentication page provides:

- Email address or username
- Password
- Sign in
- Forgot Password
- Forgot Username
- Google reCAPTCHA protection

Account recovery uses OTP verification. Detailed authentication documentation will be added in a separate document.

## Dashboard Summary

The authenticated dashboard provides a school-level operational overview:

- 1,140 enrolled students
- 66 active employees
- 19 active classes
- 1 pending parent-account approval
- 0 absentees today
- 100% attendance accounting
- 8,920 SMS credits available

The dashboard also links to approvals, attendance, fee reports, class details, leave requests, and the module catalog.

Detailed dashboard documentation:

- [Dashboard](./modules/dashboard.md)

## Module Documentation Status

| Module | Status | Document |
|---|---|---|
| Dashboard | Reviewed | [dashboard.md](./modules/dashboard.md) |
| Authentication | Pending detailed document | — |
| Students | Pending detailed review | — |
| Admissions | Pending detailed review | — |
| Employees | Entry-point review completed | [employees.md](./modules/employees.md) |
| Approvals | Entry-point and selected subpage review completed | [approvals.md](./modules/approvals.md) |
| Fee | Pending detailed review | — |
| Examination | Pending detailed review | — |
| Certificates | Pending detailed review | — |
| Concern | Pending detailed review | — |
| Hostel | Pending detailed review | — |
| Transport | Pending detailed review | — |
| Health | Pending detailed review | — |
| Incidents | Pending detailed review | — |
| Expense Pro | Pending detailed review | — |
| LMS | Pending detailed review | — |
| Library | Pending detailed review | — |
| PTM | Pending detailed review | — |
| CRM | Pending detailed review | — |
| Notifications | Pending detailed review | — |
| SAT Reports | Pending detailed review | — |
| Reports Hub | Pending detailed review | — |
| Scheduler | Pending detailed review | — |
| Data Utility | Pending detailed review | — |
| Users | Pending detailed review | — |
| Settings | Pending detailed review | — |

## Module Categories

```mermaid
mindmap
  root((Educian Modules))
    Core Academic & Admin
      Students
      Admissions
      Employees
      Approvals
      Fee
      Examination
      Certificates
      Concern
    Operations & Campus
      Hostel
      Transport
      Health
      Incidents
      Expense Pro
    Learning & Communication
      LMS
      Library
      PTM
      CRM
      Notifications
    Analytics & Settings
      SAT Reports
      Reports Hub
      Scheduler
      Data Utility
      Users
      Settings
```

### Core Academic & Admin

Students, Admissions, Employees, Approvals, Fee, Examination, Certificates, Concern

### Operations & Campus

Hostel, Transport, Health, Incidents, Expense Pro

### Learning & Communication

LMS, Library, PTM, CRM, Notifications

### Analytics & Settings

SAT Reports, Reports Hub, Scheduler, Data Utility, Users, Settings

## Production Safety Rules

- No production records will be created or changed.
- No approval, rejection, promotion, enrollment, fee, attendance, certificate, notification, or configuration action will be executed.
- Only visible pages, labels, fields, navigation, filters, reports, and workflow paths will be inspected.
- Data-changing actions will be documented as procedures but not performed.
- The documentation will identify the review status and any unverified behavior.

## Known Limitations

- Detailed module workflows require one-by-one review.
- Role-based permission differences require additional test accounts.
- Create, edit, delete, approval, and submission actions require authorized execution testing.
- Report filters and generated output require targeted review.
- Session timeout and logout behavior require separate testing.

## Review and Approval

| Role | Name | Date | Status |
|---|---|---|---|
| Prepared by | — | — | Draft |
| Reviewed by | — | — | Pending |
| Approved by | — | — | Pending |

## Source Draft

The earlier broad draft is retained as a source-only archive:

- [Source Draft](./archive/source-draft.md)

The source draft is not intended for final submission.
