# GRIDWATCH GH – Test & Evidence Checklist

Run these tests using a real PostgreSQL database and the deployed/local application. Record the date, environment, result and screenshot or short screen recording for each test. Never mark a test passed without performing it.

| ID | Requirement | Test procedure | Expected result | Result/evidence |
|---|---|---|---|---|
| T01 | Registration | Register a new user with name, email, password, area and backup setup. | Account is created; duplicate email is rejected; password is not stored as plain text. | To be completed |
| T02 | Login/logout | Sign in with valid credentials, then sign out. Try an incorrect password. | Valid login succeeds; invalid login is rejected; signed-out session no longer accesses protected endpoints. | To be completed |
| T03 | Profile | Change neighbourhood and backup setup, save, then refresh/sign in again. | Updated details persist in PostgreSQL and appear in the profile. | To be completed |
| T04 | Report creation | Submit Power On, Outage and Low Voltage reports while signed in. | Each report is stored with its author and server timestamp. Guest submission is blocked. | To be completed |
| T05 | Feed filters | Search an area, choose a status and test each recency option. | Only matching reports are shown; newest reports appear first. | To be completed |
| T06 | Confirmations | Confirm a report; attempt to confirm it again with the same account; test with another account. | First confirmation is counted once; duplicate confirmation is not added; another account can confirm. | To be completed |
| T07 | Tips | Search tips and filter by Safety, Energy saving and Backup power. | Matching advisories are displayed. | To be completed |
| T08 | Bookmarks | Sign in, bookmark a tip, refresh, then toggle it off. | Bookmark state persists for the account and can be removed. | To be completed |
| T09 | Area summary | Set a profile neighbourhood that has reports and view the overview. | Seven-day counts/status summary is shown for that neighbourhood. | To be completed |
| T10 | Admin protection | Try to open admin functions as a normal user and call admin API routes without an admin token. | Server returns an authorization error; normal user cannot moderate. | To be completed |
| T11 | Moderation | As admin, verify a report and remove a test/spam report. | Verification state updates; removed report disappears from feed. | To be completed |
| T12 | Advisory management | As admin, publish a tip, then edit it from the tips page. | New and edited advisory is saved and visible to users. | To be completed |
| T13 | Admin metrics | Compare dashboard totals with database/report data. | Total reports, registered users and active outage areas are consistent. | To be completed |
| T14 | Deployment/API | Open the deployed frontend and `/api/health`; test account and report flows. | Frontend reaches deployed API; health check reports database connected; no CORS/network errors. | To be completed |

## Evidence to capture
- Registration form and successful account/profile screen (hide personal data).
- Report form, feed results and filter behavior.
- Confirmation count before/after confirmation.
- Tips topic filter and bookmarked state.
- Admin dashboard and verified/removed test report.
- Published/edited advisory.
- `/api/health` response and deployed frontend URL.

Use test data only. Do not include real passwords, JWTs, database credentials or private user information in screenshots or the public repository.
