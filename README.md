# App Legal Pages

Public legal and support pages for apps published by **alexGamer92**.

## Moved to alexandrustruta.ro (30 December 2026)

The privacy, terms and support pages of every app now live on https://alexandrustruta.ro (repo `alexstruta`,
`content/legal/`). Edit them there. Each app's `_redirects` sends visitors to the new
pages. Do not import the HTML files here into the site. Still served from here: Twenty Questions `/join` and
`/.well-known/`, Thumbrot `/promote`, and every `app-ads.txt`.

The sections below describe the setup before this move; where they differ, this section is right. `_redirects` works
only on Cloudflare Pages, so the HTML files are small forwarding pages: they also cover the GitHub Pages copy
(`alexgamer92.github.io/apps-legal-pages/`). The old legal text is in the git history.

## Structure

Each app gets its own folder:

```
<app-slug>/
  privacy/index.html
  terms/index.html
  support/index.html
```

The first app is `twentyquestions`.

## Cloudflare Pages (TwentyQuestions)

The TwentyQuestions pages are published by the Cloudflare Pages project `twentyquestions-legal`, which
deploys on every push to `main`. The site serves `twentyquestions/*` and `assets/` at its root, with the
privacy policy as the home page:

- `https://twentyquestions-legal.pages.dev/privacy/`
- `https://twentyquestions-legal.pages.dev/terms/`
- `https://twentyquestions-legal.pages.dev/support/`
- `https://twentyquestions-legal.pages.dev/join?code=ABC234` (and `?kind=race&code=…`): the invite link the app
  shares. With the app (build 19 or later) it opens the Join screen (a universal link, through
  `twentyquestions/.well-known/apple-app-site-association`, served as JSON by `twentyquestions/_headers`); without
  it, `twentyquestions/join/index.html` shows the code with Open in app and App Store.

Build command: `mkdir -p dist && cp -R assets dist/ && cp -R twentyquestions/. dist/ && cp dist/privacy/index.html dist/index.html`;
output directory: `dist`. It copies `twentyquestions/.`, not `twentyquestions/*`: a `*` glob skips dot-folders and would leave `.well-known` out. Check after a deploy:
`curl -sI https://twentyquestions-legal.pages.dev/.well-known/apple-app-site-association` gives `200`,
`content-type: application/json` and no `location`.

The app's Profile links (`AppLinks` in `twentyq/.../Screens/ProfileScreen.swift`) point here; App Store
Connect's privacy policy, terms and support URLs should be these too.

## TwentyQuestions pages

The TwentyQuestions privacy policy, terms and support pages describe build 17 as checked on 2026-10-23:
no registration or sign-in (an anonymous Supabase account from first launch), an optional Game Center link
(only a SHA-256 hash of the team player ID is stored, never the nickname), automatic player names, RevenueCat
purchases, "Delete my data" in Profile, and the 90-day purge of unlinked guests that never had credits;
no ads or tracking. Sources: `twentyq/docs/specs/2026-10-23-no-sign-in-*.md`, the
`20261023*` migrations and the `game-center-link`, `delete-account` and `revenuecat-webhook` functions.
Update them whenever the app's data handling changes, and keep the support contact current. They are not
attorney-reviewed.

## Adding another app

Copy the `twentyquestions` directory, rename the folder to the new app slug, then fully rewrite the app-specific legal text.

## Chef Enzo pages
- `https://alexgamer92.github.io/apps-legal-pages/chefenzo/privacy/`
- `https://alexgamer92.github.io/apps-legal-pages/chefenzo/terms/`

These pages describe the pre-release implementation reviewed on 2026-10-18: local
saves, no player account or cloud save, unavailable ads and unconfigured purchases.
Unity LevelPlay and Apple subscriptions through Unity IAP 5.4.4 / StoreKit 2 are
planned, not represented as live. Before enabling them, verify SDK data flows,
actual mediated partners, consent/ATT controls and provider retention/transfers;
update the policy and App Store privacy answers together. Confirm the subscription
benefits/content schedule and localized price before offering purchases.
Support uses the existing developer contact. These pages are not attorney-reviewed.

## Honest Minutes pages

Served by the Cloudflare Pages project `honest-minutes` from this repo (`main`). The build copies
`honestminutes/*` and `assets/` to the site root:

- `https://honest-minutes.pages.dev/privacy/`
- `https://honest-minutes.pages.dev/terms/`
- `https://honest-minutes.pages.dev/support/`

