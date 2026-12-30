# E-Prescription System

**QR-based electronic prescription platform for pharmacy networks in Kazakhstan.**

A physician issues a digital prescription, the patient receives a QR link by email, and a pharmacist opens it to dispense the medication, fully or in parts. No paper, no patient app, no patient account.

> Diploma project, Astana IT University, 2026.
>
> The interface is in English by design. Drug names, diagnoses, form placeholders, examples and interaction warnings are in Russian, because they come from Kazakhstan's drug registry (NDDA) and ICD-10.

---

## Table of contents

1. [Problem and idea](#problem-and-idea)
2. [Key features](#key-features)
3. [How it works](#how-it-works)
4. [Tech stack](#tech-stack)
5. [Project structure](#project-structure)
6. [Data model](#data-model)
7. [Getting started (local)](#getting-started-local)
8. [Environment variables](#environment-variables)
9. [Scripts](#scripts)
10. [Frontend routes](#frontend-routes)
11. [REST API](#rest-api)
12. [External API for third-party systems](#external-api-for-third-party-systems)
13. [Business rules](#business-rules)
14. [Drug reference and interaction checking](#drug-reference-and-interaction-checking)
15. [Security](#security)
16. [Background jobs](#background-jobs)
17. [Deployment on Railway](#deployment-on-railway)
18. [Limitations and future work](#limitations-and-future-work)
19. [Team](#team)

---

## Problem and idea

The system replaces the paper prescription with a digital document that has a status, a validity period and a per-item record of what has been dispensed.

- The physician creates the prescription in the web portal. It is valid for 30 days.
- The QR code contains **only the prescription ID**. All data stays on the server, so the QR always shows the current status and the remaining quantity of every drug. It is not single-use.
- The patient needs no account and no app. They receive a link by email and show the QR at the pharmacy.
- The pharmacist opens the prescription, checks the patient's ID document and records what was handed over, per item, in full or in part.
- Every significant action is written to an audit log.

On top of that the system supports the physician while writing the prescription: drug autocomplete from the national registry, ICD-10 search with suggested drugs, and interaction checks, both inside the prescription and against the patient's other active prescriptions.

**MVP scope.** No eGov / hospital information system integration, no pharmacy stock tracking, no payments, no screenshot protection of the QR. The [External API](#external-api-for-third-party-systems) is the integration point for other systems.

## Key features

**Physicians**
- Drug search in the registry (NDDA) by INN, trade name or ATX code. Selecting a drug fills the form, the route of administration and the available dosages.
- ICD-10 search, with suggested drugs for the diagnosis (13 common diagnoses).
- Patient auto-fill by IIN: age, gender and category (child under 18, adult, elderly 60+). An existing patient record is reused.
- Usage instructions generated from route, dose, frequency and course.
- Interaction warnings before saving: inside the prescription (red or yellow) and against the patient's other active prescriptions (purple).
- Edit and cancel under rules that respect partial dispensing. Resend the QR email.

**Pharmacists**
- Open a prescription by scanning the QR with the device camera, or by entering the ID manually.
- See patient, items, prescribed / dispensed / remaining. Dispense in full or in part per item. View the dispensing history.

**Patients**
- Open the emailed link and get a page with the QR, the status and the remaining quantities. No registration.

**Administrators**
- Create users (pending account with an activation link), change roles, suspend or reactivate, resend activation.
- Audit log and statistics.
- **API Organizations** tab: connected organizations, their API keys and usage, and the prescriptions created through the API. Organizations can be suspended and reactivated.

**Third-party systems**
- Self-service Developer Portal and an API-key-protected External API.

## How it works

```
Doctor --creates--> Server --emails QR link--> Patient
                                                  |  shows QR
Pharmacist <--------------------------------------+
    |  opens prescription by ID, checks the patient's ID document
    +--records dispensing (full or partial)--> Server recalculates the status
```

| Status | Meaning | Set by |
|---|---|---|
| `active` | Valid, nothing dispensed yet | Creation, status recalculation |
| `partially_dispensed` | Part of the quantity has been dispensed | Dispensing |
| `dispensed` | Every item fully dispensed | Dispensing |
| `cancelled` | Cancelled by the doctor (after partial dispensing: the remainder) | Cancel |
| `expired` | Past `expiresAt` | Background job |

`created` also exists in the schema as the initial state, but prescriptions are currently created directly as `active`.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Router, Sonner, Lucide, `@zxing/browser` (QR scanning) |
| Backend | Node.js 18, Express, TypeScript |
| Database | PostgreSQL, Prisma ORM 5.22 |
| Auth | JWT, bcrypt, role-based access control |
| Validation | Zod |
| Email | Resend |
| QR codes | `qrcode` (server side, returned as a base64 data URL) |
| Data import | `adm-zip` (XLSX read as ZIP + XML), `fs` (CSV) |
| Scheduling | `node-cron` |
| Deployment | Docker, Railway |

## Project structure

```
.
├── backend/
│   ├── data/                           Reference data read by the import script
│   │   ├── Выгрузка_из_реестр.xlsx     NDDA drug registry export
│   │   ├── mkb10.csv                   ICD-10 codes
│   │   └── db_drug_interactions.csv    Drug interactions (translated DrugBank)
│   ├── prisma/
│   │   ├── schema.prisma
│   │   └── migrations/
│   ├── src/
│   │   ├── app.ts                      Express app, routes, cron jobs
│   │   ├── middleware/
│   │   │   ├── auth.ts                 JWT, RBAC, 30-minute inactivity timeout
│   │   │   ├── apiKeyAuth.ts           X-API-Key authentication
│   │   │   └── errorHandler.ts
│   │   ├── routes/
│   │   │   ├── auth.routes.ts          Login, activation, password reset, profile changes
│   │   │   ├── prescription.routes.ts  Create, read, edit, cancel, resend email
│   │   │   ├── dispense.routes.ts      Dispensing and history
│   │   │   ├── drug.routes.ts          Drug search, ICD-10, interactions
│   │   │   ├── public.routes.ts        Patient view and QR (no auth)
│   │   │   ├── admin.routes.ts         Users, audit, stats, organizations
│   │   │   ├── portal.routes.ts        Developer Portal (organizations, keys)
│   │   │   └── external.routes.ts      External API (API key)
│   │   ├── services/                   audit, drug, email, prescription, user
│   │   └── prisma/
│   │       ├── client.ts
│   │       ├── seed.ts                 Demo users, patients, prescriptions
│   │       └── seed-drugs.ts           Registry / ICD-10 / interactions import
│   ├── Dockerfile
│   └── railway.json
├── frontend/
│   ├── vite.config.ts
│   └── src/
│       ├── routes.tsx
│       ├── hooks/useSessionTimeout.ts  Client-side inactivity logout
│       ├── lib/                        api.ts, auth.ts
│       └── components/
│           ├── Login, ForgotPassword, ResetPassword, ActivateAccount
│           ├── DashboardLayout
│           ├── DoctorPortal, CreatePrescription, EditPrescription, PrescriptionDetails
│           ├── PharmacistPortal
│           ├── PatientView
│           ├── AdminPortal, Profile, RecentActivity
│           ├── portal/                 Developer Portal: landing, register, login, dashboard, docs
│           └── ui/                     shadcn/ui components
└── E-Prescription_API.postman_collection.json
```

## Data model

| Table | Purpose |
|---|---|
| `users` | Doctors, pharmacists, admins, super admins. Role, status (`pending`, `active`, `suspended`), activation and reset tokens, one-time codes for contact changes, `lastActiveAt` |
| `patients` | Full name, IIN, phone, email, optional birth date and gender. No credentials |
| `prescriptions` | Status, `expiresAt`, doctor, patient, diagnosis (ICD-10 code and name), patient age / weight / category, notes, cancellation date and reason |
| `prescription_items` | Drug name, form, dosage, `qtyPrescribed`, `qtyDispensed`, course, plus `drugId`, `atxCode`, route, frequency, duration, instructions |
| `dispense_events` | One row per dispensing act: pharmacist, time, note |
| `dispense_items` | Quantity dispensed per item within an event |
| `audit_logs` | Who did what, to which entity, when |
| `drugs` | Registry: INN (`mnn`), trade name, ATX code, form, route, dosages, category, prescription flag |
| `icd10` | ICD-10 codes with names and group codes |
| `diagnosis_drug_links` | Diagnosis code to suggested drug |
| `drug_interactions` | Unordered drug pair, severity (`warning` or `contraindicated`), description |
| `organizations` | Third-party organizations registered in the Developer Portal |
| `api_keys` | API keys per organization: status, last use, request counter |

`prescription_items.drugId` is a plain string reference to `drugs.id`, not a foreign key, so prescriptions are never blocked by changes to the reference tables.

## Getting started (local)

### Prerequisites

- Node.js 18+
- PostgreSQL
- A [Resend](https://resend.com) API key, only needed to send real emails

### 1. Backend

```bash
cd backend
npm install --legacy-peer-deps
# create backend/.env, see "Environment variables"
npm run db:migrate                      # create tables (prisma migrate dev)
npm run db:seed                         # demo users, patients, prescriptions
npx ts-node src/prisma/seed-drugs.ts    # drug registry, ICD-10, interactions
npm run dev                             # http://localhost:3001
```

`GET http://localhost:3001/health` returns `{"status":"ok","timestamp":"..."}`.

The import reads `./data`, so run it from `backend/`. Against a remote database it can take a few minutes. If you prefer an npm script, add `"import:drugs": "ts-node src/prisma/seed-drugs.ts"` to `package.json`.

### 2. Frontend

```bash
cd frontend
npm install
# create frontend/.env with: VITE_API_URL=http://localhost:3001/api
npm run dev                             # http://localhost:3000
```

### Demo accounts

Created by `npm run db:seed`. Password for all of them is `password123`.

| Role | Email |
|---|---|
| Super admin | `superadmin@example.kz` |
| Admin | `admin@example.kz` |
| Doctor | `doctor@example.kz`, `doctor2@example.kz` |
| Pharmacist | `pharmacist@example.kz` |

The seed also creates two patients and two prescriptions (one `active`, one `partially_dispensed`). Remove or change these accounts before any real deployment.

## Environment variables

**Backend (`backend/.env`)**

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | yes | PostgreSQL connection string, for example `postgresql://USER:PASSWORD@localhost:5432/eprescription` |
| `JWT_SECRET` | yes | Secret used to sign user and portal tokens |
| `FRONTEND_URL` | yes | Frontend origin, for example `http://localhost:3000`. Used for CORS (a single origin) and for the links in emails and QR codes |
| `RESEND_API_KEY` | yes, to send email | Activation, password reset, QR link and one-time-code emails |
| `JWT_EXPIRES_IN` | no | Lifetime of user tokens, default `7d` |
| `PRESCRIPTION_VALIDITY_DAYS` | no | Validity of prescriptions created by doctors, default `30` |
| `PORT` | no | HTTP port, default `3001` |

Set `FRONTEND_URL` explicitly: the fallbacks in the code differ between modules (`5173` for CORS and the public QR route, `3000` elsewhere), and email links are built from the variable directly. The sender address of the emails is configured in `src/services/email.service.ts`, and its domain must be verified in Resend.

**Frontend (`frontend/.env`)**

| Variable | Description |
|---|---|
| `VITE_API_URL` | Backend base URL including `/api`. Default `http://localhost:3001/api`. Vite inlines it at build time |

## Scripts

**Backend**

| Command | What it does |
|---|---|
| `npm run dev` | Start with `ts-node-dev` (auto-reload) |
| `npm run build` | Compile TypeScript to `dist/` |
| `npm run start` | Run `node dist/app.js` |
| `npm run db:migrate` | `prisma migrate dev`: create and apply migrations locally |
| `npm run db:seed` | Demo users, patients and prescriptions |
| `npm run db:studio` | Open Prisma Studio |
| `npx prisma migrate deploy` | Apply existing migrations (production) |
| `npx ts-node src/prisma/seed-drugs.ts` | Import registry, ICD-10, diagnosis links and interactions |

**Frontend**: `npm run dev` (port 3000) and `npm run build` (output in `build/`).

## Frontend routes

| Path | Page | Intended role |
|---|---|---|
| `/` | Login | Public |
| `/forgot-password`, `/reset-password/:token` | Password reset | Public |
| `/activate/:token` | Account activation | Public |
| `/patient/:prescriptionId` | Patient view with QR | Public |
| `/dashboard/doctor` | Prescription list | Doctor |
| `/dashboard/doctor/create` | New prescription | Doctor |
| `/dashboard/doctor/edit/:id` | Edit prescription | Doctor |
| `/dashboard/doctor/prescription/:id` | Prescription details | Doctor |
| `/dashboard/pharmacist` | Open prescription and dispense | Pharmacist |
| `/dashboard/admin` | Users, audit log, API organizations | Admin |
| `/dashboard/profile`, `/dashboard/activity` | Profile, recent activity | Any signed-in user |
| `/developer` | Developer Portal landing | Public |
| `/developer/register`, `/developer/login` | Organization sign-up and sign-in | Public |
| `/developer/dashboard` | API keys | Organization |
| `/developer/docs` | API documentation | Public |

Roles are enforced by the backend on every API call.

## REST API

Base path: `/api`. Protected routes expect `Authorization: Bearer <JWT>`. Errors have the form `{ "error": "message" }`.

### Auth (`/api/auth`)

| Method | Path | Description |
|---|---|---|
| POST | `/login` | Email and password, returns a JWT and the user |
| GET | `/activate/:token` | Validate an activation link |
| POST | `/activate/:token` | Set the password (at least 8 characters) and activate the account |
| POST | `/forgot-password` | Email a reset link (valid for 1 hour) |
| GET | `/reset-password/:token` | Validate a reset link |
| POST | `/reset-password/:token` | Set a new password |
| GET | `/me` | Current user |
| PATCH | `/change-password` | Change the password |
| POST | `/request-change` | Request an email or phone change, sends a 6-digit code (valid for 10 minutes) |
| POST | `/confirm-change` | Confirm the change with the code |

### Prescriptions (`/api/prescriptions`)

| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/` | Doctor | Own prescriptions. Filters: `status`, `search` (patient name, IIN or prescription ID) |
| GET | `/:id` | Doctor (own), pharmacist | Prescription with patient, items and dispensing history |
| POST | `/` | Doctor | Create. Status `active`, QR email is sent |
| PATCH | `/:id` | Doctor (own) | Edit under the [rules below](#business-rules) |
| POST | `/:id/cancel` | Doctor (own) | Cancel, or cancel the remainder. Body: `{ "reason": "..." }` |
| POST | `/:id/resend-email` | Doctor (own) | Resend the QR email to the patient |

### Dispensing (`/api/dispense`), pharmacist

| Method | Path | Description |
|---|---|---|
| POST | `/:prescriptionId` | Record dispensing. Body: `{ "items": [{ "medicationId": "...", "qtyDispensed": 2 }], "note": "..." }` |
| GET | `/history` | The last 50 dispensing events of the current pharmacist |

### Drug reference (`/api/drugs`)

| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/search?q=&category=` | Doctor, pharmacist | Search by INN, trade name or ATX code (up to 20 results) |
| GET | `/icd10/search?q=` | Doctor | ICD-10 by code prefix or name (at least 2 characters, up to 15 results) |
| GET | `/by-diagnosis?code=&age=` | Doctor | Suggested drugs for a diagnosis, filtered by patient age when drug limits are known |
| GET | `/patient-info?iin=` | Doctor | Age, gender, birth date and category derived from the IIN, plus the existing patient record |
| POST | `/check-interactions` | Doctor | Body `{ "drugIds": [...] }`. Interactions inside one prescription |
| POST | `/check-patient-interactions` | Doctor | Body `{ "patientId": "...", "drugIds": [...] }`. Conflicts with the patient's active prescriptions |
| GET | `/:id` | Doctor, pharmacist | One drug |

### Public (`/api/public`), no authentication

| Method | Path | Description |
|---|---|---|
| GET | `/prescription/:id` | Status, dates, doctor name, patient name and items with `qtyRemaining`. No IIN, phone or email |
| GET | `/qr/:id` | `{ "qrDataUrl": "data:image/png;base64,...", "patientUrl": "..." }` |

### Admin (`/api/admin`), admin and super admin

| Method | Path | Description |
|---|---|---|
| GET | `/users` | List users |
| POST | `/users` | Create a pending user, returns the activation link |
| PATCH | `/users/:id` | Update name, phone, role |
| PATCH | `/users/:id/toggle` | Suspend or reactivate |
| POST | `/users/:id/resend-activation` | Resend the activation email |
| GET | `/audit-logs` | Filters: `entityType`, `userId`, `limit` |
| GET | `/stats` | Totals: users, prescriptions, active, dispensed, cancelled |
| GET | `/organizations` | API organizations with the status of their keys |
| PATCH | `/organizations/:id/approve` | Activate or reactivate an organization |
| PATCH | `/organizations/:id/suspend` | Suspend an organization (all its keys stop working) |
| GET | `/organizations/:id/keys` | Keys with usage counters (never the key value) |
| GET | `/prescriptions?orgName=` | Prescriptions created through the API by an organization |

`GET /health` (outside `/api`) is available for health checks.

## External API for third-party systems

Medical information systems and clinics can create and track prescriptions without the web UI. The API is meant for server-to-server calls: CORS only allows the configured frontend origin.

**Base URL:** `http://localhost:3001/api/external` locally, `https://<your-backend>/api/external` in production.

### Getting a key

1. Open `/developer` (also reachable from the login page) and choose **Get API Key**.
2. Register the organization: name, email, password (at least 8 characters), optional website, phone and description. The organization is active immediately, no admin approval is needed.
3. Sign in at `/developer/login` and create a key in the dashboard.
4. Copy the key. It has the form `epx_` followed by 64 hex characters and is **shown only once**.

An organization can hold at most 5 active keys. Keys can be revoked at any time. An administrator can suspend a whole organization, which blocks all of its keys immediately.

### Endpoints

All requests need the header `X-API-Key: epx_...`.

| Method | Path | Description |
|---|---|---|
| POST | `/prescriptions` | Create a prescription. The patient gets the QR link by email |
| GET | `/prescriptions/:id` | Status, patient and items with `qtyRemaining` |
| GET | `/prescriptions/:id/qr` | `{ "qrDataUrl", "patientUrl", "status" }` |
| GET | `/patients/:iin` | `{ "found": false }` or the patient with `activePrescriptions` (count) |

### Create a prescription: request body

| Field | Type | Required | Notes |
|---|---|---|---|
| `patientIin` | string, 12 characters | yes | |
| `patientName` | string | yes | |
| `patientPhone` | string | yes | |
| `patientEmail` | string | yes | The QR link is sent here |
| `diagnosisCode`, `diagnosisName` | string | no | ICD-10 code and text |
| `doctorName` | string | no | Shown in the patient email. Defaults to the organization name |
| `medications` | array, at least 1 | yes | |
| `medications[].name` | string | yes | |
| `medications[].dosage` | string | yes | |
| `medications[].quantity` | positive integer | yes | |
| `medications[].form` | string | no | Default `other` |
| `medications[].course` | string | no | Default empty |

```bash
curl -X POST https://<your-backend>/api/external/prescriptions \
  -H "X-API-Key: epx_your_key" \
  -H "Content-Type: application/json" \
  -d '{
    "patientIin": "920415350167",
    "patientName": "Asel Karimova",
    "patientPhone": "+77771234567",
    "patientEmail": "patient@example.kz",
    "diagnosisCode": "I10",
    "medications": [{
      "name": "Amlodipine",
      "dosage": "5 mg",
      "form": "Tablets",
      "quantity": 30,
      "course": "1 tablet once daily"
    }]
  }'
```

Response `201`:

```json
{
  "success": true,
  "prescriptionId": "cm5x2k9f40001qz8v3d7a1b2c",
  "qrUrl": "https://<your-frontend>/patient/cm5x2k9f40001qz8v3d7a1b2c",
  "expiresAt": "2027-01-29T10:00:00.000Z",
  "patient": { "iin": "920415350167", "fullName": "Asel Karimova" }
}
```

How it behaves:
- A patient with this IIN is reused as is, otherwise created.
- The prescription is valid for 30 days. Email delivery errors do not fail the request.
- It is stored under a system doctor account and marked `Created via API by <organization>` in `notes`, which is how the admin tab lists it.

Status of a prescription (`GET /prescriptions/:id`):

```json
{
  "id": "cm5x2k9f40001qz8v3d7a1b2c",
  "status": "partially_dispensed",
  "createdAt": "2026-12-30T10:00:00.000Z",
  "expiresAt": "2027-01-29T10:00:00.000Z",
  "qrUrl": "https://<your-frontend>/patient/cm5x2k9f40001qz8v3d7a1b2c",
  "patient": { "fullName": "Asel Karimova", "iin": "920415350167", "phone": "+77771234567", "email": "patient@example.kz" },
  "medications": [{
    "id": "...", "name": "Amlodipine", "dosage": "5 mg", "form": "Tablets",
    "qtyPrescribed": 30, "qtyDispensed": 10, "qtyRemaining": 20, "course": "1 tablet once daily"
  }]
}
```

### Errors

| Status | Meaning |
|---|---|
| 400 | `GET /patients/:iin` called with an IIN that is not 12 characters |
| 401 | `X-API-Key` missing, unknown or revoked |
| 403 | The organization is not active (suspended) |
| 404 | Prescription not found |
| 500 | Unexpected server error |

Request bodies are validated with Zod.

### Developer Portal endpoints (`/api/portal`)

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/register` | none | Register an organization. Returns `201` with `orgId` |
| POST | `/login` | none | Returns a portal token (valid for 30 days) |
| GET | `/me` | portal token | Organization and its keys. The key value is never returned |
| GET | `/keys` | portal token | List keys |
| POST | `/keys` | portal token | Body `{ "name": "..." }`. Returns the full key once |
| DELETE | `/keys/:id` | portal token | Revoke a key |

Portal tokens are sent as `Authorization: Bearer <token>` and carry `type: "portal"`, which the portal routes require.

A Postman collection with the whole flow (register, login, create key, create and read a prescription, error cases) is in `E-Prescription_API.postman_collection.json`.

## Business rules

- **Validity.** 30 days by default (`PRESCRIPTION_VALIDITY_DAYS`). Prescriptions created through the External API always use 30 days.
- **QR code.** Contains only the link to the prescription ID. It is reusable and always shows the live status and remaining quantities.
- **Identity check.** The pharmacist compares the patient's ID document with the name and IIN shown in the system. This check is procedural and is not enforced by software.
- **Creating.** A prescription needs at least one item. The patient is found by IIN and created if new, otherwise their name, phone and email are updated. The QR link is emailed to the patient.
- **Editing.** Doctors can edit only their own prescriptions, and only while they are not `dispensed`, `cancelled` or `expired`.
  - Quantity can never be set below what has already been dispensed.
  - After partial dispensing, drug name, form and dosage of an item that already has dispensed quantity are locked. New items can be added, and course, frequency and instructions stay editable.
  - The edit endpoint updates and adds items. It does not delete them.
- **Cancelling.** Doctors can cancel their own prescriptions that are not `dispensed`, `cancelled` or `expired`. After partial dispensing the remainder is cancelled: the status becomes `cancelled`, the reason is prefixed with `Remaining cancelled:` and the dispensing history is kept.
- **Dispensing.** Pharmacists only. Refused for `dispensed`, `cancelled` and `expired` prescriptions. An item cannot be dispensed beyond its remaining quantity. Each act is stored with the pharmacist, the time and a note, then the status is recalculated: `dispensed` when every item is complete, `partially_dispensed` once anything was dispensed, otherwise `active`.
- **Expiry.** A background job marks prescriptions past `expiresAt` as `expired` (see [Background jobs](#background-jobs)).

## Drug reference and interaction checking

### Data import

`backend/src/prisma/seed-drugs.ts` runs four steps in order. Data files are read from `backend/data/`.

1. **Drug registry (XLSX).** The NDDA export cannot be read by the usual spreadsheet libraries, so the file is opened as a ZIP with `adm-zip` and `xl/worksheets/sheet1.xml` is parsed directly. The 6,846 rows are deduplicated by INN and ATX code into **1,373 unique drugs**. Dosages of duplicates are merged, the first trade name is kept. The route of administration is derived from the dosage form by keyword rules (default: oral), and a coarse category from the ATX prefix.
2. **ICD-10 (CSV).** `mkb10.csv` (`;`-separated: group code, name, code) becomes **2,036 codes**.
3. **Diagnosis to drug links.** 13 common diagnoses (hypertension, ischaemic heart disease, heart failure, pneumonia, bronchitis, cystitis and others) are mapped to ATX prefixes, for example `I10` to `C02, C03, C07, C08, C09`. All registry drugs matching a prefix are linked, inserted in chunks of 1,000.
4. **Interactions (CSV).** `db_drug_interactions.csv` (translated DrugBank, `,`-separated, the description may contain commas) is matched to drugs by lower-cased INN. A pair counts once regardless of order. The severity is `contraindicated` if the description contains serious-effect keywords, otherwise `warning`. Rows are inserted in batches of 200.

Each step deletes and recreates its table, so the result is the same on every run. Drug IDs are regenerated, though: `drugId` values already stored in prescription items then no longer match the registry, and interaction checks silently skip those older items. Run the import once, before real prescriptions are created.

### Warning levels in the prescription form

| Colour | Meaning |
|---|---|
| Red | Contraindicated combination inside the prescription |
| Yellow | Caution: interaction inside the prescription |
| Purple | Interaction found when the new drugs are combined with the patient's other active prescriptions |

The purple check needs the patient to exist already (found by IIN) and the earlier prescriptions to have been saved with a `drugId`. That happens when drugs are picked from the search list instead of typed by hand. Prescriptions created through the External API are free text and are not covered.

## Security

- Passwords are hashed with bcrypt. User tokens are JWTs (7 days by default) with the payload `{ userId, role }`.
- Role-based access control on every protected route (`doctor`, `pharmacist`, `admin`, `super_admin`). Doctors can read, edit and cancel only their own prescriptions.
- **Sessions.** On every request the server re-reads the user, rejects suspended accounts and rejects sessions inactive for more than 30 minutes (`lastActiveAt` is refreshed on each request). The frontend adds an inactivity logout with a warning one minute before.
- Activation links are single-use, and accounts that stay unactivated are deleted after 24 hours. Password reset links are valid for 1 hour, one-time codes for 10 minutes.
- Inputs are validated with Zod.
- The QR holds only an ID. The public prescription endpoint returns the patient's name, the doctor's name and the items, but no IIN, phone or email.
- API keys are random (`epx_` + 32 random bytes in hex), shown once and revocable. Every request checks the key and the status of its organization. Portal tokens are separate from user tokens.
- Key actions (prescriptions, dispensing, user and organization management) are recorded in the audit log.
- Treat database connection strings and API keys as secrets: keep them out of git and chat messages.

## Background jobs

Defined in `backend/src/app.ts` with `node-cron`.

| Schedule | Job |
|---|---|
| Every 6 hours | Set `expired` on `active`, `created` and `partially_dispensed` prescriptions past `expiresAt` |
| Every hour | Delete accounts still `pending` after 24 hours |

## Deployment on Railway

Two services plus a PostgreSQL database.

**Backend** (`backend/Dockerfile`, Node 18 Alpine). The image installs dependencies, copies `prisma`, `src` and `data`, builds with `tsc` and generates the Prisma client. On start the container runs `npx prisma migrate deploy && npm run start`, so migrations are applied automatically. `railway.json` restarts the service on failure (up to 10 times).

Variables: `DATABASE_URL`, `JWT_SECRET`, `FRONTEND_URL` (public URL of the frontend), `RESEND_API_KEY`, and optionally `JWT_EXPIRES_IN` and `PRESCRIPTION_VALIDITY_DAYS`. Railway provides `PORT`.

**Frontend.** Set `VITE_API_URL` to the backend URL ending in `/api` before building, because Vite inlines it at build time. `npm run build` writes to `build/`. `vite.config.ts` has a `preview` section (host `0.0.0.0`, any host allowed) so the build can be served with `vite preview` on a platform like Railway.

### Importing reference data into production

Run the import once, from your own machine, against the database's **public** URL (`DATABASE_PUBLIC_URL` in the Railway Postgres variables). The internal `postgres.railway.internal` address is not reachable from outside Railway, and `railway run` overrides `DATABASE_URL` with that internal address, so set the variable yourself and call the script directly.

PowerShell:

```powershell
cd backend
$env:DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/railway"
npx ts-node src/prisma/seed-drugs.ts
```

bash:

```bash
cd backend
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/railway" npx ts-node src/prisma/seed-drugs.ts
```

Do not add the import to the start or pre-deploy command: it replaces the reference tables on every run.

## Limitations and future work

**Scope of the MVP**
- No eGov or hospital information system integration. The External API is the integration point.
- No pharmacy stock tracking and no payments.
- Notifications are sent by email only. SMS is not implemented.
- The QR is not protected against screenshots or forwarding. The pharmacist's ID check is the safeguard.

**Data and logic**
- Interaction severity is inferred from keywords in the translated description. It is a heuristic and not a clinical classification, and generic "risk or severity of adverse effects" phrasing counts as serious.
- Drug categories come from the ATX first letter and are approximate. Diagnosis suggestions exist for 13 diagnoses.
- Expiry is applied by a job that runs every 6 hours, so a prescription can still show as active for up to 6 hours after `expiresAt`. The dispensing endpoint relies on the stored status.

**External API**
- Prescriptions are attributed to a system doctor account (the first active doctor) with the organization recorded in `notes`. A dedicated relation to the organization is planned.
- Items are free text and not linked to the drug registry, so interaction checks do not apply to them.
- Read endpoints are not yet restricted to the organization that created a record.
- API keys are stored as is in the database. Hashing them (only a hash stored, key shown once) is planned.
- No rate limiting.

**Planned**
- HL7 FHIR support (`MedicationRequest`, `MedicationDispense`) and eGov / hospital system integration.
- SMS gateway and webhooks for dispensing events.
- Per-key rate limits and scopes, hashed keys, per-organization data access.
- Signed or time-limited QR codes.
- A curated clinical interaction database with reviewed severity levels.

