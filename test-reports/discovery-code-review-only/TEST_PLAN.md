# Test Plan — JobPortal UI

## 1. Scope and environment

> **Execution blocked: no browser testing was done.** Both `browser_navigate` and `browser_tabs` failed with:
> `Browser "chrome-for-testing" is not installed; expected executable at ~/Library/Caches/ms-playwright/chromium-1259/...`
> The cache holds Chromium builds 1248 and 1254 only. The test session could not run shell commands or change the MCP configuration.
>
> **To unblock:** `npx @playwright/mcp install-browser chrome-for-testing`, then run the scenarios below.

This document is therefore a plan plus a static review. It is not a test result.

| Item | Value |
|---|---|
| URL | http://localhost:5173 (never loaded, so server availability is unverified) |
| Browser | None available. Planned: Chromium |
| Viewports | Planned: 1440x900 and 375x812, light and dark. None run |
| Date | 2026-12-28 |
| Scope | Whole application: all routes, three roles and logged-out visitor |

**Test accounts**

| Role | Email | Password | userId |
|---|---|---|---|
| Employer | employer@company.com | employer123 | 1 |
| Employer 2 | hr@startup.com | hr123 | 2 |
| Job seeker | jobseeker@email.com | jobseeker123 | 3 |
| Job seeker 2 | candidate@email.com | candidate123 | 4 |
| Admin | admin@portal.com | admin123 | 5 |

**Reset data:** in DevTools run `localStorage.clear()` and reload. Note that the seeded jobs also change on every reload (DEF-001).

**Persisted keys:** `jobPortalUser`, `authToken`, `registeredUsers`, `userProfile_{id}`, `jobApplications_{id}`, `savedJobIds_{id}`, `globalPostedJobs`, `postedJobs_{id}`, `allApplications_{id}`, `globalApplications`, `contactMessages`, `companiesOverrides`, `deletedCompanyIds`, `job-portal-theme`. Read-only fallbacks: `appliedJobs_{id}`, `savedJobs_{id}`.

## 2. Application map

| Route | Allowed | Purpose |
|---|---|---|
| `/` | All | Hero search, featured jobs, top companies, profile banner |
| `/jobs` | All | Search, filter, sort, paginate; save, apply, withdraw |
| `/jobs/:id` | All | Job detail and actions |
| `/companies` | All | Company search and filters |
| `/companies/:id` | All | Company detail (`:id` is a name slug) |
| `/login`, `/register` | All | Sign in; job seeker sign up |
| `/contact` | All | Contact form |
| `/profile` | Seeker | Profile, resume, picture |
| `/applied-jobs` | Seeker | Applications and withdraw |
| `/saved-jobs` | Seeker | Saved jobs |
| `/post-job` | Employer | Create a job |
| `/employer/jobs` | Employer | Own jobs and status |
| `/job-applicants/:jobId` | Employer | Applicants and status |
| `/admin` | Admin | Dashboard (no navbar link) |
| `/admin/companies` | Admin | Company CRUD |
| `/admin/employers` | Admin | Find user, elevate, assign company |
| `/admin/contact-messages` | Admin | Review and close messages |

## 3. Strategy

**Priorities**
1. P1: confirm DEF-001 to DEF-004, then the apply → review → status journey.
2. P2: job status, admin actions, mobile navigation, keyboard access, access control.
3. P3: search edge cases, cosmetic items, dead controls.

**Entry criteria:** app running; Playwright browser installed; storage cleared.
**Exit criteria:** all P1 and P2 scenarios run; every Suspected defect marked Confirmed or rejected; no open Critical or High; each route run for each role.

**Automate first**
1. Session persistence across two reloads (E2E-002). Small and high value.
2. Register → profile → apply → re-login (E2E-001, E2E-003).
3. Post → apply → review → status (E2E-006, E2E-007).
4. Route-guard matrix (§5), table-driven.
5. Data stability after reload (E2E-004).

Fix DEF-001 first, or pin `Math.random` in tests, otherwise assertions on seeded jobs are not repeatable.

**Also run, not tied to a defect:** on every form, empty submit, invalid formats, very long input, whitespace only and double submit; console check on every page; dark mode and 375px horizontal overflow on every page.

## 4. End-to-end scenarios

Expected results describe correct behaviour. **Every scenario is Not run.** Linked defects predict where failures are likely.

