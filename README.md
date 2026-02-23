# 🎓 Campus Placement Tracker

> A Zoho Creator application to streamline and manage the end-to-end campus recruitment process — from student profiles and company drives to interview tracking and offer acceptances.

---

## 📌 Overview

**Campus Placement Tracker** is a low-code application built on **Zoho Creator** that helps placement cells, coordinators, and institutions manage the full lifecycle of campus recruitment. It provides real-time visibility into student placement statuses, company drives, application pipelines, and offer outcomes — all from a single dashboard.

---

## ✨ Features

- 📋 **Student Management** — Maintain detailed profiles with CGPA, department, skills, resume links, and placement status
- 🏢 **Company Drives** — Log and track recruitment drives with role details, package info, eligibility criteria, and available positions
- 📄 **Application Tracking** — Monitor student applications through statuses: Applied → Interviewing → Shortlisted → Selected / Rejected
- 🤝 **Offer Acceptances** — Record and manage offer letters, acceptance/declination status, and onboarding timelines
- 📊 **Dashboard** — At-a-glance KPIs including average packages, average CGPA, total applications, and placement status breakdowns
- 🔄 **Workflow Blueprint** — A 17-stage placement workflow covering the full journey from *Application Submitted* to *Placement Closed*
- 📈 **Reports & Kanban Views** — Visual pipeline views for application statuses and department-wise student groupings with conditional formatting

---

## 🗂️ Data Model

| Form | Description |
|------|-------------|
| `students` | Student records with CGPA, department, skills, resume, and placement status |
| `company_drives` | Drive details including role, package (LPA), eligibility, and positions available |
| `applications` | Links students to drives with status tracking and interview round progress |
| `offer_acceptances` | Records offers extended, packages offered, and acceptance outcomes |

---

## 🔄 Placement Workflow (Blueprint)

The app includes a **Student Placement Process** blueprint with 17 stages:

```
Application Submitted → Eligibility Checked → Interview Scheduled
→ Interview Conducted → Interview Rounds Cleared → Offer Extended
→ Offer Accepted → Placement Confirmed → Onboarding Initiated
→ Onboarding Completed → Placement Active → Placement Completed
→ Placement Closed
```

**Rejection/Decline paths:**
- `Application Submitted` → `Application Rejected`
- `Interview Scheduled` → `Interview Rescheduled`
- `Offer Extended` → `Offer Declined`
- `Placement Active` → `Placement Terminated`

---

## 📊 Reports

| Report | Type | Description |
|--------|------|-------------|
| All Applications | List | Full application log with conditional formatting by status |
| Application Statuses | Kanban | Visual board grouped by application status |
| All Offer Acceptances | List | Offer records with acceptance/declination highlights |
| All Students | List | Student registry with placement status color coding |
| Departments | Kanban | Students grouped by department |
| Company Drives Report | List | All drive listings with package and eligibility info |

---

## 👥 User Roles & Permissions

| Role | Access |
|------|--------|
| **Administrator** | Full access to all components |
| **Placement Coordinator** | Manage drives and applications; view students |
| **Student Records Officer** | Create/edit students; view and modify applications and offer acceptances |
| **HR & Drive Liaison** | Full control over company drives; read-only on other modules |
| **Analytics & Reporting Analyst** | View-only access for reports and exports across all modules |
| **Company Recruiter** *(Portal)* | View students, drives, and offer records; modify applications |
| **Student** *(Portal)* | Submit applications; view company drives and their own offer statuses |

---

## 🎨 UI & Theming

- **Theme:** Theme 8 with color variant 4
- **Font:** Lato
- **Mobile/Tablet:** Sliding pane layout with Amethyst color scheme
- **Dashboard:** 4-panel KPI row + bar charts (Application Status × Rounds Cleared, Acceptance Status × Package) + quick links panel

---

## 🚀 Getting Started

### Prerequisites
- A **Zoho Creator** account (Free or paid plan)
- Access to install or import applications

### Installation
1. Log in to [Zoho Creator](https://www.zoho.com/creator/)
2. Go to **All Applications → Import**
3. Upload the `.ds` application file
4. Follow the import wizard to deploy forms, reports, and workflows
5. Assign users to the appropriate **roles and permission profiles** under Share Settings

### First Steps After Setup
1. Add students via the **Students** form or bulk import via CSV
2. Log upcoming recruitment events in **Company Drives**
3. Students (or coordinators) submit **Applications** linking students to drives
4. Move applications through the **Blueprint** as the recruitment process progresses
5. Record final outcomes in **Offer Acceptances**

---

## 📁 Project Structure

```
Campus Placement Tracker/
├── Forms
│   ├── students
│   ├── company_drives
│   ├── applications
│   └── offer_acceptances
├── Reports
│   ├── applications_Report
│   ├── applications_by_application_status (Kanban)
│   ├── offer_acceptances_Report
│   ├── students_Report
│   ├── students_by_department (Kanban)
│   └── company_drives_Report
├── Pages
│   └── Dashboard
└── Workflow
    └── Student Placement Process (Blueprint)
```

---

## 🛠️ Built With

- **[Zoho Creator](https://www.zoho.com/creator/)** — Low-code application platform
- **Deluge** — Zoho's scripting language (used in dashboard queries and conditional formatting)
- **ZML** — Zoho Markup Language (dashboard page layout)

---

## 👤 Author

**sandhya2410792_ssn**  

---

## 📄 License

This project is intended for internal institutional use. Refer to your Zoho Creator subscription terms for redistribution and licensing details.
