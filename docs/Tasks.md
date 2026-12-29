# Tasks: Time-limited forms

Based on `ImplementationPlan.md`. Tracks within a phase can be worked on in parallel.

## Phase 1: Foundation

### Track 1A: Contract
- [ ] Define `opensAt`, `closesAt`, `status` and `editable` in the API contract
- [ ] Define error codes `FORM_NOT_YET_OPEN` and `FORM_CLOSED`
- [ ] Update frontend types

### Track 1B: Data and status rule
- [ ] Add `opens_at` and `closes_at` to the `Form` entity
- [ ] Update DTOs and MapStruct mapper
- [ ] Implement `FormStatus` with an injected `Clock`
- [ ] Write boundary unit tests for the status rule

## Phase 2: Feature development

### Track 2A: Backend
- [ ] Validate that `closesAt` is after `opensAt`
- [ ] Reject new submissions to forms that are not open
- [ ] Return `404` for submissions to unknown forms
- [ ] Reject non-admin edits of submissions for forms that are not open
- [ ] Filter `GET /api/forms` and `GET /api/forms/all` by status and role
- [ ] Add `editable` to submission responses
- [ ] Map `FormNotOpenException` to `409`
- [ ] Write integration tests

### Track 2B: Admin UI
- [ ] Add date-time inputs and clear buttons to the form editor
- [ ] Add date range validation
- [ ] Add the form edit route if it is missing
- [ ] Show status badges to admins
- [ ] Write editor and list tests

### Track 2C: User UI
- [ ] Show the deadline on the list and the form
- [ ] Add closed and not-yet-open states
- [ ] Handle `409` without losing typed input
- [ ] Show Edit only when the submission is editable
- [ ] Add translation keys
- [ ] Write tests for the user views

### Track 2D: Support
- [ ] Support optional dates in seed JSON files and `DatabaseInitializer`
- [ ] Update requirements, technical specification and use cases

## Phase 3: Integration and release

### Track 3A: Verification
- [ ] Connect the frontend to the real API
- [ ] Run the end-to-end scenario
- [ ] Run regression tests and check coverage

### Track 3B: Release preparation
- [ ] Write release notes and admin instructions
- [ ] List the existing forms that need dates

### Release (after 3A and 3B)
- [ ] Deploy
- [ ] Set dates on existing forms
