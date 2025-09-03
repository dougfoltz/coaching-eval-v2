# Coaching Evaluator — API Specification

## structure context
Output file: `7-api/api-spec.md`  
Template: `7-api/api-spec-template.md`

---

## reference
- PRD: `1-prd-doc/prd.md`
- User stories: `2-user-stories/user-stories.md`
- User flows index: `3-user-flows/index.md`
- App flow: `4-app-flow/app-flow.md`
- Data model: `6-data/data-model.md`
- Roles & permissions: `10-roles/roles-permissions.md`

---

## overview
JSON REST API, versioned under `/v1`. Private endpoints require Supabase JWT; public share endpoint allows token-based access. Rate limits moderate (MVP). Webhooks used for storage upload triggers and auth signup.

---

## authentication & authorization
- Method: Supabase JWT (Bearer)  
- Token lifecycle: issued at sign-in, refresh via Supabase  
- Scopes: enforced via RLS + per-endpoint role checks  
- Rate limits: soft per-IP limits (documented later)

---

## endpoints

### GET /v1/health
Description: Health check for uptime monitoring.

Response
- 200 OK `{ "status": "ok", "time": "2025-01-01T00:00:00Z" }`

---

### Organizations

POST /v1/orgs
- Description: Create organization (creator becomes Owner)
- Body `{ "name": "Acme Coaching" }`
- 201 `{ "id": "...", "name": "..." }`

GET /v1/orgs/:id
- 200 `{ "id": "...", "name": "...", "owner_user_id": "..." }`

PATCH /v1/orgs/:id
- Body `{ "name": "New Name" }`

DELETE /v1/orgs/:id (Owner only)
- 204

GET /v1/orgs/:id/members
- 200 `[ { "user_id": "...", "role": "coach" } ]`

PATCH /v1/orgs/:id/members/:userId (Admin/Owner)
- Body `{ "role": "admin" }`

DELETE /v1/orgs/:id/members/:userId (Admin/Owner)
- 204

---

### Invitations

POST /v1/orgs/:id/invitations
- Body `{ "email": "user@example.com", "role": "coach" }`
- 201 `{ "id": "...", "expires_at": "..." }`

GET /v1/orgs/:id/invitations
- 200 `[ { "id": "...", "email": "...", "role": "coach", "expires_at": "..." } ]`

POST /v1/invitations/:id/accept
- Body `{ "token": "..." }`
- 200 `{ "membership": { ... } }`

---

### Sessions

POST /v1/sessions
- Body `{ "org_id": "...", "title": "...", "client": "...", "date": "2025-09-01", "notes_pre": "..." }`
- 201 `{ "id": "...", "status": "draft" }`

GET /v1/sessions?org_id=...&author=me
- 200 `[ { "id": "...", "title": "...", "status": "..." } ]`

GET /v1/sessions/:id
- 200 `{ "id": "...", "status": "...", "assets": [ ... ] }`

PATCH /v1/sessions/:id
- Body `{ "title": "...", "notes_post": "..." }`

DELETE /v1/sessions/:id
- 204

POST /v1/sessions/:id/assets (multipart)
- Fields: `file`, `type` (transcript_file|audio)
- 201 `{ "id": "...", "type": "audio", "storage_path": "..." }`

POST /v1/sessions/:id/submit
- Description: Queue analysis job
- 202 `{ "status": "submitted" }`

---

### Reports

GET /v1/sessions/:id/report
- 200 `{ "report_id": "..." }`

GET /v1/reports/:id
- 200 `{ "id": "...", "summary": "...", "ratings": [ { "competency_key": "...", "level": "foundation", "evidence": "..." } ], "strengths": [ ... ], "recommendations": [ ... ] }`

POST /v1/reports/:id/pdf
- Description: Render HTML→PDF; returns signed URL
- 201 `{ "url": "https://...signed" }`

---

### Share Links

POST /v1/reports/:id/share-links
- Body `{ "scope": "org_internal", "expires_at": "2025-12-31T23:59:59Z" }`
- 201 `{ "id": "...", "token": "...", "expires_at": "..." }`

GET /v1/reports/:id/share-links
- 200 `[ { "id": "...", "scope": "org_internal", "expires_at": "..." } ]`

DELETE /v1/share-links/:id
- 204

GET /v1/public/reports/:token
- Description: Public view via token
- 200 `{ "id": "...", "summary": "...", "ratings": [ ... ] }` or 410 expired

---

### Privacy

GET /v1/privacy-consent
- 200 `{ "data_sharing_opt_in": false, "updated_at": "..." }`

PUT /v1/privacy-consent
- Body `{ "data_sharing_opt_in": true }`

---

### Audit Logs (Admin)

GET /v1/audit-logs?org_id=...&limit=50
- 200 `[ { "user_id": "...", "action": "pdf_exported", "object_type": "report", "object_id": "...", "created_at": "..." } ]`

---

## errors
Common error object
```json
{ "error": { "code": "validation_failed", "message": "Invalid email", "field": "email" } }
```
- 400 validation_failed; 401 unauthorized; 403 forbidden; 404 not_found; 409 conflict; 429 rate_limited; 500 internal

---

## events & webhooks
Inbound
- POST /webhooks/storage/file_uploaded — `{ "session_id": "...", "asset_id": "..." }` → triggers transcription/analysis
- POST /webhooks/auth/user_signed_up — `{ "user_id": "..." }` → create profile row

Outbound
- report_completed — `{ "session_id": "...", "report_id": "..." }`
- invite_accepted — `{ "org_id": "...", "user_id": "..." }`

Delivery: HTTP POST; retries with exponential backoff; idempotency keys

---

## versioning & lifecycle
- Current: v1 under `/v1/`
- Breaking changes → introduce `/v2/`; keep old versions for ≥90 days

---

## open questions
- Accept invitation via magic link vs token POST?  
- PDF render timeouts and retry policy

---

## revision
- Owner: API
- Last updated: today
- Status: Draft
