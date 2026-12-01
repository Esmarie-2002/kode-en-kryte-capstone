# Kode en Kryte — School Management System

> Capstone Project · BSc Software Engineering · Akademia · 2026  
> **3rd place — Capstone Project Competition**

Kode en Kryte is a full-stack school management platform built for a private Afrikaans school. It covers the complete learner lifecycle — from online application and enrolment, through daily school operations (attendance, activities, messaging, school bag reminders), to child collection at the end of the day — with an integrated online payment system and an AI-powered financial assistant.

The system serves three user roles: **Parents (Ouer)**, **Teachers (Onderwyser)**, and the **Principal (Skoolhoof)**. Each has a purpose-built interface in a cross-platform Flutter app.

---

## What it does

### 1. Online enrolment and application (`aansoek_bestuur`)

Prospective parents apply for a school place through a public-facing website, without needing an account in the main system first. The enrollment flow:

- Parent creates a **website profile** (separate from the main app account).
- Submits a detailed **application form** including: learner ID number, date of birth, home language, address, known allergies, full medical profile (doctor, medical aid, vaccinations, emergency treatment consent), and two emergency contacts.
- Uploads supporting **documents** (PDF, JPG — max 5 MB per file), validated both client-side and server-side.
- Application moves through a workflow: **submitted → reviewed → approved or declined**.
- On approval, all learner and parent data is migrated into the main system models and accounts are created.
- A management command (`verwyder_verworpe_aansoeke`) purges rejected applications to keep the system clean.

---

### 2. Child collection / pickup management (Optelbestuur)

One of the system's core safety features. Every child release at end of day is logged and controlled through three escalating levels of trust:

| Level | Who | How |
|-------|-----|-----|
| **Level 3 — Parent** | The learner's registered parent | One tap from day one; no code needed |
| **Level 2 — Recurring person** | A trusted recurring collector (e.g., grandparent, au pair) | One tap after being promoted |
| **Level 1 — One-time person** | Anyone the parent authorises for a single collection | Parent generates a one-time code; teacher scans or enters it |

