# App Store Connect — field cheat sheet

Internal reference. Excluded from the public site (see `mkdocs.yml`
`exclude_docs`). Paste-ready copy for the US App Store submission of
**Let It Drop**.

The App Store display name is **Let It Drop** (a disambiguator
chosen because "Let It Be" was already taken on the store). The
bundle identifier remains the original `info.kontiki.let-it-be` to
avoid a sandbox-container migration.

---

## 1. App identity (one-time)

| Field            | Value                                           |
|------------------|-------------------------------------------------|
| Platforms        | iOS first; macOS added later via Add Platform   |
| Bundle ID        | `info.kontiki.let-it-be`                        |
| App name         | `Let It Drop`                                   |
| Primary language | English (U.S.)                                  |
| SKU              | `info.kontiki.let-it-be`                        |
| User access      | Full Access                                     |

## 2. Pricing and availability

| Field         | Value (recommended)                              |
|---------------|--------------------------------------------------|
| Price         | **TBD — confirm Free vs Paid (Tier 1 = $0.99)**  |
| Availability  | **United States only** (first release)           |
| Pre-orders    | Off                                              |

## 3. App information (per-version, localized en-US)

### Subtitle (30 char max)

```
Drop a ball. Take the answer.
```
(29 chars)

### Promotional text (170 char max, editable without resubmission)

```
A tiny Plinko-style decision helper for the moments you're stuck on a choice. No accounts, no tracking, no ads. Drop a ball, watch it land, move on.
```
(146 chars)

### Description (4000 char max)

```
Let It Drop is a small, focused decision tool. When you can't make
up your mind between a handful of options, drop a ball through a peg
field and let physics pick for you.

— What it is —
A pocket-sized "Plinko machine" for everyday choices: lunch, the
next book, who goes first, which task to tackle. You add the
options, the ball does the rest.

— What it isn't —
• No account, no login, no email.
• No analytics, no telemetry, no crash reporters.
• No ads, no in-app purchases.
• No cloud sync — your data stays on your device.

— How it works —
• Make a group with your options (2 to 8, your call).
• Choose how many picks you want per run (K = 1, 2, 3…).
• Tap, drop, watch. Done.

— Built for you, not for engagement —
Let It Drop is designed to help you stop deliberating and get on
with your day. It opens fast, makes one decision, and stays out of
the way.

We hope it helps.
```
(885 chars — well under the 4000 limit)

### Keywords (100 char max, comma-separated, used by store search)

```
decision,choice,random,picker,plinko,coin flip,yes no,wheel of fortune,roulette,dice
```
(85 chars)

### Support URL (required)

```
https://kontiki.info/let_it_drop_site/support/
```

### Marketing URL (optional)

```
https://kontiki.info/let_it_drop_site/
```

### Privacy Policy URL (required)

```
https://kontiki.info/let_it_drop_site/privacy/
```

### Category

| Field    | Value (recommended)                  |
|----------|--------------------------------------|
| Primary  | **Utilities**                        |
| Secondary| **Lifestyle**                        |

(Alternative: Primary = Lifestyle, Secondary = Entertainment.
Avoid "Games" — physics is incidental, not the product.)

### Copyright

```
© 2026 Kontiki Games
```

### Age rating

Answer the questionnaire with **all "None"** except:

| Question                                            | Answer       |
|-----------------------------------------------------|--------------|
| Unrestricted Web Access                             | No           |
| Gambling                                            | No           |
| Contests                                            | No           |
| Cartoon or Fantasy Violence                         | None         |
| Realistic Violence                                  | None         |
| Sexual Content or Nudity                            | None         |
| Profanity or Crude Humor                            | None         |
| Alcohol, Tobacco, or Drug Use                       | None         |
| Mature/Suggestive Themes                            | None         |
| Horror/Fear Themes                                  | None         |
| Medical/Treatment Information                       | None         |
| Simulated Gambling                                  | None         |

Resulting rating: **4+**.

## 4. App Privacy (separate section, NOT the Privacy Policy URL)

See [`app-privacy-questionnaire.md`](app-privacy-questionnaire.md).
Top-line answer: **Data Not Collected**.

## 5. Build / TestFlight

| Field                  | Value                                        |
|------------------------|----------------------------------------------|
| Build source           | Xcode Organizer → Distribute App → App Store Connect |
| Test Information email | `kontiki-games@hotmail.com`                  |
| Beta App Description   | "A tiny Plinko-style decision helper."       |
| Beta App Feedback Email| `kontiki-games@hotmail.com`                  |
| Beta App Review Notes  | "No account required. App is fully usable without any setup — just open and drop." |
| Export Compliance      | **No** (uses no encryption beyond the OS HTTPS stack the app does not call) |

## 6. Screenshots required

iOS (per device class — at least one set):

- 6.7" iPhone (e.g. iPhone 15 Pro Max) — **required**
- 6.5" iPhone (e.g. iPhone 11 Pro Max) — required if you don't supply 6.7"
- 5.5" iPhone (iPhone 8 Plus) — strictly speaking still required for older device support; many apps now skip
- 12.9" iPad Pro (3rd gen) — required if you support iPad
- 11" iPad Pro — required if you support iPad

macOS (only when the macOS platform is added later):

- 16:10 desktop screenshot — at least one, 1280×800 minimum

Use the in-app PNG-export hook (or screencap) on each simulator size.

## 7. Pre-submission checklist

- [ ] Bundle archive uploaded (Xcode → Organizer)
- [ ] Build selected for the version on ASC
- [ ] Privacy URL filled
- [ ] Support URL filled
- [ ] App Privacy questionnaire submitted (all None)
- [ ] Age rating questionnaire submitted (4+)
- [ ] Description, subtitle, promo, keywords filled
- [ ] Screenshots uploaded for every required device class
- [ ] Copyright filled
- [ ] Pricing tier selected
- [ ] Availability set to US only
- [ ] Export compliance answered (No)
- [ ] App review information: contact name, phone, email, demo account = N/A
- [ ] Notes for reviewer: "No account or network required. App is fully local."
- [ ] Submit for review
