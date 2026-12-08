# Civic Issue Reporter

**Grama Sachivalayam Citizen Grievance & Transparency Portal**

A full-stack web application that lets villagers report local infrastructure problems with photos and exact map locations, lets Grama Sachivalayam staff resolve them with mandatory completion-photo proof and transparent expense tracking, and gives District Administrators analytics, fund management, and audit logs.

Built as a Community Service Project (CSP) at **Vasireddy Venkatadri Institute of Technology (VVIT), Nambur**, Department of Information Technology, academic year 2026-2027.

---

## Why This Project

During household surveys and geotagged field visits in July 2026 across Vinukonda, Pedakakani, Chebrolu, Zilkilbadra, Davuluru, Namburu, Peda Kancherla, and Madala (Guntur and Palnadu districts), residents repeatedly reported:

- Poor sanitation and open drainage
- Uncollected plastic and household waste
- Irregular drinking water supply
- Damaged roads
- No reliable way to report a problem digitally or to check whether it was ever fixed

Traditional reporting (verbal visits and informal phone calls) leaves no timestamped record, no photo or GPS evidence, no progress visibility, and no link between complaints and Panchayat spending. Civic Issue Reporter addresses each of these gaps.

---

## Key Features

### Citizen Portal
- Compact, mobile-friendly Sign In / Sign Up (email or 10-digit mobile number, village selection at signup)
- Report an issue with title, category, village, priority (Normal or Emergency), landmark/address, and description
- Upload up to **5 photos** per complaint (JPG, PNG, WEBP; max 5 MB each) with instant previews
- Pin the exact location on an interactive **Leaflet + OpenStreetMap** map, or use "Detect Current GPS"
- Unique complaint ID for every report (for example `CIR-2026-0001`)
- Clear **3-stage progress tracker** with an explicit **Complete / Not Complete** badge:
  `Submitted (Not Started)` → `Work In Progress (Pending)` → `Completed`
- View citizen before-work photos next to staff after-work completion proof
- Full status timeline and in-app notifications on every status or assignment change

### Grama Sachivalayam Staff Portal
- **Village-isolated** queue: staff see only complaints from their assigned Panchayat
- Views: All Issues, Emergency Issues (with sidebar alert badge), Normal Issues, and Map View
- Update work status and add remarks
- Upload **mandatory completion photo proof** when closing an issue
- Record estimated and actual repair costs linked to each complaint
- View village funds and log expenditures, with overspend protection against the remaining balance
- Village-level reports and charts

### District Admin Portal
- Admin Control Center with live KPIs (citizens, staff, villages, complaints, emergencies, pending, completed, fund allocation, recorded expenditure)
- Manage citizens, staff accounts, and villages
- View all complaints and emergency complaints across villages
- Allocate village funds by fiscal year and category; review expenditure reports
- **Recharts** analytics: issues by category, status, village, and monthly trend
- System-wide Activity Logs (audit trail)

### Security and Governance
- JWT authentication and bcrypt password hashing
- Role-based access control (citizen, staff, admin) enforced in backend middleware
- Server-side village isolation for staff on issues, funds, expenditures, and reports
- Helmet security headers, CORS, request validation, and rate limiting
- Immutable `IssueHistory` entry for every status change

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18 (Vite), React Router DOM, Tailwind CSS, Axios, Lucide React, Leaflet and OpenStreetMap (`react-leaflet`), Recharts |
| **Backend** | Node.js, Express.js, JWT, bcryptjs, Multer, Cloudinary (local disk fallback in development), Helmet, express-validator, express-rate-limit |
| **Database** | MongoDB with Mongoose (automatic in-memory MongoDB fallback in local development if `MONGODB_URI` is unreachable) |
| **Testing / QA** | Custom Node HTTP integration test suite (13 tests), headless Chromium / Playwright UI verification |

---

## System Architecture

```
Presentation Layer (React 18 + Vite + Tailwind)
  Citizen / Staff / Admin portals, Leaflet map picker, Recharts dashboards, Complete / Not Complete tracker
            │
            ▼
Application Layer (Express API, 8 route groups)
  JWT + role guards, village data isolation, Multer upload pipeline, validation middleware
            │
            ▼
Data & Storage Layer
  MongoDB (8 Mongoose models) + media store (local /uploads or Cloudinary)
```