**Safety rules enforced by the system:**
- An unknown person (not on the child's authorised list) → child is not released; parents receive an immediate in-app message.
- A child can only be released once per day.
- Manual override by a teacher is only allowed for someone already on the authorised list; a reason is mandatory and parents are notified automatically.
- Every release, blocked attempt, and override is written to an **OptelLog** (audit trail).

**Promotion from Level 1 to Level 2:** after `BEVORDERING_DREMPEL` successful one-time code verifications for the same person and child, the app asks the parent whether that person should become a recurring authorised collector.

---

### 3. Activity management (`aktiwiteite`, `akt_bestuur`)

Teachers and the principal manage the school's activities — curriculum and extra-curricular — including scheduling, age-group matching, parent consent, and attendance.

- **Activity types:** KURRIKULUM and NIE-KURRIKULUM (non-curriculum).
- Activities have an **age group**, **duration**, optional **cost**, and a flag for whether participation is optional or mandatory.
- **Scheduling** per class or for individual learners.
- **Parent response workflow:** for activities with a cost, parents confirm or decline their child's participation via the app before a deadline.
  - Optional activity: no response by deadline → automatically declined (parent is never charged without consent).
  - Mandatory activity: no response by deadline → automatically confirmed (silence cannot be used to avoid payment).
- A batch script (`los_hangende_aktiwiteit_reaksies_op.bat`) runs the auto-resolve logic.
- **Attendance tracking** per scheduled instance, with class-level views and PDF attendance reports for teachers.
- Teachers can **propose new activities** for the principal's approval (`akt_bestuur`).

---

### 4. Encrypted messaging (`boodskap_bestuur`)

Internal messaging between staff and parents, with all sensitive content encrypted at rest.

- **Subject and message body** are stored encrypted (Fernet symmetric encryption via `encrypted_model_fields`).
- **Attachments** are supported; the filename itself is also encrypted.
- Messages carry an **urgency level**: LAAG (low), MEDIUM, or HOOG (high).
- Messages can be linked to a specific **learner** or an entire **class**.
- **Threaded replies** — messages can reference a parent message.
- **Group broadcasting** via channels (`kanaal_utils.py`) — staff can message an entire class group or activity group at once.

---

### 5. Finances (`finansies`)

The most complex module. Handles all money movement through the school — fees, activities, school fund, online payments, and financial reporting — with an AI assistant layered on top.

**School fund (Skoolfonds)**
- The principal creates a **SkoolfondsSjabloon** (template) once per year, specifying the amount and validity period.
- 12 monthly **BetalingKaartjies** (payment cards) are generated upfront for all learners immediately.

**Payment types**
- `SKOOLFONDS` — monthly school fund contributions
- `REGISTRASIEFOOI` — registration fee for new learners
- `AKTIWITEIT` — activity participation fees (auto-generated when a parent confirms an activity)
- `FINANSIES` — custom finance items
- `ANDER` — miscellaneous

**Payment methods**
- **PayFast** — online card payments via South Africa's leading payment gateway; payment is only settled after secure ITN (Instant Transaction Notification) confirmation.
- **Credit** — overpayments create account credit, which can be applied to future obligations.
- **KONTANT / STELSEL** — the principal can manually record cash payments or system adjustments.

**Obligations and invoicing**
- Payment obligations are tracked with due dates, discounts, and cancellation handling.
- Invoices are generated as PDFs and sent automatically (`stuur_fakture.bat`, `fakture.py`).
- Registration fee logic is handled separately (`utils_registrasiefooi.py`).

**Analytics**
- Financial analytics across classes, learners, and time periods (`analytics_calculations.py`, `analytics_views.py`).
- Metrics include: total charged, confirmed received, outstanding, and overdue (overdue is a subset of outstanding — not an extra charge).

**AI financial assistant (Ollama / Gemma)**
- A **read-only** natural language financial assistant (`assistant.py`, `assistant_queries.py`) powered by Ollama running `gemma3:4b` locally.
- Parents or the principal can ask plain-language questions about fee balances, outstanding amounts, and payment history.
- The assistant has strictly defined topic definitions (payment flow, what "charged", "confirmed", "outstanding", and "overdue" each mean) to prevent hallucination on financial data.

---

### 6. School bag reminders (`skooltas`)

Teachers send item reminders directly to parents' app — things a child needs to bring to school.

- Items can be sent to an **entire class** or a **specific learner**.
- Each item has: name, icon, quantity, and an optional note.
- **Date modes:**
  - Deadline-based: bring this on or before the date; item disappears from the list after the date.
  - Day-specific (`net_op_dag`): bring this on exactly this day (used for activity-linked items).
- **Parents mark items as packed** in the app (`SkooltasIngepak`), giving them a checklist view.
- Items use **soft-delete** so packing history is preserved.

---

### 7. Attendance (`Bywoning`)

- Teachers mark daily attendance per class.
- Views for the teacher: today's class attendance, weekly overview, class-level statistics.
- PDF attendance report generation per class and date range.
- Activity attendance tracked separately per scheduled activity instance.

---

### 8. User management and profiles (`stelsel`)

**User roles:** OUER (parent), ONDERWYSER (teacher), SKOOLHOOF (principal).

**Learner profiles** include:
- Personal: ID number, DOB, age, gender, home language, address, handedness.
- Medical: known allergies, medical conditions, vaccinations (JSON list), doctor name and practice, medical aid fund and member number, emergency treatment consent.
- Emergency contacts: two contacts with name, number, and relationship.
- Therapy flag (`ontvang_terapie`).

**Parent profiles** include relationship to learner, address, authorised pickup people.

**Teacher profiles** include qualifications, age, and class assignments.

**Security features:**
- OTP-based password reset (6-digit code with expiry).
- `moet_wagwoord_verander` flag — forces a password change on next login for new accounts.
- Account deactivation rather than deletion (preserves history).

---

### 9. Mobile API for Flutter (`mobiel_api`)

A REST API layer that serves the Flutter frontend for all three user roles. Key endpoint groups:

**Parent views:** learner profiles and activities (day/week/month), authorised pickup people, activity responses, school bag checklist.

**Teacher views:** class and learner lists, daily and weekly activity schedules, attendance marking, attendance PDF export, learner full profiles and photos.

**Common:** login, profile management, messaging, activity details.

---

## Tech stack

### Backend

| Layer | Technology |
|-------|-----------|
| Framework | Django 6.0.6 |
| Language | Python 3.12+ |
| API | Django REST Framework |
| Database | PostgreSQL |
| Message encryption | `encrypted_model_fields` (Fernet) |
| Payments | PayFast (South African payment gateway) |
| AI assistant | Ollama (`gemma3:4b`) |
| PDF generation | ReportLab / WeasyPrint |
| Containerisation | Docker |

### Frontend

| Layer | Technology |
|-------|-----------|
| Framework | Flutter (web + mobile) |
| Language | Dart ^3.11.4 |
| Tested on | Flutter 3.41.9 / Dart 3.11.5 |

---

## Module structure (backend)

| Module | Afrikaans name | Description |
|--------|---------------|-------------|
| `aansoek_bestuur` | Aansoekbestuur | Online enrolment and application management |
| `aktiwiteite` | Aktiwiteite | Activity scheduling, parent responses, attendance |
| `akt_bestuur` | Aktiwiteitebestuur | Activity proposal and approval workflow |
| `boodskap_bestuur` | Boodskapbestuur | Encrypted messaging (direct and group) |
| `finansies` | Finansies | Fees, payments, invoicing, analytics, AI assistant |
| `mobiel_api` | Mobiele API | REST API for the Flutter frontend |
| `skooltas` | Skooltas | School bag item reminders and packing checklist |
| `stelsel` | Stelsel | Core models: users, classes, learners, pickup management |
| `stelsel_bestuur` | Stelselbestuur | Administrative tools and configuration |
| `teken_in` | Teken in | Authentication (OTP password reset, session management) |

---

## Project context

Kode en Kryte was built as the capstone project for the BSc Software Engineering degree at Akademia. The project placed **3rd** in the capstone project competition.

The system is designed for a private Afrikaans school environment, addressing safety (child collection), financial transparency (parent-facing fee tracking and online payments), and daily communication — all in Afrikaans, in one integrated platform accessible from a phone.

For local setup instructions, see `OPSTELLINGS.md`.

---

## Code ownership

All source code is the property of Akademia and is hosted on Akademia's internal GitLab instance.

---

## Contact

Built by **Esmarie Hoffmann** as part of the BSc Software Engineering programme at Akademia (2026).
