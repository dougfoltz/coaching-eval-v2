# Upload & Analysis

## reference
- PRD: `1-prd-doc/prd.md`
- User stories: `2-user-stories/user-stories.md`
- User flows index: `3-user-flows/index.md`
- App flow: `4-app-flow/app-flow.md`
- Roles & permissions: `10-roles/roles-permissions.md`

---

## structure context
Output files: `4-app-flow/workflows/upload-and-analysis.md`  
Template: `4-app-flow/workflows/workflows-template.md`  
Index: `4-app-flow/workflows/index.md`

---

## purpose
Enable a coach to submit a session (metadata + content) and obtain a completed AI report.

---

## entry points
- Dashboard → New Session
- Sessions → New Session

---

## preconditions
- Roles: Coach (author) or Admin (org-wide)
- Data: organization membership; session metadata
- System: authenticated; email verified

---

## steps (high-level)
1) Create session (metadata) → references: UF-1, [pg-session-new]  
2) Attach content (file or recording) → references: UF-1, [pg-session-new]  
3) Submit for analysis (queue job) → references: UF-1, [pg-session-detail]  
4) View status (Analyzing → Complete/Failed) → references: UF-1, [pg-session-detail]  
5) Open report when complete → references: UF-1, [pg-report-detail]

---

## pages involved
- [pg-session-new] — route: /sessions/new — create & attach content  
- [pg-session-detail] — route: /sessions/:id — status & actions  
- [pg-report-detail] — route: /reports/:id — report viewing/export

---

## forms and validation
- Form: Session metadata — fields: title (required), client, date (required), notes — rules: required fields must be valid before submit  
- Upload: transcript types (.pdf .txt .md .doc .docx ≤2MB) or audio (.mp3 .wav .m4a ≤100MB) — rules: validate type/size; retries on failure

---

## states
- Loading: form load, upload progress, analysis in progress  
- Empty: no asset yet  
- Success: submitted; report complete  
- Error: upload/parse/analysis failed

---

## permissions
- Coach: create/view/update/delete own sessions; view own reports  
- Admin: view/update/delete all sessions and reports in org  
- Owner: same as Admin; can manage org

---

## notifications and messages
- Session submitted → in-app banner (author)  
- Report completed → email + in-app (author)  
- Report failed → email + in-app (author)

---

## errors and fallbacks
- Unsupported file → block submit with guidance  
- Upload failure → show retry  
- Analysis failure → Failed state with Retry

---

## analytics
- session_started; session_submitted; analysis_started; report_completed; report_failed  
- Linked metric: North-star (upload → viewed → downloaded)

---

## open questions
- Post-session reflection on create vs detail?

---

## revision
- Owner: Product  
- Last updated: today  
- Status: Draft
