# Source Draft — Not for Final Submission

> **Draft status:** This document covers the public authentication flows and the authenticated administrator dashboard reviewed on 13 December 2026. Module pages were reviewed at their entry points; detailed field-level workflows require further role-specific testing.

## 1. Overview

The New Greenland application is available at:

- **Application URL:** https://app.educian.com/newgreenland
- **Authentication provider:** GSF / Educian

Opening the application URL redirects the browser to the GSF sign-in page. A valid account is required to continue to the application.

The authenticated review used an administrator account for **NEW GREENLAND PUBLIC SCHOOL**.

## 2. Accessing the Application

1. Open https://app.educian.com/newgreenland.
2. The browser redirects to the GSF authentication page.
3. Enter your account credentials.
4. Select **Sign in**.
5. On successful authentication, the application proceeds to the New Greenland application.

If authentication fails, remain on the sign-in page and correct the entered credentials or use one of the account-recovery options.

## 3. Sign-In

The sign-in page contains:

- **Email address** field
- **Password** field
- **Sign in** button
- **Forgot Password?** link
- **Forgot Username?** link

The sign-in page is protected by Google reCAPTCHA.

### 3.1 Sign-In Steps

1. Enter your registered email address or username in **Email address**.
2. Enter your password.
3. Select **Sign in**.
4. Complete any reCAPTCHA challenge presented by the page.
5. Wait for the authentication result.

### 3.2 Sign-In Notes

- Credentials are case-sensitive where the authentication provider requires it.
- Do not share credentials or reCAPTCHA tokens.
- If the page does not advance after sign-in, verify the entered credentials and check that browser scripts and cookies are allowed.

## 4. Forgot Username

The **Forgot Username?** flow allows a user to recover a username by using either an email address or phone number.

### 4.1 Forgot Username Steps

1. From the sign-in page, select **Forgot Username?**.
2. Enter either:
   - your registered **Email address**, or
   - your registered **Phone Number**
3. Select **Submit**.
4. Follow the OTP instructions sent to the selected account contact.
5. Use the recovered username to sign in.

The **Submit** button remains disabled until the required recovery information is entered.

Use **Back** to return to the previous authentication page.

## 5. Forgot Password

The **Forgot Password?** flow allows a user to reset a password using an email address or username.

### 5.1 Forgot Password Steps

1. From the sign-in page, select **Forgot Password?**.
2. Enter your registered **Email address or username**.
3. Select **Submit**.
4. Follow the OTP instructions sent to the registered account contact.
5. Complete the password-reset process.
6. Return to the sign-in page and sign in with the new password.

Use **Back** to return to the previous authentication page.

## 6. Authentication and Security

- Authentication is handled by the GSF / Educian authentication service.
- The application entry URL redirects to an authorization endpoint.
- The sign-in and recovery pages use OTP-based account verification.
- The sign-in page uses reCAPTCHA to reduce automated abuse.
- Passwords should be kept confidential and should not be entered on pages other than the official GSF authentication domain.

## 7. Troubleshooting

### 7.1 The application redirects to a sign-in page

This is expected behavior. Authenticate with a valid account before accessing the application.

### 7.2 The sign-in page does not accept credentials

- Verify the email address, username, and password.
- Use **Forgot Username?** if the username is unknown.
- Use **Forgot Password?** if the password is unknown.
- Confirm that browser cookies and scripts are enabled.

### 7.3 Recovery OTP is not received

- Confirm that the entered email address or phone number is associated with the account.
- Check spam or junk email folders.
- Wait briefly for delivery and retry only as permitted by the page.
- Contact the organization administrator if the account contact information is outdated.

### 7.4 The page reports a reCAPTCHA error

- Reload the page.
- Verify that browser scripts and third-party content are allowed.
- Check whether a browser extension is blocking reCAPTCHA.
- Try a different supported browser if the issue continues.

## 8. Authenticated Dashboard

After successful sign-in, the application opens the **School Operations Dashboard**.

