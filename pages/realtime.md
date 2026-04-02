---
id: realtime
title: Real-time Updates (Laravel Reverb)
---

# Real-time Updates (Laravel Reverb)

Discussion pages use **Laravel Reverb** — a first-party WebSocket server — together with **Laravel Echo** on the frontend to deliver real-time updates without polling.

## Overview

~~~
Server action (post response, lock discussion, …)
  → Event dispatched (DiscussionUpdated | ResponsesUpdated)
  → Reverb broadcasts event to channel discussions.{id}
  → Echo listener in browser receives the event
  → Livewire component refreshes the affected part of the UI
~~~

---

## Broadcast Events

### `DiscussionUpdated`

**Class:** `App\Events\DiscussionUpdated`

Dispatched when the discussion record itself changes — primarily when a discussion is locked (either manually by the teacher or automatically by `LockOverdueDiscussions`).

| Property | Type | Description |
|---|---|---|
| `$discussion` | `int` | The ID of the updated discussion |

**Channel:** `discussions.{discussion}`

### `ResponsesUpdated`

**Class:** `App\Events\ResponsesUpdated`

Dispatched when the list of responses for a discussion changes — e.g. a new response is posted or a response is edited.

| Property | Type | Description |
|---|---|---|
| `$discussion` | `int` | The ID of the discussion whose responses changed |

**Channel:** `discussions.{discussion}`

Both events implement `ShouldBroadcast` and are serialised via `SerializesModels`.

---

## Channel Configuration

Broadcast channels are registered in `routes/channels.php`. The `discussions.{id}` channel is a **public** channel — no authorisation callback is required because discussion content is visible to all enrolled participants.

---

## Reverb Server Configuration

The Reverb server is configured in `config/reverb.php`. Key settings:

| Config key | Environment variable | Default | Description |
|---|---|---|---|
| `servers.reverb.host` | `REVERB_SERVER_HOST` | `0.0.0.0` | Interface to listen on |
| `servers.reverb.port` | `REVERB_SERVER_PORT` | `8080` | WebSocket port |
| `apps[0].key` | `REVERB_APP_KEY` | — | App key (matches Echo config) |
| `apps[0].secret` | `REVERB_APP_SECRET` | — | App secret |
| `apps[0].app_id` | `REVERB_APP_ID` | — | App ID |
| `apps[0].options.host` | `REVERB_HOST` | — | Public hostname for clients |
| `apps[0].options.port` | `REVERB_PORT` | `443` | Public port for clients |
| `apps[0].options.scheme` | `REVERB_SCHEME` | `https` | `https` or `http` |
| `apps[0].allowed_origins` | (hardcoded) | `['harknology.com']` | Allowed CORS origins |

### Starting Reverb

~~~bash
php artisan reverb:start
# or via the composer dev:reverb script:
composer dev:reverb
~~~

In production, Reverb should be run as a supervised daemon (e.g. Supervisor) with TLS termination handled upstream by a reverse proxy.

---

## Frontend Integration

The JavaScript entry point sets up Echo with the Reverb connection details injected by Vite from the environment:

~~~js
// resources/js/echo.js (typical setup)
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

window.Echo = new Echo({
    broadcaster: 'reverb',
    key: import.meta.env.VITE_REVERB_APP_KEY,
    wsHost: import.meta.env.VITE_REVERB_HOST,
    wsPort: import.meta.env.VITE_REVERB_PORT,
    wssPort: import.meta.env.VITE_REVERB_PORT,
    forceTLS: import.meta.env.VITE_REVERB_SCHEME === 'https',
    enabledTransports: ['ws', 'wss'],
});
~~~

Livewire's `wire:poll` or direct Echo channel listeners inside the discussion Livewire component trigger a `$refresh` (or a targeted Livewire action) whenever a broadcast event arrives on the `discussions.{id}` channel.
