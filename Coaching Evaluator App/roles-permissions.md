# Coaching Evaluator — Roles & Permissions

## structure context
Output file: `10-roles/roles-permissions.md`  
Template: `10-roles/roles-permissions-template.md`

---

## reference
- PRD: `1-prd-doc/prd.md`
- User stories: `2-user-stories/user-stories.md`
- User flows index: `3-user-flows/index.md`
- App flow: `4-app-flow/app-flow.md`
- Design spec: `5-design/design-spec-doc.md`
- Data model: `6-data/data-model.md`
- API spec: `7-api/api-spec.md`

---

## overview
RBAC with organizational scoping. Roles: Visitor, Coach, Org Admin, Org Owner, Platform Admin (read-only for compliance). RLS ensures members access only their org data. Share links provide token-scoped public access to reports.

---

## roles
- Visitor — not signed in  
- Coach — signed in, member of one or more orgs  
- Org Admin — manages an org’s people, sessions, and settings  
- Org Owner — same as Admin, plus org ownership (transfer/delete)  
- Platform Admin — staff support (read-only, compliance)

---

## objects (MVP)
- Organization, Membership, User Profile, Session, Report, ShareLink, Invitation, Privacy Consent, Audit Log

---

## permissions matrix (summary)
| Object | Visitor | Coach | Org Admin | Org Owner | Platform Admin |
|---|---|---|---|---|---|
| Organization | — | View own orgs | View/Update | View/Update/Delete, Transfer | View |
| Membership | — | View own memberships | View/Add/Update/Remove members | Same as Admin | View |
| User Profile | — | View/Update own | View member profiles in org | Same as Admin | View |
| Session | — | Create; View/Update/Delete own | View/Update/Delete all in org | Same as Admin | View only |
| Report | — | View/export own; create share links | View/export all; manage share links | Same as Admin | View only (audit) |
| ShareLink | — | Create/View/Revoke for own reports | Create/View/Revoke for any org report | Same as Admin | View/Revoke |
| Invitation | — | — | Create/View/Revoke; assign Coach/Admin | Same as Admin | View |
| Privacy Consent | — | Toggle own data sharing | View aggregated states | View aggregated states | View |
| Audit Log | — | View own actions | View org audit log | Same as Admin | View all |

Key rules
- Sessions/Reports: Coach manages own; Admin manages all in org; reports inherit from session.  
- Organizations: Any user can create; creator becomes Owner; only Owner can delete or transfer.  
- Memberships: Coaches can belong to multiple orgs; Admins manage roles within their org (not Owner).  
- Invitations: Sent by Admins; expire after 14 days; role set on acceptance.  
- Privacy: Each user controls their own data sharing; org sees only aggregates.  
- Account deletion: User can delete account if they don’t own an org; otherwise transfer/delete org first.  
- Audit: Log who/what/org/object/timestamp/IP; include downloads and share events with scope.

---

## page-level access (App Flow IDs)
- [pg-dashboard] — authenticated (scoped content)  
- [pg-session-new] — Coach/Admin  
- [pg-session-detail] — Author Coach; Admins in org  
- [pg-report-detail] — Author Coach; Admins in org; Platform Admin read-only  
- [pg-settings-profile] — authenticated user  
- [pg-settings-account] — authenticated user  
- [pg-org-settings] — Admin/Owner; owner-only actions for transfer/delete  
- [pg-admin-org-dashboard] — Admin/Owner  
- [pg-shared-report] — token (public)

---

## api access (selected)
- POST /v1/orgs — Authenticated  
- GET /v1/orgs/:id — Member  
- PATCH /v1/orgs/:id — Admin/Owner  
- DELETE /v1/orgs/:id — Owner  
- Membership management — Admin/Owner  
- Sessions — Coach (own), Admin (any in org)  
- Reports — same as session  
- Share links — owner of report or Admin  
- Invitations — Admin  
- Privacy consent — self  
- Audit logs — Admin/Owner; Platform Admin (read-only)

---

## conditional ui
- Hide admin-only actions for Coaches  
- Read-only banner for Platform Admin  
- Show scope and expiry on shared reports

---

## open questions
- Should Platform Admin access be time-limited or audited with reason codes?  
- Default share link scope/expiry?

---

## revision
- Owner: Security/Platform
- Last updated: today
- Status: Draft
