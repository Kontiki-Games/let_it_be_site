# App Store Connect — App Privacy questionnaire (draft answers)

Internal reference. Not part of the public site (excluded from nav
and the build via `exclude_docs` in `mkdocs.yml`).

**App: Let It Drop (`info.kontiki.let-it-be`)** — display name "Let It Drop"; bundle id remains the original `info.kontiki.let-it-be` (kept stable to avoid sandbox container migration).

## Data collection

Do you or your third-party partners collect data from this app?

- **No.**

(The app collects no data of any kind: no analytics, no crash
reporter, no ad SDK, no account system, no telemetry, no network
calls during normal use.)

If "No" is selected, the rest of the questionnaire short-circuits.
The store listing will display **Data Not Collected**.

## If Apple later requires per-category answers, the truthful state is:

- Contact info: **None**
- Health & fitness: **None**
- Financial info: **None**
- Location: **None**
- Sensitive info: **None**
- Contacts: **None**
- User content: stored only on-device; not transmitted off-device.
- Browsing history: **None**
- Search history: **None**
- Identifiers: **None**
- Purchases: **None** (in-app purchases not implemented in v0.1).
- Usage data: **None** (no analytics, no telemetry).
- Diagnostics: **None** (no crash reporter, no logs collected).

## Tracking

- Data used to track you: **No**
- Data linked to you: **No**
- Data not linked to you: **No**

## Notes for the reviewer (if asked)

- No SDKs in the build perform network calls. SDL3, abseil,
  ink-stroke-modeler, nlohmann/json are all local-only.
- Files written: see `privacy.md` on the public site.
- Privacy Policy URL: `https://kontiki.info/let_it_drop_site/privacy/`
- Support URL: `https://kontiki.info/let_it_drop_site/support/`