### E2E-001 — New seeker registers, completes profile, applies
P1 · Visitor → Seeker · Pre: storage cleared · Data: name "Test Seeker", `seeker@test.dev`, mobile `9876543210`, password `Passw0rd!`, one PDF, one image · Defects: DEF-014, DEF-029 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Submit `/register` empty | A message per required field |
| 2 | Enter whitespace name, 9-digit mobile, mismatched passwords | Each rejected with a specific message |
| 3 | Register with valid data | Redirect to login with success message |
| 4 | Register the same email in capitals | "Email already registered" |
| 5 | Sign in | Profile banner shown; apply asks to complete profile |
| 6 | Save profile with all starred fields and resume, no picture | Either complete, or told a picture is required |
| 7 | Add picture, save | 100%, apply enabled |
| 8 | Apply to a job and confirm | Success; listed once in Applied Jobs; badge 1 |

### E2E-002 — Session persists across reloads
P1 · All roles · Pre: logged out · Defects: DEF-003 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Sign in | User menu shows name and role |
| 2 | Reload | Still signed in; `authToken` present |
| 3 | Reload twice more | Still signed in |
| 4 | Sign out on a protected page, reload | Lands on a public page, stays signed out |
| 5 | Sign in as another role | No data or redirect carried over from the previous user |

### E2E-003 — Profile completion survives logout
P1 · Seeker · Pre: completed profile · Defects: DEF-004 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Sign out, sign in | No profile banner |
| 2 | Open a job | "Apply Now" enabled |
| 3 | Open Profile | Saved values, picture and resume present |

### E2E-004 — Saved job stays the same job
P1 · Seeker · Defects: DEF-001, DEF-011 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Save a job, note title, company, salary | Saved badge 1 |
| 2 | Reload, open Saved Jobs | Same title, company and salary |
| 3 | Open the job | Same details, marked Saved |
| 4 | Unsave, reload | List empty, badge gone |

### E2E-005 — Apply, quick apply, withdraw
P1 · Seeker · Pre: complete profile, two saved jobs · Defects: DEF-001, DEF-011, DEF-012 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Quick Apply from Saved Jobs | Confirmation, then success message |
| 2 | Quick Apply with an incomplete profile (second account) | Explanation and route to Profile |
| 3 | Apply from `/jobs`; double-click confirm | Exactly one application |
| 4 | Open Applied Jobs after reload | Correct jobs, salaries, count 2 |
| 5 | Withdraw, cancel; withdraw, confirm | Cancel keeps it; confirm removes it everywhere |

### E2E-006 — Employer posts, seeker finds and applies
P1 · Employer, Seeker · Data: title "QA Lead E2E", 90000–120000, Mid level · Defects: DEF-002, DEF-015, DEF-016, DEF-018, DEF-021, DEF-025, DEF-027 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | With no jobs, use the empty-state "Post a Job" | Form opens |
| 2 | Submit empty, whitespace only, max below min | Specific errors, nothing saved |
| 3 | Post the job (double-click submit) | One job in My Jobs, badge 1 |
| 4 | As seeker, search the title | One result |
| 5 | Filter by "Mid Level" | Job included |
| 6 | Open it → View Company Profile | Company page, or no link |
| 7 | Apply | Success; count 1 |
| 8 | As employer, open My Jobs | Applicants 1 |

### E2E-007 — Review applicant, change status, seeker sees it
P1 · Employer, Seeker · Pre: E2E-006 · Defects: DEF-002, DEF-010 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Open Applicants | Seeker listed with real name and email; "Applied (1)" |
| 2 | View Profile, View Resume | Profile data and resume shown |
| 3 | Set "Interview" | Success; tab counts update; persists after reload |
| 4 | As seeker, open Applied Jobs | Status "Interview" |
| 5 | Seeker withdraws; employer reloads | Applicant removed, counts 0 |

### E2E-008 — Closed and Draft jobs
P2 · Employer, Seeker · Pre: posted job · Defects: DEF-005 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Set Closed, confirm | Badge Closed, persists |
| 2 | As seeker, open the job | Cannot apply |
| 3 | Set Draft; search as seeker and open the URL | Hidden |
| 4 | Set Active | Visible and applicable |

### E2E-009 — Salary currency and period
P2 · Employer, Seeker · Defects: DEF-019 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Post hourly 25–40 | Accepted |
| 2 | Post INR 5000–8000 monthly | Accepted |
| 3 | View in lists and detail | Correct currency and period |

### E2E-010 — Access control
P2 · All · Defects: DEF-009 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Visitor opens each protected route | Login, then back to the route after sign-in |
| 2 | Each wrong role opens each protected route | Redirect home or access denied |
| 3 | Employer 2 opens Employer 1's applicants page | Denied |
| 4 | Edit `role` in storage, reload | Elevated access refused (see RISK-001) |

