---
id: data-model
title: Data Model
---

# Data Model

This document describes every Eloquent model, its database columns, relationships, and notable behaviour.

## Entity Relationship Overview

~~~
Organization ──< User >──< Course (course_student pivot)
                  │            │
            UserAuthMethod  Discussion ──< DiscussionResponse
                                               │         │
                                         repliesTo   repliedBy
                                      (replies pivot — self-referential)
Organization ──< OrganizationInvite
Course ──< JoinCode
~~~

---

## User

**Table:** `users`

| Column | Type | Notes |
|---|---|---|
| `id` | bigint | PK |
| `name` | string | Display name |
| `email` | string | Unique |
| `password` | string | Hashed; nullable for pure-OAuth accounts |
| `email_verified_at` | timestamp | Nullable |
| `timezone` | string | User's preferred timezone |
| `translation_enabled` | boolean | Whether auto-translation is on |
| `translation_language` | string | Target language code (e.g. `es`) |
| `organization_id` | bigint | FK → organizations; nullable |
| `subscription_tier_override` | string | `'paid'`, `'free'`, or null |
| `two_factor_secret` | text | Nullable; managed by Fortify |
| `two_factor_recovery_codes` | text | Nullable; managed by Fortify |
| `remember_token` | string | Nullable |
| `created_at` / `updated_at` | timestamp | |

**Traits:** `Billable` (Cashier Paddle), `TwoFactorAuthenticatable` (Fortify), `Notifiable`, `HasFactory`

**Key relationships:**

| Method | Type | Description |
|---|---|---|
| `coursesTeaching()` | `HasMany<Course>` | Courses where this user is the teacher |
| `coursesStudent()` | `BelongsToMany<Course>` | Courses where this user is enrolled (via `course_student`) |
| `organization()` | `BelongsTo<Organization>` | The organization the user belongs to |
| `managedOrganization()` | `HasOne<Organization>` | The organization this user manages (billing manager) |
| `authMethods()` | `HasMany<UserAuthMethod>` | Linked OAuth providers |

**Key methods:**

- `hasPaidTier()` — returns `true` if the user has an active Pro Paddle subscription, or `subscription_tier_override === 'paid'`.
- `hasPaidFeatureAccess()` — also returns `true` if the user's billing manager has a paid tier (organization-shared access).
- `ensureManagedOrganization()` — lazily creates an organization for the user when they first access billing settings.
- `canInviteUsersToOrganization()` — `true` if the user is the billing manager of an org and has a paid tier.
- `isSubscriptionAllowanceAllowed($allowance)` — gate used by `EnsureSubscriptionAllowance` middleware.

---

## Course

**Table:** `courses`

| Column | Type | Notes |
|---|---|---|
| `id` | bigint | PK |
| `name` | string | |
| `description` | text | |
| `teacher_id` | bigint | FK → users |
| `created_at` / `updated_at` | timestamp | |

**Relationships:**

| Method | Type | Description |
|---|---|---|
| `teacher()` | `BelongsTo<User>` | The teacher of the course |
| `discussions()` | `HasMany<Discussion>` | All discussions in this course |
| `students()` | `BelongsToMany<User>` | Enrolled students (via `course_student`) |

**Pivot table:** `course_student` — columns: `course_id`, `user_id`

**Key methods:**

- `authorized(?User $user)` — returns `true` if the given user (or authenticated user) is either the teacher or an enrolled student.

---

## Discussion

**Table:** `discussions`

| Column | Type | Notes |
|---|---|---|
| `id` | bigint | PK |
| `course_id` | bigint | FK → courses |
| `title` | string | |
| `description` | text | Supports Markdown |
| `locked` | boolean | When `true`, students cannot post new responses |
| `due` | timestamp | Nullable; auto-locks discussion when passed |
| `created_at` / `updated_at` | timestamp | |

**Relationships:**

| Method | Type | Description |
|---|---|---|
| `course()` | `BelongsTo<Course>` | Parent course |
| `responses()` | `HasMany<DiscussionResponse>` | All responses to this discussion |

**Notable behaviour:**

- The `slug` virtual attribute is derived from `title` via `Str::slug()` and is used in export filenames.
- On creation, `slug` is populated automatically via a `creating` model event.

