# GIT CareerAI — AI-Powered Placement & Career Platform

GIT CareerAI is an enterprise-grade, role-based campus placement and career readiness intelligence platform designed for students, recruiting companies, and Training & Placement (T&P) administrators.

---

## 🚀 Tech Stack

- **Framework**: React 18 (SPA)
- **Bundler & Dev Server**: Vite
- **Styling**: Tailwind CSS with custom editorial enterprise color palette (`paper`, `ink`, `teal`, `amber`, `coral`)
- **Routing**: React Router v6 (Nested routes, role-based route guards, and protected routes)
- **Icons**: Lucide React
- **State & Persistence**: React Context API (`AuthContext`) + Browser `localStorage` mock service layer
- **Code Quality**: ESLint

---

## 👥 Role-Based Modules

### 1. Student Module (`/dashboard`, `/profile`, `/resume`, etc.)
- **Dashboard**: Career readiness score, quick actions, recommended drives, upcoming interview reminders.
- **Profile**: Academic history, CGPA, department, skills, and portfolio links.
- **Resume Studio**: AI-assisted resume builder and structured resume preview.
- **Jobs & Placement Drives**: Filterable campus job listings, CTC, eligibility criteria, and 1-click applications.
- **My Applications**: Comprehensive tracking with status badges (Applied, Under Review, Shortlisted, Rejected).
- **Interviews**: Upcoming schedule, venue/meeting links, and interview prep guides.
- **Career Pathways**: AI career path recommendations and industry role benchmarks.
- **Skill Gap Analysis**: Interactive skill radar/bars identifying missing competencies for target roles.
- **Notifications**: Real-time alerts for drive announcements, application updates, and shortlists.

### 2. Company / Recruiter Module (`/company/*`)
- **Recruiter Dashboard**: Total postings, applicant counts, interview counts, recent candidate activity.
- **Company Profile**: Brand overview, headquarters, culture, tier, and contact points.
- **Job Management**: List, filter, publish, and close job postings.
- **Create Job**: Comprehensive multi-field posting form (CTC, eligibility, requirements, deadlines).
- **Candidate Pipeline**: Filterable applicant tables by job, department, CGPA, and status.
- **Candidate Dossier**: Deep-dive profile review, resume view, and 1-click status transitions (Review, Shortlist, Interview, Offer, Reject).
- **Shortlisted Candidates**: Dedicated management view for shortlisted talent.
- **Notifications**: Alerts on new applicants and administrative approvals.

### 3. Admin / T&P Cell Module (`/admin/*`)
- **Executive Dashboard**: College-wide placement statistics, hiring trends, department-wise placement metrics.
- **Student Management**: Filterable student roster, academic verification, placement eligibility controls.
- **Company Management**: Recruiter approvals, tier assignments, and partnership tracking.
- **Job Approvals**: T&P verification workflow for newly submitted recruiter openings.
- **Placement Drives**: Calendar, scheduling, venue coordination, and company drive announcements.
- **Placements & Offers**: Offer tracking, dual-offer compliance, and highest/average CTC metrics.
- **College-wide Applications**: Comprehensive oversight of all institutional student applications.
- **Reports & Analytics**: Exportable placement metrics, department breakdowns, and accreditation readiness reports.
- **Administrative Notifications**: System broadcasts and operational alerts.

---

## 🔑 Demo Credentials

Use any of the following pre-configured credentials on the Login screen (`/login`):

| Role | Email | Password | Target Route |
| :--- | :--- | :--- | :--- |
| **Student** | `student@git.edu` | `student123` | `/dashboard` |
| **Company** | `recruiter@tcs.com` | `company123` | `/company/dashboard` |
| **Admin (T&P)** | `admin@git.edu` | `admin123` | `/admin/dashboard` |

> *Tip: You can also use the Quick Role Selector dropdown on the login page for instantaneous 1-click credential switching.*

---

## 🛠️ Getting Started

### Prerequisites
- Node.js (v18.0.0 or higher recommended)
- npm (v9.0.0 or higher)

### Installation
```bash
# Clone repository
git clone https://github.com/bilalmadre29/GIT-CareerAI.git

# Navigate to project directory
cd GIT-CareerAI

# Install dependencies
npm install
```

### Development Server
```bash
npm run dev
```
The application will launch at `http://localhost:5173`.

### Production Build
```bash
npm run build
```
Build output is generated into the `dist/` folder.

### Linting
```bash
npm run lint
```
Checks all JavaScript and JSX source files with zero tolerance for syntax or runtime lint errors.

---

## 📁 Project Structure

```text
GIT-CareerAI/
├── .eslintrc.cjs          # ESLint configuration
├── .gitignore             # Git ignore definitions (node_modules, dist, logs)
├── README.md              # Project documentation
├── index.html             # HTML5 template entry point
├── package.json           # Dependencies and scripts
├── postcss.config.js      # PostCSS configuration for Tailwind
├── tailwind.config.js     # Custom Tailwind theme and design tokens
├── vite.config.js         # Vite configuration
└── src/
    ├── main.jsx           # React DOM root entry
    ├── App.jsx            # Top-level routing & role-based route definitions
    ├── index.css          # Global styling & Tailwind directives
    ├── components/        # Shared components
    │   ├── Navbar.jsx
    │   ├── Sidebar.jsx
    │   ├── ProtectedRoute.jsx
    │   ├── admin/         # Admin-specific navigation & components
    │   ├── company/       # Company-specific widgets & components
    │   └── ui/            # Design system primitives (Button, Card, DataTable, etc.)
    ├── context/           # React Context (AuthContext)
    ├── data/              # Realistic mock databases & storage seeds
    ├── layouts/           # Page layouts (AuthLayout, DashboardLayout, AdminLayout, etc.)
    ├── pages/             # Page components
    │   ├── StudentDashboard.jsx
    │   ├── admin/         # Admin module pages
    │   ├── auth/          # Authentication pages (Login, Register, ForgotPassword)
    │   ├── company/       # Company module pages
    │   └── student/       # Student module pages
    ├── services/          # Decoupled mock/API service layer
    └── utils/             # Roles, validators, and helper utilities
```

---

## 🔌 Backend Integration Readiness

This frontend is architected to seamlessly transition from `localStorage` mock data to live REST/GraphQL APIs:
- All data mutations pass through asynchronous service wrappers (`src/services/authService.js`, `studentService.js`, `companyService.js`, `adminService.js`).
- Mock responses mimic standard JSON API payloads with HTTP-like status simulation.
- Replacing the mock services with `fetch` or `axios` requires zero modifications to UI page components.
