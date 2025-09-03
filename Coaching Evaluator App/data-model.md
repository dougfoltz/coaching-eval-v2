# Coaching Evaluator — Data Model

## structure context
Output file: `6-data/data-model.md`  
Template: `6-data/data-model-template.md`

---

## reference
- PRD: `1-prd-doc/prd.md`
- User stories: `2-user-stories/user-stories.md`
- User flows index: `3-user-flows/index.md`
- App flow: `4-app-flow/app-flow.md`
- Design spec: `5-design/design-spec-doc.md`
- Roles & permissions: `10-roles/roles-permissions.md`

---

## overview
Core entities and relationships for uploading, analyzing, and sharing coaching sessions in organizations. Supabase Postgres + RLS; Storage with signed URLs. GDPR delete supported.

---

## entities (catalog)
- User — identity & preferences (Supabase Auth)
- Organization — grouping and ownership
- Membership — user’s role in an organization
- Session — a coaching conversation to be analyzed
- SessionAsset — transcript or audio attached to a session
- Report — AI analysis output for a session
- ReportRating — per-competency rating with evidence
- ShareLink — scoped access token for a report
- Invitation — pending invitation to an org
- PrivacyConsent — user’s data sharing preference
- AuditLog — records sensitive actions

---

## entity: User
Represents an authenticated account.

### fields
| Field | Type | Req | Default | Validation / Format | Notes |
|---|---|---|---|---|---|
| id | uuid | yes | gen | | pk; from Auth |
| display_name | text(120) | yes | | non-empty | |
| email | email | yes | | unique | pii |
| created_at | timestamp | yes | now | | audit |
| updated_at | timestamp | yes | now | | audit |

### relationships
- has many Membership, PrivacyConsent, AuditLog

### constraints & indexes
- UK: email; IDX: display_name

### lifecycle & access patterns
- Read/update self; Admins read members via org scope

---

## entity: Organization
Groups people and data.

### fields
| Field | Type | Req | Default | Validation | Notes |
|---|---|---|---|---|---|
| id | uuid | yes | gen | | pk |
| name | text(140) | yes | | unique | display |
| owner_user_id | uuid | yes | | fk → user.id | owner |
| created_at | timestamp | yes | now | | |

### relationships
- has many Membership, Session, Invitation

### constraints & indexes
- UK: name; FK: owner_user_id → User.id (restrict delete)

---

## entity: Membership
Connects a user to an organization with a role.

### fields
| Field | Type | Req | Default | Validation | Notes |
|---|---|---|---|---|---|
| id | uuid | yes | gen | | pk |
| org_id | uuid | yes | | fk → org.id | |
| user_id | uuid | yes | | fk → user.id | |
| role | enum(coach, admin, owner) | yes | coach | | |
| created_at | timestamp | yes | now | | |

### constraints & indexes
- UK: (org_id, user_id); IDX: org_id, user_id

---

## entity: Session
A coaching session to analyze.

### fields
| Field | Type | Req | Default | Validation | Notes |
|---|---|---|---|---|---|
| id | uuid | yes | gen | | pk |
| org_id | uuid | yes | | fk → org.id | scope |
| author_user_id | uuid | yes | | fk → user.id | owner |
| title | text(160) | yes | | non-empty | sort |
| client | text(160) | no | | | |
| date | date | yes | | past/today | sort |
| notes_pre | text | no | | | |
| notes_post | text | no | | | |
| status | enum(draft, submitted, analyzing, complete, failed) | yes | draft | | |
| created_at | timestamp | yes | now | | |

### relationships
- has many SessionAsset; has one Report

### indexes
- (org_id, author_user_id, date), title

---

## entity: SessionAsset
Attachment for a session.

### fields
| Field | Type | Req | Default | Validation | Notes |
|---|---|---|---|---|---|
| id | uuid | yes | gen | | pk |
| session_id | uuid | yes | | fk → session.id | |
| type | enum(transcript_text, transcript_file, audio) | yes | | | |
| storage_path | text | yes | | private bucket | |
| size_bytes | int | yes | | ≤2MB text; ≤100MB audio | |
| created_at | timestamp | yes | now | | |

### indexes
- session_id, type

---

## entity: Report
AI analysis output for a session.

### fields
| Field | Type | Req | Default | Validation | Notes |
|---|---|---|---|---|---|
| id | uuid | yes | gen | | pk |
| session_id | uuid | yes | | fk → session.id | unique |
| completed_at | timestamp | no | | | |
| summary | text | no | | | |

