<p align="center">
  <img src="assets/marca/banner.png" alt="DentalDent, dental clinic management system" width="100%" />
</p>

<p align="center">
  <a href="README.md">Español</a> · <b>English</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-25-0B7A64?style=flat-square&logo=openjdk&logoColor=white" alt="Java 25" />
  <img src="https://img.shields.io/badge/Spring%20Boot-4-0B7A64?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot 4" />
  <img src="https://img.shields.io/badge/PostgreSQL-18-153348?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 18" />
  <img src="https://img.shields.io/badge/React-19-153348?style=flat-square&logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/Flutter-Android-153348?style=flat-square&logo=flutter&logoColor=white" alt="Flutter for Android" />
  <img src="https://img.shields.io/badge/Electron-Windows-153348?style=flat-square&logo=electron&logoColor=white" alt="Electron for Windows" />
  <img src="https://img.shields.io/badge/Docker-Compose-153348?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose" />
  <br/>
  <img src="https://img.shields.io/badge/status-preparing%20pilot-F2E8DC?style=flat-square" alt="Status: preparing the pilot" />
  <img src="https://img.shields.io/badge/tests-1%2C850%2B-0F9E81?style=flat-square" alt="More than 1,850 automated tests" />
  <img src="https://img.shields.io/badge/source%20code-private-666666?style=flat-square" alt="Private source code" />
</p>

<p align="center">
  <a href="#what-is-dentaldent">What it is</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#quality-and-testing">Quality</a> ·
  <a href="#how-i-build-it">How I build it</a> ·
  <a href="#progress">Progress</a> ·
  <a href="#author">Author</a>
</p>

---

> [!NOTE]
> This repository is a **showcase** of the project: it shows the idea, the design, the architecture and the progress. **The source code is in a private repository** while the system gets ready for a real clinic. There is no code, no keys and no patient data here; all screenshots use **fake data**. The app interface is in Spanish.

## What is DentalDent

DentalDent is a management system for **small dental clinics** (1 to 5 dental chairs). It is my final project for the Software Analysis and Development program at SENA (Colombia), and I have been building it alone since August 2026 for a real clinic in Cali, Colombia.

**The problem.** A small clinic often keeps appointments, clinical records and payments on paper, in spreadsheets or in chat messages. Appointments get lost, it is hard to follow a treatment, and nobody knows exactly how much each patient owes.

**The solution.** One system, with one REST API and three clients, that brings together the schedule, the clinical record with a dental chart (odontogram), finances, reminders and clinic administration, with different permissions for each role.

### In numbers

| | | | |
|:---:|:---:|:---:|:---:|
| **78**<br/>functional requirements | **71**<br/>use cases | **43**<br/>tables in the data model | **250+**<br/>documented design decisions |
| **5**<br/>roles with different permissions | **3**<br/>clients on one API | **1,850+**<br/>automated tests | **95%**<br/>API line coverage |

<sub>Numbers from December 13, 2026.</sub>

## Screenshots

<p align="center">
  <img src="assets/gif/recorrido-web.gif" alt="Tour of the web app: daily schedule, patient record, patient sign-up, confirmation dialog and admin dashboard" width="90%" />
  <br/><sub>Tour of the staff web app: daily schedule, patient record, patient sign-up, confirmation and admin dashboard.</sub>
</p>

<table>
  <tr>
    <td width="50%"><img src="assets/capturas/agenda-del-dia.png" alt="Reception daily schedule" /><br/><sub><b>Daily schedule.</b> Appointments by dentist, visit status and pending consent signature.</sub></td>
    <td width="50%"><img src="assets/capturas/ficha-paciente-oscuro.png" alt="Patient record in dark mode" /><br/><sub><b>Patient record</b> in dark mode, with next appointments and actions.</sub></td>
  </tr>
  <tr>
    <td><img src="assets/capturas/registrar-paciente.png" alt="Patient sign-up form" /><br/><sub><b>Patient sign-up</b> with consent for personal data processing.</sub></td>
    <td><img src="assets/capturas/catalogo-componentes.png" alt="Design system component catalog" /><br/><sub><b>Own design system</b>: buttons, status chips and accessible color contrast.</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center"><img src="assets/gif/guia-interactiva-agenda.gif" alt="Step-by-step interactive guide for the schedule" /><br/><sub><b>Interactive guides</b> that explain each module step by step.</sub></td>
    <td width="50%" align="center"><img src="assets/gif/tema-claro-oscuro.gif" alt="Switching between light and dark mode" /><br/><sub><b>Light and dark mode</b> in the whole web app.</sub></td>
  </tr>
