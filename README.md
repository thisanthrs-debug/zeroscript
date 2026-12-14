# ZeroScript

Medication guidance through verified package photographs, visual cues, Tamil audio, and a picture-based comprehension check.

Team Synapse · Unscripted 2026 · Track 02 — Care for Patients Who Can’t Read

Confirm event details and advance-work rules against the organizer instructions.

## Hackathon MVP

1. Upload a fictional prescription image.
2. Extract a structured draft using Gemini.
3. Let a pharmacist review and correct the instructions.
4. Verify the photograph of each medication package.
5. Generate and review Tamil audio through ElevenLabs.
6. Publish the matching visual and spoken plan.
7. Run two Show Me comprehension questions.
8. Support manual entry when extraction is unavailable.

Read [PRD.md](PRD.md) for the complete version 2.0 product specification and [contracts/README.md](contracts/README.md) for the initial API agreement.

## Architecture

| Component | Selection |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Backend | Python, FastAPI, Pydantic |
| Database, authentication, private storage | Supabase |
| Extraction | Gemini |
| Model experiment | Adaption, subject to access and event requirements |
| Voice | ElevenLabs |
| Deployment | Vercel frontend and one FastAPI-compatible backend host |

This preparation repository contains setup documents and fictional fixtures. Application entry points and dependency files will be added during implementation.

## Team ownership

| Member | Responsibility |
|---|---|
| 1 | Pharmacist interface, frontend deployment, merge coordination |
| 2 | FastAPI, database, authentication, API contract, backend deployment |
| 3 | Gemini extraction, fallback, Adaption experiment and evaluation |
| 4 | Patient interface, ElevenLabs, visual cues, comprehension check |

Member 2 coordinates database migrations and shared schema changes. Each API change includes the affected frontend caller and example payload.

## Repository layout

```text
frontend/       React application and frontend environment example
backend/        FastAPI application and backend environment example
contracts/      API schemas and request/response examples
fixtures/       Fictional draft and demonstration assets
supabase/       Database migrations
.github/        Pull-request checklist
```

## Git workflow

1. Update local main with git pull --ff-only.
2. Create a short task branch from main.
3. Implement and check one behavior.
4. Push the task branch and open a pull request.
5. Review shared-contract and publication changes.
6. Merge and check the shared deployed application.

Suggested task branches are feat/pharmacist-review, feat/backend-foundation, feat/gemini-extraction, and feat/patient-audio.

Deploy the first frontend-to-backend fixture flow within the first hour. Freeze features by hour six of the assumed eight-hour build.

## Environment setup

Copy each .env.example to that application's local .env file and supply the actual account configuration. The same variable names belong in the deployment dashboards.

Frontend variables are exposed to the browser. Backend provider keys and privileged Supabase keys belong exclusively in backend configuration.

Distribute credentials through an agreed password manager or private credential channel. Every teammate needs their own GitHub access.

## Pre-hackathon checklist

- [ ] Confirm build duration, submission deadline, team eligibility, and advance-work rules.
- [ ] Confirm whether three AI tools must run inside the product.
- [ ] Confirm the event name and track.
- [ ] Add the three teammates as repository collaborators and accept invitations.
- [ ] Each teammate clones, pushes a task branch, and completes a practice pull request if permitted.
- [ ] Install Git, Node.js LTS, Python 3.11 or 3.12, and an editor.
- [ ] Test one actual Gemini image request.
- [ ] Test one ElevenLabs Tamil recording and its API access.
- [ ] Check Adaption access, requirements, credits, and inference availability.
- [ ] Create or verify the Supabase, Vercel, and backend-host accounts.
- [ ] Check provider quotas, billing requirements, and deployment limits.
- [ ] Prepare fictional prescription images and distinct package photographs.
- [ ] Arrange a competent Tamil reviewer.
- [ ] Assign team ownership and approve the shared contract.
- [ ] Prepare chargers, a power strip, a hotspot, and presentation adapters.

Create project resources before the event only when the organizer rules permit that preparation.

## Join the team repository

The owner adds teammates through GitHub Settings → Collaborators. Each teammate accepts the invitation using their own account.

```sh
git clone https://github.com/thisanthrs-debug/zeroscript.git
cd zeroscript
git switch -c feat/your-task
```

After making and reviewing changes, commit the intended files and push the task branch.

```sh
git add path/to/changed-file
git commit -m "Describe the completed change"
git push -u origin feat/your-task
```

Open a pull request into main and request a teammate review. The owner coordinates shared-file changes and merging.

## Consistency requirements

- Professional approval belongs to a specific draft revision.
- Publication produces an immutable snapshot.
- Audio is associated with the exact instruction, script hash, language, and revision.
- Content changes require renewed approval and matching audio review.
- Stable medication and instruction IDs survive display reordering.
- Comprehension results reference the published version tested.
- Private storage and server-side ownership checks protect plan assets.

## Initial verification

Once the application skeleton exists, document its exact dependency-installation, development, build, and test commands here.

The first deployed check is frontend → backend fixture → database save/load. The final check is upload → review → publish → audio → comprehension.

Use fictional data during the hackathon demonstration and describe any prepared fallback content accurately.