### relationships
- has many ReportRating; belongs to Session

### constraints
- UK: session_id; IDX: completed_at

---

## entity: ReportRating
One row per competency rating.

### fields
| Field | Type | Req | Default | Validation | Notes |
|---|---|---|---|---|---|
| id | uuid | yes | gen | | pk |
| report_id | uuid | yes | | fk → report.id | |
| competency_key | text | yes | | one of 12 keys | |
| level | enum(na, not_demo, foundation, development, transformative) | yes | | allowed labels | |
| evidence | text | yes | | N/A uses "No clear opportunity..." | |

### constraints
- UK: (report_id, competency_key)

---

## entity: ShareLink
Scoped report sharing.

### fields
| Field | Type | Req | Default | Validation | Notes |
|---|---|---|---|---|---|
| id | uuid | yes | gen | | pk |
| report_id | uuid | yes | | fk → report.id | |
| scope | enum(org_internal, public) | yes | org_internal | | |
| token | text | yes | gen | unique, signed | public path |
| expires_at | timestamp | no | | optional | |
| revoked_at | timestamp | no | | | |
| created_by | uuid | yes | | fk → user.id | |
| created_at | timestamp | yes | now | | |

### indexes
- token (UK); report_id, expires_at

---

## entity: Invitation
Invite users to an org.

### fields
| Field | Type | Req | Default | Validation | Notes |
|---|---|---|---|---|---|
| id | uuid | yes | gen | | pk |
| org_id | uuid | yes | | fk → org.id | |
| email | email | yes | | lowercased | |
| role | enum(coach, admin) | yes | coach | | |
| expires_at | timestamp | yes | now + 14d | | |
| accepted_at | timestamp | no | | | |
| created_at | timestamp | yes | now | | |

### indexes
- (org_id, email); expires_at

---

## entity: PrivacyConsent
User privacy preference for anonymized insights.

### fields
| Field | Type | Req | Default | Validation | Notes |
|---|---|---|---|---|---|
| user_id | uuid | yes | | pk, fk → user.id | |
| data_sharing_opt_in | boolean | yes | false | | |
| updated_at | timestamp | yes | now | | |

---

## entity: AuditLog
Record sensitive actions.

### fields
| Field | Type | Req | Default | Validation | Notes |
|---|---|---|---|---|---|
| id | uuid | yes | gen | | pk |
| user_id | uuid | yes | | fk → user.id | |
| org_id | uuid | yes | | fk → org.id | |
| object_type | text | yes | | enum-like | |
| object_id | uuid | yes | | | |
| action | text | yes | | e.g., upload/share/delete | |
| ip | inet | no | | | |
| created_at | timestamp | yes | now | | |

### indexes
- org_id, user_id, created_at

---

## relationships (global view)
- User M—N Organization via Membership
- Organization 1—M Session
- Session 1—M SessionAsset; Session 1—1 Report
- Report 1—M ReportRating; Report 1—M ShareLink
- Organization 1—M Invitation
- User 1—1 PrivacyConsent
- AuditLog links to User and Organization

---

## enumerations
- Role: coach, admin, owner
- SessionStatus: draft, submitted, analyzing, complete, failed
- AssetType: transcript_text, transcript_file, audio
- RatingLevel: na, not_demo, foundation, development, transformative
- ShareScope: org_internal, public

---

## constraints & data quality
- Enforce file size/type limits at upload
- Unique share tokens; enforce expiration & revoke
- RLS: members only see org-scoped data

---

## privacy & security
- PII: email, names; transcripts/audio are sensitive
- Encryption at rest (DB, storage) and TLS in transit
- Private buckets + signed URLs
- Audit downloads and share events

---

## events & integration points
- Inbound: file_uploaded(session_id) → start analysis
- Inbound: user_signed_up(user_id) → create profile row
- Outbound: report_completed(session_id); invite_accepted(user_id, org_id)

---

## api surfaces (reference)
- Mapped in API Spec: /v1/sessions, /v1/reports, /v1/share-links, /v1/orgs, /v1/invitations

---

## sample queries
```sql
-- Recent sessions for a coach
SELECT id, title, date, status
FROM sessions
WHERE author_user_id = :user
ORDER BY date DESC
LIMIT 5;
```

---

## open questions
- Store parsed transcript text in DB vs storage only?
- Maintain consent history (versioned) for privacy changes?

---

## revision
- Owner: Data
- Last updated: today
- Status: Draft