</table>

<p align="center">
  <img src="assets/capturas/inicio-sesion-movil.png" alt="Login on a phone screen" width="22%" />
  &nbsp;&nbsp;
  <img src="assets/capturas/registrar-paciente-movil.png" alt="Patient sign-up on a phone screen" width="22%" />
  <br/><sub>The web app adapts to 360 px phone screens.</sub>
</p>

More screenshots in [`assets/capturas/`](assets/capturas/).

## Features

| Module | What it solves |
|---|---|
| 📅 **Schedule** | Availability by dentist, book, move and cancel appointments, visit progress (arrived, in the chair, attended or no-show) and follow-up of missed visits. |
| 🦷 **Clinical record** | Visit notes, **odontogram** with the history of each tooth, medical history, treatment plans and consent signed on a phone with a QR code. |
| 🔔 **Communication** | Automatic reminders by **email**, **WhatsApp** and **phone notifications**, with delivery status and respect for patients who do not want to be contacted. |
| 💰 **Finances** | Quotes, manually recorded payments, promotions and balance per patient, with an audit trail. |
| ⚙️ **Administration** | Staff and roles, services, opening hours, templates, versions of the privacy policy and consent form, requests and complaints. |
| 🤝 **Shared access** | A dentist can give a colleague read-only access to a clinical case for a limited time. |
| 📊 **Reports** | Appointments, no-shows, most requested treatments and an exportable financial report. |

### Five roles, five experiences

| Role | What they do | Where |
|---|---|---|
| Administrator | Sets up the clinic, staff and services, and sees reports | Web |
| Dentist | Treats patients: clinical record, odontogram and treatment plans | Web and desktop |
| Receptionist | Patients, appointments, quotes, payments and reminders | Web and desktop |
| Dental assistant | Daily schedule and visit progress, read-only | Web and desktop |
| Patient | Their appointments, treatment, promotions and notifications | Mobile app and web |

## Architecture

One **REST API** serves three clients. On the server, a reverse proxy serves the web app and the API from the same origin over HTTPS.

```mermaid
flowchart LR
    subgraph Clients
        W["🌐 Web<br/>React + TypeScript"]
        D["🖥️ Desktop<br/>Electron (Windows)"]
        M["📱 Mobile app<br/>Flutter (Android)"]
    end

    subgraph Server["Linux server · Docker Compose"]
        P["Reverse proxy<br/>Caddy · HTTPS"]
        A["REST API<br/>Java 25 · Spring Boot"]
        B[("PostgreSQL 18<br/>Flyway migrations")]
    end

    subgraph External["External services"]
        E["✉️ Email"]
        WA["💬 WhatsApp Business"]
        F["🔔 Firebase Cloud Messaging"]
    end

    W --> P
    D --> P
    M --> P
    P --> A
    A --> B
    A --> E
    A --> WA
    A --> F
```

**Inside the API** the code is organized **by feature** (schedule, clinical, finances, patients…) and every feature follows the same layered flow:

```mermaid
flowchart LR
    C["Controller<br/>REST + validation"] --> S["Service<br/>business rules"] --> R["Repository<br/>Spring Data JPA"] --> DB[("PostgreSQL")]
    SEC["Spring Security<br/>role permissions"] -.protects.-> C
```

An **ArchUnit** architecture test checks these rules on every build: a controller never talks to the database, there are no cycles between packages, time always comes from an injected `Clock` (so it can be tested), and **any new endpoint without a role breaks the test**.