---

## DiscussionResponse

**Table:** `discussion_responses`

| Column | Type | Notes |
|---|---|---|
| `id` | bigint | PK |
| `discussion_id` | bigint | FK → discussions |
| `user_id` | bigint | FK → users |
| `content` | text | The response body |
| `used_evidence` | boolean | Whether the student cited evidence |
| `created_at` / `updated_at` | timestamp | |

**Relationships:**

| Method | Type | Description |
|---|---|---|
| `discussion()` | `BelongsTo<Discussion>` | Parent discussion |
| `user()` | `BelongsTo<User>` | Author |
| `repliesTo()` | `BelongsToMany<DiscussionResponse>` | Responses this response replies to (via `replies` pivot, `from_id → to_id`) |
| `repliedBy()` | `BelongsToMany<DiscussionResponse>` | Responses that reply to this one (via `replies` pivot, `to_id → from_id`) |

**Pivot table:** `replies` — columns: `from_id`, `to_id` (both FK → `discussion_responses`)

---

## JoinCode

**Table:** `join_codes`

| Column | Type | Notes |
|---|---|---|
| `code` | string | PK (6-char hex string) |
| `course_id` | bigint | FK → courses |
| `created_at` / `updated_at` | timestamp | |

**Relationships:**

| Method | Type | Description |
|---|---|---|
| `course()` | `BelongsTo<Course>` | The course this code grants access to |

**Notable behaviour:**

- `JoinCode::generate()` produces a cryptographically random 6-hex-character code via `bin2hex(random_bytes(3))`.
- Codes older than 3 days are deleted by the `DeleteExpiredCodes` scheduled job.

---

## Organization

**Table:** `organizations`

| Column | Type | Notes |
|---|---|---|
| `id` | bigint | PK |
| `name` | string | Display name |
| `billing_manager_id` | bigint | FK → users |
| `auto_login_domain` | string | Nullable; email domain that auto-assigns new users |
| `created_at` / `updated_at` | timestamp | |

**Relationships:**

| Method | Type | Description |
|---|---|---|
| `billingManager()` | `BelongsTo<User>` | The user responsible for billing |
| `members()` | `HasMany<User>` | All users in this organization |
| `invites()` | `HasMany<OrganizationInvite>` | All invites issued for this organization |

**Key methods:**

- `fromEmailDomain(string $email)` — looks up an organization by the domain portion of an email address (case-insensitive). Used at sign-up to auto-assign users.

---

## OrganizationInvite

**Table:** `organization_invites`

| Column | Type | Notes |
|---|---|---|
| `id` | bigint | PK |
| `organization_id` | bigint | FK → organizations |
| `code` | string | Random 12-char lowercase string |
| `expires_at` | timestamp | Invite valid for 3 days |
| `created_at` / `updated_at` | timestamp | |

**Relationships:**

| Method | Type | Description |
|---|---|---|
| `organization()` | `BelongsTo<Organization>` | Parent organization |

**Scopes & methods:**

- `scopeValid($query)` — filters to invites where `expires_at > now()`.
- `issueForOrganization(Organization $org)` — creates a new invite code valid for 3 days.

---

## UserAuthMethod

**Table:** `user_auth_methods`

| Column | Type | Notes |
|---|---|---|
| `id` | bigint | PK |
| `user_id` | bigint | FK → users |
| `provider` | string | `'google'` or `'microsoft'` |
| `provider_id` | string | External OAuth user ID |
| `email` | string | Nullable; email from the provider |
| `access_token` | text | Encrypted at rest; nullable |
| `refresh_token` | text | Encrypted at rest; nullable |
| `token_expires_at` | timestamp | Nullable |
| `created_at` / `updated_at` | timestamp | |

**Relationships:**

| Method | Type | Description |
|---|---|---|
| `user()` | `BelongsTo<User>` | Owner |

**Key methods:**

- `hasValidToken()` — returns `true` if `access_token` is set and not expired.
- `refreshGoogleToken()` — exchanges the stored refresh token with Google's token endpoint and updates `access_token` / `token_expires_at`.
- `refreshMicrosoftToken()` — same flow for Microsoft's identity platform.
