---
id: features
title: Features
---

# Features

This document covers the core product features: courses, discussions, export, AI translation, and QR codes.

---

## Courses

### Creating a Course

Teachers create a course from the courses index (`/courses`). A course requires a `name` and `description`. On save, the authenticated user is set as the `teacher_id`.

### Joining a Course (Students)

Students join via a **join code** — a 6-character hex string auto-generated when a teacher first views a course.

~~~
GET  /courses/join?code={hex}   → CourseController::joinPage()
POST /courses/join              → CourseController::join()
~~~

`CourseController::join()` validates the code, finds the associated course via `JoinCode`, and calls `$course->students()->syncWithoutDetaching([auth()->id()])` to enroll the student without removing other enrollments.

### Course Detail Page

`GET /courses/{course}` renders the course detail view with:
- The list of discussions.
- The join code and a QR-code URL pointing to the join page.
- A `JoinCode` is lazily created with `firstOrCreate` if one does not yet exist.

Access is checked with `Course::authorized()` — only the teacher and enrolled students can view a course; everyone else gets a 404.

---

## Discussions

### Creating a Discussion (Normal)

Teachers post a new discussion from the course detail page:

~~~
POST /discussions/{course}   → DiscussionController::store()
~~~

Only the course's teacher is authorised to create discussions. The controller validates this via an inline `Validator::after()` callback that produces a friendly error for unauthorised attempts.

### Creating a Scaffolded Discussion

A *scaffolded* discussion is pre-populated with responses written by the teacher (useful for seeding a discussion with model answers or sample posts):

~~~
GET  /courses/{course}/discussions/scaffold   → DiscussionController::createScaffold()
POST /courses/{course}/discussions/scaffold   → DiscussionController::storeScaffold()
~~~

Validation is handled by `StoreScaffoldedDiscussionRequest`. Each response in the `responses[]` array includes `user_id`, `content`, and optional `used_evidence`.

### Viewing a Discussion

~~~
GET /discussions/{discussion}   → Livewire page component (pages::discussion.show)
~~~

The discussion page is a Livewire full-page component that renders existing responses and allows students to post new ones. Real-time updates are pushed via Reverb (see [realtime.md](realtime.md)).

### Discussion Locking

A discussion can be locked manually or automatically:

- **Manual lock:** teacher sets `locked = true` via the discussion UI.
- **Automatic lock:** the `LockOverdueDiscussions` scheduled job sets `locked = true` on any discussion where `due <= now()`.

When locked, students cannot post new responses.

---

## Export

Teachers can export discussion data in several formats. All export routes require the authenticated user to be the course's teacher (403 otherwise).

### Response Exports

Exports every response in the discussion with reply-graph information.

| Route | Format | Filename |
|---|---|---|
| `GET /discussions/{id}/export/responses` | CSV | `{slug}-{date}-responses.csv` |
| `GET /discussions/{id}/export/responses/excel` | Excel (.xlsx) | `{slug}-{date}-responses.xlsx` |

**Columns:** `#`, `Student`, `Response`, `Posted At`, `Last Edited At`, `Replies To (#)`, `Replied By (#)`, `Used Evidence`

The `#` column is a zero-based index. `Replies To` and `Replied By` are comma-separated lists of the indices of the referenced responses, enabling graph reconstruction.

### Statistics Exports

Aggregates per-student participation metrics, including students who posted nothing.

| Route | Format | Filename |
|---|---|---|
| `GET /discussions/{id}/export/statistics` | CSV | `{slug}-{date}-statistics.csv` |
| `GET /discussions/{id}/export/statistics/excel` | Excel (.xlsx) | `{slug}-{date}-statistics.xlsx` |

**Columns:** `Name`, `Responses`, `Replies`, `Replies To`, `Evidence Used`

### Cloud Drive Export (Google Drive & OneDrive)

Users can authorize cloud storage access from their profile settings. Once authorized, export pages offer an option to save the spreadsheet directly to Google Drive or OneDrive.

#### OneDrive folder selection

Folder selection uses the **OneDrive JS Picker SDK** (`https://js.live.net/v7.2/OneDrive.js`), loaded at runtime from the CDN. When the user chooses OneDrive export, the frontend calls `window.OneDrive.open()` with `viewType: 'folders'` to open the Microsoft folder picker in a popup. A redirect page at `/onedrive-picker-redirect.html` (served from `public/`) is required to complete the picker's OAuth handshake. Once the user selects a folder, the picker returns the folder ID, which is passed back to the Livewire component via `$wire.exportToCloudFolder(folderId)`.

#### OneDrive upload

`M365GraphExportService::uploadSpreadsheet()` uploads a `.xlsx` file to the user's OneDrive using the **Microsoft Graph PHP SDK** (`microsoft/microsoft-graph`). Authentication is handled by an inline anonymous class implementing `AccessTokenProvider`, which injects the stored OAuth access token into the SDK's `BaseBearerTokenAuthenticationProvider`. The service first resolves the user's drive ID via `GET /me/drive`, then uploads the file to the selected folder (or root) using a `PUT` request to the drive item content endpoint.

---

## AI Translation

Users with a paid-tier subscription can enable automatic translation of discussion content into their preferred language.

### Configuration

| Environment variable | Purpose |
|---|---|
| `HUGGINGFACE_INFERENCE_API_TOKEN` | API key for the HuggingFace Inference API |
| `HUGGINGFACE_INFERENCE_ENDPOINT` | Base URL (default: HuggingFace router) |
| `HUGGINGFACE_TRANSLATION_MODEL` | Model to use (default: `google/madlad400-3b-mt`) |
| `HUGGINGFACE_INFERENCE_TIMEOUT` | HTTP timeout in seconds (default: 20) |

### Translation Service (`MadladTranslator`)

The `MadladTranslator` service:

1. **Normalises** the language code (strips region, lowercases, maps `cn → zh`).
2. **Checks** the language against a configurable allow-list (`translation.madlad_supported_languages`).
3. **Caches** translations for 7 days using a SHA-1 cache key derived from `language|text` (cache version is configurable for bulk invalidation).
4. **Calls** the HuggingFace Inference API with the MadLad input format: `"<2{lang}> {text}"`.
5. **Returns** the original text on any error (network failure, empty response, unsupported language).

Key public methods:

| Method | Description |
|---|---|
| `translate(string $text, string $lang)` | Translate a single string |
| `translateMany(array $texts, string $lang)` | Translate an array of strings |
| `translateForCurrentUser(string $text)` | Translate only if the current user has translation enabled and a paid allowance |
| `shouldTranslateLanguage(string $lang)` | Returns `true` if translation is needed (not English, language is supported) |

### Translation API Endpoint

~~~
POST /api/translation   (requires auth + subscription.allowance:translation)
~~~

Request body:
~~~json
{ "text": "Hello world", "target_language": "es" }
~~~

Response:
~~~json
{ "translated_text": "Hola mundo" }
~~~

---

## QR Codes

~~~
GET /qr?code={text}   → QRController::render()
~~~

Renders any URL or string as a PNG QR code using `chillerlan/php-qrcode`. Used on the course detail page to display a scannable join link for students.

The controller returns a raw `image/png` response — no base64 encoding or HTML wrapper.
