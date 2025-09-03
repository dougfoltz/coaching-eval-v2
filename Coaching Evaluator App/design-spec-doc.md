# Coaching Evaluator — Design Spec

## structure context
Output file: `5-design/design-spec-doc.md`  
Template: `5-design/design-spec-template.md`  
Page-level specs: `5-design/pages/page-[slug].md`  
Page template: `5-design/pages/page-template.md`

---

## reference
- PRD: `1-prd-doc/prd.md`  
- User stories: `2-user-stories/user-stories.md`  
- User flows index: `3-user-flows/index.md`  
- App flow: `4-app-flow/app-flow.md`  
- Workflows index: `4-app-flow/workflows/index.md`  
- Roles and permissions: `10-roles/roles-permissions.md`

---

## overview
Coaching Evaluator helps coaches upload sessions and receive rubric-based AI feedback. The design emphasizes clarity, trust, and privacy, with a clean, neutral UI and a single royal-blue accent. Accessibility targets WCAG 2.1 AA.

Constraints and priorities:  
- Privacy-forward messaging and scoped sharing  
- Clear status and progress feedback  
- Minimal, accessible forms and components  
- Desktop-first, responsive to tablet and mobile

---

## screens
- [pg-auth-login] — Login / Sign-up — route: /auth/login  
- [pg-dashboard] — Dashboard — route: /dashboard  
- [pg-session-new] — New Session — route: /sessions/new  
- [pg-session-detail] — Session Detail — route: /sessions/:id  
- [pg-report-detail] — Report Detail — route: /reports/:id  
- [pg-settings-profile] — Profile Settings — route: /settings/profile  
- [pg-settings-account] — Account Settings — route: /settings/account  
- [pg-org-settings] — Organization Settings — route: /orgs/:id  
- [pg-admin-org-dashboard] — Admin Org Dashboard — route: /admin/orgs/:id/dashboard  
- [pg-shared-report] — Shared Report — route: /share/:token

---

## global styles
### color
- Surface: white; Background alt: #F7F7F8  
- Text: near-black (#111)  
- Accent: royal blue (#2B6FF0)  
- Success: #14B8A6; Warning: #F59E0B; Error: #EF4444  
- Contrast: maintain AA (4.5:1) minimum for text

### typography
- Font: Inter (fallback: system-ui)  
- Scale: 32/24/20/16/14/12; weights 600/500/400  
- Line height: 1.4 body; 1.2 headings

### spacing
- 4/8/12/16/24/32/48  
- Containers: max-width 1200px; 24px gutters

### elevation and shadows
- Subtle shadows for cards and modals; focus rings instead of heavy shadows

### iconography
- Lucide or Heroicons; 16/20/24 sizes; consistent stroke

### motion
- 150–250ms; ease-out for entrances; prefers-reduced-motion honored

---

## responsive behavior
- Breakpoints: 640, 768, 1024, 1280  
- Navigation collapses to header menu on <768px  
- Tables become stacked cards on small screens

---

## component library
- Base components: Headless UI + Tailwind primitives  
- Forms: React Hook Form + Zod validation  
- Charts: lightweight SVG for the wheel (custom)

---

## page links
- [pg-auth-login] → `5-design/pages/page-auth-login.md`  
- [pg-dashboard] → `5-design/pages/page-dashboard.md`  
- [pg-session-new] → `5-design/pages/page-session-new.md`  
- [pg-session-detail] → `5-design/pages/page-session-detail.md`  
- [pg-report-detail] → `5-design/pages/page-report-detail.md`  
- [pg-settings-profile] → `5-design/pages/page-settings-profile.md`  
- [pg-settings-account] → `5-design/pages/page-settings-account.md`  
- [pg-org-settings] → `5-design/pages/page-org-settings.md`  
- [pg-admin-org-dashboard] → `5-design/pages/page-admin-org-dashboard.md`  
- [pg-shared-report] → `5-design/pages/page-shared-report.md`

---

## analytics
- Map events per page to PRD metrics (see page specs)  
- Ensure PostHog captures page view + key interactions

---

## open questions
- Wheel color mapping by competency level; legend and color-blind safe palette  
- PDF footer content and branding lockups  
- Default share link expiration