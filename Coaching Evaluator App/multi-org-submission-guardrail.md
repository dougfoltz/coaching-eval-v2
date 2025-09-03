# Multi-Org Submission Guardrail

## reference
- PRD: `1-prd-doc/prd.md`
- User stories: `2-user-stories/user-stories.md`
- User flows index: `3-user-flows/index.md`
- App flow: `4-app-flow/app-flow.md`
- Roles & permissions: `10-roles/roles-permissions.md`

---

## structure context
Output files: `4-app-flow/workflows/multi-org-submission-guardrail.md`  
Template: `4-app-flow/workflows/workflows-template.md`  
Index: `4-app-flow/workflows/index.md`

---

## purpose
Prevent accidental submission to the wrong organization when a coach belongs to multiple orgs.

---

## entry points
- Dashboard → New Session  
- /sessions/new (org selector visible)

---

## preconditions
- Roles: Coach  
- Data: coach has 2+ org memberships

---

## steps (high-level)
1) Select organization at top of form → references: EP-1, [pg-session-new]  
2) Fill metadata and attach content → references: EP-1, [pg-session-new]  
3) Final review card: confirm org before submit → references: EP-1, [pg-session-new]  
4) Submit → create under selected org → references: EP-1, [pg-session-detail]

---

## pages involved
- [pg-session-new] — route: /sessions/new — org selector + review card

---

## forms and validation
- Require org selection  
- Highlight org badge on submit button

---

## states
- Empty: no org selected  
- Success: org confirmed  
- Error: attempted submit without org → inline error

---

## permissions
- Coach: can only submit to orgs they belong to

---

## notifications and messages
- After submit: banner shows target org; link to "Move session" within 15 minutes (future)

---

## errors and fallbacks
- Wrong org selected → (future) allow move within 15 minutes; otherwise admin can move

---

## analytics
- org_context_changed; session_submitted

---

## open questions
- Should move require admin approval? Time window?

---

## revision
- Owner: Product  
- Last updated: today  
- Status: Draft
