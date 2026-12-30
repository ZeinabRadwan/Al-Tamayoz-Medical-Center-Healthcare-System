# Al Tamayoz Medical Rehabilitation System

![Laravel](https://img.shields.io/badge/Laravel_11-FF2D20?style=flat&logo=laravel&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Alpine.js](https://img.shields.io/badge/Alpine.js-8BC0D0?style=flat&logo=alpinedotjs&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)

A healthcare management system built for Al Tamayoz, a medical rehabilitation center in Saudi Arabia. It covers the full path from booking to treatment: patients, clinics, appointments, specialist assessments, treatment plans, reports and billing, together with the center's public website.

**Website:** [altamayozsh.com](https://altamayozsh.com/)

## The problem it solves

Rehabilitation centers do not work like general clinics. A speech therapist, a physiotherapist and an occupational therapist each assess the same patient with a different form. This system gives every specialty its own digital assessment and keeps all of them in one patient file, linked to appointments, follow-up reports and invoices.

## Features

### Patients and scheduling
- Patient records with case numbers, conditions and Excel export
- Clinics, departments and services, with staff assigned to each clinic
- Appointment slots generated per clinic, with booking for new and existing patients
- Doctor pages for all appointments, today's appointments and own patients
- Visit status tracking

### Clinical assessments

| Specialty | Forms |
|-----------|-------|
| **Speech and language** | Dysarthria checklist, dysfluency (stuttering), dysphagia (swallowing), voice evaluation, nasality protocol, language disorder sheet |
| **Physiotherapy** | General assessment and adult assessment |
| **Occupational therapy** | Occupational assessment and everyday living tasks |
| **All specialties** | Treatment plan of care, follow-up reports and report templates |

### Billing
- Create, edit, view and return invoices
- Saudi e-invoicing: signing requests, invoice XML, hashing, digital signatures and QR codes

### Staff
- Staff profiles linked to clinics and departments
- Roles and permissions for each part of the system, plus extra permissions for a single user
- Leave requests with admin approval
- Accounts can be deactivated when someone leaves

### Website
- Home page, blog, gallery, about and contact pages
- Content managed from the dashboard, with an inbox for contact messages

### Integration
- REST endpoint that shares departments, clinics and services with other systems, with search, filters and pagination
- Postman collection in [`postman/`](postman)

## Tech stack

| Layer | Tools |
|-------|-------|
| Backend | PHP 8.2, Laravel 11 |
| Frontend | Blade, Alpine.js, Tailwind CSS, Flowbite, Vite |
| Permissions and settings | Spatie Laravel Permission, Spatie Laravel Settings |
| Invoicing | Salla ZATCA, phpseclib, PHP QR Code |
| Export | Maatwebsite Excel |

## Run it locally

You need PHP 8.2+, Composer, Node.js and MySQL.

```bash
git clone https://github.com/ZeinabRadwan/Al-Tamayoz-Medical-Center-Healthcare-System.git
cd Al-Tamayoz-Medical-Center-Healthcare-System
composer install
npm install
cp .env.example .env
php artisan key:generate
```

Set the database details in `.env`, then:

```bash
php artisan migrate
npm run build
php artisan serve
```

## Project structure

```
app/
├── Http/Controllers/        # Patients, appointments, assessments, billing, website
├── Http/Controllers/Api/V1/ # Integration endpoint
├── Models/
├── Services/Zatca/          # Certificate, XML, hash and signature
├── Exports/                 # Excel exports
└── Console/Commands/        # Appointment slot generation
resources/views/             # Blade pages (Arabic interface)
routes/web.php               # Web routes
routes/api.php               # Integration API
```

## Author

**Zeinab Abdelghaffar Radwan**, Senior Full Stack Web Developer

[LinkedIn](https://www.linkedin.com/in/zeinab-abdelghaffar) · [GitHub](https://github.com/ZeinabRadwan)

This system was built for a client. The code is shared here as part of my portfolio.
