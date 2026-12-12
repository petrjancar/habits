# Roadmap

Ideas for features to come. Nothing here is promised or scheduled; the order is a suggestion.

## Localization (Czech first)

Translate the app, starting with Czech.

- Best done before the other features, since each one adds more text to translate.
- Dates and numbers already go through `Intl` (`frontend/src/format.js`); the work is moving the texts from HTML and JS into a dictionary behind a small `t()` helper.
- Plurals need `Intl.PluralRules` (Czech: 1 den, 2 dny, 5 dní).
- The language is stored in the account settings, next to the first day of the week, and defaults to the browser's language. The docs stay in English.

## Note per check-in

A short note on a day's check-in ("ran 5 km, felt great"), turning a habit's calendar into a small journal.

- Should notes also be allowed on skipped days ("sick", "travelling")?
- **Reset progress** deletes check-ins, so it would delete their notes too: say so in its confirmation, or keep notes apart.
- Add notes to the backup format (bump its version) and to `docs/privacy.md`.

## Measurable habits

A habit with a daily target and a unit (8 glasses, 5 km); a day counts as done when its value reaches the target, so streaks and statistics keep working as they do.

- The progress ring can show partial progress.
- Chosen over a checklist inside a habit, which is mostly a group of habits.

## Profile image

An image for the account. Of little use while every account is a single person with nothing shared, so low priority.

## Notifications (reminders)

Remind about habits not done yet.

- Web Push needs a service worker, VAPID keys and a job in `pb_hooks` (`cronAdd`). On iOS, push works only in the app added to the home screen.
- Cheaper alternatives: an ICS calendar feed with reminders, subscribed to in the phone's calendar, or emails through PocketBase's SMTP settings.
- Shares the service worker with offline check-ins.

## Offline check-ins

Check off habits without a connection and sync them when it comes back.

- Needs a service worker, a queue in IndexedDB and syncing. A check-in is just "habit + day", so conflicts are simple.
- The service worker's caching must not bring back the stale pages fixed in 2.0.1 (`pb_hooks/cache.pb.js`).

## Sign-in with OIDC

Sign in through an identity provider, such as tinyauth, Authelia, Authentik or Keycloak.

- **Preferred:** PocketBase's built-in OIDC providers (`oidc`, `oidc2`, `oidc3`) on the `users` collection, configured from environment variables, plus a button on the sign-in page calling `authWithOAuth2({ provider: 'oidc' })`. Works if the provider serves `/.well-known/openid-configuration`.
- To decide: link to an existing account with the same (verified) email, create accounts on first sign-in even when registration is closed, an option to hide password sign-in, and the button's label.
- **Fallback** for a provider that only does forward auth: a route in `pb_hooks` that trusts a header such as `Remote-User` or `Remote-Email` from the reverse proxy. Off by default and limited to the proxy's address, since anyone who can reach PocketBase directly could fake the header.
