# Session Detail — Page Spec

## structure context
Output files: `5-design/pages/page-session-detail.md`  
Template: `5-design/pages/page-template.md`  
Index: `5-design/pages/index.md`

---

## reference
- PRD: `1-prd-doc/prd.md`  
- User flows: `3-user-flows/session-upload-user-flows.md`  
- App flow: `4-app-flow/app-flow.md`

---

## overview
Show session metadata and analysis status; provide link to report when complete.

## route
/sessions/:id

## layout
- Header with title, client, date  
- Status banner  
- Metadata and assets panels  
- Actions panel (retry on fail)

## sections
- Status: Draft / Submitted / Analyzing / Complete / Failed  
- Metadata fields  
- Assets list (transcript/audio)

## components
- Badge for status  
- Key/value list  
- Links to report when Complete

## interaction states
- Loading skeletons  
- Error banner on fetch failure

## forms and validation
- Metadata edits allowed only in Draft

## ux copy
- Status: "Analyzing… This can take a few minutes."  
- Failed: "We couldn't process this session. Try again."

## accessibility
- Live region for status updates  
- Labels for attachments and actions

## permissions
- Author Coach: full view/update (Draft)  
- Admin: view/update all in org

## notifications
- On Complete/Failed: in-app banner

## errors and fallbacks
- Missing asset → show guidance to upload

## analytics
- None beyond page view

## open questions
- Should we allow editing post-session reflection here?

## revision
- Owner: Design  
- Last updated: today  
- Status: Draft
