# Defects — JobPortal UI (2026-12-28)

> **Nothing here has been reproduced in a browser.** Playwright MCP could not start (see `TEST_PLAN.md` §1), so every item is **Suspected**: found by reading the source. There are no screenshots. Severity is what the defect would rate *if confirmed*. "Actual" is the behaviour predicted from the code. "Steps" are also the steps that would confirm it.

## Summary

| ID | Severity | Status | Area | Title |
|---|---|---|---|---|
| DEF-001 | Critical | Suspected | Data | Job data is regenerated on every page load, so saved and applied jobs turn into different jobs |
| DEF-002 | Critical | Suspected | Employer | Applicants page crashes as soon as a job has an application |
| DEF-003 | High | Suspected | Auth | User is logged out on the second reload |
| DEF-004 | High | Suspected | Auth / Profile | A completed profile counts as incomplete after logging in again |
| DEF-005 | High | Suspected | Employer / Jobs | Closed and Draft jobs stay listed and accept applications |
| DEF-006 | High | Suspected | Admin | Company add, edit and delete report success but change nothing |
| DEF-007 | High | Suspected | Mobile | Mobile menu has no role-specific links |
| DEF-008 | High | Suspected | Accessibility | Resume and picture upload cannot be operated by keyboard |
| DEF-009 | High | Suspected | Employer | Any employer can open the applicants page of any job |
| DEF-010 | Medium | Suspected | Applications | Initial status `APPLIED` does not match the employer's status values |
| DEF-011 | Medium | Suspected | Seeker | Applied and Saved pages show `$NaNk - $NaNk` for seeded jobs |
| DEF-012 | Medium | Suspected | Seeker | Quick Apply on Saved Jobs has no confirmation, message or error |
| DEF-013 | Medium | Suspected | Profile | Edits to name, email and phone are discarded after "success" |
| DEF-014 | Medium | Suspected | Profile | Saving without a picture succeeds but applying stays blocked |
| DEF-015 | Medium | Suspected | Jobs | Employer-posted jobs appear twice on `/jobs` |
| DEF-016 | Medium | Suspected | Employer | Applicant count stays 0 |
| DEF-017 | Medium | Suspected | Search | Changing filters keeps the old page number |
| DEF-018 | Medium | Suspected | Post Job | Posted experience levels and "Other" category do not match the search filters |
| DEF-019 | Medium | Suspected | Post Job | Salary currency and period are ignored, and hourly rates are rejected |
| DEF-020 | Medium | Suspected | Admin | Elevating or assigning a demo account reports success but does nothing |
| DEF-021 | Medium | Suspected | Employer | "Post a Job" in the empty state leads to a blank page |
| DEF-022 | Medium | Suspected | Accessibility | Unlabelled fields and icon buttons; modals without dialog behaviour |
| DEF-023 | Low | Suspected | Routing | Unknown URLs show an empty page |
| DEF-024 | Low | Suspected | Job detail | "Job Not Found" flashes while jobs load |
| DEF-025 | Low | Suspected | Job detail | "View Company Profile" on a posted job says Company Not Found |
| DEF-026 | Low | Suspected | General | Buttons and footer links that do nothing or go to the wrong place |
| DEF-027 | Low | Suspected | Navbar | Posted-jobs badge is stale after posting |
| DEF-028 | Low | Suspected | Admin | Closing the last message on a page leaves an empty "Page 2 of 1" |
| DEF-029 | Low | Suspected | Register | The same email in different case creates a second account |

Totals: Critical 2, High 7, Medium 13, Low 7 = 29. Confirmed 0, Suspected 29.

Demo accounts used in steps: seeker `jobseeker@email.com` / `jobseeker123`, employer `employer@company.com` / `employer123`, second employer `hr@startup.com` / `hr123`, admin `admin@portal.com` / `admin123`.

---

