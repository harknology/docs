---
id: architecture
title: Application Architecture
---

# Application Architecture

Harknology is a classroom discussion platform that lets teachers create courses, post discussions, and track student participation. Students join courses, post responses, reply to peers, and optionally have their responses translated in real time.

## Tech Stack

| Layer | Technology |
|---|---|
| Language | PHP 8.4+ |
| Framework | Laravel 12 |
| Frontend | Livewire 4 + Flux UI (Tailwind CSS) + Vite |
| Real-time | Laravel Reverb (WebSockets) |
| Auth | Laravel Fortify (local) + Laravel Socialite (OAuth) |
| Billing | Laravel Cashier Paddle |
| Queue | Database-backed queue |
| Translation | HuggingFace Inference API (MadLAD-400 model, default: 3B variant) |
| Spreadsheet export | PhpSpreadsheet |
| QR codes | chillerlan/php-qrcode |
| Markdown rendering | spatie/laravel-markdown |
| Observability | Laravel Nightwatch |
| Testing | Pest 4 |

## Directory Layout

~~~
app/
├── Actions/          # Single-purpose action classes (Fortify)
├── Concerns/         # Reusable validation rule traits
├── Enums/            # Backed enums (UserSubscriptionAllowance)
├── Events/           # Broadcast events (DiscussionUpdated, ResponsesUpdated)
├── Http/
│   ├── Controllers/  # Route controllers (web + API)
│   ├── Middleware/   # Custom middleware
│   └── Requests/     # Form request validation classes
├── Jobs/             # Queued / scheduled jobs
├── Livewire/         # Livewire components (pages + settings)
├── Models/           # Eloquent models
├── Providers/        # Service providers
├── Services/
│   ├── Export/       # CSV / Excel / cloud-drive export
│   └── Translation/  # MadLad translation service
├── Socialite/        # Custom Socialite provider (Microsoft)
└── View/             # Blade view components
config/               # Laravel config files (billing, reverb, fortify, …)
database/
├── factories/        # Eloquent model factories
├── migrations/       # Database schema migrations
└── seeders/          # Database seeders
resources/
├── css/              # Tailwind entry point
├── js/               # Vite JS entry points (Echo, Alpine)
└── views/            # Blade templates
routes/
├── web.php           # Public + authenticated web routes
├── api.php           # Authenticated API routes
├── settings.php      # Settings-area routes (profile, billing, 2FA, …)
├── channels.php      # Broadcast channel authorisation
└── console.php       # Scheduled tasks
tests/                # Pest feature & unit tests
~~~

## Architectural Layers

### 1. Routing

All HTTP entry points are defined in `routes/`. Web routes in `web.php` and `settings.php` are handled by either a standard controller or a Livewire full-page component. API routes in `api.php` are stateless JSON endpoints protected by the `auth` middleware and an additional subscription-allowance gate.

### 2. Controllers

Standard Laravel controllers live in `app/Http/Controllers/`. They handle request validation (via dedicated Form Request classes in `app/Http/Requests/`), delegate business logic to services or models, and return views or redirects.

Livewire full-page components (in `app/Livewire/`) act as their own controllers for interactive pages. They hold reactive state and respond to user actions without full page reloads.

### 3. Models & Data Layer

Eloquent models in `app/Models/` represent every core domain concept. Relationships are declared as typed methods returning `HasMany`, `BelongsTo`, etc. See [data-model.md](data-model.md) for the full schema.

### 4. Services

Self-contained service classes in `app/Services/` encapsulate logic that does not belong in a controller or model:

- **`DiscussionExportService`** — builds headers+rows arrays for CSV/Excel exports.
- **`M365GraphExportService`** — uploads spreadsheets to a user's OneDrive via the Microsoft Graph API.
- **`MadladTranslator`** — calls the HuggingFace Inference API to translate text, with a 7-day cache.

### 5. Real-time (Reverb)

Laravel Reverb runs as a separate WebSocket server. When a discussion is updated or new responses arrive, the application dispatches `DiscussionUpdated` or `ResponsesUpdated` broadcast events. The frontend (via Laravel Echo) listens on `discussions.{id}` channels and updates the Livewire component without a page refresh. See [realtime.md](realtime.md).

### 6. Queue & Scheduler

Background work runs through the database queue. The scheduler (defined in `routes/console.php`) triggers two jobs every hour:

- `DeleteExpiredCodes` — purges join codes older than three days.
- `LockOverdueDiscussions` — locks any discussion whose `due` date has passed and broadcasts a `DiscussionUpdated` event for each.

See [jobs.md](jobs.md).

### 7. Authentication

Multiple auth flows are supported: username/password with optional 2FA, and OAuth via Google or Microsoft. On first social login the platform auto-creates an account and may auto-assign the user to an organization based on their email domain. See [authentication.md](authentication.md).

### 8. Billing & Organisations

Subscription management is handled by Laravel Cashier Paddle. Users have a Free tier by default and can upgrade to the Pro tier. A billing manager can create an organization, invite members, and configure an auto-login email domain. See [billing.md](billing.md).

## Request Lifecycle (web)

~~~
Browser → Nginx/PHP-FPM
  → Laravel bootstrap (public/index.php)
  → Middleware pipeline
      [EncryptCookies, StartSession, VerifyCsrfToken, auth, verified, …]
  → Router matches route
  → Form Request validation (if applicable)
  → Controller / Livewire component
  → Service / Model / Eloquent
  → Blade view rendered
  → HTTP Response
~~~

## Environment Configuration

Key environment variables (see `.env.example`):

| Variable | Purpose |
|---|---|
| `DB_CONNECTION` | Database driver (default: `sqlite`) |
| `BROADCAST_CONNECTION` | Broadcasting driver (`reverb` in production) |
| `QUEUE_CONNECTION` | Queue driver (`database`) |
| `GOOGLE_CLIENT_ID/SECRET` | Google OAuth credentials |
| `MICROSOFT_CLIENT_ID/SECRET/TENANT_ID` | Microsoft OAuth credentials |
| `HUGGINGFACE_INFERENCE_API_TOKEN` | HuggingFace API key for translation |
| `PADDLE_API_KEY` / `PADDLE_WEBHOOK_SECRET` | Paddle billing credentials |
| `REVERB_APP_KEY/SECRET/APP_ID` | Laravel Reverb WebSocket credentials |
