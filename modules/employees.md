# Employees Module

## Document Status

| Item | Value |
|---|---|
| Module | Employees |
| Review status | Entry-point review completed |
| Review date | 13 December 2026 |
| Environment | Production |
| Account role | ADMIN |
| Institution | NEW GREENLAND PUBLIC SCHOOL |
| Academic session | 2026-2027 |
| Production safety | Read-only; no employee record was created or changed |

## Purpose

The Employees module manages the school's employee and staff directory. It provides a central entry point for viewing registered employees and links to employee-related administration.

The reviewed page describes employees as workers and managers employed by the organization and states that it displays the list of registered employees.

## Entry Point

The Employees module is available from:

- **Modules → Core Academic & Admin → Employees**
- The direct module URL:

`https://app.educian.com/newgreenland/employees/?secController=employee&action=listView`

The reviewed account was an administrator account for **NEW GREENLAND PUBLIC SCHOOL**.

## Module Position

```mermaid
flowchart LR
    A[Authenticated Admin] --> B[Modules]
    B --> C[Core Academic & Admin]
    C --> D[Employees]
    D --> E[Employee Directory]

    E --> F[Search]
    E --> G[Records-per-page]
    E --> H[Employee Table]
    E --> I[Pagination]
    E --> J[Add Employee Action]
```

Employees belongs to the **Core Academic & Admin** module group. It is linked to the school employee directory and is related to attendance, approvals, reports, and user administration.

## Page Overview

The Employees entry page contains:

- Page heading: **Employees**
- Module description
- Add employee control
- Records-per-page selector
- Search field
- Employee table
- Pagination controls
- Current result count

The page is a list-oriented administrative screen.

## Major Features and System Impact

This section explains the major capabilities visible on the Employees page and the possible system impact of each action.

The impact assessment is intentionally conservative:

- **Verified:** the behavior was visible on the live website.
- **Logical / unverified:** the effect is likely based on module relationships, but it was not proven by executing the action.
- **Production safety:** no employee data-changing action was executed.

### Major Features

| Major Feature | What It Enables | Production Impact |
|---|---|---|
| Employee directory | View registered employees in a list | Read-only |
| Search | Locate an employee by indexed or visible information | Read-only |
| Records-per-page | Change the number of rows displayed | Read-only |
| Employee table | Review number, name, department, title, status, and picture | Read-only |
| Profile action | Open an employee profile | Read-only |
| Add employee | Start an employee creation workflow | Data-changing; not executed |
| Row actions | Access employee profile or future edit/status actions | Potentially data-changing; exact actions not verified |

### Action-to-System-Impact Matrix

| Action | Direct System Effect | Possible Side Effects | Impact Level | Verification Status |
|---|---|---|---|---|
| View employee list | Reads employee directory data | No direct change | Low | Verified |
| Search employee | Filters displayed records | No direct change | Low | Visible control; exact behavior not tested |
| Change rows per page | Changes display count | No direct change | Low | Verified |
| Open employee profile | Reads employee profile | May load related profile sections | Low | Verified |
| Add employee | Creates a new employee master record | May affect employee counts, reports, attendance lists, and user/account setup | High | Not executed |
| Edit employee details | Updates employee master data | May change reports, attendance identity, department/title filters, and linked records | High | Not executed |
| Change employee status | Changes active/suspended or other status | May affect directory visibility, attendance eligibility, reporting, and access-related behavior | High | Not executed |
| Change department or title | Updates employment information | May change reporting groups, filters, scheduling, and organizational structure | High | Not executed |
| Upload/change picture | Updates employee profile image | May affect profile, ID-card, or document display | Medium | Not executed |
| Delete/deactivate employee | Removes or disables employee record | May affect historical reports, attendance, linked users, and records that reference the employee | High | Not executed |

### Side-Effect Chain

```mermaid
flowchart LR
    A[Employee Action] --> B[Direct Employee Record Change]
    B --> C[Directory and Profile]
    B --> D[Attendance and Staff Lists]
    B --> E[Reports and Analytics]
    B --> F[Users and Application Access]
    B --> H[Notifications and Communications]
    G[Settings and Lookup Values] --> B

    C --> I[Visible employee information changes]
    D --> J[Staff eligibility or attendance records may change]
    E --> K[Counts, filters, and report output may change]
    F --> L[Login or permission behavior may change]
    G --> M[Department, title, or status values are supplied]
    H --> N[Recipient or communication behavior may change]
```

The diagram shows **possible** side-effect paths. It does not prove that every listed module is automatically updated.

