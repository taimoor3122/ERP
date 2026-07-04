# Nexora — Smart ERP Solution

A full stack Enterprise Resource Planning (ERP) web application built for small to medium sized manufacturing businesses. Nexora brings four core business departments — Manufacturing, Human Resources, Accounting, and Marketing — into a single platform with shared data and role based access control.

![Next.js](https://img.shields.io/badge/Framework-Next.js-black)
![Prisma](https://img.shields.io/badge/ORM-Prisma-2D3748)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

---

## Table of Contents

1. [About This Project](#about-this-project)
2. [Tech Stack](#tech-stack)
3. [Modules and Features](#modules-and-features)
4. [User Roles and Access Control](#user-roles-and-access-control)
5. [Folder Structure](#folder-structure)
6. [Database Schema](#database-schema)
7. [Installation and Setup](#installation-and-setup)
8. [Default Login Credentials](#default-login-credentials)
9. [Skills Demonstrated](#skills-demonstrated)
10. [Planned Improvements](#planned-improvements)
11. [License](#license)

---

## About This Project

Nexora is an original ERP system I designed and built to solve a common problem faced by small manufacturers: business data scattered across spreadsheets, paper records, and disconnected tools. Nexora centralizes Manufacturing, HR, Accounting, and Marketing into one system so every department works from the same live data.

The project began with a full written blueprint (`Nexora_ERP_Blueprint.docx` in this repository) covering the problem statement, system goals, module specifications, and UI guidelines. During development, the technology choices evolved from the original plan: the blueprint proposed a Node.js and Express backend with a MySQL database, but the final build uses Next.js API routes as the backend layer, with Prisma as the ORM and PostgreSQL as the database. This change simplified the codebase into a single unified project and removed the need to run and maintain two separate servers.

This repository is part of my personal learning portfolio while I build practical, hands on experience in full stack web development, and while I prepare to apply for web development internships.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (App Router), React |
| Backend | Next.js API Routes |
| ORM | Prisma |
| Database | PostgreSQL |
| Authentication | JWT (JSON Web Tokens), bcrypt for password hashing |
| Styling | Tailwind CSS |
| Charts | Recharts |
| Icons | Lucide React |
| HTTP Client | Axios |

---

## Modules and Features

### Manufacturing
- Production order management with status tracking (Draft, Scheduled, In Production, Quality Check, Completed, Cancelled)
- Bill of Materials (BOM) linking products to the raw materials required to build them
- Raw material inventory tracking with reorder level alerts
- Finished goods inventory linked to product records
- Work centre management with capacity and load tracking
- Quality control checks recorded per production order

### Human Resources
- Employee records linked to user accounts, departments, and positions
- Attendance tracking with clock-in and clock-out records
- Leave request submission with a manager approval workflow
- Payroll generation with base salary, deductions, and net pay calculation
- Job posting management for recruitment
- Performance reviews with scoring and reviewer comments

### Accounting
- Chart of accounts supporting double entry bookkeeping
- General ledger with journal entries and balanced debit/credit lines
- Invoice management (accounts receivable) with due dates and payment status
- Bill management (accounts payable) with supplier tracking
- Department budget allocation with spent versus remaining tracking
- Tax record tracking by period and status

### Marketing
- Campaign management across multiple types (Digital, Email, Social Media, Event, Print)
- Lead management with status tracking from New through Won or Lost
- Automatic customer record creation when a lead converts
- Campaign performance metrics: impressions, clicks, conversions, and revenue
- Marketing budget tracking per campaign, linked to the Accounting module

### System Wide
- Central dashboard with cross department summary data
- Audit log tracking changes made by users across the system
- In app notifications

---

## User Roles and Access Control

Nexora uses Role Based Access Control (RBAC). Each user is assigned exactly one role, and navigation plus API access is restricted based on that role.

| Role | Access |
|---|---|
| `super_admin` | Full access to all modules |
| `manufacturing_manager` | Full Manufacturing module access |
| `manufacturing_staff` | Manufacturing module, limited to operational tasks |
| `hr_manager` | Full Human Resources module access |
| `hr_staff` | Human Resources module, limited to operational tasks |
| `accountant` | Full Accounting module access, plus payroll visibility in HR |
| `marketing_manager` | Full Marketing module access |
| `marketing_staff` | Marketing module, limited to operational tasks |
| `general_employee` | Personal dashboard, attendance, and leave requests only |

Authentication uses a signed JWT issued at login. The token carries the user's role and is checked on both the page level and the API route level before any data is returned.

---

## Folder Structure

```
ERP/
├── Nexora_ERP_Blueprint.docx      # Original planning and design document
├── prisma/
│   ├── schema.prisma               # Full database schema
│   ├── seed-data.js                 # Seed script for sample business data
│   └── seed-users.js                # Seed script for the 9 demo user accounts
├── public/                        # Static assets
└── src/
    ├── app/
    │   ├── (auth)/login/            # Login page
    │   ├── (dashboard)/              # Protected pages, grouped by module
    │   │   ├── dashboard/
    │   │   ├── manufacturing/
    │   │   ├── hr/
    │   │   ├── accounting/
    │   │   └── marketing/
    │   └── api/                       # Backend API routes, grouped by module
    │       ├── auth/
    │       ├── manufacturing/
    │       ├── hr/
    │       ├── accounting/
    │       └── marketing/
    ├── components/                  # Reusable UI components
    ├── context/
    │   └── AuthContext.js             # Client side authentication state
    └── lib/
        ├── auth-server.js              # JWT verification and route protection
        ├── db.js                        # Prisma client instance
        ├── api.js                       # Axios instance for API calls
        └── constants.js                 # Roles and navigation configuration
```

---

## Database Schema

The schema is organized into four department groups plus shared system tables, managed through Prisma.

**Shared / System**
- `User`, `Department`, `AuditLog`, `Notification`

**Manufacturing**
- `Product`, `RawMaterial`, `BillOfMaterial`, `WorkCentre`, `ProductionOrder`, `QualityCheck`

**Human Resources**
- `Employee`, `Attendance`, `LeaveRequest`, `Payroll`, `JobPosting`, `PerformanceReview`

**Accounting**
- `ChartOfAccount`, `JournalEntry`, `JournalLine`, `Invoice`, `Bill`, `Budget`, `TaxRecord`

**Marketing**
- `Campaign`, `Lead`, `Customer`, `CampaignMetric`, `MarketingBudget`

Relationships follow standard relational design: for example, a `ProductionOrder` references a `Product` and an optional `WorkCentre`; a `LeaveRequest` references an `Employee` and an approving `User`; a `Lead` can convert into a `Customer`.

---

## Installation and Setup

```bash
# 1. Clone the repository
git clone https://github.com/taimoor3122/ERP.git
cd ERP

# 2. Install dependencies
npm install

# 3. Create a .env file in the project root with the following variables
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE"
DIRECT_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE"
JWT_SECRET="replace-with-a-long-random-string"
JWT_EXPIRES_IN="8h"

# 4. Generate the Prisma client and push the schema to your database
npx prisma generate
npx prisma db push

# 5. Seed demo users and sample business data
node prisma/seed-users.js
node prisma/seed-data.js

# 6. Run the development server
npm run dev

# 7. Open in your browser
http://localhost:3000
```

---

## Default Login Credentials

These accounts are created by the seed script for local development and testing only. Change or remove them before any real deployment.

| Role | Email | Password |
|---|---|---|
| Super Admin | admin@nexora.com | Admin@123 |
| HR Manager | hr.manager@nexora.com | HRManager@123 |
| HR Staff | hr.staff@nexora.com | HRStaff@123 |
| Manufacturing Manager | mfg.manager@nexora.com | MfgManager@123 |
| Manufacturing Staff | mfg.staff@nexora.com | MfgStaff@123 |
| Accountant | accountant@nexora.com | Accountant@123 |
| Marketing Manager | mkt.manager@nexora.com | MktManager@123 |
| Marketing Staff | mkt.staff@nexora.com | MktStaff@123 |
| General Employee | employee@nexora.com | Employee@123 |

---

## Skills Demonstrated

Building Nexora has given me hands on, end to end experience in:

- Designing a relational database schema for a multi department business system, including foreign key relationships across 20+ tables
- Implementing authentication and role based authorization from scratch using JWT and bcrypt
- Building a full REST API layer with Next.js API routes across four business domains
- Writing a formal system blueprint before writing code, then adapting the technical plan as real constraints appeared during development
- Working with Prisma as an ORM, including schema migrations and seed scripts
- Structuring a large Next.js App Router project with route groups, protected layouts, and shared components
- Connecting business modules together logically, such as marketing spend flowing into accounting budgets, and leave requests affecting payroll

---

## Planned Improvements

- Add automated tests for the API routes, particularly payroll and journal entry calculations
- Add server side pagination for large data lists (employees, leads, journal entries)
- Add PDF export for invoices, payslips, and financial reports
- Add a proper email delivery service for the marketing campaign tool, replacing any placeholder logic
- Expand the audit log to cover all write operations consistently across every module

---

## License

This repository is shared for educational and portfolio purposes. The code and database design are original work and may be referenced with attribution to this repository.
