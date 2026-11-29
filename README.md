\# ClinicDesk - Clinic Management Dashboard



A full-featured clinic management system built with PHP, MySQL, and AdminLTE 3.



\## Project Overview

ClinicDesk is a private, login-protected clinic management dashboard serving three roles: Admin, Doctor, and Patient.



\## Features

\- Multi-role authentication (Admin, Doctor, Patient)

\- Appointment booking with conflict detection

\- Prescription management

\- Real-time notifications

\- Patient ratings for doctors

\- Weekly calendar view for doctors

\- Reports with CSV export

\- Dark mode support

\- First-login password change enforcement

\- CSRF protection on all forms

\- XSS prevention

\- Secure file serving



\## Tech Stack

\- PHP 8.2 (Apache), no framework

\- MariaDB 10.11 (MySQL compatible, accessed with mysqli)

\- AdminLTE 3, Bootstrap 4, Chart.js, DataTables

\- Docker and Docker Compose



\## Run with Docker (recommended)



The project is containerized with Docker Compose: a \*\*PHP 8.2 + Apache\*\* web

container and a \*\*MariaDB 10.11\*\* database container. The database is

initialized automatically from `docker/db/init.sql`.



\### Prerequisites

\- Docker Desktop (with Docker Compose v2)

\- Port 80 free (stop XAMPP/Apache first if it is running)



\### Build and run

```bash

git clone https://github.com/mostafasido2005-cell/clinicdesk.git

cd clinicdesk

docker compose up -d --build

```



Wait until both containers are up and the database is healthy:

```bash

docker compose ps

```



\### How to test

1\. Open http://localhost/clinicdesk/

2\. Log in with a demo account (see the table below), e.g. `admin@clinic.local` / `Admin@1234`.

3\. The admin dashboard should load with patients, doctors and appointments statistics.

4\. Check container health with `docker compose ps` (both services should be `Up`, db `healthy`).

5\. Upload a profile picture, then run `docker compose down` and `docker compose up -d`. The image should still be there (named volume).



\### Stop and clean up

```bash

docker compose down        # stop and remove containers (data is kept)

docker compose down -v     # also delete volumes (database and uploaded avatars)

```



\### Configuration

| Setting | Where | Default |

|---------|-------|---------|

| Web port | `docker-compose.yml` (`ports`) | `80:80` |

| DB host / name | `docker-compose.yml` (`DB\_HOST`, `DB\_NAME`) | `db` / `clinicdesk\_db` |

| DB user / password | `docker-compose.yml` (`DB\_USER`, `DB\_PASS`) | `clinicdesk` / `clinicdesk\_pass` |

| Database data | named volume `db\_data` | persistent |

| Uploaded avatars | named volume `avatars` | persistent |



The app is served under `/clinicdesk/`, so keep the web port at `80` (the app's

`BASE\_URL` expects it).



\### Project structure

```

clinicdesk/

├── src/                 # PHP application source

├── docker/db/init.sql   # Database schema and demo data

├── docs/                # Notes and screenshots

├── Dockerfile

├── docker-compose.yml

├── .dockerignore

└── .gitignore

```



\## Installation (XAMPP, without Docker)

Requirements: PHP 8.0+, MySQL 5.7+, XAMPP, a web browser.



1\. Copy project to: C:/xampp/htdocs/clinicdesk/

2\. Open phpMyAdmin and create database: clinicdesk\_db

3\. Import: clinicdesk\_db.sql

4\. Open in browser: http://localhost/clinicdesk



\## Demo Accounts



| Role    | Email                     | Password   |

|---------|---------------------------|------------|

| Admin   | admin@clinic.local        | Admin@1234 |

| Doctor  | doctor@clinic.local       | Admin@1234 |

| Doctor  | sara@clinic.local         | Admin@1234 |

| Doctor  | khaled@clinic.local       | Admin@1234 |

| Patient | john.doe@patient.local    | Admin@1234 |

| Patient | alice.smith@patient.local | Admin@1234 |

| Patient | bob.johnson@patient.local | Admin@1234 |

| Patient | ahmad@patient.local       | Admin@1234 |



\## Database Schema

\- users - All system users

\- specializations - Medical specializations

\- doctors - Doctor profiles

\- appointments - Patient appointments

\- prescriptions - Medical prescriptions

\- notifications - System notifications

\- ratings - Patient ratings for doctors



\## Security Features

\- password\_hash/password\_verify BCRYPT

\- CSRF tokens on all POST forms

\- Prepared statements

\- XSS prevention

\- Session fixation prevention

\- File type validation

\- Role-based access control



\## Built With

\- PHP no framework

\- MySQL with mysqli

\- AdminLTE 3

\- Bootstrap 4

\- Chart.js

\- DataTables



\## Course Info

\- Islamic University of Gaza

\- Faculty of Information Technology

\- Course: SDEV 2106 / WDMM 2010 / MOBC 2102

\- Semester 2, 2025-2026

\- Instructor: Eng. Mohammed Zuqlam

