# Doctor Hub — Healthcare Consultation Platform

Final semester project: a production-style healthcare consultation and patient history management system.

## Features

- **Doctor search** — Filter by disease, treatment type (Allopathic, Homeopathic, Herbal)
- **Appointment booking** — Payment screenshot → assistant verification → confirmation
- **Medical history** — Immutable records (no delete; doctors add only)
- **Prescriptions** — Locked after creation (no edit; patients cannot remove)
- **RBAC** — Patient, Doctor, Assistant, Admin, Super Admin
- **JWT auth** — Register, login, forgot/reset password
- **Clinics & schedules** — Doctor-managed
- **Analytics** — Admin dashboard reports

## Tech Stack

| Layer    | Stack                          |
|----------|--------------------------------|
| Backend  | Node.js, Express, Prisma, SQLite |
| Frontend | React 19, Vite, Tailwind CSS 4 |
| Auth     | JWT, bcrypt                    |

## Quick Start

### 1. Backend

```bash
cd backend
cp .env.example .env
npm install
npm run db:setup
npm run dev
```

API: `http://localhost:5000`

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

App: `http://localhost:5173`

## Demo Accounts

Password for all: **`password123`**

| Role         | Email                      |
|--------------|----------------------------|
| Patient      | patient@doctorhub.com      |
| Doctor       | doctor@doctorhub.com       |
| Homeopathic  | homeo@doctorhub.com        |
| Herbal       | herbal@doctorhub.com       |
| Assistant    | assistant@doctorhub.com    |
| Admin        | admin@doctorhub.com        |
| Super Admin  | superadmin@doctorhub.com   |

## REST API

| Method | Endpoint                    | Description              |
|--------|-----------------------------|--------------------------|
| POST   | `/api/auth/register`        | Register                 |
| POST   | `/api/auth/login`           | Login                    |
| POST   | `/api/auth/forgot-password` | Request reset token      |
| GET    | `/api/doctors`              | List/filter doctors      |
| POST   | `/api/appointments`         | Book appointment         |
| POST   | `/api/payments`             | Upload payment screenshot|
| GET    | `/api/history`              | Medical history          |
| GET    | `/api/admin/analytics`      | Reports (admin)          |

## Appointment Workflow

1. Patient searches doctor by disease/treatment type  
2. Patient books appointment  
3. Patient uploads payment screenshot  
4. Assistant verifies payment  
5. Appointment confirmed  

## Database Tables

`users`, `doctors`, `patients`, `appointments`, `prescriptions`, `medical_history`, `payments`, `assistants`, `clinics`, `schedules`, `messages`

## Deployment

**Backend:** Set `JWT_SECRET`, `DATABASE_URL`, run `npm run db:setup && npm start`  
**Frontend:** `npm run build` — serve `dist/` behind nginx with API proxy  

## Future Enhancements

- AI disease prediction  
- Video consultation  
- WhatsApp notifications  
- E-prescription PDF generation  

## License

Academic project — Doctor Hub © 2026
