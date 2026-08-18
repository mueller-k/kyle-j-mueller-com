# Privacy-preserving Strava running feed

Research current as of 2026-08-17. Sources are limited to Strava's current developer documentation, API reference, Help Center, and legal terms.

## Decision

Do **not** build the public date-and-distance feed from the Strava API under the current terms. Strava's API Policy says data supplied by a specific user may be displayed or disclosed only to that authenticated user, not to other users—even when the data is publicly viewable on Strava. Trimming an activity to its start time and distance does not change that provenance, so it does not make the data safe to publish to anonymous visitors. The same policy limits cached Strava data to seven days and otherwise prohibits storing or displaying it to a third party. [Strava API Policy §§2.3 and 6.2](https://www.strava.com/legal/api_policy)

For the public site, use one of these paths:

1. **Recommended:** keep a tiny site-native run log in committed Markdown/frontmatter, authored by Kyle or populated from an independent source whose terms permit public display. Store only a date, distance, and optional note; consider date-only display and a delay before publication to avoid exposing a recurring routine.
2. Use Strava's supported profile/activity-feed embed if its fixed presentation and privacy behavior are acceptable. Strava explicitly supports embedding recent runs or a weekly summary, but the profile card includes activities governed by Strava's visibility rules and is not the proposed custom, reduced-field feed. [Strava: Sharing Your Activities and Routes With a Strava Embed](https://support.strava.com/en-us/articles/15402053-sharing-your-activities-and-routes-with-a-strava-embed)
3. If API-driven public display remains important, obtain written confirmation from Strava before implementation; Strava directs developers to contact it about unsupported or uncertain uses. [Strava API Agreement §2.2](https://www.strava.com/legal/api)

The remaining implementation notes apply only to a private surface shown to Kyle after authenticating him, or to a future public use that Strava expressly approves.

## API access and authentication

- Register one Strava API application. A newly created app starts with athlete capacity 1 ("Single Player Mode"), which is sufficient for Kyle's own account. [Strava rate limits: Athlete Capacity](https://developers.strava.com/docs/rate-limits/)
- Use Strava's OAuth 2.0 authorization-code flow. A web app sends Kyle to `GET https://www.strava.com/oauth/authorize`, verifies the returned `state` and accepted scopes, then exchanges the one-use code at `POST https://www.strava.com/oauth/token`. The application receives a short-lived access token, refresh token, expiry, and the scopes actually granted. [Strava authentication](https://developers.strava.com/docs/authentication/)
- Request only `activity:read`. It reads Kyle's activities visible to Everyone or Followers and excludes privacy-zone data. Do not request `activity:read_all`: it also exposes Only Me activities and privacy-zone data, neither of which this feature needs. The activity-list endpoint requires `activity:read`; Only Me activities are omitted without `activity:read_all`. [Strava authentication: scopes](https://developers.strava.com/docs/authentication/#detailsaboutrequestingaccess), [API reference: List Athlete Activities](https://developers.strava.com/docs/reference/#api-Activities-getLoggedInAthleteActivities)
- Keep the client secret and both tokens server-side. Access tokens expire six hours after creation. Before a request, refresh an expired or soon-to-expire token through `POST https://www.strava.com/oauth/token` with `grant_type=refresh_token`. Each successful refresh can rotate the refresh token; persist the newest value immediately because the previous refresh token is invalidated. [Strava authentication: refreshing expired access tokens](https://developers.strava.com/docs/authentication/#refreshingexpiredaccesstokens)
- Support revocation and deletion. Strava's current recommended revocation endpoint is `POST /oauth/revoke`; it becomes the only supported endpoint on 2027-06-01. Revocation invalidates associated tokens. [Strava authentication: deauthorization](https://developers.strava.com/docs/authentication/#deauthorization)

## Retrieval and strict data minimization

For an initial private backfill, call `GET /api/v3/athlete/activities` using `after`, `before`, and pagination. It returns complete `SummaryActivity` objects; the endpoint does not document a field-selection parameter. [API reference: List Athlete Activities](https://developers.strava.com/docs/reference/#api-Activities-getLoggedInAthleteActivities)

Immediately project each response into this allowlist and discard the original object:

| Field | Purpose |
| --- | --- |
| `id` | Deduplicate and handle later update/delete events; never display it. |
| `sport_type` | Keep `Run`, `TrailRun`, and, if desired, `VirtualRun`; discard all other activities. |
| `start_date` or `start_date_local` | Supply the run's time. Prefer `start_date` for stable UTC storage; derive display time explicitly. For stronger public privacy, publish only the calendar date and optionally delay it. |
| `distance` | Distance in meters; convert at presentation time and round deliberately. |

These field meanings and sport values are defined by Strava's `SummaryActivity` and `SportType` models. [API reference: SummaryActivity](https://developers.strava.com/docs/reference/#api-models-SummaryActivity), [API reference: SportType](https://developers.strava.com/docs/reference/#api-models-SportType)

The same response also contains location-bearing and identifying data, including `start_latlng`, `end_latlng`, `map`, activity name, device, gear, and exact local time. Never log, serialize, cache, commit, or forward the raw response. `activity:read` reduces exposure by excluding privacy-zone data, but it does not turn the response into a location-free payload; the `SummaryActivity` schema still includes coordinates and a map. [API reference: SummaryActivity](https://developers.strava.com/docs/reference/#api-models-SummaryActivity), [Strava authentication: scopes](https://developers.strava.com/docs/authentication/#detailsaboutrequestingaccess)

## Cache, deletion, and rate limits

- Strava Data may remain in a cache for no more than seven days. If an item checked at Strava is no longer available, remove it immediately. A Strava deletion must stop appearing within 48 hours. Revocation, account deletion, stopping API use, or termination triggers permanent deletion obligations. These rules make a durable, API-derived historical feed or a generated data file committed to the site repository unsuitable. [Strava API Policy §§6.2–7.4](https://www.strava.com/legal/api_policy)
- Default application limits are 200 overall requests per 15 minutes and 2,000 per day, plus a separate non-upload limit of 100 per 15 minutes and 1,000 per day. Limits reset on natural quarter hours and at midnight UTC; an over-limit request returns `429`. Read and overall limit/usage values arrive in the `X-RateLimit-*` and `X-ReadRateLimit-*` headers. [Strava rate limits](https://developers.strava.com/docs/rate-limits/)
- A single-athlete feed is small, but Strava specifically identifies activity polling as a cause of daily-limit exhaustion and recommends webhooks. [Strava rate limits: Adjustment Requests](https://developers.strava.com/docs/rate-limits/#adjustmentrequests)

## Webhooks versus polling

Prefer a webhook for a permitted private implementation:

- One application may have one subscription covering all authorized athletes. A public callback is registered with the app's client ID, client secret, URL, and verification token; it must echo Strava's challenge during setup. [Strava webhooks: Subscriptions](https://developers.strava.com/docs/webhooks/#subscriptions)
- Webhooks cover activity create/delete, selected updates (title, type, privacy), and athlete deauthorization. Their payload contains identifiers and change metadata, not distance or activity start time, so a create event triggers one authenticated activity fetch and immediate allowlist projection. [Strava webhooks: Event Data](https://developers.strava.com/docs/webhooks/#event-data)
- A callback must answer `200 OK` within two seconds; Strava retries up to three total attempts. Queue any fetching or processing asynchronously. [Strava webhooks: Event Data](https://developers.strava.com/docs/webhooks/#event-data)
- With only `activity:read`, changing an activity to Only Me produces a delete event and changing it back produces a create event. Delete the projected record on that event. [Strava webhooks: privacy changes](https://developers.strava.com/docs/webhooks/#event-data)

Use bounded polling only as a fallback if operating a webhook is disproportionate: fetch only activities after the last successful sync, observe the response headers, back off on `429`, and still reconcile deletions/privacy changes inside 48 hours. Polling does not relax the cache or public-display restrictions.

## Acceptance constraints for later planning

A first-release running feed is viable only if it satisfies all of these:

- Public run data is site-native/independently sourced, uses a supported Strava embed, or has explicit Strava approval; anonymous visitors never receive Strava API-derived data by default.
- No route, coordinate, map/polyline, activity name, health/performance metric, device, gear, or raw API payload reaches site storage, logs, build artifacts, analytics, or the browser.
- The public model contains only date, deliberately rounded distance, and optional authored commentary; precise time is an explicit opt-in because it can reveal routine.
- Any private Strava integration keeps credentials server-side, requests only `activity:read`, rotates refresh tokens safely, uses a seven-day-or-shorter cache, and handles deletion, privacy change, revocation, and rate limiting.
- The implementation rechecks Strava's then-current API Agreement, API Policy, and developer docs before launch because Strava may update them. [Strava API Agreement](https://www.strava.com/legal/api), [Strava API Policy](https://www.strava.com/legal/api_policy)