### Why This Section Is Valuable

This impact analysis helps management and system owners:

- Understand which actions are read-only and which can change production data
- Identify the modules that may be affected by an employee change
- Plan access control and approval requirements
- Assess reporting and historical-data risk
- Decide when a change requires a test environment or formal authorization
- Prepare a controlled change-management or rollback procedure

For a higher-authority report, this section should be treated as a **change-impact assessment**, not as proof of database-level integration.

## Visible Controls

### Add Employee

An add control is visible as a plus icon.

The control is expected to open an employee creation workflow, but the creation form was not submitted or inspected during this production review.

No employee record was created.

### Records Per Page

The records-per-page selector provides:

- 10
- 25
- 50
- 100

The reviewed page selected **10**.

### Search

A search field is available above the employee table.

The search field can be used to locate employees by visible or indexed employee information. Exact searchable fields require separate validation.

### Pagination

The page provides:

- Previous
- Next

The reviewed page showed:

- Showing 1 to 10 of 170 entries
- Employee rows loaded in the table

## Employee Table

The table contains the following columns:

| Column | Purpose |
|---|---|
| Picture | Employee photograph or placeholder |
| Employees Number | Employee identifier |
| Name | Employee name |
| Department | Assigned department |
| Employee Title | Job title or designation |
| Status | Current employee status |
| Actions | Available row-level actions |

The reviewed table loaded employee rows and displayed active and suspended statuses.

Visible sample values included:

- Employee number
- Employee name
- Department
- Employee title
- Status

Specific employee names and identifiers are intentionally omitted from this report.

## Read-Only Review Workflow

```mermaid
sequenceDiagram
    actor Reviewer as Documentation Reviewer
    participant App as Educian Application
    participant Menu as Module Menu
    participant Employees as Employees List

    Reviewer->>App: Open authenticated application
    App-->>Reviewer: Display dashboard and module menu
    Reviewer->>Menu: Open Core Academic & Admin
    Menu-->>Reviewer: Display Employees link
    Reviewer->>Employees: Open Employees list
    Employees-->>Reviewer: Display heading, description, controls, and table
    Reviewer->>Employees: Review visible controls and table columns
    Employees-->>Reviewer: Show 170 entries with 10 rows per page
    Note over Reviewer,Employees: No record was created or changed
```

The entry-point review was performed as follows:

1. Open the authenticated application.
2. Open **Modules**.
3. Open **Core Academic & Admin**.
4. Select **Employees**.
5. Confirm that the page heading is **Employees**.
6. Review the visible description.
7. Review the add control.
8. Review records-per-page options.
9. Review the search field.
10. Review table columns.
11. Review pagination and result count.

No employee record was opened, created, edited, or deleted.

## Employee Directory Workflow

The logical employee directory workflow is:

```mermaid
flowchart TD
    A[Open Employees Module] --> B[View Employee List]
    B --> C{Employee found?}
    C -->|Yes| D[Open or review employee record]
    C -->|No| E[Use search or adjust filters]
    E --> B
    D --> F[View employee information]
    D --> G[Use available row action]

    H[Add Employee control] --> I[Open creation workflow]
    I --> J[Complete required fields]
    J --> K[Submit]
    K --> L[Create employee record]

    Note1[Creation and edit actions are not executed in production]
```

The creation workflow shown above is a logical description only. It was not executed during the read-only review.

## Data-Changing Actions Not Executed

The Employees module may expose actions that can change production data, including:

- Add employee
- Edit employee
- Delete or deactivate employee
- Change employee status
- Update department or title
- Upload or change employee picture
- Save employee details

None of these actions was executed.

## Related Modules

The live website was checked for direct evidence of relationships.

### Verified from the Website

| Related Module | Visible Evidence |
|---|---|
| Attendance | Daily Attendance Report contains Employees Name, Employees No., Department, Attendance Status, and Substitute columns |
| Users | User Management has a **Type** option for **Employees** and a role option for **EMPLOYEE** |
| Settings | System Settings contains an **Employees** configuration category |
| Reports Hub | Reports Hub contains an **Employees Reports** category with 5 reports |

### Not Verified from the Inspected Pages

| Related Module | Result of Cross-Check |
|---|---|
| Approvals | The Approvals page lists parent/student, registration/enrollment, and examination requests; no employee-specific approval was visible |
| Notifications | The Notification Center has generic recipient search and delivery filters; no explicit Employee recipient type was visible |

The direct relationship to Approvals and Notifications should not be represented as verified until a specific employee workflow is inspected.

