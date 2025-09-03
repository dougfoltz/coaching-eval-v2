# Coaching Evaluator — Security Checklist

## structure context
Output file: `12-security-doc/security-checklist.md`  
Template: `12-security-doc/security-checklist-template.md`

---

## reference
- PRD: `1-prd-doc/prd.md`
- User stories: `2-user-stories/user-stories.md`
- User flows index: `3-user-flows/index.md`
- App flow: `4-app-flow/app-flow.md`
- Design spec: `5-design/design-spec-doc.md`
- Data model: `6-data/data-model.md`
- API spec: `7-api/api-spec.md`
- Backend structure: `8-backend/backend-structure.md`
- Frontend guidelines: `9-frontend/frontend-guidelines.md`
- Tech stack: `11-tech-doc/tech-stack.md`
- Roles & permissions: `10-roles/roles-permissions.md`

---

## authentication & authorization
- Auth method: Supabase Auth (email/password, magic link, Google); email verification required  
- Session handling: Supabase JWT; token refresh as per provider  
- Roles: Visitor, Coach, Org Admin, Org Owner, Platform Admin (read-only)  
- Enforcement: RLS per org; endpoint role checks; page-level guards  
- MFA/2FA: later phase; not in MVP

---

## data protection
- TLS for all traffic; HSTS on primary domain  
- Encryption at rest: Postgres and Storage (provider default)  
- Private buckets; access via short-lived signed URLs  
- Sensitive data: transcripts/audio treated as confidential  
- Data retention: audit logs ≥12 months; temporary PDFs ≤24h; delete on request (GDPR)

---

## input validation & sanitization
- Client & server validation with Zod/schemas  
- Prevent injection: parameterized queries; output encoding for report text/evidence  
- File uploads: enforce type/size; reject executables; scan if provider supports  
- Rate-limit public endpoints (share view)

---

## dependencies & pipelines
- Dependabot or Renovate for updates  
- CI: lint, type-check, tests; dependency and image scanning  
- Secrets in provider store; never commit; rotate quarterly

---

## infrastructure & environment
- Principle of least privilege for service keys  
- Separate dev/stage/prod projects; no prod data in dev  
- Lockdown storage bucket policies; signed URL expirations

---

## logging & monitoring
- Structured logs; redact PII and sensitive content  
- Log sensitive actions: upload, download, share, delete, role change  
- Alerts on repeated failures (analysis, PDF), and auth anomalies

---

## incident response
- Playbook: classify, contain, notify, remediate, post-mortem  
- Contacts: owner emails on-call  
- Backups verify restore quarterly

---

## compliance & privacy
- GDPR: account/data deletion on request; export basic profile and session metadata (transcripts as files)  
- Privacy toggle: opt-in only for anonymized analytics  
- No HIPAA/PCI scope in MVP

---

## open questions
- Add re-auth before deleting account?  
- Content scanning for uploaded files (PDF/Doc) needed?

---

## revision
- Owner: Security
- Last updated: today
- Status: Draft
