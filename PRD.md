# ZeroScript — Updated Product Requirements Document

**Team** Synapse  
**Event** Unscripted 2026  
**Track** 02 — Care for Patients Who Can’t Read  
**Team size** 4  
**Build window** 8 hours  
**Version** 2.0 — Integrated Hackathon MVP  
**Primary deliverable** A deployed prescription-to-verified-visual-and-voice workflow with a comprehension check.

## 1. Product overview

### Product vision

ZeroScript is an AI-assisted medication accessibility platform that transforms a prescription into a verified, text-free visual medication plan with spoken guidance.

It is designed for patients who cannot read, have limited health literacy, or struggle to understand conventional prescription instructions.

ZeroScript communicates reviewed instructions through verified package photographs, dose illustrations, confirmed time and food cues, spoken instructions, and picture-based comprehension interactions.

### Product purpose

ZeroScript communicates an existing prescription after pharmacist or clinician verification. It preserves prescribed instructions and flags uncertainty for human clarification.

### Users

| User | Need |
|---|---|
| Patient | Understand medication instructions through pictures and speech |
| Caregiver | Assist with upload, navigation, and replay |
| Pharmacist or clinician | Review extracted instructions, clarify uncertainty, and approve the plan |

### Core user story

> As a pharmacist, I can review a prescription, correct extraction errors, approve a visual and spoken plan, and check whether the patient can interpret its instructions.

### Hackathon success

A judge watches a prescription become a reviewed patient plan, hears matching audio, and completes a picture-based question that records a misunderstanding and provides support.

## 2. Decisions and assumptions

| Item | Decision |
|---|---|
| Frontend | React, TypeScript, Vite |
| Backend | Python, FastAPI, Pydantic |
| Database and storage | Supabase |
| Primary extraction | Gemini image input, after verifying selected-model support |
| Model experiment | Adaption |
| Voice | ElevenLabs |
| Patient handoff | Same authenticated device |
| MVP language | Tamil, reviewed by a competent Tamil speaker |
| Professional interface | English |
| Demo data | Fictional prescriptions and medication packages |
| Plan size | Up to three medicines |
| First deployment | Within the first hour |
| Feature freeze | End of hour six |

Confirm the event name and track before submission. This document uses the supplied slides. API availability, quotas, credits, and training requirements need verification in the actual accounts.

## 3. Problem statement

Patients may leave a consultation with prescriptions they cannot read or understand. Written instructions, unfamiliar abbreviations, multiple medicines, and complex schedules create a communication gap.

Patients can confuse medicines, misunderstand dose or frequency, take medicine at an unintended time, miss doses, or depend on another person to interpret instructions.

> How can patients with limited literacy understand verified medication instructions without reading a conventional prescription?

## 4. Product differentiation

### Visual communication

The patient plan uses verified package photographs, dose illustrations, and reviewed time and meal cues. Each displayed medicine connects to the corresponding physical package.

### Show Me comprehension support

The patient hears a question and selects a matching picture. The application records the answer, replays the instruction after an incorrect selection, and asks the pharmacist to help when confusion continues.

### Matching audio and highlights

The corresponding instruction card highlights while its recording plays. Whole-card highlighting satisfies the MVP. Word-by-word animation is a later enhancement.

These are product design goals. Clinical effectiveness requires separate evaluation.

## 5. MVP scope and priorities

### Required features — P0

| Feature | Required behavior |
|---|---|
| Upload | Accept a JPG or PNG prescription image |
| Extraction | Gemini returns a structured draft with source text and review issues |
| Validation | Check response structure and supported values |
| Manual entry | Create or complete a draft when extraction fails |
| Professional review | Compare fields with the original prescription |
| Medication identity | Verify each package photograph |
| Visual plan | Map approved instructions to consistent cues |
| Voice | Generate audio from reviewed Tamil scripts |
| Audio storage | Reuse audio for the exact approved instructions |
| Audio preview | Review required recordings before publication |
| Patient view | Display the active published plan with zero written instructions |
| Show Me | Run two picture-based questions and record attempts |
| Version consistency | Require renewed review and matching audio approval after changes |
| Deployment | All teammates test the same shared application |

### Optional enhancements — P1

- Audio-speed control and adjustable visual size.
- Additional tested language.
- Detailed audio-to-symbol highlighting.
- Existing local OCR component, if image extraction proves insufficient.
- Adaption live inference, if a working deployment is available.

### Future scope