### Data Models (8 Mongoose collections)

| Model | Purpose |
|---|---|
| `User` | Citizen, staff, and admin accounts (name, email, phone, hashed password, role, `villageId`, designation, `isActive`) |
| `Village` | Panchayat / Grama Sachivalayam unit (name, district, mandal, pincode, center coordinates, population) |
| `Issue` | Core complaint: code, title, description, category, priority, status, village, citizen, assigned staff, location, `photos[]`, `completionPhotos[]`, estimated and actual cost |
| `IssueHistory` | Immutable timeline of every status change (previous and new status, updater, remarks, attachments) |
| `FundAllocation` | Grants allocated to each village (fiscal year, category, source grant, amount) |
| `Expenditure` | Itemized repair expenses tied to an issue and a fund |
| `Notification` | In-app alerts on submissions, updates, and closures |
| `ActivityLog` | System-wide governance and admin audit entries |

### Issue Categories
Drinking Water Problems, Street Light Failures, Damaged Roads, Drainage & Sanitation, Garbage & Waste Management, Electricity Problems, Public Facility Maintenance.

### Issue Status Flow
`Not Started` → `Pending` (shown as Work In Progress / Not Complete) → `Completed`

---

## Project Structure

```
civic-issue-reporter/
  backend/
    config/
    controllers/
    middleware/
    models/
    routes/
    services/
    tests/
    utils/
  frontend/
    src/
      assets/
      components/
      context/
      dashboards/
      hooks/
      layouts/
      pages/
      services/
      utils/
  LICENSE
  README.md
  .gitignore
```

---

## Setup Instructions

**Prerequisites:** Node.js (v18 or later; the project was verified on Node v24) and MongoDB (local or Atlas). MongoDB is optional in development because of the in-memory fallback.

### 1. Backend Setup

```bash
cd civic-issue-reporter/backend
cp .env.example .env
npm install
```

Update `backend/.env`:
- `MONGODB_URI`: Your local MongoDB or MongoDB Atlas connection string.
- `JWT_SECRET`: A strong random secret key.
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` (optional): Add Cloudinary credentials from your Cloudinary Console (`Settings -> Access Keys`). If left blank in development, uploaded photos and bills are saved locally in `backend/uploads/`.

Seed sample data (if using a persistent MongoDB database):
```bash
npm run seed
```

Start the backend API:
```bash
npm run dev
```
The API runs on `http://localhost:5000`. Health check: `GET /api/health`.

### 2. Frontend Setup

```bash
cd civic-issue-reporter/frontend
cp .env.example .env
npm install
npm run dev
```
The React app runs on `http://localhost:5173`.

---

## Seeded Demo Accounts

The seed script (`backend/utils/seed.js`) creates three sample villages (**Mangalagiri Rural**, **Tadepalli Panchayat**, **Amaravati Grama**) along with sample grants, issues, histories, expenditures, notifications, and these accounts:

| Role | Email | Password | Scope |
|---|---|---|---|
| Admin | `admin@gramaseva.gov.in` | `Admin@12345` | All district villages |
| Staff | `staff.mangalagiri@gramaseva.gov.in` | `Staff@12345` | Mangalagiri Rural (isolated) |
| Staff | `staff.tadepalli@gramaseva.gov.in` | `Staff@12345` | Tadepalli Panchayat (isolated) |
| Citizen | `ravi.citizen@example.com` | `Citizen@123` | Mangalagiri Rural |
| Citizen | `lakshmi.citizen@example.com` | `Citizen@123` | Tadepalli Panchayat |

> These credentials are for local demo and evaluation only. Change or remove them before any real deployment.

---

## REST API Overview

All routes are under `/api`, return JSON in the form `{ success, message, data }`, and use JWT Bearer authentication unless marked public.