## DEF-001 — Job data is regenerated on every page load (Critical)
**Code:** `src/data/mockData.js:703-774, 867` (`Math.random()` at module load); ids are 1–1000. `savedJobService.js:21-24` and `jobApplicationService.js:48-56` store only the id and look it up again.
**Steps:** Log in as seeker. Save job A from `/jobs` and note title and company. Reload. Open `/saved-jobs`.
**Expected:** Job A.
**Actual (predicted):** Whatever job now holds that id, with a different title, company and salary. Applications, `/jobs/:id` bookmarks and employer views of seeded jobs shift the same way.
**Scenarios:** E2E-004, E2E-005
**Fix:** Ship static seed data, or use a seeded random generator, or persist the generated set. Keeping mock data is fine, but it must be stable.

## DEF-002 — Applicants page crashes when a job has an application (Critical)
**Code:** `jobApplicationService.js:87-93` returns `applicantName` / `applicantEmail`. `JobApplicants.jsx:133-134` reads `app.userName` / `app.userEmail`, and line 409 calls `application.applicant.name.charAt(0)`. There is no error boundary.
**Steps:** Employer posts a job. Seeker completes the profile and applies. Employer opens My Jobs → Applicants.
**Expected:** The applicant is listed with name, email, profile and resume.
**Actual (predicted):** `TypeError: Cannot read properties of undefined` and the whole app goes blank. The employer cannot review anyone or change a status. The service also returns no `userProfile`, so profile and resume would be empty even without the crash.
**Scenarios:** E2E-006, E2E-007
**Fix:** Build the applicant from `registeredUsers`, the demo users and `userProfile_{id}`, using one agreed shape. Add an error boundary.

## DEF-003 — Logged out on the second reload (High)
**Code:** `AuthContext.jsx:126-161`. On mount the load effect queues `setUser`, then the save effect runs in the same commit with `user === null` and removes `jobPortalUser` and `authToken`. The next render rewrites only `jobPortalUser`.
**Steps:** Log in. Reload (still logged in). Check `localStorage.authToken`. Reload again.
**Expected:** Session persists until Sign Out.
**Actual (predicted):** `authToken` is gone after the first reload. The second reload logs the user out.
**Scenarios:** E2E-002
**Fix:** Do not clear storage while `isLoading` is true, or initialise `user` from storage in `useState`. Clear only in `logout`.

## DEF-004 — Completed profile treated as incomplete after re-login (High)
**Code:** `AuthContext.jsx:202-217` calls `getProfile()` before `setUser`. `profileService.js:3-8` takes the id from `jobPortalUser`, which logout removed, so it reads `userProfile_undefined`.
**Steps:** Seeker completes the profile with picture and resume. Sign out. Sign in. Open any job.
**Expected:** "Apply Now" is enabled.
**Actual (predicted):** Disabled "Complete Profile First" and the Home banner returns. Workaround: open Profile and click Update Profile after every login.
**Scenarios:** E2E-003
**Fix:** Pass `foundUser.id` into the profile lookup.

## DEF-005 — Closed and Draft jobs stay public (High)
**Code:** `MyJobs.jsx:78-95` writes `status`. No list or detail page reads it (`companyService.js:18-22`, `Jobs.jsx:48-61`, `JobDetail.jsx`, `JobContext.jsx:131-169`). The modal text (`MyJobs.jsx:464-478`) promises otherwise.
**Steps:** Employer sets a job to Closed (repeat with Draft). Sign out, sign in as seeker, find the job on `/jobs` and apply.
**Expected:** Draft is hidden. Closed refuses applications.
**Actual (predicted):** Both are listed and can be applied to.
**Scenarios:** E2E-008
**Fix:** Filter by status in the data layer and check it again in `applyForJob`.

## DEF-006 — Admin company changes have no effect (High)
**Code:** `CompanyManagement.jsx:49-60, 119-121` writes `companiesOverrides` and `deletedCompanyIds`. Nothing reads either key; `companyService.js:7-13` returns the seed list.
**Steps:** Admin adds a company, edits one and deletes one. Check the table and `/companies`, then reload.
**Expected:** Changes are visible.
**Actual (predicted):** Success messages appear and nothing changes.
**Scenarios:** E2E-012
**Fix:** Merge overrides and deletions in `fetchCompanies`. Convert `locations` to an array on edit too (`:53` does not).

