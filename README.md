# ShopLive Live-Commerce POC

## Overview

POC integrating the [ShopLive](https://www.shoplive.cloud/) live-commerce platform into the Ahal Community app. When a live broadcast is running, the beneficiary home screen shows a "LIVE now" banner; tapping it opens the ShopLive native player (video + chat + likes + PIP).

**Scope (POC):** viewer-only, guest authentication, access/campaign keys hardcoded with a Firebase Remote Config override. No backend involvement.

## Why the native SDK instead of a WebView

| | `shoplive_player` SDK (chosen) | WebView (campaign URL) |
|---|---|---|
| Playback | Native player, hardware decode | Browser player, heavier |
| Chat / likes / coupons | Built-in | Works but no native bridge |
| PIP | Real OS-level + in-app PIP | Not available |
| Deep integration (auth, events, product clicks) | Event streams over platform channels | postMessage hacks |
| Effort | `pub add` + 2 keys | Similar effort, worse UX |

WebView remains a fallback: load the campaign share URL from ShopLive Studio inside `webview_flutter` (already a dependency, see `lib/core/utils/web_view/app_web_view.dart`). Only worth it if the SDK becomes a blocker (e.g. store review or binary-size concerns).

## Architecture

```
lib/modules/shared/shoplive/
├── data/
│   └── shoplive_service.dart            @lazySingleton SDK wrapper (setAccessKey, play, close, PIP)
└── presentation/
    ├── provider/
    │   └── shoplive_provider.dart       ChangeNotifier — live availability + openLive()
    └── ui/
        └── live_now_view.dart           Home banner (pulsing LIVE badge, RTL-aware)
```

Supporting changes:

- **Config** — POC fallback keys (`accessKey`, `campaignKey`) in app constants:
  ```dart
  static const String shopLiveAccessKey   = '<ACCESS_KEY>';
  static const String shopLiveCampaignKey = '<CAMPAIGN_KEY>';
  ```
- **Remote Config service** — reads the RC key that drives live info:
  ```dart
  Future<String> getShopLiveConfig() async => getString('shoplive_config');
  ```
- **Providers** — register `ShopLiveProvider` app-wide and load status once at startup:
  ```dart
  ChangeNotifierProvider(
    create: (_) => ShopLiveProvider(shopLiveService, remoteConfigService)
      ..loadLiveStatus(),
  ),
  ```
- **Home screen** — drop the banner after the story carousel:
  ```dart
  const LiveNowView(),
  ```
- **Localization** — `liveNowBadge`, `liveNowTitle`, `liveNowSubtitle` (en + ar).
- **Analytics** — `shoplive_banner_click` event:
  ```dart
  FirebaseEventString.shopLiveBannerClick
      .log(parameters: {'campaign_key': campaignKey});
  ```

## Flow

1. App start → `ShopLiveProvider.loadLiveStatus()`.
2. Provider reads Remote Config key `shoplive_config`:
   ```json
   { "enabled": true, "campaignKey": "xxxxxxxx" }
   ```
   - RC empty / parse failure → fallback to `AppConfig.shopLiveCampaignKey` (hidden while placeholder value).
3. `isLiveAvailable == true` → `LiveNowView` renders on beneficiary home; otherwise `SizedBox.shrink()` (no gap).
4. Tap → analytics event → `ShopLiveService.init()` (idempotent `setAccessKey`) → `play(campaignKey)`.
5. `play()` launches the **native** ShopLive Activity/ViewController — fullscreen player with chat. Back/close returns to Flutter. No route registration needed.

## Getting the keys (ShopLive Studio)

1. Sign in to ShopLive Studio.
2. **Access key**: Admin → API key management (per account).
3. **Campaign key**: create a campaign (broadcast) → campaign detail → campaign key. Each broadcast has its own key.
4. For POC: paste both into `AppConfig`, or set `shoplive_config` in Firebase Console (dev project) — RC wins when present.

## Testing

1. Start a test broadcast from ShopLive Studio (or ShopLive Studio mobile app as broadcaster).
2. `fvm flutter run --flavor dev --target lib/main_dev.dart`
3. Verify:
   - Banner appears on beneficiary home (check Arabic RTL and English).
   - Tap opens fullscreen player with live video + chat.
   - Close returns to home; re-tap works.
   - RC `enabled=false` → banner fully hidden, no empty gap.

## Production path (making it dynamic)

### 1. Campaign discovery — replace the hardcoded key

Two options, in order of preference:

- **Backend endpoint** (recommended): Takamolat API returns the campaign schedule, e.g. `GET /v1/AhelApp/GetLiveCampaigns` →
  ```json
  { "campaignKey": "...", "title": "...", "thumbnailUrl": "...", "startsAt": "...", "isLive": true }
  ```
  Server tracks status via ShopLive server-side API/webhooks. Banner shows real title + thumbnail, plus a "starting soon" state before go-live.
- **Remote Config only** (cheap interim): keep `shoplive_config` JSON, extended with `title`/`thumbnail`/`startsAt`. Operations team flips `enabled` when the broadcast starts/ends. Downside: manual, RC fetch interval delays (~30s in this app).

Additionally: the SDK's `changeCampaignStatus` stream (already exposed via `ShopLiveService`) reports live/ended transitions while the player is open.

### 2. Secrets

Move `shopLiveAccessKey` out of source — same track as the existing `clientId`/`clientSecret` TODO in `AppConfig` (`--dart-define` / secrets manager). Separate ShopLive account/keys per flavor (dev/prod).

### 3. Authenticated viewers

Guest today. For production chat with real identity:

- Preferred: **JWT** — backend mints a ShopLive user JWT, app calls `ShopLiveCommon().setAuthToken(userJWT: ...)`. No PII sent from the client.
- Simpler: `setUser(ShopLiveCommonUser(userId, userName, ...))` — sends identity from the device; needs NHC privacy review before use.

### 4. Engagement / UX upgrades

- **Push + deep link**: OneSignal notification at go-live; deep link opens `play()` directly (SDK step 8 "deeplink" docs).
- **Preview mode**: `ShopLivePlayer().showPreview(campaignKey:)` — small muted floating preview instead of (or before) fullscreen; converts better than a static banner.
- **PIP**: `setEnterPipModeOnBackPressed(isEnterPipMode: true)` so back gesture shrinks the player instead of killing it; iOS needs `UIBackgroundModes: audio` for background audio.
- **Product clicks**: `handleNavigation` stream → route product URLs into in-app screens.

### 5. Ops & hardening

- Kill switch stays: RC `enabled=false` hides the entry point instantly.
- Pin the exact `shoplive_player` version (unverified pub.dev publisher); review on every upgrade.
- Release build: verify R8/ProGuard keeps `cloud.shoplive.**`; smoke-test alongside SSL pinning and jailbreak/root checks.
- Analytics funnel: banner impressions vs `shoplive_banner_click` vs watch time (`campaignInfo` / `log` streams).

## Known limitations (POC)

- No Flutter API to *query* live status — availability is config-driven, not truth-driven.
- Banner has no thumbnail/title from the actual campaign (static localized copy).
- Single campaign at a time.
- Player UI language follows the SDK/ShopLive Studio settings, not the app locale.