| Method and Path | Access | Description |
|---|---|---|
| `GET /api/health` | Public | API health check |
| `POST /api/auth/register` | Public | Register a citizen and link a village |
| `POST /api/auth/login` | Public | Login via email or phone, returns JWT |
| `GET /api/auth/me` | Authenticated | Current user profile and village context |
| `GET /api/villages` | Public / Auth | List villages |
| `POST /api/villages` | Admin | Create a village |
| `GET /api/issues` | Authenticated | List complaints, scoped by role (own, village, or all) |
| `POST /api/issues` | Citizen | Create a complaint with up to 5 photos and coordinates |
| `GET /api/issues/:id` | Authenticated | Complaint detail, status, photos, proof, history |
| `POST /api/issues/:id/photos` | Citizen (owner) | Add more evidence photos |
| `PATCH /api/issues/:id/status` | Staff / Admin | Update status and log history |
| `POST /api/issues/:id/completionphotos` | Staff / Admin | Upload completion proof photos |
| `GET, POST /api/funds` | Staff / Admin | View village funds; admin creates allocations |
| `GET, POST /api/expenditures` | Staff / Admin | Log and view repair costs with balance checks |
| `GET /api/notifications` | Authenticated | List notifications |
| `PATCH /api/notifications/read-all` | Authenticated | Mark all as read |
| `GET /api/reports/summary` | Staff / Admin | Aggregated analytics and exports |
| `GET /api/users`, `GET /api/users/logs` | Admin | Manage users and view audit logs |

---

## Role-Based Access Summary

| Capability | Citizen | Staff | Admin |
|---|---|---|---|
| Submit issue and upload evidence photos | Yes | No | No |
| View complaint status | Own only | Assigned village only | All villages |
| Update work status | No | Assigned village only | Yes |
| Upload completion proof | No | Assigned village only | Yes |
| Record expenditure | No | Assigned village only | Yes |
| Allocate grants / create staff and villages | No | No | Yes |
| View audit logs and user directory | No | No | Yes |

Unauthorized actions return `403`.

---

## Automated Backend Verification

Run the end-to-end API integration test suite:
```bash
cd civic-issue-reporter/backend
npm test
```

The suite contains **13 integration tests** covering registration and validation, JWT guards, role permissions, village isolation, citizen photo uploads, Complete / Not Complete tracking, staff completion proof uploads, fund and expenditure ledgers, and admin reports.

Verify the frontend production build:
```bash
cd civic-issue-reporter/frontend
npm run build
```

Reported verification results: all 13 backend tests passed, the Vite build transformed 2,313 modules with exit code 0, and headless Chromium QA observed 0 console errors and 0 failed HTTP requests.

---

## Future Scope

- Telugu and bilingual interface with voice-to-text descriptions
- SMS and WhatsApp alerts on status changes
- Offline-first Progressive Web App (PWA) with auto-sync
- Automatic duplicate-issue clustering using geospatial proximity
- Escalation SLAs and district heatmaps for recurring problem clusters

---

## Team

Department of Information Technology, VVIT. Project guide: **P. Nagababu**, Associate Professor and CSP Coordinator.

| Member | Roll Number | Responsibility |
|---|---|---|
| T. Kartheek | 25BQ5A1218 | Project planning, Zilkilbadra survey, backend API, documentation |
| P. Satish | 25BQ5A1216 | Vinukonda survey, citizen portal UI, issue photo upload module |
| P. Mokshith | 24BQ1A12E5 | Chebrolu survey, Leaflet GPS mapping, progress tracker UI |
| Y. Sasi Kumar | 24BQ1A12E8 | Pedakakani survey, staff portal, completion proof |
| SK. Ashik Aman | 24BQ1A12F2 | Field coordination, admin analytics, fund ledger, system testing |

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](./LICENSE) file for details.

Copyright (c) 2026 T. Kartheek, P. Satish, P. Mokshith, Y. Sasi Kumar, SK. Ashik Aman.

---

## Acknowledgements

Thanks to the residents of Vinukonda, Pedakakani, Chebrolu, Zilkilbadra, Davuluru, Namburu, Peda Kancherla, and Madala for sharing their civic concerns, and to the VVIT Office of NSS & Community Service and Department of Information Technology for their guidance and support.
