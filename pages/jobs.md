---
id: jobs
title: Scheduled Jobs & Queue Workers
---

# Scheduled Jobs & Queue Workers

Background and scheduled work is handled through Laravel's **database queue** and the built-in **task scheduler**.

## Running the Queue Worker

~~~bash
php artisan queue:listen --tries=1 --timeout=0
~~~

The `--tries=1` flag means failed jobs are not retried automatically. Failed jobs are recorded in the `failed_jobs` table.

## Running the Scheduler

The scheduler should be configured as a cron entry on the server:

~~~
* * * * * cd /path/to/app && php artisan schedule:run >> /dev/null 2>&1
~~~

---

## Scheduled Jobs

Both jobs are dispatched **hourly** via the scheduler (defined in `routes/console.php`):

~~~php
Schedule::job(new DeleteExpiredCodes)->hourly();
Schedule::job(new LockOverdueDiscussions)->hourly();
~~~

---

### `DeleteExpiredCodes`

**Class:** `App\Jobs\DeleteExpiredCodes`

**Purpose:** Removes join codes that are more than 3 days old to keep the `join_codes` table clean.

**Logic:**

~~~php
JoinCode::where('created_at', '<', now()->subDays(3))->delete();
~~~

No model events are fired (uses a mass-delete query).

---

### `LockOverdueDiscussions`

**Class:** `App\Jobs\LockOverdueDiscussions`

**Purpose:** Automatically locks any discussion whose `due` date has passed, preventing students from posting new responses.

**Logic:**

1. Finds all discussions where `due <= now()`.
2. Mass-updates them to `locked = true`.
3. Iterates the updated discussions in chunks of 100 and dispatches a `DiscussionUpdated` broadcast event for each, so any open browser tabs reflect the lock immediately.

~~~php
tap(Discussion::where('due', '<=', now()), function ($query) {
    $query->update(['locked' => true]);
})
    ->select(['id'])
    ->chunk(100, function ($discussions) {
        foreach ($discussions as $discussion) {
            DiscussionUpdated::dispatch($discussion->id);
        }
    });
~~~

The chunked broadcast ensures large batches do not exhaust memory.

---

## Development Workflow

The `composer dev` script starts all necessary processes concurrently:

~~~bash
composer dev
~~~

This runs:

| Process | Command |
|---|---|
| PHP dev server | `php artisan serve` |
| Queue worker | `php artisan queue:listen --tries=1 --timeout=0` |
| Log tail | `php artisan pail --timeout=0` |
| Vite dev server | `npm run dev` |

Reverb is started separately with `composer dev:reverb` (`php artisan reverb:start`).
