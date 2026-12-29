# Implementation Plan: Time-limited forms

Forms get an optional opening time and closing time. Outside that window they do not accept submissions. Impact details are in `ImpactAnalysis.md`. This plan is based on the specification documents, so verify class and route names against the code.

## 1. Design decisions

The customer answers below were role-played for this exercise.

| # | Topic | Decision |
|---|---|---|
| 1 | Dates | Start and end are both optional |
| 2 | Precision | Date and time. Stored in UTC, entered and shown in the browser's local time with the zone visible (users are in one time zone) |
| 3 | Visibility | Users do not see forms that are not open. A direct link shows a message |
| 4 | Editing after closing | Users cannot edit. Admins can |
| 5 | Open on screen at closing time | Rejected. The typed input stays on screen |
| 6 | Deadline | Shown on the list and on the form |
| 7 | Admin submitting to a closed form | Not allowed |
| 8 | Closing immediately | Set the closing time to now |
| 9 | Reopening | Change the dates |
| 10 | Existing forms | Stay open until an admin sets dates after release |
| 11 | Notifications | Not included |
| 12 | Recurring opening | Not included |

**Rule:** a form is open when `(opensAt is null or opensAt <= now) and (closesAt is null or now < closesAt)`. The server clock decides.

## 2. Changes

### Database
- `form.opens_at` and `form.closes_at`: nullable `TIMESTAMP WITH TIME ZONE`, mapped to `Instant`.
- Added by Hibernate `ddl-auto: update`. No data migration.

### Backend
- `Form` entity, DTOs and MapStruct mapper: the two new fields.
- `FormStatus` (`SCHEDULED`, `OPEN`, `CLOSED`) computed in one place with an injected `Clock`.
- Validation: `closesAt` must be after `opensAt`.
- Creating a submission: reject if the form is not open; return `404` if the form does not exist.
- Updating a submission: reject for non-admins if the form is not open. Submissions of deleted forms behave as before.
- `FormNotOpenException`, mapped in `@RestControllerAdvice`.

### API

| Endpoint | Change |
|---|---|
| `POST /api/forms`, `PUT /api/forms/{key}` | Accept `opensAt`, `closesAt` (ISO-8601 with offset). On `PUT`, `null` clears the value |
| `GET /api/forms` | Return only open forms, with `closesAt`. Stays public |
| `GET /api/forms/all` | Admin: all forms with `status`. User: open forms only |
| `GET /api/forms/{key}` | Include `opensAt`, `closesAt`, `status` |
| `POST /api/form-data/{key}` | `409` with `FORM_NOT_YET_OPEN` or `FORM_CLOSED` |
| `PUT /api/form-data/submission/{id}` | Same `409` for non-admins |
| Submission `GET` responses | Add `editable`, computed for the current user |

### Frontend
- Types and `formClient.ts`: new fields and error codes.
- `EditForm.tsx`: two optional date-time inputs, clear buttons, range validation. Add an edit route for form definitions if the code has none.
- `Forms.tsx`: show the deadline; show status badges to admins.
- `FormSubmission.tsx`: closed and not-yet-open states; handle `409` without resetting the form.
- `FormSubmissions.tsx`, `SubmissionDetail.tsx`: offer **Edit** only when `editable`.
- Translation keys for all new texts. Refetch form queries after a `409`.

## 3. Testing plan

| Level | What is tested |
|---|---|
| Backend unit | Status before, at and after each boundary; one or no dates; range validation |
| Backend integration | Saving and clearing dates; `409` on create and edit; admin edit allowed; list filtering by role; `404` for unknown form |
| Frontend | Editor validation; badges and deadline; closed states; input kept after `409`; Edit button visibility |
| End to end | Schedule a form, confirm it is blocked, open it, submit, close it, confirm editing is blocked |
| Regression | Forms without dates behave as before; test coverage stays above 70% |

## 4. Implementation order

1. Agree on the API contract (section 2).
2. Add the columns, fields, mapping and status rule with unit tests.
3. Enforce the rule in the services and filter the lists.
4. Build the editor and the user views.
5. Update seed data and specifications.
6. Run end-to-end and regression tests, release, set dates on existing forms.

## 5. Phases

### Phase 1: Foundation
- **Entry:** design decisions approved.
- **Track 1A (contract):** API fields, error codes, frontend types.
- **Track 1B (data):** columns, entity, DTOs, mapper, status rule, unit tests.
- **Exit:** contract agreed, build and unit tests pass.

### Phase 2: Feature development
- **Entry:** Phase 1 exit criteria met.
- **Track 2A (backend):** validation, enforcement, list filtering, error handling, integration tests.
- **Track 2B (admin UI):** form editor and status badges, against mocked responses.
- **Track 2C (user UI):** deadline, closed states, rejection handling, Edit visibility, against mocked responses.
- **Track 2D (support):** seed data support and specification updates.
- **Exit:** all track tests pass and code is reviewed.
- Tracks 2B and 2C both touch `Forms.tsx` and translation files, so coordinate those edits.

### Phase 3: Integration and release
- **Entry:** Phase 2 exit criteria met.
- **Track 3A (verification):** connect frontend to the real API, end-to-end and regression tests.
- **Track 3B (release preparation):** release notes, admin instructions, list of forms that need dates.
- **Exit:** tests pass, released, dates set on existing forms.

## 6. Concurrency map and critical path

```mermaid
graph LR
    A[1A Contract] --> B[1B Data and status rule]
    B --> C[2A Backend enforcement]
    A --> D[2B Admin UI]
    A --> E[2C User UI]
    B --> F[2D Seed data and docs]
    C --> G[3A Integration and E2E]
    D --> G
    E --> G
    F --> H[Release]
    A --> I[3B Release preparation]
    G --> H
    I --> H
    classDef critical stroke-width:4px
    class A,B,C,G,H critical
```

**Critical path:** 1A → 1B → 2A → 3A → Release. The UI tracks can start once the contract is agreed, but Phase 2 closes only after Phase 1.
