# Profile Settings — Page Spec

## structure context
Output files: `5-design/pages/page-settings-profile.md`  
Template: `5-design/pages/page-template.md`  
Index: `5-design/pages/index.md`

---

## reference
- PRD: `1-prd-doc/prd.md`  
- App flow: `4-app-flow/app-flow.md`

---

## overview
Edit display name and email address.

## route
/settings/profile

## layout
- Single-column form  
- Card with actions at bottom

## sections
- Profile form (name, email)

## components
- TextInput (name, email)  
- Button: Save

## interaction states
- Disabled Save until changes  
- Success toast  
- Error banner (email taken)

## forms and validation
- Name required  
- Email valid format; uniqueness server check

## ux copy
- Title: "Profile"  
- Helper: "This information appears on shared reports when applicable."

## accessibility
- Labels, error descriptions, focus order

## permissions
- Self only

## notifications
- On save: "Profile updated"

## errors and fallbacks
- Email taken → "That email is already in use"

## analytics
- profile_updated

## open questions
- Show org memberships here or only on Account?

## revision
- Owner: Design  
- Last updated: today  
- Status: Draft
