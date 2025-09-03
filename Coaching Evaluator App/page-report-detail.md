# Report Detail — Page Spec

## structure context
Output files: `5-design/pages/page-report-detail.md`  
Template: `5-design/pages/page-template.md`  
Index: `5-design/pages/index.md`

---

## reference
- PRD: `1-prd-doc/prd.md`  
- User stories: `2-user-stories/user-stories.md`  
- User flows: `3-user-flows/reports-user-flows.md`  
- App flow: `4-app-flow/app-flow.md`

---

## overview
Display AI-generated evaluation with 12 competencies, evidence quotes, strengths, recommendations, and summary. Provide export/share actions.

## route
/reports/:id

## layout
- Two-column: ratings grid left; actions and summary right (stack on mobile)

## sections
- Ratings (12 competencies with level label and color)  
- Evidence quotes (expand/collapse per competency)  
- Top strengths (3)  
- Development recommendations (3) with goal and practical action  
- Summary paragraph  
- Share/export actions

## components
- Badge for levels (Not applicable / Not demonstrated / Foundation / Development / Transformative)  
- Accordion for evidence  
- Buttons: Download PDF, Create share link

## interaction states
- Loading states for sections  
- Disabled export while generating PDF  
- Link created toast and copy-to-clipboard

## forms and validation
- Share dialog: scope (org-internal/public), optional expiration date

## ux copy
- Section titles: "Ratings", "Evidence", "Strengths", "Recommendations", "Summary"  
- Share helper: "Links can expire and be revoked at any time."

## accessibility
- ARIA labels for accordion; semantic sections; button labels describe actions  
- Focus management after opening share dialog

## permissions
- Coach: own reports  
- Admin: any org report  
- Platform Admin: read-only (compliance)

## notifications
- Report ready banner; share link created confirmation

## errors and fallbacks
- PDF render failed → retry option  
- Missing evidence quote → placeholder

## analytics
- report_viewed; pdf_exported; share_link_created

## open questions
- Should we permit printing the page directly with print CSS?

## revision
- Owner: Design  
- Last updated: today  
- Status: Draft
