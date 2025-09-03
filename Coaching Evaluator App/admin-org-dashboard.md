# Admin Org Dashboard

## reference
- PRD: `1-prd-doc/prd.md`
- User stories: `2-user-stories/user-stories.md`
- User flows index: `3-user-flows/index.md`
- App flow: `4-app-flow/app-flow.md`
- Roles & permissions: `10-roles/roles-permissions.md`

---

## structure context
Output files: `4-app-flow/workflows/admin-org-dashboard.md`  
Template: `4-app-flow/workflows/workflows-template.md`  
Index: `4-app-flow/workflows/index.md`

---

## purpose
Allow admins to monitor sessions and reports across the org, filter lists, and export metadata.

---

## entry points
- Dashboard → Organization view  
- /admin/orgs/:id/dashboard

---

## preconditions
- Roles: Admin or Owner  
- Data: sessions and members in org

---

## steps (high-level)
1) Open org dashboard → references: EP-7, [pg-admin-org-dashboard]  
2) Filter sessions by coach/date/client/status → references: EP-7, [pg-admin-org-dashboard]  
3) Open a session report → references: EP-3, [pg-report-detail]  
4) Export CSV of session metadata → references: EP-7

---

## pages involved
- [pg-admin-org-dashboard] — route: /admin/orgs/:id/dashboard — org activity  
- [pg-report-detail] — route: /reports/:id — report viewing

---

## forms and validation
- Filters: coach (select), date range (valid), client (text), status (enum)

---

## states
- Empty: no sessions yet  
- Success: filtered results  
- Error: export failure

---

## permissions
- Admin/Owner: full org visibility  
- Coach: no access to admin dashboard

---

## notifications and messages
- Export completed → in-app toast  
- Export failed → error toast with retry

---

## errors and fallbacks
- Large result sets → pagination and server-side filtering

---

## analytics
- org_dashboard_viewed; report_viewed_admin; export_performed

---

## open questions
- Max CSV size and columns?

---

## revision
- Owner: Product  
- Last updated: today  
- Status: Draft