More details in [Architecture and technical decisions](docs/en/architecture.md).

### Data model (simplified view)

```mermaid
erDiagram
    PACIENTE ||--o{ CITA : books
    ODONTOLOGO ||--o{ CITA : attends
    SERVICIO ||--o{ CITA : includes
    CITA ||--o{ RECORDATORIO : creates
    PACIENTE ||--o{ PLAN_TRATAMIENTO : follows
    PLAN_TRATAMIENTO |o--o{ CITA : groups
    PACIENTE ||--o{ PRESUPUESTO : receives
    PRESUPUESTO ||--o{ PAGO : is_paid_by
    PACIENTE ||--o| HISTORIAL_CLINICO : has
    HISTORIAL_CLINICO ||--o{ NOTA_CONSULTA : collects
    HISTORIAL_CLINICO ||--o| ODONTOGRAMA : includes
    ODONTOGRAMA ||--o{ ESTADO_DIENTE : records
```

<sub>Table names are in Spanish, as in the real model: patient, appointment, dentist, service, reminder, treatment plan, quote, payment, clinical record, visit note, odontogram and tooth status. The real model has 43 tables and 32 enums, documented in a data dictionary that is the single source of truth.</sub>

## Quality and testing

| Part | Automated tests | Tools |
|---|---:|---|
| API | 712 | JUnit 5, Mockito, embedded PostgreSQL, ArchUnit, JaCoCo (95% lines) |
| Web | 920 | Vitest, Testing Library, accessibility tests |
| Mobile app | 185 + 8 integration | `flutter test` |
| Desktop | 15 + 16 end-to-end | Unit tests and Playwright |

Also:

- **Accessibility:** AA contrast in the brand colors, keyboard navigation, and the web app tested with 200% text size.
- **Security:** JWT session in a cookie with key rotation, role permissions on every endpoint, lockout after failed attempts, audit of financial changes, and an OWASP ZAP dynamic scan with no failures. Configuration details are not published.
- **Personal data:** versioned consent for data processing and a flow for data owner requests and complaints, designed for the Colombian data protection law.
- **Consistent documentation:** a checker makes sure that requirements, use cases, data model and code say the same thing.

## How I build it

I build DentalDent **with AI agents**, following rules written in the repository. My role is to:

1. **Decide what to build**: I interviewed the dentist, the receptionist and the clinic owner to collect the requirements.
2. **Review what the AI proposes** and correct the design decisions that are not good enough.
3. **Keep the code maintainable**: every change comes in a pull request with its tests, and every decision is recorded with its reason.
4. **Decide what gets merged** and keep the documentation in line with the code.

What I have learned the most: model the data carefully before coding, write tests that protect the business rules, and document the *why* of each decision.

## Progress

```mermaid
timeline
    title DentalDent in 2026
    August : Idea and project scope
    September : Interviews with the clinic : Style guide : First requirements and use cases
    October : Data model : Screen designs in Figma : API and web app construction starts
    November : Desktop and mobile apps : WhatsApp and notifications tested on a real phone : Full audit and fixes
    December : Interactive guides and dark mode : Audit toward a minimum viable product : Improvement plan by phases
```

**Right now** I am getting the system ready to run in the clinic: off-server backups, a business continuity manual and load tests.

**Next:** full continuous integration, a `/api/v1` version of the API contract, and the pilot at the clinic. Full roadmap in [docs/en/progress.md](docs/en/progress.md).

## Author

**Alejandro Naranjo Gallego**, backend developer in training (Java and Spring Boot), Cali, Colombia.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Alejandro%20Naranjo%20Gallego-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alejandro-naranjo-gallego)
[![GitHub](https://img.shields.io/badge/GitHub-nranjoale-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/nranjoale)

If you want to see the code in an interview or have questions about the project, write to me at **alejonaranjo2007@gmail.com**.

---

<sub>© 2026 Alejandro Naranjo Gallego. All rights reserved. This repository only contains documentation and sample images; the DentalDent name and logo are part of the project.</sub>