- PDF input.
- Patient QR links and independent patient sessions.
- Multiple caregiver accounts.
- Reminders, dose-completion reporting, and adherence dashboards.
- Offline access and synchronization.
- Automated medication-interaction checks.
- Packaging recognition and clinical-system integrations.
- Complex medication schedules.

Dose tracking and reminders are excluded from the MVP workflow.

## 6. Supported medication instructions

The demonstration supports scheduled oral tablets or capsules with clearly representable instructions. Use fictional examples with one or two whole units per administration, explicitly reviewed time periods, and reviewed meal instructions when present.

Tapering schedules, variable doses, as-needed instructions, unclear handwriting, and unsupported patterns remain flagged for pharmacist handling.

### Timing and meal rules

- Preserve original wording.
- Pharmacist confirms time periods before a frequency such as twice daily becomes morning and night.
- Missing meal instructions remain unspecified.
- Food and water cues appear only when included in verified instructions.
- Duration appears only when confirmed and representable.
- Failed extraction leaves missing clinical details unresolved.

## 7. Roles and approval permissions

| Role | Allowed actions |
|---|---|
| Caregiver | Assist with upload, package photographs, navigation, and replay |
| Pharmacist or clinician | Correct clinical fields, resolve ambiguity, verify identity, approve scripts and audio, publish |
| Patient | View the active plan, play audio, and complete questions |

Use one seeded authenticated pharmacist account and a same-device patient handoff. Provide a clear return control for the professional interface. Describe fictional data and role-playing accurately during judging.

Caregiver assistance cannot resolve ambiguous medication instructions. Those require pharmacist or clinician clarification.

## 8. End-to-end workflow

### Create draft

Sign in, create a reference-coded plan, select the supported language, and upload the fictional prescription.

### Extract

Check file size and contents, call Gemini, validate its response, and display extracted fields with review issues. Offer manual entry after failure.

### Review

Show the original beside editable fields. Confirm timing, meal instructions, package photographs, and patient scripts. Resolve every blocking issue and record professional approval.

### Generate audio

Generate recordings from the reviewed Tamil scripts. Store each recording with the draft revision and script hash. Preview and approve every required recording.

### Publish

Revalidate the current revision, professional approval, and audio approvals. Atomically create an immutable snapshot and activate it.

### Patient handoff

Open patient mode on the same device. The first deliberate play action enables browser audio. Highlight the matching card during playback and permit replay.

### Show Me

Ask a spoken question, show picture choices, record a selection, replay after an incorrect choice, and rearrange choices for one retry. A second incorrect answer requests pharmacist explanation.

## 9. Screens and accessibility

| Screen | Required content |
|---|---|
| Dashboard | Create plan, reference, status, open plan |
| Upload | Image picker, preview, processing state, manual entry |
| Review | Original image, fields, issues, package photos |
| Audio review | Reviewed script, generation state, playback, approval |
| Publish | Validation result and patient-view action |
| Patient plan | Package photos, dose pictures, time/meal cues, audio controls |
| Show Me | Spoken prompt and picture choices |
| Results | First-attempt answers, retries, help requests |

### Patient interface requirements

- Zero written labels or instructions in the normal patient plan.
- Dose quantities represented using tablet or capsule illustrations.
- Touch targets at least 48 × 48 pixels.
- High contrast, consistent placement, and color paired with shape or imagery.
- Screen-reader names, one recording at a time, and replay for every instruction.
- Spoken introduction to unfamiliar cues.
- Consistent symbolic loading and playback feedback.

### Medication identity

Every medicine needs a pharmacist-verified package photograph. Fictional packages should be visually distinct and can carry matching physical shape identifiers.

Use the same photograph in review, patient cards, playback highlights, and comprehension questions.

### Visual vocabulary

| Meaning | Candidate representation |
|---|---|
| Morning | Sunrise |
| Afternoon | Sun |
| Night | Moon |
| Before food | Reviewed before-meal sequence |
| With food | Medicine and meal together |
| After food | Reviewed after-meal sequence |
| One or two units | Matching count of tablet or capsule illustrations |
| Replay | Speaker/play control |
| Needs assistance | Consistent help symbol |

Test cues with someone unfamiliar with the interface. Meal cues require particular attention because plate images can have different interpretations.

## 10. Show Me behavior and measurement

The MVP asks two questions. One identifies a medication package. The other identifies a timing or meal cue from a reviewed instruction.