## DEF-007 — Mobile menu has no role links (High)
**Code:** `Navbar.jsx:442-469` shows only the user card and Sign Out when authenticated.
**Steps:** At 375x812, log in as each role and open the menu.
**Expected:** The same destinations as the desktop user menu.
**Actual (predicted):** No Profile, Applied, Saved, Post Job, My Jobs or admin links. Employers and admins must type URLs.
**Scenarios:** E2E-015
**Fix:** Render the role link groups in the mobile menu.

## DEF-008 — File upload not keyboard operable (High)
**Code:** `Profile.jsx:468-473, 630-638, 652-660, 681-689, 704-712`. Inputs are `className="hidden"` inside a `<label>` that sits inside a `<button type="button">` with no handler.
**Steps:** Keyboard only: `/profile` → Files tab → Tab to "Choose Resume File" → press Enter or Space.
**Expected:** The file chooser opens.
**Actual (predicted):** Nothing happens. A resume is required, so a keyboard user cannot complete the profile or apply.
**Scenarios:** E2E-016
**Fix:** Use a button that calls `inputRef.current.click()`, or a focusable visually hidden input.

## DEF-009 — No ownership check on applicants page (High)
**Code:** `JobApplicants.jsx:41-56` loads any `jobId`; `postedBy` is never compared.
**Steps:** Log in as `hr@startup.com`. Open `/job-applicants/1`, or the id of a job posted by `employer@company.com`.
**Expected:** Access denied or not found.
**Actual (predicted):** The page renders for someone else's job. Once DEF-002 is fixed, this would expose applicants' contact details and resumes, so fix both together.
**Scenarios:** E2E-010
**Fix:** Require `job.postedBy === user.userId`, and enforce it server-side when a backend exists.

## DEF-010 — Application status values do not match (Medium)
**Code:** `jobApplicationService.js:23` sets `APPLIED`; `JobApplicants.jsx:222-228, 437-446` expects `Applied`, `In Review` and so on.
**Steps:** After DEF-002 is fixed, open applicants for a new application and click the "Applied" tab.
**Expected:** Count 1, applicant listed, dropdown shows Applied.
**Actual (predicted):** "Applied (0)", empty tab, dropdown value unmatched. The seeker sees raw `APPLIED`.
**Scenarios:** E2E-007
**Fix:** One status enum with separate display labels.

## DEF-011 — `$NaNk` salary (Medium)
**Code:** `AppliedJobs.jsx:248` and `SavedJobs.jsx:206` read `job.salaryMin` / `salaryMax`. Seeded jobs only have `salary.min` / `salary.max` (`mockData.js:743-748`).
**Steps:** Save and apply to a seeded job; open both pages.
**Expected:** The same range as on `/jobs`.
**Actual (predicted):** `$NaNk - $NaNk`.
**Scenarios:** E2E-004, E2E-005
**Fix:** Read `job.salary.*` through one shared formatter.

## DEF-012 — Quick Apply on Saved Jobs is silent (Medium)
**Code:** `SavedJobs.jsx:30-38` does not `await applyForJob`, so `result.success` is `undefined`.
**Steps:** Click Quick Apply on a saved job, once with a complete profile and once without.
**Expected:** A confirmation, then a success message, or an explanation and a link to Profile.
**Actual (predicted):** Applies immediately with no confirmation or message (only the button later changes to "✓ Applied"). With an incomplete profile nothing visible happens.
**Scenarios:** E2E-005
**Fix:** Await the result and reuse the confirmation and notification used on `/jobs`.

## DEF-013 — Name, email and phone edits discarded (Medium)
**Code:** `Profile.jsx:268-274` omits `name`, `email` and `phone`, although they are editable and required.
**Steps:** Change name and phone, Update Profile, leave the page and return.
**Expected:** New values, also in the navbar and to employers.
**Actual (predicted):** "Profile updated successfully!" and the old values come back.
**Scenarios:** E2E-011
**Fix:** Persist them, or make them read-only.

