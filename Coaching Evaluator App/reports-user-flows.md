# Reports — User Flows

reference
- PRD: `1-prd-doc/prd.md`
- User stories: `2-user-stories/user-stories.md`

overview
List flow IDs and short names covered for this feature.

- UF-1: Coach reviews the AI coaching report
- UF-2: Share and export a report (PDF or link)

flow: UF-1 Coach reviews the AI coaching report

related
- Epic: EP-3
- Story: EP-3-1

goal
View a completed report with ratings, evidence, strengths, recommendations, and summary.

entry points
- Dashboard → Recent Sessions → Completed session
- Sessions → Session Detail (Complete)

preconditions
- Role requirement: Coach is the author or Admin of org
- System state: Session has status Complete; Report exists

main path
- Step 1: Open Session Detail → system fetches report → S-loading → S-success
- Step 2: Report page shows 12 competencies with levels and quotes
- Step 3: Strengths and recommendations show with goals and practical actions
- Step 4: Summary paragraph visible; wheel slice click deep-links to evidence

decision points
- D1: Missing evidence quote
  - Branch A: Show placeholder and flag for regeneration
  - Branch B: Request re-run (admin) or fall back to transcript excerpt

states
- S-loading: Fetching report
- S-success: Report rendered
- S-error: Report not found or generation error

permissions
- Coaches view own session reports; Admins view all org reports

notifications
- Trigger: report_completed → Audience: author → Channel: email + in-app → Timing: immediate

errors and fallbacks
- Report generation error → show retry; keep transcript visible if available

analytics
- Event: report_viewed — fires on open
- Event: slice_drilled — fires when clicking a competency slice

open questions
- Any redaction needed before sharing outside org?

flow: UF-2 Share and export a report (PDF or link)

related
- Epic: EP-3
- Story: EP-3-2, EP-3-3

goal
Allow users to export a PDF or create a share link with scope and expiration.

entry points
- Report Detail → Share

preconditions
- Role requirement: Coach (own report) or Admin (any org report)
- System state: Report status Complete

main path
- Step 1: Click Share → choose Download PDF or Create Link
- Step 2: For PDF: server renders HTML→PDF; signed URL download; audit log
- Step 3: For Link: set scope (org-internal/public), optional expiration; create link; copy to clipboard

decision points
- D1: Link expired or revoked
  - Branch A: Show expired page with guidance
  - Branch B: Recreate link if permitted

states
- S-loading: Generating PDF; creating link
- S-success: PDF downloaded; link created and copied
- S-error: Render failed; link creation failed

permissions
- Coaches: manage shares for own reports; Admins: any org report; Platform Admin read-only

notifications
- Trigger: share_link_created → Audience: author → Channel: in-app → Timing: immediate

errors and fallbacks
- PDF render failed → retry; offer email delivery on success (later)

analytics
- Event: pdf_exported — fires on successful download
- Event: share_scope_selected; share_link_created — fires on link creation

open questions
- Default link expiration duration?