- Use stable medication and instruction IDs.
- Associate questions with the active published version.
- Replay the relevant instruction after an incorrect answer.
- Rearrange choices for the second attempt.
- Request pharmacist help after the second incorrect answer.
- Start a new session for a replacement published version.

Record first-attempt correctness, attempts, explanation requests, and completion time. These are interaction measures and require separate evidence before supporting adherence or clinical-effectiveness claims.

## 11. Technology stack

| Layer | Technology | MVP decision |
|---|---|---|
| Frontend | React, TypeScript, Vite | One responsive application |
| Styling | Tailwind CSS | Reusable components |
| Icons | One library and reviewed assets | Consistent symbols |
| Backend | FastAPI | One API service |
| Validation | Pydantic | Authoritative schemas |
| Image checks | Pillow if needed | Lightweight validation |
| Extraction | Gemini | Direct image input after access test |
| Adaptation | Adaption | Controlled experiment |
| Voice | ElevenLabs | Reviewed scripts and stored recordings |
| Auth | Supabase Auth | One professional account |
| Database | Supabase Postgres | Drafts, versions, assets, results |
| Storage | Private Supabase Storage | Prescription images, package photos, audio |
| Frontend hosting | Vercel | GitHub deployment |
| Backend hosting | One FastAPI-compatible host | Verify in hour one |

A local OCR installation, animation framework, message queue, and additional services are optional. Start with bounded synchronous extraction and per-instruction audio requests. Test execution limits and use a supported job mechanism if needed.

## 12. AI implementation

### Gemini

Input includes the fictional prescription image, response schema, and instructions to preserve source wording and flag uncertainty.

Output includes medicine entries, original text, extracted fields, and review issues.

- Call Gemini from FastAPI with a configurable model.
- Validate structure and supported values with Pydantic.
- Preserve incomplete fields inside a review-required draft.
- Reject malformed response structures.
- Retain source images and wording.
- Use timeouts and limited retries for transient errors.
- Support manual entry after quota failures.
- Reuse successful extraction for the same source and configuration.

A structurally valid draft can contain unresolved fields. Publication requires resolution.

### Adaption

Evaluate whether an adapted supported model converts prescription text into the shared schema.

1. Confirm access, workflow, costs, and dataset requirements.
2. Prepare synthetic examples and expected outputs.
3. Separate training and evaluation data before training.
4. Establish a baseline.
5. Run one controlled experiment if feasible.
6. Compare schema validity, field correctness, and uncertainty handling.
7. Record dataset size, configuration, results, and limitations.
8. Integrate inference only after testing a compatible deployment.

Credit allowances remain unverified. Record actual balances and transfer restrictions before spending.

Confirm whether the event accepts development-time adaptation or requires three live product integrations. If live inference is mandatory, test it immediately and treat access as a delivery dependency. Describe an unmet requirement accurately.

### ElevenLabs

Use controlled Tamil templates populated from approved instructions. Review each complete script, generate audio, store its hash and revision, preview it, and approve it for publication.

Use one short recording per instruction card. Test actual voice, language, credits, and API access.

Reuse valid recordings. Browser speech is an optional fallback only after the exact voice is tested. Identify the provider in the professional interface and demo.

A failed generation preserves the draft and visual preview. Existing published plans remain accessible without regeneration. New complete audio-and-visual publications require matching audio approvals.

The normal judging flow demonstrates ElevenLabs successfully.

## 13. Shared data contract

Use snake_case payloads. Pydantic models are authoritative. Commit exported OpenAPI and matching frontend types during implementation.

### Draft

| Field | Meaning |
|---|---|
| id | Stable plan ID |
| reference_code | Short professional reference |
| draft_revision | Integer incremented by editable content changes |
| status | Preparation state |
| language | Reviewed audio language |
| timezone | Explicit plan timezone |
| source_file_id | Private prescription asset or null |
| medications | Up to three medicine records |
| review_issues | Blocking or informational findings |

### Medication

| Field | Meaning |
|---|---|
| id | Stable medication ID |
| source_text | Original wording |
| medicine_name | Professional-facing name or null |
| package_photo_id | Private package asset or null |
| identity_verified | Professional confirmation |
| duration_text | Confirmed duration or null |
| instructions | Supported administration instructions |
| review_issues | Medicine-specific findings |

### Instruction

| Field | Meaning |
|---|---|
| id | Stable instruction ID |
| quantity | Confirmed integer units or null |
| unit | tablet, capsule, or null |
| time_period | morning, afternoon, night, or null |
| meal_relation | before_food, with_food, after_food, unspecified, needs_review |
| spoken_script | Reviewed language-specific script or null |
| review_issues | Instruction-specific findings |