The dashboard is organized around the current academic session and provides a quick operational overview for administrators.

### 8.1 Dashboard Header

The header contains:

- **Educian** application link
- Notification link
- Current user menu
- Institution name and role
- Global search for students, roll numbers, or modules
- Filters button
- Navigation menu

The reviewed account displayed:

- Institution: **NEW GREENLAND PUBLIC SCHOOL**
- Role: **ADMIN**
- Academic session: **2026-2027**

### 8.2 Dashboard Summary Cards

The dashboard shows the following summary cards:

| Card | Verified data |
|---|---|
| Students | 1,140 enrolled; 655 male and 485 female |
| Employees | 66 active; 54 male and 11 female |
| Classes | 19 active classes offered |
| Staff Attendance | 0 of 0 marked today; **Take Roll** link available |

The dashboard also provides quick access to:

- **Quick Links / Portals** with 2 portals
- Print
- Current date
- Academic session

### 8.3 Classes Enrollment Summary

The enrollment summary displays:

- Total students: **1,140**
- Peak cohort: **9th with 128 students**
- Primary Wing: **408 students / 36%**
- Middle Wing: **274 students / 24%**
- Secondary+: **458 students / 40%**

The cohort distribution shows 19 cohorts:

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

### 8.4 Approvals Queue

The dashboard lists approval work:

- Parent Account Approvals: **1 pending**
- Hostel Approvals: **0 pending**
- Transport Approvals: **0 pending**
- New Students Approvals: **0 pending**
- Enrollment & Promotion: **0 pending**
- Subject Enrollment: **0 pending**
- Examination Approvals: **0 pending**

The **Batch Review** link opens the parent account approvals list.

### 8.5 Absentee Summary

The reviewed dashboard showed:

- Date: **Sunday, 13 Dec 2026**
- Absentees today: **0**
- Accounted for: **1,140 of 1,140**
- Attendance rate: **100%**
- Active classes: **19**

Available actions:

- **Manage** leave requests
- **View Logs**
- **Record Leave**

### 8.6 Fee Operations

The dashboard provides:

- **Today's Daily Collection Report**
- **Today's Daily Consolidated Report**

These links open the corresponding fee reports.

### 8.7 SMS Gateway Balance

The dashboard showed:

- Available credits: **8,920**
- Used credits: **1,080**
- Total pack: **10,000**
- Usage: **11%**
- Status: **Running low**
- Warning: SMS pack expires soon and should be upgraded

## 9. Primary Navigation

The primary navigation contains:

- **Dashboard**
- **Approvals** with a pending count
- **Attendance**
- **Reports**
- **Modules**

The **Modules** menu exposes the complete application module catalog.

## 10. Module Catalog

The reviewed administrator account showed 24 modules grouped into four categories.

### 10.1 Core Academic & Admin

1. **Students** — active student directory and record search
2. **Admissions** — application management and admission statuses
3. **Employees** — employee directory and staff records
4. **Approvals** — consolidated approval queue
5. **Fee** — fee management, invoicing, and fee configuration
6. **Examination** — examination configuration and processing
7. **Certificates** — certificate templates and generation
8. **Concern** — concern tracking

### 10.2 Operations & Campus

1. **Hostel** — hostel management
2. **Transport** — transport and vehicle dashboard
3. **Health** — medical office visits
4. **Incidents** — incident records
5. **Expense Pro** — transaction and expense management

### 10.3 Learning & Communication

1. **LMS** — learning content
2. **Library** — library dashboard
3. **PTM** — parent-teacher meeting schedules
4. **CRM** — front-office and customer relationship links
5. **Notifications** — broadcast and delivery health

### 10.4 Analytics & Settings

1. **SAT Reports** — test and assessment reporting
2. **Reports Hub** — centralized report catalog
3. **Scheduler** — class scheduling
4. **Data Utility** — bulk student updates
5. **Users** — user account management
6. **Settings** — system configuration

## 11. Core Module Workflows

### 11.1 Students

The Students page provides an active-student directory.

