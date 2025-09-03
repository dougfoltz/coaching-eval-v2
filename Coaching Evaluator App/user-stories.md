# Coaching Evaluator user stories

## structure context
Output file: `2-user-stories/user-stories.md`  
Template: `2-user-stories/user-stories-template.md`

There is one global User Stories file per project.  
This template defines the required sections and ensures consistency across all User Stories.

---

## reference
- PRD file: `1-prd-doc/prd.md`  
- Roles and permissions: `10-roles/roles-permissions.md`

---

## epics overview
Brief list of epics with a one-line goal and primary roles.

- Epic: EP-1 Session Upload & Management — goal: enable coaches to submit sessions for AI evaluation — primary roles: Coach, Admin
- Epic: EP-2 AI Analysis & Report Generation — goal: turn transcripts/audio into rubric-based reports — primary roles: Coach, Admin, Platform Admin
- Epic: EP-3 Report Viewing, Export & Sharing — goal: help users consume and share insights — primary roles: Coach, Admin
- Epic: EP-4 Organizations & Memberships — goal: create and manage orgs, members, and roles — primary roles: Admin, Owner, Coach
- Epic: EP-5 Dashboard & Competency Wheel — goal: provide at-a-glance competency overview — primary roles: Coach, Admin
- Epic: EP-6 Settings & Privacy — goal: manage identity, security, and data sharing — primary roles: User (Coach/Admin/Owner)
- Epic: EP-7 Admin Org Dashboard & Reporting — goal: oversee org activity and export data — primary roles: Admin, Owner
- Epic: EP-8 Notifications & Communications — goal: keep users informed about key events — primary roles: Coach, Admin

---

## naming
- Epic ID format: EP-[number] (example: EP-1)  
- Story ID format: EP-[number]-[number] (example: EP-1-1)

---

## epic: [EP-1] Session Upload & Management

### goal
Enable coaches to create sessions, attach transcripts or audio, and submit for analysis with clear status feedback.

### primary roles
Coach (author), Admin (org-wide visibility)

### related features from prd
Session uploads; supported file types; recorder; fields; sorting; statuses; validations.

### non-goals
Analytics trends over time; multi-session synthesis.

### stories

#### story: [EP-1-1] Create a new session (form)

**user story**  
As a Coach, I want to create a session with metadata so that I can submit it for AI analysis.

**acceptance criteria**  
- [ ] Given I am signed in and belong to an org, when I click New Session, then I can select the org and fill title, client, date, pre-session notes.
- [ ] UI behavior: disable Submit until required fields are valid; show validation for missing/invalid inputs.
- [ ] Data behavior: create session record in Draft with selected org and author.
- [ ] Permissions: Coach creates own sessions; Admins can see all sessions in their org.
- [ ] Empty and error states: show errors for unsupported file types, missing required fields.
- [ ] Performance threshold: form interactions feel instant (<100ms local), submit <2s.
- [ ] Accessibility: form fields labeled, keyboard navigable, ARIA for errors.

**priority**  
High

**dependencies**  
Auth, Orgs/Memberships, Sessions table

**data touched**  
Session(title, date, client, notes, org_id, author_id, status)

**edge cases**  
Multiple org memberships; wrong org selected; late date entry

**analytics**  
Event: session_started when form opened

**definition of done**  
- [ ] All acceptance criteria pass  
- [ ] Tests in place  
- [ ] Tracking implemented

**open questions**  
- Post-session reflection captured on detail page or creation form?

---

#### story: [EP-1-2] Upload transcript file

**user story**  
As a Coach, I want to upload a transcript file so that AI can analyze my session.

**acceptance criteria**  
- [ ] Given a Draft session, when I upload a file of type .pdf, .txt, .md, .doc, or .docx ≤2MB, then the file is stored privately and parsed to text.
- [ ] UI behavior: show file name, type, size; allow remove/replace.
- [ ] Data behavior: link asset to session; store parsed text.
- [ ] Permissions: only author and org Admins can view asset; signed URLs for access.
- [ ] Empty and error states: show unsupported type, too large, upload failures with retry.
- [ ] Performance threshold: upload progress, parse within 10s for typical files.
- [ ] Accessibility: file input accessible; announce errors to screen readers.

