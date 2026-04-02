---
id: authentication
title: Authentication
---

# Authentication

Harknology supports three authentication strategies, all coordinated by **Laravel Fortify** (local) and **Laravel Socialite** (OAuth).

## 1. Local (Email + Password)

Standard username/password auth provided by Fortify.

- Registration, login, email verification, and password reset are handled by Fortify's built-in actions under `app/Actions/Fortify/`.
- Password rules (enforced in production): minimum 6 characters, must contain letters and numbers, must not appear in known data-breach lists (`Password::uncompromised()`).
- Sessions are stored in the `sessions` database table with a 120-minute lifetime.

### Two-Factor Authentication (2FA)

2FA is available to all users and managed through the Settings → Password page (`/settings/two-factor`).

- Implemented via `TwoFactorAuthenticatable` (Fortify).
- Secret and recovery codes are stored encrypted in the `users` table.
- Enabling 2FA requires a password confirmation step (`password.confirm` middleware).
- The Livewire component `App\Livewire\Settings\TwoFactor` provides the UI.

---

## 2. Social OAuth (Google & Microsoft)

Handled by `App\Http\Controllers\Auth\SocialAuthController`.

### Login / Register flow

~~~
GET  /auth/{provider}/redirect   → SocialAuthController::redirect()
GET  /auth/{provider}/callback   → SocialAuthController::callback()
~~~

Supported providers: `google`, `microsoft`.

**Callback logic:**

1. Retrieve the OAuth user from Socialite.
2. Look up an existing `UserAuthMethod` record matching `(provider, provider_id)`.
3. If no record exists, look up an existing `User` by email.
4. If still no user is found, **auto-create** a new `User`:
   - Name: OAuth display name, or the local-part of the email.
   - Password: a random 40-character string (user will use OAuth to log in).
   - `organization_id`: automatically set if an `Organization` with a matching `auto_login_domain` exists.
5. Create or update the `UserAuthMethod` record.
6. Log the user in (`Auth::login($user, remember: true)`).

### Account Linking (OAuth → existing account)

Users can link an OAuth provider to their existing account from Settings → Password.

~~~
GET    /settings/auth/{provider}/link           → SocialAuthController::link()
GET    /settings/auth/{provider}/link/callback  → SocialAuthController::linkCallback()
DELETE /settings/auth/{provider}/unlink         → SocialAuthController::unlink()
~~~

Linking stores a `UserAuthMethod` record for the provider. Unlinking deletes it.

---

## 3. Organization Auto-Login Domain

When a user signs up (or logs in for the first time) via social OAuth, the system calls `Organization::fromEmailDomain($email)`. If any `Organization` has its `auto_login_domain` set to the user's email domain (case-insensitive), the new user account is automatically assigned to that organization.

This allows schools or companies to pre-configure a domain so that all users with that email domain are automatically added to the correct organization on first login.

---

## 4. Cloud Drive OAuth (Google Drive & OneDrive)

In addition to login OAuth, users can separately authorize Google Drive and OneDrive access so they can export discussion data directly to the cloud. These flows store OAuth tokens on the `UserAuthMethod` record.

### Google Drive

~~~
GET  /auth/google/drive           → SocialAuthController::googleDriveAuthorize()
GET  /auth/google/drive/callback  → SocialAuthController::googleDriveCallback()
~~~

- Requests `drive.file` and `spreadsheets` scopes.
- Uses `access_type=offline` + `prompt=consent` to obtain a refresh token.
- Stores `access_token`, `refresh_token`, and `token_expires_at` on `UserAuthMethod` (provider: `google`).

### Microsoft OneDrive

~~~
GET  /auth/microsoft/onedrive           → SocialAuthController::onedriveAuthorize()
GET  /auth/microsoft/onedrive/callback  → SocialAuthController::onedriveCallback()
~~~

- Uses the custom `App\Socialite\MicrosoftProvider` (extends the standard provider with Microsoft-specific endpoints and a configurable tenant ID).
- Requests `openid profile email User.Read Files.ReadWrite offline_access` scopes.
- Stores tokens on `UserAuthMethod` (provider: `microsoft`).

### Token refresh

`UserAuthMethod` provides `refreshGoogleToken()` and `refreshMicrosoftToken()` to exchange the stored refresh token for a new access token when the current one has expired.

---

## Middleware Summary

| Middleware | Key | Description |
|---|---|---|
| `auth` | built-in | Requires an authenticated session |
| `verified` | built-in | Requires a verified email address |
| `guest` | built-in | Requires no authenticated session |
| `password.confirm` | built-in | Requires recent password confirmation |
| `subscription.allowance:{key}` | `EnsureSubscriptionAllowance` | Requires the user to have the specified subscription allowance (e.g. `translation`) |