Null preserves absence or unresolved input according to the field. Unspecified meal relation preserves absent meal instructions. Needs_review identifies unresolved interpretation.

Stable IDs survive display reordering. Correct-answer metadata stays on the server.

The canonical fictional draft is [fixtures/plan_draft.json](fixtures/plan_draft.json). Both interfaces use it while live routes are being implemented. Its asset IDs are placeholders until matching fictional assets are added. It starts unapproved and passes through the normal gates.

## 14. API contract

Professional routes require authentication and server-side ownership checks.

| Method and route | Purpose |
|---|---|
| GET /health | Backend readiness |
| POST /api/plans | Create draft |
| GET /api/plans/{plan_id} | Professional draft and publication state |
| POST /api/plans/{plan_id}/source | Upload prescription |
| POST /api/plans/{plan_id}/package-photo | Upload package photograph |
| POST /api/plans/{plan_id}/extract | Extract into current draft |
| PATCH /api/plans/{plan_id} | Save reviewed fields |
| POST /api/plans/{plan_id}/verify | Approve fields and scripts |
| POST /api/plans/{plan_id}/audio | Generate one instruction recording |
| POST /api/audio/{audio_id}/approve | Approve matching recording |
| POST /api/plans/{plan_id}/publish | Activate immutable snapshot |
| GET /api/plans/{plan_id}/patient | Active patient data |
| POST /api/plans/{plan_id}/checks | Start comprehension session |
| POST /api/checks/{session_id}/answers | Evaluate and record answer |
| POST /api/plans/{plan_id}/archive | Disable patient access |

Editable operations include expected_revision. Generation and publication include an Idempotency-Key bound to the account, operation, and payload. Reusing a key with a different payload is rejected. Stale revisions return 409.

Uploads use multipart requests. Initial accepted images are JPG/PNG up to 5 MB, checked against actual contents. Store originals privately.

### Error response

```json
{
  "error": {
    "code": "REVIEW_REQUIRED",
    "message": "Resolve the flagged instruction before publishing.",
    "field_ids": ["demo-med-a.instructions.demo-instruction-a.quantity"],
    "retryable": false
  }
}
```

Use 200 for successful operations, 201 for creation, 401 for missing authentication, 403 for denied access, 409 for conflicts, 413 for oversized files, 422 for invalid input or unresolved publication requirements, 429 for rate limits, and 503 for unavailable services.

Every frontend error or timeout ends the loading state and offers an appropriate recovery.

## 15. State and audio-version rules

```text
draft -> review_required -> verified -> audio_pending -> ready_to_publish -> published
```

Archiving disables the patient view.

### Draft revisions

- Every editable content change increments draft_revision.
- Save only when expected_revision matches.
- Content changes clear professional draft approval.
- Script-affecting changes require matching audio review.
- Outdated extraction responses cannot overwrite newer edits.

### Audio identity

Store plan ID, revision, instruction ID, language, exact script hash, voice configuration, provider, generation state, approval reviewer, and private path.

A recording is publishable only when its content, association, and review match the current draft. Identical audio bytes can be reused when hashes match, followed by approval against the current revision.

### Atomic publication

Recheck revision, fields, identity, professional approval, and audio approval. Then create one immutable snapshot and update the active version atomically. Idempotent retries return the same publication.

Editing prepares a new draft. Patient views use the active snapshot. Comprehension answers reference that snapshot, and answers for a superseded version receive a stale-version response.

### Generation retries

Reuse stored successful assets before calling providers again. Interrupted requests can have uncertain billing outcomes. Record operation state and avoid uncontrolled retries.

## 16. Minimum persistence model

| Entity | Required information |
|---|---|
| Professional account | Auth ID and trusted role |
| Plans | Owner, reference, draft, revision, status, active version |
| Published versions | Plan, version, immutable patient payload, timestamp |
| Assets | Owner, plan, type, private path |
| Audio assets | Instruction, hashes, revision, provider, approval |
| Verification records | Revision, reviewer, timestamp |
| Comprehension sessions | Published version, questions, attempts, results |
| Operation records | Idempotency key, payload hash, state, result |

Validated JSONB drafts and snapshots are sufficient for the MVP. Enforce ownership in API and database rules. Privileged database access requires server-side owner checks for every operation.

## 17. Failure handling