**priority**  
High

**dependencies**  
Supabase Storage, parsing service

**data touched**  
SessionAssets(type, path, size); Session.transcript_text

**edge cases**  
Empty PDF; scanned PDFs without text; malformed docx

**analytics**  
Event: session_submitted (when submitted); transcript_method_selected=file

**definition of done**  
- [ ] Criteria pass; tests; tracking

**open questions**  
- Limit PDF parsing to text-only MVP?

---

#### story: [EP-1-3] Record audio in app

**user story**  
As a Coach, I want to record audio directly so that I can capture a session without external tools.

**acceptance criteria**  
- [ ] Given media permissions granted, when I click Record, then audio recording starts with visible timer and stop action.
- [ ] Data behavior: save audio file (.mp3/.wav/.m4a) ≤100MB to private storage and link to session.
- [ ] Empty and error states: deny mic permission; recording interrupted; file too large.
- [ ] Performance threshold: recording UI responsive; save within 10s of stop.

**priority**  
Medium

**dependencies**  
Browser MediaRecorder, Storage

**data touched**  
SessionAssets(type=audio)

**edge cases**  
Network drop during save; mobile backgrounding

**analytics**  
Event: transcript_method_selected=recording

**definition of done**  
- [ ] Criteria pass; tests; tracking

**open questions**  
- MVP desktop only or mobile too?

---

#### story: [EP-1-4] Submit session for analysis

**user story**  
As a Coach, I want to submit my session so that the AI can generate a report.

**acceptance criteria**  
- [ ] Given a Draft session with content, when I click Submit, then status changes to Submitted and an analysis job is queued.
- [ ] UI behavior: status banner changes to Received → Analyzing.
- [ ] Data behavior: enqueue job; log analysis_started.
- [ ] Permissions: author and Admins can submit; prevent duplicate submissions.
- [ ] Error states: show failure with retry if queueing fails.

**priority**  
High

**dependencies**  
Supabase Function/webhook; OpenAI services

**data touched**  
Session.status, Job queue

**edge cases**  
Partial transcript; no asset present

**analytics**  
Events: session_submitted, analysis_started

**definition of done**  
- [ ] Criteria pass; tests; tracking

**open questions**  
- Max queue wait time messaging?

---

## epic: [EP-2] AI Analysis & Report Generation

### goal
Turn transcripts/audio into rubric-based evaluation with evidence, strengths, recommendations, and summary.

### primary roles
Coach, Admin, Platform Admin (read-only)

### related features from prd
Rubric, decision rules, error handling, retry, report content.

### non-goals
Multi-session synthesis; coach-to-coach comparison.

### stories

#### story: [EP-2-1] Transcribe audio to text

**user story**  
As a System, I want to transcribe uploaded audio so that analysis can use text input.

**acceptance criteria**  
- [ ] Given an audio asset, when job starts, then create transcript text with Whisper.
- [ ] Error states: large files; transcription timeout; partial outputs handled gracefully.

**priority**  
High

**dependencies**  
Whisper API; Storage

**data touched**  
Session.transcript_text; Assets

**analytics**  
Event: analysis_started (with method=audio)

---

#### story: [EP-2-2] Analyze transcript with rubric

**user story**  
As a System, I want to apply the 12-competency rubric so that the report is consistent and actionable.

**acceptance criteria**  
- [ ] Use rubric decision rules; choose lowest fully-met level; allowed labels only.
- [ ] Provide one evidence quote per non-N/A rating; "No clear opportunity" for N/A.
- [ ] Include top 3 strengths and top 3 development recommendations with goal and practical action.
- [ ] Include a one-paragraph summary.
- [ ] Handle partial transcripts; missing quotes → fallback or mark incomplete.

**priority**  
High

**dependencies**  
OpenAI text models

