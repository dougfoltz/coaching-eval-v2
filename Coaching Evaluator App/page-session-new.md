# New Session — Page Spec

## structure context
Output files: `5-design/pages/page-session-new.md`  
Template: `5-design/pages/page-template.md`  
Index: `5-design/pages/index.md`

---

## reference
- PRD: `1-prd-doc/prd.md`  
- User stories: `2-user-stories/user-stories.md`  
- User flows: `3-user-flows/session-upload-user-flows.md`  
- App flow: `4-app-flow/app-flow.md`

---

## overview
Capture metadata and content, then submit for analysis.

## route
/sessions/new

## layout
- Single column form with sections and clear grouping  
- Review card at bottom when user has multiple orgs

## sections
- Organization selector (if multiple)  
- Session metadata: title, client, date, notes  
- Content: upload transcript or record audio  
- Actions: Save Draft, Submit for analysis

## components
- Select (organization)  
- TextInput (title, client)  
- DatePicker  
- TextArea (notes)  
- FileUploader (with type/size constraints)  
- Recorder widget  
- Buttons (secondary: Save Draft; primary: Submit)

## interaction states
- Disabled Submit until required fields valid  
- Upload progress; replace file; validations inline

## forms and validation
- Required: title, date (valid), org  
- File types: .pdf .txt .md .doc .docx ≤2MB; audio .mp3 .wav .m4a ≤100MB  
- Error banners and inline messages

## ux copy
- Helper: "Upload a transcript or record audio. We'll transcribe and analyze it."  
- Error: "File exceeds size limit. Upload a smaller file."

## accessibility
- Labels linked to inputs; error ARIA describedBy  
- Keyboard operable recorder controls

## permissions
- Coach: create own; Admin: view all in org

## notifications
- On submit: banner "Session received. Analysis has started."

## errors and fallbacks
- Upload failure: retry control; keep draft intact  
- Unsupported type: guidance list

## analytics
- session_started; transcript_method_selected; session_submitted

## open questions
- Post-session reflection captured here or on detail page?

## revision
- Owner: Design  
- Last updated: today  
- Status: Draft
