# Coaching Evaluator — Backend Structure

## structure context
Output file: `8-backend/backend-structure.md`  
Template: `8-backend/backend-structure-template.md`

---

## reference
- PRD: `1-prd-doc/prd.md`
- User stories: `2-user-stories/user-stories.md`
- User flows index: `3-user-flows/index.md`
- App flow: `4-app-flow/app-flow.md`
- Design spec: `5-design/design-spec-doc.md`
- Data model: `6-data/data-model.md`
- API spec: `7-api/api-spec.md`

---

## architecture overview
- Style: Modular monolith centered on Supabase (Postgres + Auth + Storage + Edge Functions)  
- Rationale: Small team, modest scale (~100 MAU), rapid iteration, strong RLS  
- Core domains: Auth/Accounts, Orgs/Memberships, Sessions/Assets, Analysis/Reports, Sharing, Invitations, Privacy, Audit  
- Trust boundaries: Public share endpoint vs authenticated app; private storage with signed URLs

---

## services and modules

### Module: API Gateway (Supabase Edge Functions)
- Purpose: Expose REST under `/v1/*` with auth and input validation
- Interfaces: HTTP JSON; publishes audit events
- Owned data: none (DB tables owned by Postgres)
- Dependencies: Postgres, Storage, OpenAI, PostHog, Email provider
- Scaling: low QPS; burst during exports

### Module: Analysis Runner (Edge Function / Queue Worker)
- Purpose: Orchestrate transcription (Whisper) and rubric-based analysis (OpenAI)
- Interfaces: consumes storage webhook `file_uploaded`; updates `reports` and `report_ratings`
- Dependencies: Storage, OpenAI
- Availability: 99.9%; retries on failure; idempotent by `session_id`

### Module: PDF Renderer (Server Function)
- Purpose: Render report HTML→PDF (Playwright/Puppeteer) and return signed URL
- Interfaces: `/v1/reports/:id/pdf`
- Dependencies: Storage, DB

### Module: Email Notifications
- Purpose: Send transactional emails (invite, report ready/failed, role updated, member joined)
- Interfaces: Postmark API

---

## data stores and storage
- Primary DB: Postgres (Supabase), PITR on, daily backups  
- Object storage: Supabase Storage buckets (private); lifecycle: temporary PDF retention  
- Migrations: SQL-based; backward-compatible

---

## messaging and async processing
- Triggers: Storage webhook (asset uploaded) → Analysis Runner  
- Jobs: retry with exponential backoff; dead-letter capture to `audit_logs`

---

## interfaces and gateways
- API under `/v1/*`; RLS and function-level checks  
- Public share: `/v1/public/reports/:token` with token validation  
- Webhooks: inbound storage/auth; outbound events (HTTP POST)

---

## configuration and secrets
- Env vars: OPENAI_API_KEY, EMAIL_PROVIDER_KEY, POSTHOG_KEY  
- Secrets in Supabase config store; rotate quarterly

---

## security
- Auth: Supabase JWT; email verification required  
- AuthZ: RBAC via Membership + RLS policies  
- Data protection: TLS; encryption at rest; signed URLs for files  
- Audit logging for uploads, downloads, shares, role changes  
- Dependency/image scanning in CI

---

## reliability and performance
- Timeouts: OpenAI 60s; PDF 60s; retries x3  
- Circuit breakers on external APIs  
- p95 page load < 2s; analysis throughput ~25 sessions/hour

---

## observability
- Logs: structured JSON with correlation ids  
- Metrics: job durations, failures, queue depth  
- Tracing: basic request ids; expand later  
- Dashboards: job success rate, time to report

---

## environments and deployment
- Envs: dev, stage, prod  
- CI/CD: GitHub Actions → Supabase migrations + Edge Functions deploy  
- Rollout: rolling; rollback via previous function versions  
- Feature flags via config table (optional)

---

## third-party integrations
- OpenAI (analysis, Whisper)  
- Postmark or Resend (email)  
- PostHog (analytics)

---

## non-functional requirements
- Availability: 99.9%  
- Data retention: logs ≥12 months; PDF temp 24h  
- Compliance: GDPR delete; no HIPAA/PCI

---

## diagrams
```mermaid
flowchart LR
  ui[Next.js App] --> edge[Supabase Edge / API]
  edge --> db[(Postgres)]
  edge --> storage[(Supabase Storage)]
  storage -->|file_uploaded| analysis[Analysis Runner]
  analysis --> openai[OpenAI]
  edge --> pdf[PDF Renderer]
  edge --> email[Email Provider]
```

---

## open questions
- Use background queue vs direct function for long PDF renders?  
- Chunk very large audio for Whisper?

---

## revision
- Owner: Backend
- Last updated: today
- Status: Draft
