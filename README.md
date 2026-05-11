# QNM — Qatar Night Markets

Native iOS app for discovering night markets, restaurants, and menu items in Qatar — with a leaderboard, gamified check-ins, and a spin-wheel reward system.

> Tech overview. Source isn't public. The companion marketing site is a separate Next.js project.

## What it actually does

You open the app, see a map of nearby night markets, tap one, and see its restaurants, menus, and live opening status. You earn points by spending time at a market (location-tracked), climb a public leaderboard, and spin a wheel for rewards. There's an admin path for content managers to upload restaurants and menus directly from the app.

Built solo in **pure SwiftUI** — no Flutter, no React Native. Iterated heavily on the leaderboard and location-tracking flow over a six-month run.

## Numbers

- **53 Swift files** across Components / Models / Views / Services / Utils
- **24 user-facing SwiftUI views** (HomeView, MarketDetail, RestaurantMenu, SearchResults, SpinWheel, Leaderboard, Profile, …)
- **7 Firestore collections** with a documented public/private data split
- **One single-binary iOS app** with built-in admin tooling for content uploads

## Stack

| Layer | Choice | Notes |
|---|---|---|
| UI | SwiftUI (iOS) | All views, animations, navigation — no UIKit fallbacks |
| State | `@StateObject` / `@ObservedObject` + `ObservableObject` services | Plain Swift; no Redux/TCA |
| Backend | Firebase (Auth, Firestore, Functions, Storage, Realtime DB, Messaging, App Check, In-App Messaging, Crashlytics, Analytics, Installations) | Single GCP project |
| Local cache | Core Data (`QNM.xcdatamodeld`, `Persistence.swift`) | Offline-first market + restaurant browsing |
| Images | **Kingfisher** | Disk + memory cache, async loading |
| Maps | MapKit | `MarketMapPin`, `MarketAnnotation`, GPX import for venue routes |
| Search | Firestore `menuItemsSearch` collection (denormalized) | Inverted token index in the collection name, not a separate search service |
| Anti-abuse | Firebase App Check | Required before any privileged write |
| Localization | NSLocalizedString + `LanguageSelectionView` | EN + AR |

## Architecture

```
 SwiftUI views
   │
   ├─ HomeView ────────► markets list / map / featured
   ├─ MarketDetailView ─► restaurants for that market
   ├─ RestaurantDetailView ─► menu items
   ├─ SearchResultsView ──► menuItemsSearch query
   ├─ LeaderboardView ────► top users by time-at-market
   ├─ SpinWheelView ──────► reward spin (rate-limited per day)
   ├─ ProfileView ────────► public profile, Instagram pill
   └─ AdminPanelView ────► restaurant + menu upload (gated)
            │
            ▼
 Service layer (ObservableObject)
   AuthenticationManager     ── Firebase Auth + reauth
   LocationTrackingManager   ── CoreLocation + time-in-region tally
   FavoritesManager          ── Firestore favorites array sync
   FirebaseManager           ── single Firestore handle
   RestaurantBatchUploader   ── admin batch uploads with image transcode
   DataUploader              ── single-doc admin uploads
            │
            ▼
 Firestore (7 collections)
   users           ── private profile (email, FCM, location)
   usernames       ── username → uid lookup
   leaderboard     ── public score, avatar colors, time totals
   restaurants     ── public, with subcollections
   markets         ── public night-market data
   menuItemsSearch ── public, denormalized for search
   app_config      ── feature flags + maintenance state
```

## Interesting bits

### Public/private data split in Firestore is documented up front

Before writing the rules I wrote a doc enumerating which fields are public, private, and admin-only — then translated it into security rules. Public on the user doc: username, avatar colors, time-at-market totals, account creation date, favorite items, Instagram handle, leaderboard position. Private: email, FCM token, real-time location. This split lives in `firestore-security-rules.md` and the rules implement it literally.

### Location tracking that actually respects battery

`LocationTrackingManager` uses CoreLocation's region monitoring (geofences around each market) rather than continuous foreground tracking. When the OS reports an `enter` event for a market region, the manager starts a tally; on `exit`, it commits the elapsed time to Firestore. No always-on GPS, no draining battery, and survives the app being killed because region events wake it up.

### Search without a search service

`menuItemsSearch` is a Firestore collection of denormalized rows — one per menu item, with tokenized fields. Search runs as a Firestore query with `array-contains-any` against the token field. Cheap, no Algolia bill, good enough for the catalog size. The tradeoff: search index has to be rebuilt by the `RestaurantBatchUploader` whenever a menu changes.

### Built-in admin path

Rather than ship a separate admin app, admin actions live inside the same binary, gated by a custom claim and `AdminPanelView`. Content managers download the same App Store build customers do — once their claim is set, the admin tab appears.

`RestaurantBatchUploader` and `RestaurantDataUploader` handle the actual ingestion: image transcode (Kingfisher's writer), atomic Firestore batch, and a follow-up write to `menuItemsSearch` to keep search current.

### Spin wheel + leaderboard tuned for ethical engagement

`SpinWheelView` is the only place users get a daily reward. It's rate-limited via a `lastSpunAt` field on the user doc — server-side enforced in security rules so it can't be bypassed. The leaderboard rewards time-at-market (real presence), not transactions (which would be gameable).

### Reauthentication for sensitive actions

Account deletion, email change, and a few admin operations go through `ReauthenticationView` — Firebase requires recent auth for those, and the UI surfaces a clean modal rather than failing with an opaque error. Apple Sign-In requires you to handle this gracefully or App Review will reject you.

### Kingfisher choice over `AsyncImage`

`AsyncImage` (SwiftUI built-in) does no caching across views; switching tabs re-downloads. Kingfisher caches on disk + memory and supports a placeholder/error pipeline. The 10-line wrapper over `KFImage` saved a measurable amount of bandwidth on a slow mobile data plan.

### GPX routes for getting to markets

The `GPX/` folder holds curated walking/driving routes to each market. MapKit consumes them via `MKGPXImporter` to render a polyline overlay. Useful in Qatar where some night markets are inside venue complexes that aren't well-indexed by Apple Maps directions.

## What I learned

- **SwiftUI is finally production-viable** if you're targeting iOS 16+. Edge cases that bit me in 2022 (`List` perf, navigation glitches) are mostly gone.
- **Documented data-visibility table first, security rules second.** Writing rules without a public/private fields table is a recipe for leaking things later.
- **Region monitoring beats continuous location.** Two orders of magnitude better on battery, and the iOS APIs are stable.
- **Don't pay for a search service until you need one.** A denormalized `*_search` collection got QNM to launch and beyond.
- **Custom claims for admin > a separate admin app.** Especially for content-heavy apps where the people uploading aren't engineers.
- **App Review will catch your reauth flow.** Build it before submitting, not after rejection.

## Status

Released on the App Store. Active development on Instagram-pill profile views and an expanded leaderboard with seasonal resets.

## Links

- Companion marketing site: separate Next.js project (qnm-website)
- Founder portfolio: [alifrangi.com](https://alifrangi.com)
