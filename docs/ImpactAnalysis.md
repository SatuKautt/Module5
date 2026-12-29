# Impact Analysis: Time-limited forms

## Customer request

> "Hey, we have some forms that should only be open for a limited time but right now there's no way to control that — people keep submitting to old forms. Would it be possible to add some kind of start/end date thing to forms?"

**Interpretation:** a form can have an optional opening time and an optional closing time. Outside that window it does not accept submissions.

**Basis:** the three specification documents only. No source code was reviewed.

## 1. Impact by area

| Area | Changes |
|---|---|
| Database | Add nullable `opens_at` and `closes_at` to `form`, stored with time zone. Existing rows stay `NULL` (always open). Schema is updated by Hibernate `ddl-auto: update`; no migration tool is described. |
| Entity, DTO, mapper | Add both fields to `Form`, the form DTOs and the MapStruct mapping. Return a server-computed status (`SCHEDULED`, `OPEN`, `CLOSED`). |
| Service | One shared "is this form open" rule, using an injected `Clock`. Enforce it on `POST /api/form-data/{formKey}` and, depending on the answer to Q4, on `PUT /api/form-data/submission/{id}`. |
| Validation | `closes_at` must be after `opens_at` when both are set. |
| API | Extend `POST`/`PUT /api/forms` and the form `GET` responses. Define a status code and a machine-readable error code for rejected submissions (suggestion: `409`, `FORM_NOT_OPEN` / `FORM_CLOSED`). |
| Form editor | Two optional date-time inputs, client-side validation, a way to clear them. |
| Forms list | Hide or label forms that are not open (Q3). Admins need to see all of them with status. |
| Submission page | Closed or not-yet-open message for direct links. Handle rejection on submit without losing what the user typed. |
| Submissions views | Possibly hide or disable **Edit** for closed forms (Q4). |
| i18n | New translation keys for status, messages and date labels. |
| Seed data | JSON definitions and `DatabaseInitializer` must accept the optional dates. |
| Security | No new roles. Only admins set dates, through endpoints that are already admin-only. |
| Documentation | Requirements 3.2 and 3.3; data model and API sections; UC-03, 04, 07, 09, 10. |

### Tests

- Unit: the open/closed rule just before, at and just after each boundary; only one date set; none set.
- Integration: create and update with dates; invalid range; rejected create and edit of submissions; admin and user behaviour.
- Frontend: editor validation, list status, closed message, rejection while the form is open on screen.
- End to end: schedule a form, check it cannot be submitted, open it, submit.

## 2. Edge cases

1. A user has the form open when it closes.
2. A direct link or an API call bypasses the list. Hiding a form is not enough; the backend must reject.
3. Editing an old submission after closing could be used to change answers past the deadline.
4. The browser clock is wrong. The server's time must decide.
5. Time zones and daylight saving time. A date without a time is ambiguous ("closes 31.3." at 00:00 or 23:59, and where?).
6. An admin moves or removes the dates of a form that already has submissions.
7. A `PUT` that leaves out the date fields could silently clear them.
8. React Query may show a cached status after the window has changed.
9. Existing forms get no dates, so the old forms that cause the problem **stay open** until someone sets a closing time.

## 3. Gaps and conflicts in the current specifications

- `GET /api/forms` is public in the Technical Specification but requires authentication in UC-03.
- That endpoint returns only `formKey` and `title`, while UC-03 expects a description too.
- UC-09 says a saved form is immediately available to everyone. Scheduling changes this.
- UC-10 describes editing a form, but the routing table has no edit route for form definitions.
- Current timestamps have no time zone (`TIMESTAMP`, `"2024-01-15T10:30:00"`).
- The specs do not say whether submitting checks that the form exists. Submissions refer to it only by `formKey`.
- The HTTP status for `IllegalStateException` is not specified.

## 4. Questions for the customer

Each has a proposed default, so you can simply confirm or correct it.

| # | Question | Proposed default |
|---|---|---|
| 1 | Do you need both a start and an end, and can either be left empty? | Both optional |
| 2 | Is a date enough, or do you need an exact time? Which time zone applies? | Date and time, in the organisation's time zone |
| 3 | Should users see forms that are not open yet or already closed? | Hide from the list; a direct link shows a message |
| 4 | After a form closes, can users still edit what they sent? Can admins? | Users no, admins yes |
| 5 | If someone is filling in a form when it closes, do we still accept it? | No; show a clear message and keep their input on screen |
| 6 | Should users be told the deadline in advance? | Yes, on the list and on the form |
| 7 | Can admins submit to a closed form, for example to add a late answer? | No |
| 8 | Do you also need to close a form immediately, without planning a date? | Yes, by setting the end time to now |
| 9 | Can a closed form be reopened? | Yes, by changing the dates |
| 10 | Which existing forms should be closed now, and who will set their dates? | Admins set them after release |
| 11 | Are reminders or notifications needed? | Not in this version |
| 12 | Does any form need to open repeatedly, for example every month? | No |