Build command: `mkdir -p dist && cp -R assets honestminutes/* dist/`; output directory: `dist`.

They describe Honest Minutes 1.0 as of 2026-10-28: no account, no server, no analytics; pages stored only on the
device; an optional Game Center sign-in (best streak, total minutes, five achievements); a one-time Pro purchase
through Apple; local reminders. Source: the MinutesWritten repo. Not attorney-reviewed.

## Thumbrot pages

Served by the Cloudflare Pages project `thumbrot-legal` from this repo (`main`), like the other apps. The build
copies `thumbrot/*` and `assets/` to the site root (`thumbrot/index.html` is the home page):

- `https://thumbrot-legal.pages.dev/privacy/`
- `https://thumbrot-legal.pages.dev/terms/`
- `https://thumbrot-legal.pages.dev/support/`
- `https://thumbrot-legal.pages.dev/promote/`

Build command: `mkdir -p dist && cp -R assets thumbrot/* dist/`; output directory: `dist`.

The app and App Store Connect use the short links on the Cloudflare Pages project `thumbrot`
(`https://thumbrot.pages.dev/privacy`, `/terms`, `/support`, `/promote`, and `/` for the home page), which redirect
here; their `_redirects` lives in the Thumbrot repo (`remote/_redirects`). So these pages can move without an app update.
The promote page offers free card swaps only: the app links to it, and Apple doesn't allow an app to link to
the sale of ad space in that app (guideline 3.1.3(g)), so paid placements are never mentioned there.
The pages describe Thumbrot 1.0 as of 2026-10-30. Source: the Thumbrot repo. Not attorney-reviewed.

## CycleTron pages

Served by the Cloudflare Pages project `cycletron-legal` from this repo (`main`), like the other apps. The build
copies `cycletron/*` and `assets/` to the site root:

- `https://cycletron-legal.pages.dev/` (home, `cycletron/index.html`)
- `https://cycletron-legal.pages.dev/privacy/`
- `https://cycletron-legal.pages.dev/terms/`
- `https://cycletron-legal.pages.dev/support/`

Build command: `mkdir -p dist && cp -R assets cycletron/* dist/`; output directory: `dist`.

They describe CycleTron 1.0 build 24 as of 2026-11-04: local-only, with no account, sign-in, server or backup;
rides, routes and Health data stay on the iPhone and Apple Watch; Premium through Apple (StoreKit), following the
Apple Account; Apple Maps for maps and directions; no ads, analytics or tracking. They replace the pages on
cycletron.app. Source: the CycleTron repo (`docs/DECISIONS.md`, 2026-11-02 local-only release). Not attorney-reviewed.

## RAM Rush pages

Served by the Cloudflare Pages project `ramrush-legal` from this repo (`main`), like the other apps. The build
copies `ramrush/*` and `assets/` to the site root:

- `https://ramrush-legal.pages.dev/` (home, `ramrush/index.html`)
- `https://ramrush-legal.pages.dev/privacy/`
- `https://ramrush-legal.pages.dev/terms/`
- `https://ramrush-legal.pages.dev/support/`
- `https://ramrush-legal.pages.dev/app-ads.txt` (AdMob authorized sellers, `ramrush/app-ads.txt`)

Build command: `mkdir -p dist && cp -R assets ramrush/* dist/`; output directory: `dist`.

They describe RAM Rush 1.0 (pre-release) as of 2026-11-09 ("RAM Rush: 8-Bit Memory Run", bundle `com.ramrush.game`,
App Store id 6832566540, not yet released): no account, sign-in, server or analytics; progress (best results, cleared
levels, the run to resume) stored only on the device, no iCloud sync; opt-in Google AdMob rewarded ads only ("Watch ad:
+1 life" after losing all lives), with Google's UMP consent message in the EEA, UK and Switzerland, no ATT prompt and
no IDFA; the extra life only after a watched ad, none when offline or no ad is available; ECC Mode, a weekly subscription through Apple
(5 lives, 10% loss, not ad-free); ages 13+, with Apple's Declared Age Range kept on the device and used only to pick Google's
child or teen ad treatment; Google receives the approximate location derived from the IP address; Settings › Report an ad
emails us (the age check and Settings land in the app before submission). Ram Banks, the hero, is a fictional cartoon character. Source: the RAM Rush game repo.
Not attorney-reviewed.
