# Login / Sign-up — Page Spec

## structure context
Output files: `5-design/pages/page-auth-login.md`  
Template: `5-design/pages/page-template.md`  
Index: `5-design/pages/index.md`

---

## reference
- PRD: `1-prd-doc/prd.md`  
- User stories: `2-user-stories/user-stories.md`  
- App flow: `4-app-flow/app-flow.md`

---

## overview
Allow users to sign in or sign up with email/password or magic link; Google OAuth option.

## route
/auth/login

## layout
- Centered card (max 480px), vertical stack, clear headings  
- Responsive: full-width on mobile with safe margins

## sections
- Header (logo/wordmark)  
- Tabs: Login | Sign Up  
- Forms: email/password or magic link  
- Links: Forgot password

## components
- TextInput (email, password)  
- Button (primary: Sign in/Sign up; secondary: Magic link; OAuth)  
- Alert (error states)  
- Spinner (submitting)

## interaction states
- Hover, focus, disabled for buttons  
- Loading on submit  
- Error on invalid credentials

## forms and validation
- Email: RFC 5322; required  
- Password: min length; required (when not magic link)  
- Inline errors below fields  
- Submit disabled until valid

## ux copy
- Title: "Welcome back" / "Create your account"  
- Primary buttons: "Sign in" / "Create account"  
- Magic link: "Email me a magic link"  
- Errors: "Invalid email or password"

## accessibility
- Focus order: logo → tabs → fields → buttons → links  
- Visible focus rings; aria-invalid and aria-describedBy for errors  
- Semantic form and headings

## permissions
- Public page; redirects authenticated users to /dashboard

## notifications
- Magic link sent → toast: "Check your email for a magic link"

## errors and fallbacks
- Network error → toast with retry  
- OAuth popup blocked → show instructions

## analytics
- Event: login_viewed; sign_in_submitted; sign_up_submitted; magic_link_requested

## open questions
- Do we require email verification before first login?

## revision
- Owner: Design  
- Last updated: today  
- Status: Draft