## DEF-014 — Save succeeds but profile still incomplete (Medium)
**Code:** `Profile.jsx:242-256` does not require a picture; `:343-347` and `AuthContext.jsx:208-215` do.
**Steps:** New user fills every starred field, uploads a resume and no picture, and saves.
**Expected:** Either the profile is complete, or the picture is marked required.
**Actual (predicted):** Success message, 90%, apply still disabled. Nothing says the picture is the reason.
**Scenarios:** E2E-001
**Fix:** Use one completeness rule for validation, the progress bar and login.

## DEF-015 — Posted jobs listed twice (Medium)
**Code:** `companyService.js:21-22` already includes `globalPostedJobs`; `JobContext.jsx:337-340` (used at `Jobs.jsx:33-35`) appends them again.
**Steps:** Post one job and search its title on `/jobs`.
**Expected:** One result.
**Actual (predicted):** Two identical cards, an inflated total and a duplicate-key console error.
**Scenarios:** E2E-006
**Fix:** Merge posted jobs in one place only.

## DEF-016 — Applicant count stays 0 (Medium)
**Code:** `JobsDataContext.jsx:104-118` increments in memory only. `MyJobs.jsx:334` reads stored `applicationsCount`, which is never written.
**Steps:** Seeker applies to a posted job; employer opens My Jobs; also reload `/jobs/:id`.
**Expected:** 1 everywhere.
**Actual (predicted):** 0 in My Jobs and after any reload.
**Scenarios:** E2E-006
**Fix:** Derive counts from the stored applications.

## DEF-017 — Filters do not reset pagination (Medium)
**Code:** `Jobs.jsx:84-85, 239-301` and `Companies.jsx:66-67`; `currentPage` is reset only by "Clear All Filters".
**Steps:** Go to page 5 of `/jobs`, then type a search with few matches.
**Expected:** Page 1 of the results.
**Actual (predicted):** No cards and "Showing 81-N of N". With one page of results the pager is hidden. Workaround: Clear All Filters.
**Scenarios:** E2E-013
**Fix:** Reset to page 1 when any filter or sort changes.

## DEF-018 — Experience and category values mismatch (Medium)
**Code:** `PostJob.jsx:35-36` uses `Entry-level`, `Mid-level`, ..., `Other`. Filters use `Entry Level`, ... (`mockData.js:455-460`) and have no `Other`.
**Steps:** Post a job with default "Mid-level"; filter `/jobs` by "Mid Level".
**Expected:** The job is included.
**Actual (predicted):** It is excluded from every experience filter.
**Scenarios:** E2E-006
**Fix:** Share one constants module.

## DEF-019 — Salary currency and period ignored (Medium)
**Code:** `PostJob.jsx:92-98` requires at least 1,000 for any period. `Jobs.jsx:158-160`, `JobDetail.jsx:105-107`, `JobsSection.jsx:47-49` and `CompanyDetail.jsx:56-58` always print `$…k` with no period.
**Steps:** (a) Choose Hour and enter 25–40. (b) Post INR 5,000–8,000 per month.
**Expected:** (a) Accepted. (b) Shown as INR per month.
**Actual (predicted):** (a) Rejected: "at least $1,000". (b) Shown as `$5k - $8k`, which reads as annual US dollars. The min-salary filter and salary sort also compare unlike units.
**Scenarios:** E2E-009
**Fix:** Validate by period, format with currency and period, and normalise for sorting.

## DEF-020 — False success for demo accounts (Medium)
**Code:** `EmployerManagement.jsx:36-57, 132-140` only updates `registeredUsers`.
**Steps:** Admin searches `jobseeker@email.com` → Elevate → assign a company → sign in as that user.
**Expected:** The change applies, or the UI says demo accounts cannot be changed.
**Actual (predicted):** Success messages; the user is still a job seeker.
**Scenarios:** E2E-014
**Fix:** Store overrides for demo users or block the action.

## DEF-021 — Broken "Post a Job" link (Medium)
**Code:** `MyJobs.jsx:240` links to `/employer/post-job`; the route is `/post-job` (`App.jsx:74`).
**Steps:** Employer with no jobs → My Jobs → Post a Job.
**Expected:** The post form.
**Actual (predicted):** Navbar and footer with empty content. Workaround: user menu (desktop only, see DEF-007).
**Scenarios:** E2E-006
**Fix:** Link to `/post-job`.

