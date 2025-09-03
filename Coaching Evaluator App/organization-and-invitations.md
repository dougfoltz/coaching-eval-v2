# Organization & Invitations

## reference
- PRD: `1-prd-doc/prd.md`
- User stories: `2-user-stories/user-stories.md`
- User flows index: `3-user-flows/index.md`
- App flow: `4-app-flow/app-flow.md`
- Roles & permissions: `10-roles/roles-permissions.md`

---

## structure context
Output files: `4-app-flow/workflows/organization-and-invitations.md`  
Template: `4-app-flow/workflows/workflows-template.md`  
Index: `4-app-flow/workflows/index.md`

---

## purpose
Enable admins and owners to create organizations, invite members, assign roles, and manage membership.

---

## entry points
- Settings → Organization  
- Dashboard → Create organization (first-run)

---

## preconditions
- Roles: Admin or Owner  
- Data: user account  
- System: authenticated

---

## steps (high-level)
1) Create organization (name) → references: EP-4, [pg-org-settings]  
2) Invite users by email with role → references: EP-4, [pg-org-settings]  
3) Manage pending invites → references: EP-4, [pg-org-settings]  
4) Accept invite → membership created → references: EP-4

---

## pages involved
- [pg-org-settings] — route: /orgs/:id — org name, members, invites, roles

---

## forms and validation
- Org name (unique)  
- Invite email (valid format), role selection (Coach/Admin)  
- Invite expires after 14 days

---

## states
- Loading: fetching members/invites  
- Success: org created; invites sent  
- Error: duplicate name; email already in use; invite expired

---

## permissions
- Admin: manage members and invites  
- Owner: same as Admin + transfer/delete organization

---

## notifications and messages
- Invitation sent → email to invitee  
- Invitation accepted → email to admins

---

## errors and fallbacks
- Invite email already in use → show guidance to send to another address  
- Invitation expired → resend option

---

## analytics
- org_created; invite_sent; invite_accepted

---

## open questions
- Should owners be able to downgrade themselves?

---

## revision
- Owner: Product  
- Last updated: today  
- Status: Draft
