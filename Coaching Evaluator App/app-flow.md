# Coaching Evaluator — App Flow

## structure context
Output file: `4-app-flow/app-flow.md`  
Template: `4-app-flow/app-flow-template.md`  
Workflows: `4-app-flow/workflows/[workflow-slug].md`  
Index: `4-app-flow/workflows/index.md`

---

## reference
- PRD: `1-prd-doc/prd.md`  
- User stories: `2-user-stories/user-stories.md`  
- User flows index: `3-user-flows/index.md`  
- Roles & permissions: `10-roles/roles-permissions.md`

---

## overview
This App Flow defines the sitemap, routes, and page specs for Coaching Evaluator. It maps user flows and journeys into screens with clear entry/exit conditions and states.

---

## sitemap
- /auth/login — [pg-auth-login] — Login / Sign-up
- /dashboard — [pg-dashboard] — Home hub with wheel and recent sessions
- /sessions/new — [pg-session-new] — New Session form
- /sessions/:id — [pg-session-detail] — Session detail and status
- /reports/:id — [pg-report-detail] — Report detail, export/share
- /settings/profile — [pg-settings-profile] — Profile settings
- /settings/account — [pg-settings-account] — Password, privacy, danger zone
- /orgs/:id — [pg-org-settings] — Organization settings (members, invites, roles)
- /admin/orgs/:id/dashboard — [pg-admin-org-dashboard] — Org admin activity and exports
- /share/:token — [pg-shared-report] — Public share link view (if enabled)

---

## key user journeys
1. Upload a session for evaluation  
   - Step 1: /dashboard → click New Session → /sessions/new  
   - Step 2: fill metadata and attach transcript/audio → submit  
   - Step 3: view status on /sessions/:id → Analyzing → Complete

2. Review AI coaching report  
   - Step 1: /sessions/:id → open report → /reports/:id  
   - Step 2: read ratings, evidence, strengths, recommendations, summary  
   - Step 3: download PDF or create share link

3. Create org and invite coaches  
   - Step 1: /orgs/:id → invite by email with role  
   - Step 2: track pending invites; members update on acceptance

4. Multi-org submission guardrail  
   - Step 1: /sessions/new → select org  
   - Step 2: final review card confirms org before submit

5. Admin reviews team activity and reports  
   - Step 1: /admin/orgs/:id/dashboard → filter sessions and reports  
   - Step 2: open report; export CSV or PDF

6. Manage privacy and account  
   - Step 1: /settings/account → toggle data sharing; change password  
   - Step 2: delete account with ownership guardrails

7. Share and export report  
   - Step 1: /reports/:id → Share → Download PDF or Create link  
   - Step 2: confirm scope and expiration; copy link

---

## page specifications

### [pg-dashboard]
- Route: /dashboard  
- Purpose: quick overview and entry into core tasks  
- Entry points: login redirect; app nav  
- Exit conditions: navigate to New Session, Session Detail, or Report  
- Sections and components:  
  - [comp-header] — top bar with user/org switcher  
  - [comp-competency-wheel] — wheel with session selector  
  - [comp-recent-sessions] — last five with status  
- States: loading, empty (no sessions), success, error

### [pg-session-new]
- Route: /sessions/new  
- Purpose: capture metadata and content to submit analysis  
- Entry points: dashboard button  
- Exit conditions: session created → /sessions/:id  
- Sections and components:  
  - [form-session-metadata] — title, client, date, notes, org select  
  - [uploader-transcript] — accepts .pdf .txt .md .doc .docx (≤2MB)  
  - [recorder-audio] — records .mp3/.wav/.m4a (≤100MB)  
  - [btn-submit] — queues analysis  
- Validation: required fields; file types and sizes  
- States: loading, empty, success, error

### [pg-session-detail]
- Route: /sessions/:id  
- Purpose: show metadata and analysis status  
- Entry points: after creation; from dashboard  
- Exit conditions: open report when Complete  
- Sections and components: status banner; metadata; assets list; actions (retry on fail)  
- States: Draft, Submitted, Analyzing, Complete, Failed

### [pg-report-detail]
- Route: /reports/:id  
- Purpose: consume the report and export/share  
- Entry points: from session detail or dashboard wheel  
- Exit conditions: download PDF or create share link  
- Sections and components: ratings grid; evidence; strengths; recommendations; summary; Share actions  
- States: loading, success, error (not found)

### [pg-settings-profile]
- Route: /settings/profile  
- Purpose: manage display name and email  
- States: loading, success, error

### [pg-settings-account]
- Route: /settings/account  
- Purpose: password, privacy toggle, memberships, delete account  
- States: loading, success, error; guardrails on delete

### [pg-org-settings]
- Route: /orgs/:id  
- Purpose: manage org name, members, roles, invites, ownership  
- States: loading, success, error

### [pg-admin-org-dashboard]
- Route: /admin/orgs/:id/dashboard  
- Purpose: org-wide sessions/reports view with filters, exports  
- States: loading, empty, success, error

### [pg-shared-report]
- Route: /share/:token  
- Purpose: external view for shared report within scope/expiration  
- States: loading, expired, revoked, success

---

## global states and transitions
- Auth: unauthenticated → authenticated → session expired  
- Data: fetching → loaded → stale → failed  
- Navigation: persist org selection across pages; return intents

---

## notifications and system messages
- Session submitted → author → in-app banner → immediate  
- Report completed → author → email + in-app → immediate  
- Report failed → author → email + in-app → immediate  
- Invitation sent/accepted → invitee/admin → email → immediate  
- Role updated → affected user → email → immediate

---

## permission gates
- Dashboard: all authenticated users; content scoped by org membership  
- Session pages: author + org Admins  
- Reports: author + org Admins (Platform Admin read-only)  
- Org settings: Admin/Owner; delete/transfer restricted to Owner  
- Admin dashboard: Admin/Owner only

---

## edge cases and error handling
- No sessions yet → dashboard empty state prompts New Session  
- Unsupported upload type/size → validation error with help text  
- Analysis failed → retry with preserved context  
- Invalid share link → expired/revoked page with guidance

---

## analytics and success signals
- Upload → report_completed → report_viewed → pdf_exported (activation funnel)  
- Org created → invites sent → invites accepted (org setup)  
- First 7 days: account_created → session_submitted → report_viewed

---

## open questions
- Default scope and expiration for share links?  
- Wheel color mapping for accessibility beyond AA?  
- Preferred font (Inter vs Open Sans) and final accent token?
