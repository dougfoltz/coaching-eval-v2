# Dashboard — Page Spec

## structure context
Output files: `5-design/pages/page-dashboard.md`  
Template: `5-design/pages/page-template.md`  
Index: `5-design/pages/index.md`

---

## reference
- PRD: `1-prd-doc/prd.md`  
- User stories: `2-user-stories/user-stories.md`  
- User flows: `3-user-flows/index.md`  
- App flow: `4-app-flow/app-flow.md`

---

## overview
Provide a snapshot of activity with a competency wheel for a selected recent session and a Recent Sessions list.

## route
/dashboard

## layout
- Two-column on desktop: wheel left, recent sessions right  
- Single column on mobile

## sections
- Header with user/org switcher  
- Competency Overview wheel with session selector  
- Recent Sessions (last five) with statuses  
- New Session primary action

## components
- Select (session selector)  
- Wheel chart (12 slices, color by level)  
- List with status badges  
- Button: New Session

## interaction states
- Loading skeletons for wheel and list  
- Empty state when no completed sessions  
- Error states with retry

## forms and validation
- None beyond simple selectors

## ux copy
- Empty wheel: "No completed sessions yet. Upload your first session."  
- Recent list empty: "No recent sessions"

## accessibility
- Wheel has aria-label per slice with competency and level  
- Keyboard drills into slices; Enter opens report; focus outline visible

## permissions
- Coaches: own sessions/reports  
- Admins: all sessions in org

## notifications
- Banners for submission, report ready/failed

## errors and fallbacks
- Analytics errors do not block UI; silently fail

## analytics
- dashboard_viewed; competency_wheel_viewed; slice_drilled

## open questions
- Should the wheel show numeric labels?

## revision
- Owner: Design  
- Last updated: today  
- Status: Draft
