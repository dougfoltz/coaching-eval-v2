# Coaching Evaluator — Content Style Guide

## structure context
Output file: `13-style-doc/content-style.md`  
Template: `13-style-doc/content-style-template.md`

---

## reference
- PRD: `1-prd-doc/prd.md`
- Design spec: `5-design/design-spec-doc.md`
- User flows: `3-user-flows/index.md`
- Frontend guidelines: `9-frontend/frontend-guidelines.md`
- Security checklist: `12-security-doc/security-checklist.md`

---

## voice & tone
- Overall tone: professional, encouraging, privacy-forward  
- Voice traits: clear, concise, supportive, trustworthy  
- Adjustments:  
  - Success: celebratory but calm ("Report ready")  
  - Error: empathetic and actionable ("We couldn’t process your file. Try a smaller file or another format.")  
  - Neutral: direct and minimal

---

## grammar & mechanics
- Sentence case for headings and buttons  
- Oxford comma; contractions allowed  
- Numerals: use digits for 10+; dates in ISO or "Sep 2, 2025"  
- Timezones: show local time; include UTC in logs where relevant

---

## terminology & naming
- Use "Session", "Report", "Organization", "Coach", "Admin", "Owner" consistently  
- Use "Submit for analysis" (not "Send" or "Upload only")  
- Levels: "Not applicable", "Not demonstrated", "Foundation", "Development", "Transformative"

---

## patterns for messages
### errors
- Pattern: brief cause + action  
- Example: "File exceeds 2 MB limit. Upload a smaller file or paste text."

### empty states
- Pattern: context + next step  
- Example: "No completed sessions yet. Upload a session to see your competency wheel."

### success
- Pattern: confirm + next action  
- Example: "Session received. We’ve started analysis."

### loading
- Pattern: action + reassurance  
- Example: "Analyzing your session… This may take a few minutes."

---

## notifications
- Levels: success, info, warning, error  
- Email subject style: imperative, concise ("Your report is ready")  
- In-app banners: short, dismissible; do not block actions

---

## accessibility & inclusivity
- Plain language; avoid jargon  
- Gender-neutral and person-first phrasing  
- Avoid idioms; be culturally neutral  
- Provide descriptive alt text and labels

---

## internationalization
- English only MVP; avoid hard-coded date/time words in copy  
- Prepare strings for extraction (later)

---

## examples
Before → After  
- "Upload successful" → "Session received. We’ve started analysis."  
- "Error occurred" → "We couldn’t process your file. Try again with a smaller file."  
- "Share created" → "Share link created. It expires on Sep 30."

---

## open questions
- PDF footer copy (privacy and attribution)  
- Public share page disclaimer text

---

## revision
- Owner: Content
- Last updated: today
- Status: Draft