**data touched**  
Report, ReportRatings

**analytics**  
Event: report_completed (on success); failure path logs

---

#### story: [EP-2-3] Handle analysis failures and retries

**user story**  
As a Coach, I want clear failure messages and a retry so that I can recover from transient issues.

**acceptance criteria**  
- [ ] Status transitions to Failed with explanation; Retry button available.
- [ ] Email + in-app banner for failure.
- [ ] Audit log records failure.

**priority**  
Medium

**dependencies**  
Functions; Email

**data touched**  
Session.status; AuditLog

**analytics**  
Event: report_failed; retry_clicked

---

## epic: [EP-3] Report Viewing, Export & Sharing

### goal
Help users consume reports, export to PDF, and optionally share via scoped links.

### primary roles
Coach, Admin

### related features from prd
Report detail, PDF generation, share links with expiration and revoke.

### non-goals
External annotations or comments; multi-report compare.

### stories

#### story: [EP-3-1] View report detail

**user story**  
As a Coach, I want to view a completed report so that I can understand my strengths and growth priorities.

**acceptance criteria**  
- [ ] Show 12 competency ratings with allowed labels and evidence quotes.
- [ ] Show top 3 strengths and top 3 recommendations (goal + practical action) and the summary.
- [ ] Slice click from wheel deep-links to evidence.

**priority**  
High

**dependencies**  
Reports data

**data touched**  
Read Report and ReportRatings

**analytics**  
Event: report_viewed

---

#### story: [EP-3-2] Download report as PDF

**user story**  
As a Coach, I want to download a PDF so that I can save or share the report.

**acceptance criteria**  
- [ ] Server renders HTML→PDF with Playwright/Puppeteer.
- [ ] Store temporarily; download via signed URL; log export.

**priority**  
High

**dependencies**  
PDF service; Storage

**analytics**  
Event: pdf_exported

---

#### story: [EP-3-3] Create and manage share links

**user story**  
As a Coach, I want to create a share link so that others can view my report securely.

**acceptance criteria**  
- [ ] Choose scope (org-internal, public link) and optional expiration.
- [ ] Revoke link; audit log records actions.
- [ ] Public view honors expiration and revoke.

**priority**  
Medium

**dependencies**  
ShareLink table; signed routes

**analytics**  
Events: share_link_created; share_scope_selected

---

## epic: [EP-4] Organizations & Memberships

### goal
Allow creation and management of organizations, members, and roles.

### primary roles
Admin, Owner, Coach (member)

### related features from prd
Org create; invitations; role management; guardrails for deletion/ownership.

### non-goals
Billing plans; SCIM/SSO.

### stories

#### story: [EP-4-1] Create organization

**user story**  
As an Admin/Owner, I want to create an org so that I can invite coaches.

**acceptance criteria**  
- [ ] Provide org name; creator becomes Owner; duplicate names handled.
- [ ] Show org on dashboard; navigate to org settings.

**priority**  
High

**dependencies**  
Auth; Orgs table

**analytics**  
Event: org_created

---

#### story: [EP-4-2] Invite user by email with role

**user story**  
As an Admin, I want to invite users so that they can join with Coach or Admin role.

**acceptance criteria**  
- [ ] Enter email and role; send invite; expires in 14 days; track pending invites.
- [ ] Acceptance creates membership with selected role.

**priority**  
High

**dependencies**  
Invitations; Email

**analytics**  
Events: invite_sent; invite_accepted

---

#### story: [EP-4-3] Transfer or delete organization (owner)

**user story**  
As an Owner, I want to transfer or delete the org so that control remains clear.

**acceptance criteria**  
- [ ] Only Owner can transfer or delete; deletion requires confirmation and empties memberships.

**priority**  
Medium

**dependencies**  
Ownership checks

**analytics**  
Event: org_transferred; org_deleted

---

## epic: [EP-5] Dashboard & Competency Wheel

### goal
Provide at-a-glance view of competency distribution for a selected session and recent activity.

### primary roles
Coach, Admin

