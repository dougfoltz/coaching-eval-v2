# Coaching Evaluator – PRD

## structure context
Output file: `1-prd-doc/prd.md`  
Template: `1-prd-doc/prd-template.md`

There is one global PRD per project.  
This template defines the required sections and ensures consistency across all PRDs.

---

## 🧭 Overview
Coaching Evaluator is a web app that helps coaches elevate their craft by turning real coaching sessions into structured, expert‑style feedback. Coaches upload a transcript or audio, and the system analyzes the session against a 12‑competency rubric to produce a clear report with ratings, evidence quotes, strengths, and development recommendations. Organizations can invite coaches, review reports, and manage access with role‑based permissions.

---

## Problem Statement
Developing competency as a coach requires both training and timely expert feedback. Individual coaches often lack access to experts, and experts lack time to review sessions at scale. Organizations need a consistent, ethical, and private way to evaluate coaching sessions and provide developmental guidance across many coaches.

Why now: High‑quality AI transcription and analysis enable scalable, rubric‑based evaluation, meeting privacy and accessibility expectations for small teams and organizations.

---

## Objectives & Success Metrics
- Deliver reliable, rubric‑based AI reports from uploaded coaching sessions
- Provide coaches with clear strengths and targeted growth recommendations
- Enable organizations to manage members, view reports, and ensure privacy controls
- Keep MVP focused on core value (single‑session analysis and report export/share)

**Success Metrics**
- North star: Percentage of uploaded coaching sessions that result in a completed report which the coach views and downloads
- 70%+ of uploaded sessions reach “report viewed”
- Organizations onboard 2–3 coaches within 60 days
- Coaches upload at least one session per month in early cohorts

---

## Target Audience / Roles
- Visitor – not signed in; can only access public share links if enabled
- Coach – signed in, member of one or more organizations; uploads sessions and views own reports
- Org Admin – manages org people, sessions, and settings; views all reports in org
- Org Owner – same as Org Admin plus org ownership (transfer or delete)
- Platform Admin – staff support account (read‑only, compliance)

---

## Key Features & Functionality
- Session upload and capture
  - Record in‑app or upload transcript files (.pdf, .txt, .md, .doc, .docx); audio (.mp3, .wav, .m4a)
  - Session fields: date, client, session title, pre‑session notes, post‑session reflection, organization
  - Sort sessions by title, date, client, organization
- AI analysis and report generation
  - Transcription via Whisper; rubric‑based analysis via OpenAI
  - 12‑competency evaluation with standardized levels and evidence quotes
  - Top 3 strengths, top 3 development recommendations (goal + practical action), summary
- Reports and exports
  - View report detail; download as PDF; create and revoke share links (optional expiration)
- Dashboard
  - Competency Overview wheel (color by level, 12 slices, deep link to evidence)
  - Recent Sessions (last five, with status)
- Settings
  - Profile (display name, email)
  - Account (change password, privacy data sharing toggle, org memberships)
  - Organizations (create org, invite members by email with role; role management; transfer/delete for owners)
  - Danger Zone: delete account with ownership guardrails
- Notifications & communications
  - Email via Postmark; in‑app banners for key events
- Analytics & audit
  - Product analytics with PostHog; comprehensive audit logging of sensitive actions

---

## Scope
**In Scope**
- Authentication: email/password, magic link; Google sign‑in
- Organizations and memberships (Coach, Admin, Owner); invites and role management
- Session uploads: transcript files and audio recording; in‑app recorder (basic)
- AI analysis workflow (transcribe → analyze → create report)
- Report viewing, PDF export, and share links
- Coach dashboard (competency wheel, recent sessions)
- Admin org dashboard (sessions/reports visibility, basic exports)
- Settings (profile, account, privacy toggle, memberships, danger zone)
- Analytics events and audit logging

**Out of Scope (MVP)**
- Trends in coaching competency over time
- Feedback based on multiple sessions
- Pre‑session questionnaires for coaching clients
- Summary of previous sessions for upcoming prep
- Billing and payments
- SMS and push notifications

---

## Requirements
**Functional Requirements**
- Authentication & Accounts
  - Users can sign up/sign in via email/password, magic link, and Google OAuth
  - Require email verification before app access
  - Users can edit display name and email; change password; delete account (only when not owning an org)
- Organizations & Memberships
  - Any user can create an organization; creator becomes Owner
  - Admins can invite users by email with Coach or Admin role; invitations expire after 14 days
  - Owners can transfer or delete the org; Admins can manage members (not Owner role)
  - Coaches can belong to multiple orgs; select org context when uploading a session
- Sessions
  - Create, view, update, delete own sessions (Coach); Admins manage all sessions in their org
  - Fields: title, date, client, pre‑session notes, post‑session reflection, author, org
  - Assets: transcript text/file; audio; stored in private storage buckets
  - Status: draft → submitted → analyzing → complete | failed
  - Sorting: by title, date, client, organization
  - Validation: supported file types; size limits (2 MB text, 100 MB audio); missing fields; wrong org