Visible controls and fields include:

- **Advanced Search**
- Academic Year filter
- Status filter
- Records-per-page selector
- Search field
- Column visibility
- Student table columns:
  - Picture
  - Student Name
  - Gender
  - Registration Number
  - Class
  - Section
  - Roll Number
  - Academic Year
  - Student Email
  - Bus Number
  - Action

The current page is filtered to:

- Academic Year: **2026-2027**
- Status: **Active**

### 11.2 Admissions

The Admission page provides:

- **Add New Application**
- Application status tabs:
  - All
  - Incomplete
  - Submitted
  - Shortlisted
  - Waiting
  - Rejected
  - Selected
  - Accepted
  - Declined

The reviewed page showed zero applications in each status.

### 11.3 Employees

The Employees page displays registered staff and provides:

- Records-per-page selector
- Search
- Employee table columns:
  - Picture
  - Employee Number
  - Name
  - Department
  - Employee Title
  - Status
  - Actions

The reviewed page did not contain employee rows because the table was loading or no records were available.

### 11.4 Fee

The Fee module entry page exposes:

- **Fee Management**
- **Invoicing**
- **Fee Configuration**

The dashboard also links to daily collection and consolidated daily collection reports.

### 11.5 Examination

The Examination page displays:

- Examination Management heading
- Academic-year selector
- **List of examination configured for academic year**

The reviewed page did not show configured examinations.

### 11.6 Attendance

The Daily Attendance Report page provides:

- Report parameters and filters
- Attendance log
- Export actions:
  - Copy
  - XLS
  - CSV
  - PDF
  - Print
- Search
- Row-count selector
- Column visibility

The attendance table includes:

- Attendance Date
- Employee Name
- Employee Number
- Department
- Class
- Section
- Attendance Status
- Substitute

The reviewed page showed no records.

### 11.7 Reports Hub

The Reports Hub shows **64 reports across 9 modules**.

Verified report categories:

| Category | Reports | Purpose |
|---|---:|---|
| Fee Reports | 16 | Collections, dues, balances, and ledgers |
| Examination Reports | 5 | Results, report cards, and analysis |
| Attendance Reports | 6 | Daily, monthly, and yearly attendance |
| Students Reports | 4 | Profiles, transfers, and siblings |
| Transport Reports | 9 | Requests, allotments, and routes |
| Library Reports | 10 | Issues, returns, and purchases |
| Expense Pro Reports | 8 | Transactions, day book, and expenses |
| Employees Reports | 5 | Learning events and e-content |
| Health Reports | 1 | Medical office visits |

The Reports Hub includes report search.

### 11.8 System Settings

The System Settings page contains configuration categories:

- Campus
- Class
- Attendance
- Application
- Examination
- Lookups
- Fee
- Security
- Workflow
- Scheduler
- Employees
- Library
- Health
- Link
- ID Card

The **ID Card Setting** page is linked from the ID Card category.

## 12. Account and Session Controls

The authenticated interface provides:

- **Sign Out**
- **Settings**
- User menu with the current administrator role
- Notification access

Sign Out is available from the module menu.

## 13. Data and Access Notes

- The dashboard metrics are specific to the reviewed school and academic session.
- Counts shown in the dashboard may change as records are added or updated.
- Module availability depends on account permissions.
- The current administrator account displayed 24 modules.
- Some module entry pages showed loading states or no records; this does not necessarily indicate a system failure.
- Screens and fields should be revalidated after configuration changes or role changes.

## 14. Documentation Limitations

The following items require a valid account and credentialed review:

- Detailed forms and validation rules for every module
- Create, edit, delete, and approval action paths
- Role-based permission differences
- Report filter behavior and generated output
- API integrations
- Session timeout behavior
- Full account profile and preference behavior
- End-to-end testing of data-changing workflows

To complete the documentation, provide:

1. A test account for each required role.
2. The intended audience, such as end users, administrators, or developers.
3. The documentation format, such as user guide, administrator guide, or technical specification.