### related features from prd
Competency Overview wheel; Recent Sessions list.

### non-goals
Trends over time; cross-session aggregates.

### stories

#### story: [EP-5-1] View competency wheel

**user story**  
As a Coach, I want to view a 12-part wheel so that I can grasp my distribution of levels at a glance.

**acceptance criteria**  
- [ ] Select a recent session; wheel displays 12 slices colored by level.
- [ ] Clicking a slice deep-links to report evidence.
- [ ] Empty state prompts upload when no completed sessions.

**priority**  
High

**analytics**  
Events: competency_wheel_viewed; slice_drilled

---

#### story: [EP-5-2] Recent Sessions list

**user story**  
As a Coach, I want to see the last five sessions with status so that I can track progress.

**acceptance criteria**  
- [ ] List last five sessions with Received/Analyzing/Complete/Failed.

**priority**  
High

**analytics**  
Event: dashboard_viewed

---

## epic: [EP-6] Settings & Privacy

### goal
Let users manage identity, password, data sharing, memberships, and account deletion with guardrails.

### primary roles
User (Coach/Admin/Owner)

### related features from prd
Profile; Account; Privacy toggle; Danger Zone.

### stories

#### story: [EP-6-1] Edit profile

**user story**  
As a User, I want to edit my display name and email so that my profile stays current.

**acceptance criteria**  
- [ ] Update display name/email; handle email-taken errors.

**priority**  
Medium

---

#### story: [EP-6-2] Change password

**user story**  
As a User, I want to change my password so that I can keep my account secure.

**acceptance criteria**  
- [ ] Enforce password policy; success banner; audit log.

**priority**  
High

---

#### story: [EP-6-3] Toggle data sharing (privacy)

**user story**  
As a User, I want to control anonymized data sharing so that my privacy preferences are honored.

**acceptance criteria**  
- [ ] Toggle on/off with explanatory modal; store consent with timestamp history; analytics logs without content.

**priority**  
High

---

#### story: [EP-6-4] Delete account with org ownership guardrails

**user story**  
As a User, I want to delete my account so that my data can be removed when I no longer use the app.

**acceptance criteria**  
- [ ] If user owns an org, require transfer/deletion first; confirm with password; delete only when no owned orgs remain.

**priority**  
Medium

---

## epic: [EP-7] Admin Org Dashboard & Reporting

### goal
Give admins visibility into org sessions and reports and export capabilities.

### primary roles
Admin, Owner

### related features from prd
Org dashboard; filters; exports.

### stories

#### story: [EP-7-1] View org sessions table with filters

**user story**  
As an Admin, I want to filter sessions by coach, client, date, and status so that I can find items quickly.

**acceptance criteria**  
- [ ] Table with filters and pagination; search by title/client.

**priority**  
Medium

---

#### story: [EP-7-2] Export session metadata to CSV

**user story**  
As an Admin, I want to export a CSV so that I can review activity offline.

**acceptance criteria**  
- [ ] Export selected filters into CSV; audit log export.

**priority**  
Low

---

## epic: [EP-8] Notifications & Communications

### goal
Inform users about key lifecycle events via email and in-app banners.

### primary roles
Coach, Admin

### related features from prd
Templates; triggers; channels.

### stories

#### story: [EP-8-1] Invitation email

**user story**  
As an Admin, I want invitees to receive an email so that they can join our org.

**acceptance criteria**  
- [ ] Send template with role and accept link; track delivery failures.

**priority**  
High

---

#### story: [EP-8-2] Report completed notification

**user story**  
As a Coach, I want to be notified when my report is ready so that I can review it promptly.

**acceptance criteria**  
- [ ] Send email + in-app banner with link to report.

**priority**  
High

---

## backlog
Stories that are out of scope for the first release but worth tracking.

- EP-5-x: Trends over time and cross-session insights
- EP-3-x: Public comments or annotations on reports
- EP-4-x: SCIM/SSO enterprise integrations
- EP-8-x: Push notifications and SMS channels
