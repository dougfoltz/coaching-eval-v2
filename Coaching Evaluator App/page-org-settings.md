# Organization Settings — Page Spec

## structure context
Output files: `5-design/pages/page-org-settings.md`  
Template: `5-design/pages/page-template.md`  
Index: `5-design/pages/index.md`

---

## reference
- PRD: `1-prd-doc/prd.md`  
- App flow: `4-app-flow/app-flow.md`

---

## overview
Manage org name, members, roles, invitations, and ownership.

## route
/orgs/:id

## layout
- Two-column: members list + invite panel  
- Ownership actions in a separate card

## sections
- Organization name  
- Members list with role badges and actions  
- Invite form (email + role)  
- Ownership: transfer/delete (owner only)

## components
- TextInput (org name)  
- Table/List (members)  
- Select (role)  
- Button: Invite  
- Danger buttons: Transfer, Delete

## interaction states
- Loading members/invites  
- Success toasts  
- Error banners for duplicates

## forms and validation
- Unique name check  
- Invite: valid email; role required; expiry noted

## ux copy
- Invite success: "Invitation sent to [email]. Expires in 14 days."

## accessibility
- Role controls labeled; action buttons have aria-labels

## permissions
- Admin/Owner; only Owner can transfer/delete

## notifications
- Invite sent emails; member joined emails

## errors and fallbacks
- Duplicate org name; invite email already used; expired invite

## analytics
- org_created; invite_sent; invite_accepted

## open questions
- Allow CSV bulk invites later?

## revision
- Owner: Design  
- Last updated: today  
- Status: Draft
