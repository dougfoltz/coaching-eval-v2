# Coaching Evaluator — Frontend Guidelines

## structure context
Output file: `9-frontend/frontend-guidelines.md`  
Template: `9-frontend/frontend-guidelines-template.md`

---

## reference
- Design spec: `5-design/design-spec-doc.md`
- Page specs index: `5-design/pages/index.md`
- App flow: `4-app-flow/app-flow.md`
- API spec: `7-api/api-spec.md`
- Data model: `6-data/data-model.md`
- Security checklist: `12-security-doc/security-checklist.md`

---

## tech stack
- Framework: Next.js (App Router) + React  
- Language: TypeScript (strict: on)  
- Build: Next.js (Vercel)  
- Styling: TailwindCSS + design tokens  
- State/data: TanStack Query (React Query) + optimistic updates  
- Forms: React Hook Form + Zod  
- Charts: custom SVG for competency wheel

---

## project structure
/app — routes and layouts  
/components — shared UI  
/features — feature slices (session, report, org)  
/lib — utilities (auth, fetcher, analytics)  
/styles — globals and tokens  
/services — API clients and query keys  
/tests — unit and e2e helpers

Naming  
- Components: PascalCase  
- Hooks: useThing.ts  
- Files: kebab-case.ts/tsx

---

## routing & layouts
- Public: /auth/*, /share/:token  
- Private: /dashboard, /sessions/*, /reports/*, /settings/*, /orgs/*, /admin/*  
- Layout persists header with org switcher; guard routes by auth

---

## components & patterns
- Inputs, Buttons, Modals from headless primitives + Tailwind  
- Tables: responsive → stacked cards on mobile  
- Wheel: accessible slices with aria-labels and keyboard activation

---

## data fetching
- API client wraps fetch with auth header and error mapping  
- Query keys grouped by entity (`['sessions', id]`)  
- Cache invalidation on mutations; optimistic for small edits

---

## forms & validation
- React Hook Form + Zod schemas  
- Inline errors; disabled submit until valid  
- File upload with type/size pre-checks

---

## accessibility
- WCAG 2.1 AA  
- Focus outlines visible; skip-to-content  
- Semantic landmarks; aria-live for status banners  
- Keyboard-only paths for uploads and dialogs

---

## performance
- p95 route TTFB < 500ms (cached auth)  
- Code-split per route; lazy-load heavy components (PDF preview)  
- Use next/image for logos/icons where useful

---

## analytics
- PostHog: track events per PRD (dashboard_viewed, session_submitted, report_viewed, pdf_exported, share_link_created, privacy_toggle_on/off)  
- Respect privacy opt-in; do not send PII content

---

## errors & loading UX
- Consistent skeletons and spinners  
- Toasts for recoverable errors; inline messages for validation  
- Global error boundary for 500s

---

## testing & quality
- Unit: Vitest/Jest + Testing Library  
- E2E: Playwright (critical flows: auth, upload, report view, share)  
- Lint: ESLint; Format: Prettier; CI: GitHub Actions

---

## security considerations
- Never embed signed URLs in HTML; fetch at click-time  
- Sanitize and escape all rendered text (quotes, evidence)  
- Strict CSP (no inline scripts); use next/script with nonce  
- Validate file inputs client-side before upload

---

## i18n
- English only for MVP; prepare for expansion (t function wrappers)

---

## open questions
- Wheel color mapping details; print styles for reports

---

## revision
- Owner: Frontend
- Last updated: today
- Status: Draft
