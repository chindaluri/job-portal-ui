# Risks — JobPortal UI (2026-12-28)

All risks come from reading the source; none was exercised in a browser.

| ID | Category | Description | Likelihood | Impact | Mitigation |
|---|---|---|---|---|---|
| RISK-001 | Security | Identity and role are trusted from `localStorage.jobPortalUser`. Editing `role` to `ROLE_ADMIN` (with any `authToken` value) should grant admin pages. Expected for a mock, unsafe if carried to production. | High | High | Server-issued, verified sessions; server-side authorisation on every call. |
| RISK-002 | Security | Demo passwords are in the shipped bundle (`AuthContext.jsx:7-111`) and shown on the login page; registered passwords are stored in plain text in `registeredUsers`. Users may reuse real passwords. | High | High | Label the app as a demo; never persist passwords; remove demo credentials from production builds. |
| RISK-003 | Privacy | Profiles, resumes, pictures and contact messages sit unencrypted in `localStorage`, shared by everyone using the browser. Profile and job objects are also logged to the console. | Medium | High | Move to a backend; remove data logging. |
| RISK-004 | Data loss | Files are stored as data URLs with no size limit. A large resume or picture can exceed the storage quota and make saving fail with a generic error. | Medium | High | Limit size and type; use file storage. |
| RISK-005 | Robustness | No error boundary: any render error blanks the whole app (see DEF-002). | Medium | High | Add route-level error boundaries. |
| RISK-006 | Robustness | Many `JSON.parse` calls on storage are unguarded. A corrupted `registeredUsers` or `globalPostedJobs` value can block login or job loading. | Low | High | One safe storage helper with schema checks. |
| RISK-007 | Mock behaviour | Posts, applications and messages exist only in one browser. Cross-user journeys will behave differently with a real backend, including concurrency and permissions. | High | Medium | Define API contracts; test journeys against them. |
| RISK-008 | Mock behaviour | File type checks are client-side only (MIME type and `accept`). | Medium | Medium | Validate on the server. |
| RISK-009 | Maintainability | Two job-posting paths (`JobContext.postJob` and `PostJob.jsx`), two application stores (`jobApplications_*` and `globalApplications`), and unused `updateJob`/`deleteJob`. These drive DEF-002, DEF-015, DEF-016 and DEF-027. | High | Medium | One data layer per entity. |
| RISK-010 | Maintainability | `CLAUDE.md` lists `savedJobs_{userId}`; the code writes `savedJobIds_{userId}`. It omits `userProfile_*`, `contactMessages` and others. Reset scripts and tests built from the docs would miss data. | High | Low | Update the docs; centralise key names. |
| RISK-011 | Product gap | Employers cannot edit or delete a job; the application deadline is stored but never shown or enforced; employers cannot self-register. | High | Medium | Confirm scope with the product owner. |
| RISK-012 | Trust | Static claims ("50K+ jobs", "10K+ companies", "Updated daily", invented mission, culture and benefits text) do not reflect the data. The applicant profile modal shows testing instructions to employers (`JobApplicants.jsx:682-690`). | High | Low | Remove or derive from data before release. |
| RISK-013 | Testability | No `data-testid` attributes and weak accessible names (DEF-022) make automated selectors brittle. Random seed data (DEF-001) prevents deterministic assertions. | High | Medium | Fix labels, add test ids, seed the data. |
| RISK-014 | Scalability | 1,000 jobs are generated, filtered and sorted on the client, and `/jobs` recomputes on each render. | Medium | Medium | Server-side search and pagination. |
| RISK-015 | Quality | The repository has no test script or test runner configured in its documented commands. | High | Medium | Add Playwright and unit tests; see `TEST_PLAN.md` §3. |
| RISK-016 | Security | No rate limiting or spam control on login, registration or the contact form. | Medium | Medium | Enforce on the backend. |
