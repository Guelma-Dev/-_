# «وجباتي» (wajabati) backend — standalone server

Anonymous install stats + announcements + FCM push + student
support inbox for the «وجباتي» app. No personal data.

## Fully independent — no shared state

This server is **separate** from the original University Meals
server. Nothing is shared between the two deployments:

- **Database/state:** deploy with this server's **own**
  `DATABASE_URL` (its own Postgres/Neon database). Installs,
  announcements, banner, booking health, support inbox, rate
  limits and alert cooldowns all live in this deployment's own
  state only.
- **Admin:** its own `ADMIN_PASSWORD` environment variable.
- **FCM:** its own Firebase service account
  (`FIREBASE_SERVICE_ACCOUNT_JSON`) and its own topics —
  `wajabati-announcements` for announcements and
  `wajabati-admin-alerts` for admin/support alerts, **never** the
  original server's shared `announcements` / `admin-alerts`
  topics. A push from here reaches «وجباتي» installs only. The
  topics are env-configurable via `FCM_ANNOUNCEMENTS_TOPIC` and
  `FCM_ADMIN_ALERTS_TOPIC`; a blank/invalid value falls back to
  the wajabati default.

No secret values belong in this repo: `DATABASE_URL`,
`ADMIN_PASSWORD` and `FIREBASE_SERVICE_ACCOUNT_JSON` are set only
as deployment environment variables.

Storage requires `DATABASE_URL` (Postgres/Neon). Local file storage is
explicit opt-in only: set `ALLOW_FILE_STORAGE=1` for local dev/tests;
without either, the server answers 503 instead of writing to an
ephemeral file. Public `/health` is liveness-only; DB/FCM detail is
behind admin auth at `/admin/health`.

## API contract (unchanged)

The contract is exactly what the current «وجباتي» app already
speaks, so the app works against this server as-is:

- The app identifies itself with `app="wajabati"` in `/register`,
  `/ping` and `/support` bodies; the tag is stored on the install
  and support records. A record with no (or an unknown) `app`
  falls into the legacy default bucket (`"university-meals"`)
  inside this server's own database — kept purely for contract
  compatibility. Only the two known ids are accepted as tags;
  anything else is stored as the legacy bucket, never as a new
  stats bucket.
- `GET /stats?app=wajabati` — wajabati installs/active/versions/
  wilayas/residences and wajabati `supportUnread`. `GET /stats`
  with **no** app parameter is the legacy bucket only (wajabati
  excluded by default), exactly as before. The reply also carries
  `app` (the selected app) and `installsByApp` (live install
  totals per bucket in this server's own state). Booking health,
  banner and announcement count carry no app tag in the client
  contract and belong to this deployment only.
- `GET /admin/support?app=wajabati` — wajabati inbox only
  (pagination, `total` and `unread` all describe that inbox); no
  app parameter is the legacy bucket's inbox only. Each message
  carries its `app`.
- `POST /admin/support/read|delete|bulk` accept an optional body
  `app`: it scopes the action and the returned `unread` count to
  that inbox. A bulk `scope` selector without `app` only ever
  touches the legacy bucket's inbox, so one bucket's delete-all
  cannot wipe the other's messages — the wajabati app sends
  `app="wajabati"` for bulk actions.
- An unknown `?app=`/body `app` value on those admin routes is
  `400 {"error": "bad_app"}`, never a silent fallback.
- A ping/support follow-up with no app field never flips a
  wajabati record back to the legacy bucket.

Run tests: `python3 -m unittest test_app_guard -v`