### E2E-011 — Profile edits persist
P2 · Seeker · Defects: DEF-013 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Change name, phone, title; save | Success |
| 2 | Leave, return, reload | All new values, navbar name updated |
| 3 | Upload a non-PDF resume and a very large PDF | Clear rejection |

### E2E-012 — Admin manages companies
P2 · Admin, Visitor · Data: "Acme E2E" · Defects: DEF-006 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Add company | In table and on `/companies`, persists after reload |
| 2 | Edit its industry and locations | Updated everywhere; company page renders |
| 3 | Delete it | Removed everywhere |

### E2E-013 — Search and pagination
P2 · Visitor · Defects: DEF-017 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Search from Home by title and location | `/jobs` filtered accordingly |
| 2 | Go to page 5, then narrow the search | Page 1 of results |
| 3 | Search gibberish | Clear empty state, sensible "Showing" text |
| 4 | Clear All Filters; repeat on `/companies` | Full list, page 1 |

### E2E-014 — Admin elevates a user
P2 · Admin, registered user and demo user · Defects: DEF-020 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Search an unknown email | "User not found" |
| 2 | Elevate a registered user, assign a company | Success |
| 3 | Sign in as that user | Employer menu and company shown |
| 4 | Repeat with `jobseeker@email.com` | Works, or clearly refused |

### E2E-015 — Mobile journeys (375x812)
P2 · All · Defects: DEF-007 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Open the menu as each role | All role destinations reachable |
| 2 | Apply; post a job | Completable without horizontal page scroll |
| 3 | Open company tabs, admin tables, modals | Usable and not clipped |

### E2E-016 — Keyboard only and accessible names
P2 · Seeker, Employer · Defects: DEF-008, DEF-022 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Sign in by keyboard | Fields named, focus visible |
| 2 | Upload resume and picture | File chooser opens |
| 3 | Apply and confirm in the modal | Focus moves into the dialog; Escape closes |
| 4 | Change a job status | Same |

### E2E-017 — Contact message reaches admin
P2 · Visitor, Admin · Data: 6 messages · Defects: DEF-028 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Submit empty, bad email, 9-character message | Errors |
| 2 | Submit 6 valid messages, one very long | Success each; no duplicates on double-click |
| 3 | As admin, sort, expand, page at 5 | All present, order correct, layout intact |
| 4 | Close the one on page 2 | Returns to page 1; stays closed after reload |

### E2E-018 — Edge URLs and controls
P3 · Visitor · Defects: DEF-023, DEF-024, DEF-026 · **Result: Not run**

| # | Step | Expected |
|---|---|---|
| 1 | Open `/nope` | Not-found page |
| 2 | Open `/jobs/999999`, `/jobs/abc`, `/companies/nope` | Not-found message |
| 3 | Open `/jobs/1` directly | No false not-found flash |
| 4 | Click share, follow and footer controls | Each does something |
| 5 | Toggle theme, reload, visit every page | Theme persists and text is readable |

## 5. Coverage matrix

**Nothing was tested in a browser.** Each cell is **NT** (not tested: browser not installed). The letter is the behaviour predicted from `App.jsx`, to be verified: **R** renders, **L** redirects to login, **H** redirects home, **B** blank content. All routes were reviewed in source.

| Route | Visitor | Seeker | Employer | Admin |
|---|---|---|---|---|
| `/` | NT R | NT R | NT R | NT R |
| `/jobs` | NT R | NT R | NT R | NT R |
| `/jobs/:id` | NT R | NT R | NT R | NT R |
| `/companies` | NT R | NT R | NT R | NT R |
| `/companies/:id` | NT R | NT R | NT R | NT R |
| `/login` | NT R | NT R | NT R | NT R |
| `/register` | NT R | NT R | NT R | NT R |
| `/contact` | NT R | NT R | NT R | NT R |
| `/profile` | NT L | NT R | NT H | NT H |
| `/applied-jobs` | NT L | NT R | NT H | NT H |
| `/saved-jobs` | NT L | NT R | NT H | NT H |
| `/post-job` | NT L | NT H | NT R | NT H |
| `/employer/jobs` | NT L | NT H | NT R | NT H |
| `/job-applicants/:jobId` | NT L | NT H | NT R | NT H |
| `/admin` | NT L | NT H | NT H | NT R |
| `/admin/companies` | NT L | NT H | NT H | NT R |
| `/admin/employers` | NT L | NT H | NT H | NT R |
| `/admin/contact-messages` | NT L | NT H | NT H | NT R |
| unknown path | NT B | NT B | NT B | NT B |
