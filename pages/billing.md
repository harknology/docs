---
id: billing
title: Billing & Organisations
---

# Billing & Organisations

Harknology uses **Laravel Cashier Paddle** for subscription management. Billing is organized around the concept of a *billing manager* — a single user who owns and pays for an organization's subscription, while other members of the organization benefit from paid-tier features.

## Subscription Tiers

| Tier | Name | Price |
|---|---|---|
| Free | Free | $0 |
| Paid | Pro | $15 / month (configurable) |

Tier names and prices are configured in `config/billing.php`. The Paddle price ID for the monthly Pro subscription is set via the `PADDLE_PRICE_PAID_MONTHLY` environment variable.

### Determining a User's Tier

`User::hasPaidTier()` returns `true` when **any** of the following is true:

1. `subscription_tier_override === 'paid'` (manual override, useful for testing or comped accounts).
2. The user has an active Paddle subscription to the configured Pro monthly price ID.

`User::hasPaidFeatureAccess()` returns `true` when:

1. The user has a paid tier, **or**
2. The user belongs to an organization whose billing manager has a paid tier.

This allows a single Pro subscriber (the billing manager) to extend paid-feature access to all members of their organization.

### Override / Dummy Plans

In local development, `BILLING_DUMMY_PLANS_ENABLED=true` is set by default. When enabled, the billing settings page shows a simple toggle to switch between Free and Pro tiers without going through Paddle, stored in `User::subscription_tier_override`. This avoids the need for Paddle sandbox credentials during development.

---

## Organisations

An `Organization` groups users under a shared billing relationship. Every user can be a member of at most one organization.

### Creating an Organisation

An organization is created lazily when a billing manager first visits the billing settings page. `User::ensureManagedOrganization()`:

1. Checks if the user already manages an organization.
2. If not, creates one named `"{UserName}'s Organization"`.
3. Sets the user's `organization_id` to the newly created org.

### Billing Manager

The billing manager is the user identified by `Organization::billing_manager_id`. They are responsible for the Paddle subscription. `User::billingManager()` walks the chain:

- If the user has an organization with a billing manager, returns that manager.
- Otherwise returns the user themselves (self-managed).

### Auto-Login Domain

An organization can set an `auto_login_domain` (e.g. `schooldistrict.edu`). When any user signs up via social OAuth with an email matching that domain, they are automatically added to the organization. See [authentication.md](authentication.md) for the full flow.

---

## Organisation Invites

Paid billing managers can invite additional users to their organization.

~~~
POST  /settings/billing/invites           → OrganizationInviteController::store()
GET   /settings/billing/join/{code}       → OrganizationInviteController::accept()
~~~

- `OrganizationInvite::issueForOrganization()` generates a random 12-character lowercase invite code valid for 3 days.
- Accepting an invite sets the accepting user's `organization_id` to the inviting organization.
- The `scopeValid()` scope filters to non-expired invites.

---

## Billing Routes & Controller

| Route | Controller method | Description |
|---|---|---|
| `GET /settings/billing` | `BillingController::show()` | Billing settings page |
| `POST /settings/billing/organization-name` | `BillingController::updateOrganizationName()` | Rename the organization |
| `POST /settings/billing/organization-domain` | `BillingController::updateOrganizationDomain()` | Set/clear the auto-login domain |
| `POST /settings/billing/dummy-plan` | `BillingController::updateDummySubscriptionTier()` | Toggle dummy plan (dev only) |
| `POST /settings/billing/invites` | `OrganizationInviteController::store()` | Issue a new invite |
| `GET /settings/billing/join/{code}` | `OrganizationInviteController::accept()` | Accept an invite |

`BillingController::show()` passes a Cashier Paddle **checkout object** to the view when the billing manager does not yet have a paid tier and Paddle is fully configured, enabling an inline embedded checkout.

---

## Subscription Allowances

Fine-grained feature gating uses the `UserSubscriptionAllowance` enum:

| Case | Value | Gated by |
|---|---|---|
| `TRANSLATION` | `'translation'` | `hasPaidFeatureAccess()` |

The `EnsureSubscriptionAllowance` middleware (`subscription.allowance:{key}`) is applied to API routes that require a specific allowance:

~~~php
// routes/api.php
Route::middleware(['auth', 'subscription.allowance:translation'])->group(function () {
    Route::post('translation', TranslationController::class);
});
~~~

`UserSubscriptionAllowance::isAllowed()` is also called directly by `MadladTranslator::translateForCurrentUser()` before attempting any translation.