- AI Analysis & Reports
  - On asset upload/submission, backend function triggers transcription (if audio) and analysis
  - Analysis must follow the Coaching Competency Rubric (12 competencies; standardized levels)
  - Decision rules: choose lowest fully‑met level; include evidence quote for each non‑N/A rating; use only allowed labels
  - Report content: per‑competency ratings + evidence, top 3 strengths, top 3 recommendations (title, goal, practical action), one‑paragraph summary
  - Errors: handle partial transcripts; missing evidence; analysis failures → fail status + notifications
- Reports, Export & Share
  - Report detail page with ratings, evidence, strengths, recommendations, summary
  - Download PDF (server‑side HTML→PDF via Playwright/Puppeteer; stored temporarily; signed URL)
  - Create share links with scope (org‑internal, link‑based), optional expiration; revoke support
  - Permissions: Coaches access own reports; Admins access all org reports; Platform Admin read‑only
- Dashboard & Visualization
  - Competency Overview wheel for selected recent session (12 slices; color by level; slice links to evidence)
  - Recent Sessions (last 5) with status banners (Received → Analyzing → Complete/Failed)
- Settings & Privacy
  - Profile: display name, email
  - Account: password change, privacy data sharing toggle, org memberships, Danger Zone (delete account with guardrails)
  - Privacy: user‑level opt‑in controls anonymized data sharing; org sees only aggregates
- Notifications & Communications
  - Emails (Invitation, Report ready, Report failed, Role updated, Member joined)
  - In‑app banners for session submitted, report ready/failed, share link actions
- Analytics & Audit
  - PostHog events: onboarding (account_created, org_created, invite_sent, invite_accepted), session funnel (session_started, session_submitted, analysis_started, report_completed, report_viewed, pdf_exported, share_link_created), engagement (dashboard_viewed, competency_wheel_viewed, slice_drilled), privacy/account events (privacy_toggle_on/off, account_deleted)
  - Audit log records sensitive actions with who, org, object, timestamp, IP; retain ≥12 months

**Non‑Functional Requirements**
- Performance & Scale: ~100 MAU target; process ~25 sessions/hour peak; audio up to 100 MB, text up to 2 MB
- Availability: 99.9% uptime for web app and analysis API
- Security: RLS on all org‑scoped data; private storage with signed URLs; HTTPS/TLS; encryption at rest (Postgres/Supabase defaults)
- Compliance: GDPR deletion (user and data on request); SOC2/HIPAA not required for MVP
- Accessibility: WCAG 2.1 AA basics (contrast, keyboard, ARIA); English only
- Reliability: idempotent analysis triggers; retries and failure capture; clear status messages
- Branding: neutral white/gray/black with royal‑blue accent; Google Fonts (Inter/Open Sans)

---

## Dependencies & Constraints
- Supabase (Auth, Postgres, Storage, Functions) for backend, RLS, and webhooks
- Next.js (React) on Vercel; TailwindCSS for styling
- OpenAI Whisper for transcription; OpenAI for text analysis aligned to rubric
- Playwright or Puppeteer for HTML→PDF export
- Postmark for transactional email
- PostHog for analytics; GA4 optional for traffic
- No SMS or push in MVP; no billing/payments
- File size constraints: transcripts ≤2 MB; audio ≤100 MB

---

## Assumptions
- Supabase covers auth, database, storage, and serverless functions without an additional backend
- OpenAI services are reliable and cost‑effective for projected volume
- Coaches will upload real sessions when privacy and control are emphasized
- Product analytics needs are met by PostHog alone

---

## Risks
- AI quality risk: reports may feel inaccurate or unfair → set expectations and emphasize developmental use
- File size risk: long audio may exceed limits → chunking or enforced limits
- Security risk: transcripts/audio are sensitive → strict private storage and signed URL access
- Scope risk: adding non‑MVP features could delay launch → enforce scope boundaries
- Adoption risk: hesitation to upload recordings → highlight privacy controls and share‑link scoping

---

## Timeline / Milestones
- Weeks 1–2: Finalize requirements, data model, designs (wireframes, style guide)
- Weeks 3–6: Build core flows — auth, orgs, memberships, session upload/storage
- Weeks 7–10: Integrate AI analysis, generate reports, add PDF export and share links
- Weeks 11–12: Build dashboards (coach + admin), competency wheel, notifications
- Weeks 13–14: QA, bug fixes, polish, prepare hosted environment
- Week 15: Private beta with a handful of coaches and one org
- Week 16: MVP launch

---

## Open Questions
- Any required legal/brand footer elements for PDFs and share pages?
- Preferred Google Font (Inter vs Open Sans) and final accent color token
- Competency wheel color mapping per level; any accessibility contrast constraints beyond AA?
- Share link default scope and expiration durations
- Any additional consent copy or messaging to reinforce privacy and developmental framing?

