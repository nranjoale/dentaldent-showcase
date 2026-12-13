# Progress and roadmap

[← Back to the README](../../README.en.md) · [Español](../es/avance.md)

Last update: **December 13, 2026**.

## Where it is today

| Area | Status |
|---|---|
| Requirements, use cases and data model | ✅ Complete and traced to each other |
| REST API | ✅ Main features ready, 712 tests |
| Web app for staff and patients | ✅ Ready, with interactive guides, dark mode and responsive design |
| Desktop app (Windows) | ✅ Ready for reception, dentists and assistants |
| Mobile app (Android) | ✅ Ready for patients, with notifications |
| Reminders by email, WhatsApp and notifications | ✅ Tested on a real phone |
| Getting ready to run in the clinic | 🔄 In progress: off-server backups, continuity manual, load tests |
| Pilot at the clinic | ⏳ After the security gates of the deployment plan |

## How it got here

### August and September 2026: understanding the problem

- I defined the idea and the scope of the project.
- I interviewed the dentist and the receptionist, and then validated the scope with the clinic owner.
- First version of the requirements, use cases and style guide (Poppins font and the green and blue brand colors).

### October 2026: designing and starting to build

- Data dictionary and numbered design decisions.
- Screen designs in Figma.
- Construction starts: API with authentication, users and roles, patients, schedule and reminders; first version of the web app.
- Independent review of the API with 25 findings, all handled.

### November 2026: finishing the clients and auditing

- Desktop app with Electron, mobile app with Flutter and clickable prototypes in Figma.
- WhatsApp reminders and phone notifications, tested on a real phone.
- Full project audit (documentation, database, security and tests) and a correction plan.

### December 2026: polishing and thinking as a product

- Interactive guides in every module, dark mode and a more modern, accessible web app.
- New odontogram states, medical history and the patient's clinical file archive.
- Audit toward a **minimum viable product** with 35 findings and an improvement plan by phases; phases 0, 1, 3 and 4 are already closed.

## What comes next

1. **Full continuous integration** in GitHub Actions for every part of the system.
2. **Versioning the API contract** (`/api/v1`) and generating the client types from that contract.
3. **Load tests on the server** and backup restore drills.
4. **Pilot at the clinic** with real data, after meeting the security gates.
5. Later: several branches or clinics, per-clinic customization, Colombian health reporting (RIPS) and electronic invoicing.

## Out of scope for this version

- Online payment gateway (payments are recorded manually).
- Real-time messaging.
- Certified digital signature.
- iOS app.
