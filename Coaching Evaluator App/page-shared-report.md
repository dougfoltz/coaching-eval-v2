# Shared Report — Page Spec

## structure context
Output files: `5-design/pages/page-shared-report.md`  
Template: `5-design/pages/page-template.md`  
Index: `5-design/pages/index.md`

---

## reference
- PRD: `1-prd-doc/prd.md`  
- App flow: `4-app-flow/app-flow.md`

---

## overview
Public, scoped view of a shared report (token-based) honoring expiration and revoke.

## route
/share/:token

## layout
- Single column; limited chrome; clear header showing scope

## sections
- Report content (read-only): ratings, evidence, strengths, recommendations, summary  
- Expiration banner if near expiry

## components
- Badge: scope  
- Alert: expired/revoked

## interaction states
- Loading  
- Success  
- Expired/revoked

## forms and validation
- None

## ux copy
- Expired: "This link has expired. Contact the author for a new link."

## accessibility
- Same semantics as Report Detail; ensure headings and regions

## permissions
- Link-based access only; no auth required

## notifications
- None

## errors and fallbacks
- Invalid token → show revoked  
- Network error → retry

## analytics
- share_link_viewed (if tracked)

## open questions
- Should we mask certain fields for public scope?

## revision
- Owner: Design  
- Last updated: today  
- Status: Draft
