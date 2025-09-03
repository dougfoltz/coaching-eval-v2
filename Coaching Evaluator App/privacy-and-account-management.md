# Privacy & Account Management

## reference
- PRD: `1-prd-doc/prd.md`
- User stories: `2-user-stories/user-stories.md`
- User flows index: `3-user-flows/index.md`
- App flow: `4-app-flow/app-flow.md`
- Roles & permissions: `10-roles/roles-permissions.md`

---

## structure context
Output files: `4-app-flow/workflows/privacy-and-account-management.md`  
Template: `4-app-flow/workflows/workflows-template.md`  
Index: `4-app-flow/workflows/index.md`

---

## purpose
Allow users to manage profile, password, privacy data sharing, org memberships, and account deletion with guardrails.

---

## entry points
- Settings → Profile  
- Settings → Account → Privacy & Danger Zone

---

## preconditions
- Roles: any authenticated user  
- System: email verified

---

## steps (high-level)
1) Edit profile (name/email) → references: EP-6, [pg-settings-profile]  
2) Change password → references: EP-6, [pg-settings-account]  
3) Toggle data sharing (modal confirm) → references: EP-6, [pg-settings-account]  
4) Delete account with ownership guardrails → references: EP-6, [pg-settings-account]

---

## pages involved
- [pg-settings-profile] — route: /settings/profile — identity  
- [pg-settings-account] — route: /settings/account — security, privacy, danger zone

---

## forms and validation
- Email format checks; uniqueness error handling  
- Password policy; current password confirm  
- Privacy toggle confirmation with audit timestamp

---

## states
- Loading: fetching profile/memberships  
- Success: updated settings  
- Error: email taken; password policy not met; blocked deletion due to org ownership

---

## permissions
- Only the Owner can delete or transfer an org they own  
- Deletion blocked until no owned orgs remain

---

## notifications and messages
- Profile updated; password changed; account delete initiated/completed

---

## errors and fallbacks
- Email already taken → show specific message  
- Password weak → policy hints  
- Delete blocked → link to transfer/delete org

---

## analytics
- profile_updated; password_changed; privacy_toggle_on/off; account_delete_initiated; account_deleted

---

## open questions
- Should we require re-auth for privacy toggle?

---

## revision
- Owner: Product  
- Last updated: today  
- Status: Draft
