# Account Settings — Page Spec

## structure context
Output files: `5-design/pages/page-settings-account.md`  
Template: `5-design/pages/page-template.md`  
Index: `5-design/pages/index.md`

---

## reference
- PRD: `1-prd-doc/prd.md`  
- App flow: `4-app-flow/app-flow.md`

---

## overview
Change password, toggle privacy data sharing, view org memberships, and delete account (with guardrails).

## route
/settings/account

## layout
- Sections with dividers  
- Danger Zone panel at bottom

## sections
- Change password  
- Privacy: Data Sharing toggle with modal  
- Memberships: org list with roles  
- Danger Zone: Delete account

## components
- Password inputs (current, new, confirm)  
- Toggle switch (data sharing)  
- List (memberships)  
- Button: Delete account

## interaction states
- Disabled actions during submit  
- Confirmation modal for delete

## forms and validation
- Password policy; confirm matches  
- Delete requires password and ownership checks

## ux copy
- Privacy modal: "We use anonymized insights only if you opt in."

## accessibility
- Keyboard operable toggles  
- Confirm dialogs focus trap and labels

## permissions
- Only the user; delete blocked if owns an org

## notifications
- Password changed; privacy toggled; account delete initiated/completed

## errors and fallbacks
- Weak password; policy hints  
- Delete blocked with explanation

## analytics
- password_changed; privacy_toggle_on/off; account_delete_initiated; account_deleted

## open questions
- Require re-auth for privacy toggle?

## revision
- Owner: Design  
- Last updated: today  
- Status: Draft
