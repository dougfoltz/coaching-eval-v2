# Report Consumption & Sharing

## reference
- PRD: `1-prd-doc/prd.md`
- User stories: `2-user-stories/user-stories.md`
- User flows index: `3-user-flows/index.md`
- App flow: `4-app-flow/app-flow.md`
- Roles & permissions: `10-roles/roles-permissions.md`

---

## structure context
Output files: `4-app-flow/workflows/report-consumption-and-sharing.md`  
Template: `4-app-flow/workflows/workflows-template.md`  
Index: `4-app-flow/workflows/index.md`

---

## purpose
Help coaches and admins read reports, export PDFs, and share securely within or beyond the organization.

---

## entry points
- Dashboard → Recent Sessions → Completed  
- Session Detail → View report  
- Report Detail → Share

---

## preconditions
- Roles: Coach (author) or Admin (org-wide)  
- Data: Report exists with status Complete  
- System: authenticated (except share link viewers)

---

## steps (high-level)
1) Open completed report → references: UF-1, [pg-report-detail]  
2) Review ratings, evidence, strengths, recommendations, summary → references: UF-1, [pg-report-detail]  
3) Export as PDF or create share link → references: UF-2, [pg-report-detail]  
4) Optional: manage/revoke share links → references: UF-2, [pg-report-detail]

---

## pages involved
- [pg-report-detail] — route: /reports/:id — report viewing/export  
- [pg-shared-report] — route: /share/:token — external scoped view

---

## forms and validation
- Share dialog: scope (org-internal/public), optional expiration; validation for dates and scope combination

---

## states
- Loading: report fetch; PDF render; link creation  
- Success: report visible; PDF downloaded; link created  
- Error: fetch/render/link failure

---

## permissions
- Coach: own reports; manage own share links  
- Admin: any org report and links  
- Platform Admin: read-only for compliance

---

## notifications and messages
- Report ready → email + in-app  
- Share link created → in-app confirmation  
- Link expired → expired page guidance

---

## errors and fallbacks
- Missing evidence quote → placeholder; allow regeneration later  
- PDF render failed → retry; download later via email (future)

---

## analytics
- report_viewed; pdf_exported; share_scope_selected; share_link_created  
- Linked metric: North-star (viewed, exported)

---

## open questions
- Default expiration for public links?

---

## revision
- Owner: Product  
- Last updated: today  
- Status: Draft
