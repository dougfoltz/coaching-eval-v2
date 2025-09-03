# Coaching Evaluator — Tech Stack

## structure context
Output file: `11-tech-doc/tech-stack.md`  
Template: `11-tech-doc/tech-stack-template.md`

---

## reference
- PRD: `1-prd-doc/prd.md`
- Frontend guidelines: `9-frontend/frontend-guidelines.md`
- Backend structure: `8-backend/backend-structure.md`
- Data model: `6-data/data-model.md`
- API spec: `7-api/api-spec.md`
- Security checklist: `12-security-doc/security-checklist.md`

---

## languages
- Primary: TypeScript (frontend and functions)  
- Secondary: SQL (Postgres), Bash (scripts)

---

## frontend
- Framework: Next.js (App Router)  
- State: TanStack Query (React Query)  
- Styling: TailwindCSS + tokens  
- Components: Headless UI, custom primitives  
- Forms & validation: React Hook Form + Zod  
- Charts: custom SVG for wheel

---

## backend
- Runtime: Supabase Edge Functions (Deno/TypeScript)  
- Auth: Supabase Auth (email/password, magic link, Google)  
- Storage: Supabase Storage (private buckets)  
- Background: Edge Functions triggered by storage webhooks  
- Email: Postmark  
- Analytics: PostHog

---

## databases & storage
- Postgres (Supabase) with RLS  
- Storage buckets for transcripts, audio, PDFs; signed URLs; lifecycle policies

---

## messaging & queues
- Webhook-triggered functions; optional queue table for retries (MVP)

---

## cloud & infrastructure
- Hosting: Vercel (frontend) + Supabase (backend)  
- DNS/SSL: managed by providers  
- CDN: Vercel CDN

---

## testing & QA
- Unit: Vitest/Jest + Testing Library  
- E2E: Playwright  
- CI: GitHub Actions (lint, test, build, deploy)

---

## observability
- Logs: Supabase + Vercel logs  
- Metrics: PostHog for product; basic function metrics  
- Tracing: minimal (request ids)

---

## ci/cd & developer tools
- GitHub Actions pipelines  
- Package manager: pnpm or npm  
- Lint/format: ESLint + Prettier  
- Docs: Markdown in repo

---

## rationale
- Supabase covers auth, DB, storage, and functions → reduces backend overhead  
- Next.js + Tailwind speeds MVP with accessible defaults  
- PostHog supports funnels and activation goals without heavy setup  
- OpenAI provides mature transcription and analysis APIs

---

## open questions
- Choose Postmark vs Resend (deliverability, pricing, dev experience)  
- Any future need for a dedicated job queue (e.g., QStash, Inngest)?

---

## revision
- Owner: Platform
- Last updated: today
- Status: Draft
