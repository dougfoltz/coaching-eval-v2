# Admin Org Dashboard — Page Spec

## structure context
Output files: `5-design/pages/page-admin-org-dashboard.md`  
Template: `5-design/pages/page-template.md`  
Index: `5-design/pages/index.md`

---

## reference
- PRD: `1-prd-doc/prd.md`  
- App flow: `4-app-flow/app-flow.md`

---

## overview
Give admins oversight of sessions and reports across the org with filters and export.

## route
/admin/orgs/:id/dashboard

## layout
- Filters bar on top  
- Table with pagination

## sections
- Filters: coach, date range, client, status  
- Sessions table  
- Quick actions: open report, export CSV

## components
- Selects, date range picker, text input  
- Table with sortable columns  
- Buttons: Export CSV

## interaction states
- Loading table  
- Empty state (no sessions)  
- Error toast on export failure

## forms and validation
- Valid date range; coach must belong to org

## ux copy
- Empty: "No sessions yet. Invite coaches or upload your first session."

## accessibility
- Table headers announced; filters labeled  
- Keyboard nav for pagination

## permissions
- Admin/Owner only

## notifications
- Export done toast

## errors and fallbacks
- Large orgs: server-side pagination and search

## analytics
- org_dashboard_viewed; export_performed

## open questions
- Which columns in CSV by default?

## revision
- Owner: Design  
- Last updated: today  
- Status: Draft