## DEF-022 — Missing accessible names and dialog behaviour (Medium)
**Code:** No `htmlFor` anywhere in `src/`, so visible labels on Login, Register, Contact, Profile and Post Job are not associated. Unnamed: hamburger and mobile theme button (`Navbar.jsx:403-420, 490-495`), pagination arrows, remove-item and modal close buttons. `ConfirmationModal.jsx` and the other modals have no `role="dialog"`, focus move or focus trap; only `ConfirmationModal` handles Escape. The "Remote Only" checkbox is `sr-only` with no focus style.
**Steps:** Inspect the accessibility tree; complete apply and status-change flows by keyboard.
**Expected:** Every control is named and modals hold focus.
**Actual (predicted):** Unnamed fields and buttons; focus stays behind the modal.
**Scenarios:** E2E-016
**Fix:** Add `id`/`htmlFor`, `aria-label`, and a shared accessible dialog.

## DEF-023 — No 404 page (Low)
**Code:** `App.jsx:38-139` has no `path="*"`.
**Steps:** Open `/does-not-exist`. **Expected:** Not-found page. **Actual:** Empty content between navbar and footer. **Scenarios:** E2E-018. **Fix:** Add a catch-all route.

## DEF-024 — "Job Not Found" flash (Low)
**Code:** `JobDetail.jsx:122-140` ignores `loading`; the fetch is delayed 300 ms.
**Steps:** Open `/jobs/1` directly. **Expected:** Spinner, then job. **Actual:** "Job Not Found", then job. **Scenarios:** E2E-018. **Fix:** Check `loading` first.

## DEF-025 — Company profile missing for posted jobs (Low)
**Code:** `JobDetail.jsx:431-436`; "Tech Solutions Inc." is not in the company list. The sidebar also hard-codes size 1001-5000, founded 2010 and industry = job category (`:413-429`) for every company.
**Steps:** Open a posted job → View Company Profile. **Expected:** A profile, or no link; real company facts. **Actual:** "Company Not Found". **Scenarios:** E2E-006. **Fix:** Show the link and facts only from a matching company record.

## DEF-026 — Dead or misleading controls (Low)
**Code:** Share buttons (`JobDetail.jsx:443-453`); Follow Company, Follow on LinkedIn, Contact HR (`CompanyDetail.jsx:197, 506-511`); Privacy, Terms and Cookie are `<a>` without `href`, so hover only and unreachable by keyboard or touch (`Footer.jsx:144-170`); "Post a Job" and "Browse Candidates" go to `/login` even when logged in (`Footer.jsx:118-133`).
**Steps:** Click each. **Expected:** An action or destination. **Actual:** Nothing, or the login form. **Scenarios:** E2E-018. **Fix:** Implement or remove.

## DEF-027 — Stale posted-jobs badge (Low)
**Code:** `PostJob.jsx:171-178` writes storage directly and bypasses `JobContext.postJob`.
**Steps:** Post a job, open the user menu. **Expected:** Badge equals the My Jobs count. **Actual:** Old number until reload. **Scenarios:** E2E-006. **Fix:** Post through the context.

## DEF-028 — Empty page after closing last message (Low)
**Code:** `ContactMessages.jsx:30-56, 70-77` never clamps `pageNumber`.
**Steps:** With 6 open messages at 5 per page, close the one on page 2. **Expected:** Page 1. **Actual:** "Page 2 of 1", "No contact messages found". **Scenarios:** E2E-017. **Fix:** Clamp to `totalPages - 1`.

## DEF-029 — Case-sensitive duplicate emails (Low)
**Code:** `AuthContext.jsx:180, 250` compare exactly.
**Steps:** Register `JobSeeker@email.com`. **Expected:** "Email already registered". **Actual:** A second account is created. **Scenarios:** E2E-001. **Fix:** Trim and lower-case on register and login.