### Employee Relationship Map

```mermaid
flowchart LR
    subgraph EMP["EMPLOYEES MODULE — VERIFIED PAGE"]
        direction TB
        E0["Employees<br/>Main module"]
        E1["Employee Directory<br/>Search and list"]
        E2["Employee Fields<br/>Number, name, department, title, status"]
        E3["Profile Action<br/>Open employee profile"]
        E4["Profile Navigation<br/>Employee Info, Learning Center, Message Center"]
        E0 --> E1
        E1 --> E2
        E2 --> E3
        E3 --> E4
    end

    subgraph VERIFIED["VERIFIED RELATED MODULES"]
        direction TB
        A["Attendance<br/>Employee name, number, department, status"]
        U["Users<br/>Type: Employees; Role: EMPLOYEE"]
        S["Settings<br/>Employees configuration category"]
        R["Reports Hub<br/>Employees Reports category: 5 reports"]
    end

    subgraph UNVERIFIED["NOT VERIFIED ON INSPECTED PAGES"]
        direction TB
        AP["Approvals<br/>No employee-specific request visible"]
        N["Notifications<br/>No explicit Employee recipient type visible"]
    end

    E2 -->|"Employee fields visible"| A
    E2 -->|"Employees type visible"| U
    E2 -->|"Employees category visible"| S
    E2 -->|"Employees Reports category visible"| R

    E2 -.->|"No direct evidence"| AP
    E2 -.->|"No direct evidence"| N

    classDef main fill:#DCEEFF,stroke:#1769AA,stroke-width:3px,color:#0B2E4F;
    classDef verified fill:#E2F0D9,stroke:#548235,stroke-width:2px,color:#2F4F1F;
    classDef unverified fill:#FCE4D6,stroke:#C65911,stroke-width:2px,color:#843C0C;

    class E0 main;
    class E1,E2,E3,E4 main;
    class A,U,S,R verified;
    class AP,N unverified;

    style EMP fill:#F3F8FC,stroke:#1769AA,stroke-width:3px;
    style VERIFIED fill:#F4FAF0,stroke:#548235,stroke-width:2px;
    style UNVERIFIED fill:#FFF4ED,stroke:#C65911,stroke-width:2px;
```

The diagram separates:

- **Verified page elements:** employee directory, fields, profile action, and profile navigation
- **Verified related modules:** Attendance, Users, Settings, and Reports Hub
- **Not verified:** Approvals and Notifications
- **Dashed arrows:** no direct employee relationship was found on the inspected pages

The diagram does not claim that every employee field is linked to every related module. Exact field-level connections require separate workflow confirmation.

| Related Module | Relationship to Employees | What It Does |
|---|---|---|
| Attendance | Daily Attendance Report includes employee fields | Records or reports staff attendance and presence |
| Users | User Management includes an Employees type and EMPLOYEE role | Controls login identity and module permissions |
| Settings | System Settings includes an Employees category | Provides employee configuration areas |
| Reports Hub | Employees Reports category contains 5 reports | The exact employee-master relationship requires further review |
| Approvals | No employee-specific request visible | Direct employee relationship not verified |
| Notifications | No explicit Employee recipient type visible | Direct employee relationship not verified |

The verified relationships above are limited to visible website evidence. They do not prove exact database or field-level integration.

## Validation and Field Details

The following details require a separate authorized review:

- Required fields for employee creation
- Employee number generation rules
- Department and title options
- Status values
- Picture requirements
- Duplicate-record rules
- Edit and delete permissions
- Audit or history behavior
- Role-based visibility

## Known Limitations

- The reviewed table showed 170 entries, with 10 rows displayed per page.
- Employee names and identifiers are omitted from this report.
- The profile action was visible; exact row-level actions and form behavior were not tested.
- Add employee form fields were not inspected.
- Exact search behavior was not tested.
- The employee table was loaded, but no row-level action was executed.
- Permission differences across roles were not tested.
- The current employee count may differ from dashboard totals.
- The exact downstream effects of add, edit, status, and delete actions were not executed or verified.

## Review Outcome

The Employees module entry point was verified as accessible to the reviewed administrator account.

The page provides:

- Employee directory heading
- Add employee control
- Records-per-page selector
- Search
- Employee table columns
- Pagination and result count

The module requires additional read-only review for employee-profile fields and action behavior. Detailed create, edit, status, or delete workflows require authorized testing and must not be executed in the production environment.

## Related Documents

- [Main README](../README.md)
- [Dashboard](./dashboard.md)