| Failure | Behavior |
|---|---|
| Blurry image | Preserve draft and offer clearer upload or manual entry |
| Gemini quota or outage | Offer manual entry and preserve published-plan access |
| Invalid extraction | Limited retry and recoverable error |
| Missing clinical field | Keep review required |
| Unsupported pattern | Request pharmacist handling |
| Missing package photo | Block publication |
| Adaption unavailable | Record dependency and apply event-compliance decision |
| ElevenLabs failure | Preserve approved data, assets, and visual preview |
| Wrong language/script | Correct, regenerate, and review |
| Playback failure | Preserve visuals and offer retry/help |
| Stale draft or late response | Reject write with conflict |
| Duplicate publish | Return existing result |
| Network interruption | Preserve saved state and permit controlled retry |

Use prepared fictional data and a backup recording when needed. Identify prepared content accurately during judging.

## 18. Repository and ownership

```text
frontend/
backend/
contracts/
fixtures/
supabase/migrations/
.github/
PRD.md
README.md
.gitignore
```

| Member | Responsibility |
|---|---|
| 1 | Pharmacist frontend, frontend deployment, merge coordination |
| 2 | API, database, auth, schemas, publication, backend deployment |
| 3 | Gemini, extraction fallback/evaluation, Adaption experiment |
| 4 | Patient frontend, ElevenLabs, visuals, Show Me, accessibility |

Member 4 owns patient screens from the beginning and coordinates backend audio work with Member 2. Contract changes include their callers and fixture updates.

## 19. Git and integration workflow

Initialize shared skeletons, API examples, fixtures, and development resources. Deploy in hour one.

```text
Update main -> task branch -> implement -> local checks -> push -> PR -> review -> merge -> deployed check
```

Use short feature branches. Coordinate shared files, dependency updates, and migrations through their owners. Fix a broken shared flow before adding another feature. Keep real credentials outside commits and assistant prompts.

PR checks cover relevant builds, normal application behavior, contract/fixture consistency, and approval/audio-version rules. Review shared-contract and publication changes with another teammate.

## 20. Deployment and environment configuration

```text
Four local environments -> GitHub main -> Vercel frontend
                                     -> FastAPI host -> Supabase and AI services
```

### First-hour milestone

Expose /health, serve the fictional plan, render it in the frontend, and save/load a draft from the database. Verify on two laptops.

### Configuration

Use [frontend/.env.example](frontend/.env.example) and [backend/.env.example](backend/.env.example). Supply real values locally and in hosting dashboards.

Frontend values are browser-visible. Privileged Supabase and provider credentials belong in the backend.

- Frontend root is frontend/ and backend root is backend/.
- Both deploy from main.
- Backend listens on the host-supplied port.
- Configure the specific production and local origins.
- Test request limits and startup behavior before judging.
- Member 2 coordinates migrations.
- Preview frontends must use their intended backend configuration.
- Use distinct fictional plan IDs when sharing a development database.

After meaningful merges, open the shared app, load the fixture, save a review change, open the active plan, play audio, and answer a question.

## 21. Eight-hour execution plan

| Time | Member 1 | Member 2 | Member 3 | Member 4 |
|---|---|---|---|---|
| 0:00–0:30 | Frontend skeleton/review | Schema, database, auth | Gemini/Adaption access | ElevenLabs/visual assets |
| 0:30–1:00 | Deploy and render fixture | Deploy and save/load | Extraction request | Patient fixture cards |
| 1:00–2:00 | Upload/editing | Upload/validation/ownership | Gemini/issues | Photos/audio request |
| 2:00–3:00 | Confirmation/scripts | Revision/verification | Manual fallback/feasible experiment | Stored audio/playback/highlight |
| 3:00–4:00 | Audio review/publish UI | Atomic publication | AI evaluation/errors | Handoff/Show Me |
| 4:00–5:00 | Complete professional flow | Audio-version checks | Document Adaption | Results/replay/help |
| 5:00–6:00 | Integration fixes | Integration fixes | Failure tests | Device/accessibility checks |
| 6:00–7:00 | Rehearsal/defects | Deployment/permissions | AI evidence/fallback | Tamil/comprehension checks |
| 7:00–8:00 | Submission/backup | Final deployed check | Results/limitations | Backup video/rehearsal |

By hour one, the frontend loads the deployed fixture. By hour two, extraction produces an editable draft. By hour four, a reviewed plan publishes with matching audio. By hour five, Show Me works. Freeze features by hour six.

If time slips, cut optional settings, languages, and polish. Preserve review, identity, matching audio, and comprehension support.

