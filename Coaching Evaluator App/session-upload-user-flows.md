# Session Upload — User Flows

reference
- PRD: `1-prd-doc/prd.md`
- User stories: `2-user-stories/user-stories.md`

overview
List flow IDs and short names covered for this feature.

- UF-1: Coach uploads a session for evaluation
- UF-2: Multi-org submission guardrail and review

flow: UF-1 Coach uploads a session for evaluation

related
- Epic: EP-1
- Story: EP-1-1, EP-1-2, EP-1-4

goal
Submit a session (metadata + transcript or audio) and queue AI analysis.

entry points
- Dashboard → New Session
- Sessions → New Session

preconditions
- Role requirement: Coach signed in
- System state requirement: belongs to at least one org
- Data requirement: basic metadata ready (title, client, date)

main path
- Step 1: Coach clicks New Session → app loads form → S-loading then S-empty
- Step 2: Coach selects org, fills title/client/date/notes → form validates → S-success (ready)
- Step 3: Coach adds content: upload transcript file or record audio → system stores asset privately → shows preview/filename → S-success
- Step 4: Coach clicks Submit → function enqueues job → status banner shows Received → S-success (Submitted)
- Step 5: Background job starts → status updates to Analyzing → S-loading
- Step 6: Job completes → status moves to Complete (or Failed) → S-success or S-error

decision points
- D1: Unsupported file type or too large
  - Branch A: Show error toast and inline message; block submit
  - Branch B: Replace file and continue
- D2: Missing required metadata
  - Branch A: Show field errors and keep submit disabled
  - Branch B: Fix inputs and proceed

states
- S-loading: Form or job in progress
- S-empty: No asset attached yet
- S-success: Valid input; submitted successfully
- S-error: Upload/parse failure or job failure

permissions
- Coaches can create sessions in any org they belong to
- Admins see all sessions in their org

notifications
- Trigger: session_submitted → Audience: author → Channel: in-app banner → Timing: immediate
- Trigger: report_completed → Audience: author → Channel: email + in-app → Timing: on completion

errors and fallbacks
- Upload fails → retry; show guidance for limits (2MB text, 100MB audio)
- Analysis fails → mark Failed with retry button

analytics
- Event: session_started — fires when form opened
- Event: transcript_method_selected — fires when file vs recording chosen
- Event: session_submitted — fires on submit
- Event: analysis_started — when job enqueued

open questions
- Should post-session reflection live on detail page or create form?

backlog flows
- UF-3: Move session to different org within 15 minutes (admin-approved)