## 22. Testing and acceptance

### Functional

- Valid upload, invalid-file recovery, editable extraction, and manual entry work.
- Uncertainty remains flagged and package associations are correct.
- Tamil audio matches reviewed instructions.
- Patient mode has zero written instructions.
- Playback highlights the matching card.
- Show Me records answers and retries.

### Consistency

- Stale saves and late extraction are rejected.
- Content changes require renewed approval.
- Outdated audio cannot publish.
- Duplicate publishing produces one snapshot.
- Results stay associated with their tested version.
- Display reordering preserves identity associations.

### Failure

Test Gemini quota/outage, ElevenLabs generation/playback failure, network loss, unauthorized access, and archived-plan access.

Automate focused regressions for publication gates, stale audio, revision conflicts, duplicate publishing, ownership, and question mapping. Check visual comprehension and Tamil meaning with people.

Completion requires two full deployed runs on the judging device, including an incorrect answer and recovery.

## 23. Evaluation and claims

Record fictional sample count, reviewed expected fields, field correctness, schema validity, missing-information handling, provider latency, first-attempt answers, retries, and help requests.

State sample size and conditions. Reach, costs, and medication-error reductions remain targets until supported by appropriate evidence. Synthetic evaluation has limited scope.

## 24. Safety and privacy

- Use fictional prescriptions and packages for judging.
- Preserve source wording and route ambiguity to a qualified professional.
- Require professional confirmation before publication.
- Keep assets private and enforce ownership server-side.
- Keep secrets in backend configuration.
- Record approval reviewers and revisions.
- Use reviewed language and tested cues.
- Treat comprehension as a limited interaction measure.
- Obtain qualified review before real patient use.

## 25. Three-minute demonstration

| Time | Action |
|---|---|
| 0:00–0:20 | Explain the reading difficulty |
| 0:20–0:45 | Upload fictional prescription |
| 0:45–1:15 | Resolve a flag and verify package identity |
| 1:15–1:40 | Review audio and publish |
| 1:40–2:00 | Open patient mode and play Tamil |
| 2:00–2:35 | Judge completes Show Me with a wrong selection |
| 2:35–3:00 | Show help result and AI contributions |

Prepare evidence of manual fallback, existing-plan access without extraction, and Adaption evaluation/integration status. Keep a backup recording and label prepared content accurately.

## 26. Coding-assistant workflow

Give the assistant this PRD, current contracts, fixture, assigned task, and relevant existing code.

> Read PRD.md, the shared contracts, fixtures, and existing implementation. Implement the assigned task through the normal flow. Follow agreed fields and errors. Preserve professional approval, revision checks, immutable publication, medication identity, and audio-version rules. Keep provider keys on the backend. Coordinate schema changes with callers. Run relevant checks and report changed files and unresolved issues.

One teammate owns each working branch and reviews generated changes before merging.

## 27. Pre-build checklist

- [ ] Confirm event name, track, build duration, and advance-work rules.
- [ ] Confirm the exact three-tool requirement.
- [ ] Test Gemini image input and ElevenLabs Tamil output.
- [ ] Confirm Adaption access and accepted contribution.
- [ ] Check actual API credits and quotas.
- [ ] Assign owners and freeze the first schema/fixture.
- [ ] Verify hosting accounts.
- [ ] Identify a competent Tamil reviewer.

## 28. Final submission checklist

- [ ] Frontend/backend deploy and work on the judging device.
- [ ] Professional review and publication work end to end.
- [ ] Medication identity is clear.
- [ ] Patient cues and audio match the active version.
- [ ] Show Me records retries and requests help.
- [ ] Manual fallback works.
- [ ] Ownership and private storage checks pass.
- [ ] Adaption contribution is described accurately.
- [ ] Results include sample size and limitations.
- [ ] Repository is free of secrets and contains setup instructions.
- [ ] Backup video is ready and the flow was rehearsed twice.

## 29. Implementation references

Verify current API behavior, limits, and account requirements before integration.

- Adaption documentation — https://docs.adaptionlabs.ai/
- Gemini documentation — https://ai.google.dev/gemini-api/docs
- Gemini rate limits — https://ai.google.dev/gemini-api/docs/rate-limits
- ElevenLabs TTS — https://elevenlabs.io/docs/overview/capabilities/text-to-speech
- FastAPI — https://fastapi.tiangolo.com/
- Supabase — https://supabase.com/docs
- Vercel — https://vercel.com/docs
