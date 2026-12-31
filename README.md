<div align="center">

# Zerium Browser

**A free, open-source, privacy-first browser for Android.**

Native ad & tracker blocking · Cosmetic filtering · YouTube ad suppression · No accounts · No telemetry

[![CI — Build, sign and publish](https://github.com/ansaribilal14/zerium-browser/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/ansaribilal14/zerium-browser/actions/workflows/build.yml)
[![Stable release](https://img.shields.io/github/v/release/ansaribilal14/zerium-browser?sort=semver&label=stable&color=2E7D32)](https://github.com/ansaribilal14/zerium-browser/releases/latest)
[![Rolling build](https://img.shields.io/badge/rolling-latest-1565C0)](https://github.com/ansaribilal14/zerium-browser/releases/tag/latest)
[![Platform](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://www.android.com/)
[![Java](https://img.shields.io/badge/Java-17-EE8721?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![License](https://img.shields.io/github/license/ansaribilal14/zerium-browser?color=6F42C1)](LICENSE)

[Download](#installation) · [Releases](#releases--channels) · [Documentation](#documentation) · [Report a bug](https://github.com/ansaribilal14/zerium-browser/issues/new?template=bug_report.yml) · [Security](SECURITY.md)

</div>

---

## Why Zerium

Zerium is a privacy-first Android browser that treats ad and tracker blocking as a core engine feature, not an afterthought. It is built for people who want a fast browser that respects them by default: no account, no telemetry, no ads served by the browser itself, and full source transparency under GPL-3.0.

The project follows three hard rules. First, **honesty over marketing**: every capability documented here is actually implemented in the code, and the [limitations section](#honest-limitations) is explicit about what the current engine can and cannot do. Second, **blocking must be native and transparent**: the browser ships with a bundled blocklist, counts every blocked request, and shows you the numbers. Third, **the whole product must be reproducible** from this repository with one command or one CI run.

## Feature overview

- **Network-level blocking** — ads, trackers, and malware domains are filtered in `shouldInterceptRequest` using the bundled StevenBlack unified hosts list (~80k domains, MIT licensed) plus ~60 curated URL-pattern rules covering ad exchanges, analytics pixels, and popup networks. Every blocked request is counted per page, per session, and all-time.
- **Cosmetic filtering** — 1,200 sanitized element-hiding selectors (a validated EasyList generic-hide subset, CC-BY-SA-3.0, with curated additions) are injected at document start on supporting WebViews, so ad containers are hidden before the page first paints; a debounced MutationObserver keeps hiding dynamically inserted ads.
- **YouTube ad suppression** — modeled on uBlock Origin's actively maintained YouTube scriptlets: ad structures are pruned from player responses *before the player parses them*, so most ads are never scheduled and never show up (the closest a WebView can get to Brave's aggressive-mode "block" behavior); any remaining skip buttons are clicked the instant they appear; a strictly-scoped fallback finishes unskippable in-stream ads muted and fast-forwarded, then restores your exact playback rate — overlay ads and normal playback are never touched. On by default, with a Settings toggle. See `docs/CONTENT_BLOCKING.md` for the honest scope.
- **Anti-adblock bypass** — sites that detect blockers and wall themselves off ("Ads Blocker Detected!!!", full-screen overlays, scroll locks) are handled by a dedicated layer that runs at document start: known detector scripts are blocked from a curated list, walls are removed by structural + text confidence scoring (never keyword-hiding), bait countermeasures work without spoofing any page API, and a MutationObserver catches overlays that appear late. Walls hidden inside theme wrappers are reached by a bounded descent, and published widgets (like the CHP Ads Block Detector) are caught by their un-randomizable artifacts — branding links and plugin asset paths — even when the wall's own class names and text are customized. Cookie-consent dialogs, paywalls, logins and CAPTCHAs are never touched. A "Zerium Protection" panel holds the toggles plus a per-site **Fix this site** aggressive mode. Broad compatibility is the goal — no promise that every anti-adblock system can be defeated.
- **Live transparency** — menu shows blocked counts; the padlock icon and connection dialog explain HTTPS status; a per-site allowlist exempts chosen domains.
- **Tabs** — multi-tab browsing with a Chrome-style grouped-card grid switcher, a two-mode **Normal / Private** selector (with live counts; New Tab and Close All follow the selected mode, Space chips only in Normal), edge-swipe tab switching, and session restore across restarts. Normal mode shows the active Space's regular tabs and groups; Private mode shows only private tabs.
- **Genuine private sessions** — every incognito session gets its own ephemeral engine profile (`incognito_*` via WebView multi-profile) with a dedicated cookie jar and site storage that shares nothing with the default profile or any Space. Cookies and site storage are wiped and the profile is deleted when the last private tab closes (WebViews destroyed first; AndroidX deletion lifecycle respected); a startup sweep deletes orphaned profiles after force-stop. Private tabs are never restored, never screenshotted, never grouped, never moved into Spaces, and get no history or remote autocomplete. When the WebView provider lacks multi-profile support Zerium refuses to open private tabs instead of pretending they are isolated. Downloads you explicitly make still land in Downloads.
- **Native omnibox suggestions** — while you type in the address bar: the current page (title + URL), local history matches with page title and URL (parameterized, deduplicated SQLite queries), a direct-URL row, and a search row using the selected engine. Optional **remote search suggestions** from the selected provider (Google included) behind a Search Suggestions setting that explains typed text is sent to the provider; requests are debounced (~250 ms), stale responses cancelled, capped at 8 rows, and offline falls back to local history only. Remote suggestions never run in a private tab. The start page's own typeahead is a separate surface.
- **Spaces** — tab groups with per-space logins: create isolated spaces that each carry their own cookie jar and site storage (WebView multi-profile), so the same site can stay signed in with a different account per space; switching spaces switches identity, closing tabs or the app never signs you out, and every space manages (rename, delete with data wipe) from its own sheet.
- **Tab groups inside Spaces** — Chrome-style grouped-card UI within the active space: the overview renders one compact group card per group (colour strip, name/count chip, member preview tiles) instead of flat header rows. Tap a group card to open its dedicated group-detail grid (back, overflow, member grid, "New tab in group" — new tabs join the group and the current Space). Drag a tab onto another tab to start a group, onto a group card to join it, or onto empty space to ungroup; a bare long-press opens the tab menu (add to group / remove from group / move to another Space) and a long-press on a group card opens the overflow (rename, eight-colour swatch palette, ungroup all, delete group). Grouping is pure metadata — moving tabs between groups never recreates the WebView, its history, scroll position or the space's login. See `docs/issues/tab-groups-inside-spaces.md`.
- **Privacy controls** — third-party cookie blocking (on by default), optional global cookie/JavaScript switches, Do Not Track + Global Privacy Control headers, algorithmic darkening, one-tap data clearing (history, cookies, site storage).
- **Update check, not telemetry** — once a day on launch the app fetches a static version manifest from `momoverse.cv` (no identifiers, cookies, or device/version information) and, if a newer build exists, shows a dismissible prompt linking to the APK. Nothing is reported back. See [docs/PRIVACY.md](docs/PRIVACY.md).
- **Real browser plumbing** — omnibox with smart URL/search detection, built-in plus custom search engines, bookmarks and history (SQLite), file upload support, camera/microphone permission prompts, geolocation prompts, SSL error warnings, find-in-page, share targets, long-press link/image menus (open in new tab, copy, share, download), full-screen video, Material You dynamic theming with system/light/dark modes.
- **Reader view** — clean, theme-aware article rendering powered by Mozilla Readability (Apache-2.0), with byline and estimated reading time; the original page is restored exactly on toggle-off and nothing is re-fetched.
- **Desktop site, per tab** — desktop user agent derived from the device's own WebView engine version (never a stale hardcoded one), with one-tap toggle and reload.
- **Translate page** — one-tap full-page translation through Google's `translate.goog` proxy in the same tab, no API key, with a View-original way back.
- **Print / Save as PDF & Add to home screen** — the Android printing framework renders the page (the print dialog offers Save as PDF); any site can be pinned to your launcher with its favicon.
- **HTTPS-first upgrades** — main-frame `http://` navigations are upgraded to `https://` automatically (local addresses skipped); certificate failures still raise an explicit dialog.
- **Android link handling** — Zerium registers as a full browser target for http/https links (`ACTION_VIEW` + BROWSABLE), so "open with" choosers and app-link flows can hand pages to it; a Settings → Links section lets you request **Default browser** (Android 10+ role request) and choose where external links land — default space, current space, or ask every time. Incoming http(s) links always open as a new tab in a legitimate space, never silently into an isolated space's cookies. See `docs/issues/android-browser-integration.md`.
- **Filter list updates** — the hosts blocklist and the cosmetic rules refresh themselves about once a week (or on demand from Settings) with validated, atomically swapped downloads that apply without a restart.
- **Personal tuning** — web text size (50–200%, applied live), force-enable zoom, media autoplay control, pull-to-refresh toggle, edge-swipe gesture toggle, custom start-page shortcut tiles (automatic most-visited or your own list), and a one-tap "Allow this site" exemption in the blocking dialog.
- **Site settings panel** — per-site JavaScript, per-site ad-blocking exemption and per-site desktop-site memory for the host you are on; stated plainly in the panel itself, per-site cookie rules are not possible on the WebView engine.
- **Password autofill** — delegated to the credential manager you enable at the Android system level (Bitwarden, KeePassDX, system providers); Zerium stores, reads and transmits no passwords and only surfaces the system autofill status.
- **GeckoView Phase-0 spike** — a separate `:gecko-spike` module boots a real GeckoSession and compiles in CI (`docs/GECKOVIEW_SPIKE.md`); the shipped browser stays on the System WebView. Sync was evaluated honestly and deliberately not shipped (`docs/SYNC_EVALUATION.md`).
- **Turbo download engine** — a full download manager built into the browser: multi-connection range downloads (up to 8 connections per file where the server supports HTTP ranges, automatic single-connection fallback), pause/resume with persisted partial progress that survives restarts, a bounded download queue, automatic retry with backoff, and background downloading through a foreground service with per-task progress notifications (speed, ETA, pause/resume/cancel actions). Files are organized into category folders under `Download/Zerium/` (Video, Audio, Images, Docs, Archives, APKs, Other).
- **Media grabber** — "Media on this page" lists the videos, audio tracks, HLS/DASH playlists, direct file links and blob-backed players detected on the page by an in-page scanner and network sniffing; one tap sends any item to the download engine. Blob-backed players are captured in-page and streamed to the app in chunks (300 MB cap, refused politely above it). Encrypted (AES-128/SAMPLE-AES) and DRM-protected streams are honestly refused, never silently broken.
- **Jetpack Compose (Material 3) surfaces** — the download manager, media grabber sheet and appearance screen are built with Jetpack Compose and Material 3, matching the app's tonal palette, with Material You dynamic color support and light/dark schemes mirroring the classic UI.
- **Appearance customization** — theme mode (System/Light/Dark), a Material You dynamic-color toggle (Android 12+), and six accent colors; applies instantly to the Compose screens (classic screens pick the palette up on next launch), stated honestly on the screen itself.
- **Brave-style menu and start page** — two menus, two jobs: the top ⋮ opens the full sectioned bottom sheet (circular quick-nav row: back / forward / refresh / share, then browsing, page tools and app entries), while the bottom task bar's ⋮ opens a compact quick-actions sheet (new tab / incognito / spaces / downloads row, then bookmarks, history, media, find, desktop site, reader and translate) — so the thumb-zone menu is short and the top menu is complete. The start page carries a three-metric **Privacy Stats** card (Trackers & Ads Blocked, Est. Data Saved, Est. Time Saved — Brave's conservative ≈50 KB + ≈50 ms per-block formula, computed on-device), favicon shortcut tiles with monogram fallback, and DuckDuckGo search suggestions while typing on the start page only; **Delete browsing data** (history, cookies/site data, caches) sits in the menu — the WebView cookie jar is shared engine-wide, so cookie clearing is global and stated as such.

## Releases & channels

Zerium ships on two channels. Both APKs are signed with the same key, and every release includes `SHA256SUMS.txt` for verification.

| Channel | Tag | What it is | Audience |
|---------|-----|------------|----------|
| **Stable** | `vX.Y.Z` (e.g. [`v1.1.0`](https://github.com/ansaribilal14/zerium-browser/releases/tag/v1.1.0)) | Immutable, tagged, versioned release. History in [`CHANGELOG.md`](CHANGELOG.md). | Daily use — recommended |
| **Rolling** | [`latest`](https://github.com/ansaribilal14/zerium-browser/releases/tag/latest) | Recreated on every successful build of `main`; includes the newest fixes. | Testers and contributors |

Each release provides a **signed release APK** (recommended) and a **debug APK** (for development), named `Zerium-v<version>-{release,debug}.apk`.

## Installation

1. Download `Zerium-v*-release.apk` from the [stable release](https://github.com/ansaribilal14/zerium-browser/releases/latest).
2. Optional but recommended: verify integrity with `sha256sum -c SHA256SUMS.txt`.
3. Open the APK and allow installs from your browser or file manager when prompted.
4. Requires **Android 8.0+** (API 26). Universal APK: arm64-v8a, armeabi-v7a, x86, x86_64.

## Documentation

| Document | Contents |
|----------|----------|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Engine decision matrix — why v1 ships on System WebView and what GeckoView/Chromium-fork tracks would change |
| [`docs/GECKOVIEW_MIGRATION.md`](docs/GECKOVIEW_MIGRATION.md) | Full GeckoView migration assessment — what ports untouched, what gets rewritten (API-by-API), costs, and a phased no-Chromium-fork plan |
| [`docs/GECKOVIEW_SPIKE.md`](docs/GECKOVIEW_SPIKE.md) | The Phase-0 spike module: what it proves, how to build it, what it deliberately is not |
| [`docs/SYNC_EVALUATION.md`](docs/SYNC_EVALUATION.md) | Why sync is not shipped and what the honest serverless alternative is |
| [`docs/CONTENT_BLOCKING.md`](docs/CONTENT_BLOCKING.md) | The three blocking layers, YouTube suppression scope, and why network-level in-stream removal is impossible on WebView |
| [`docs/PRIVACY.md`](docs/PRIVACY.md) | What Zerium does and does not collect (short version: nothing) |
| [`docs/BUILD.md`](docs/BUILD.md) | Toolchain requirements, release signing, CI internals |
| [`docs/RESEARCH_SUMMARY.md`](docs/RESEARCH_SUMMARY.md) | Research basis and third-party license matrix |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Prioritized future work |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history (Keep a Changelog format) |

## Honest limitations

Zerium v1 uses the **Android System WebView** engine. That is a deliberate, documented tradeoff (see `docs/ARCHITECTURE.md`): it lets a small team ship a small, fast, fully CI-buildable browser instead of maintaining a 100 GB Chromium fork. It also brings real constraints, stated plainly (the GeckoView path out of them is assessed in `docs/GECKOVIEW_MIGRATION.md`):

1. **No extension support.** WebView has no WebExtensions API.
2. **In-stream video ads (including YouTube's) cannot be removed at the network level**, because they are served from the same endpoints as the video itself. Zerium therefore suppresses them client-side (player-API pruning + auto-skip + overlay hiding), which removes or shortens most of them; it remains an arms race and some formats can still slip through as YouTube changes.
3. **Anti-adblock bypass is best-effort by design.** It handles known detector scripts and confidence-scored walls; heavily obfuscated or server-side walls may not clear, and "Fix this site" helps but does not guarantee. It never bypasses paywalls, logins or CAPTCHAs.
4. **DNT/GPC headers apply to main-frame requests**; WebView does not expose per-subresource header injection.
5. **Incognito shares the WebView cookie jar** with normal tabs; history and bookmarks are skipped. Persistent cookie isolation exists where it matters — Zerium Spaces give every isolated space its own profile (cookies, site storage, service workers) via the WebView multi-profile API, gated by a runtime capability check on devices with older WebView providers.
6. Blocking is domain/path based; it is not a full filter-list DSL (no EasyList syntax) in v1.
7. **Downloaded streams have real-world limits.** MSE/DASH media delivered as many small encrypted or indexed segments is only partially capturable; DRM (Widevine/FairPlay) streams are never downloadable. Multi-connection speedups only materialize when the server supports HTTP ranges. Blob capture needs the page's own cooperation and is capped at 300 MB. Torrents are not supported (no engine in-app).

## Roadmap

7. **GeckoView engine track** — Phase-0 spike shipped and green in CI (`:gecko-spike`, `docs/GECKOVIEW_SPIKE.md`); full plan in `docs/GECKOVIEW_MIGRATION.md`, real WebExtensions and per-profile cookie isolation become possible after the decision gate.
2. Local export/import of user data (bookmarks, history, allowlist, per-site settings) — the honest serverless alternative to sync.
3. Custom filter syntax (subset of EasyList element hiding) and domain-qualified cosmetic rules.
4. ~~WebView Profiles API for true incognito isolation~~ — shipped as Zerium Spaces (v1.10.0): persistent isolated spaces on the multi-profile API; incognito remains engine-shared by design.
5. Reproducible release signing documentation.

(Shipped in v1.10.0: Zerium Spaces — tab groups with per-space logins on the WebView multi-profile API. Shipped in v1.9.0: turbo download engine with pause/resume and background notifications, media grabber, HLS stream downloads, category folders, Jetpack Compose/Material 3 download + media + appearance screens, theme customization. Shipped in v1.5.0: HTTPS-first main-frame upgrades, reader view, translate, print, custom engines, automatic list updates. Shipped in v1.6.0: site settings panel, long-press context menus, edge-swipe tab switching, password-autofill status, downloads detail, GeckoView Phase-0 spike, sync evaluation.)

## Building from source

```bash
./gradlew assembleRelease   # signed via KEYSTORE_FILE / KEYSTORE_PASSWORD env
./gradlew assembleDebug     # no signing required
./gradlew lint
```

Full toolchain requirements are in [`docs/BUILD.md`](docs/BUILD.md). CI builds both APKs on every push to `main`, computes SHA-256 checksums, publishes the rolling `latest` release, and creates a tagged stable release whenever `versionName` changes (`.github/scripts/publish_release.sh`).

## Repository layout

```
app/src/main/java/com/zerium/browser/    Browser engine, UI, blocking, storage
app/src/main/assets/blocklists/          Bundled hosts list + cosmetic selectors
gecko-spike/                             GeckoView Phase-0 spike module (not shipped; docs/GECKOVIEW_SPIKE.md)
docs/                                    Architecture, blocking scope, privacy, build, research
.github/workflows/build.yml              CI: build, sign, checksums, release publication
.github/scripts/publish_release.sh       Release notes generation + two-channel publishing
CHANGELOG.md                             Version history (Keep a Changelog)
```

## Contributing and community

Contributions are welcome — please start with [CONTRIBUTING.md](CONTRIBUTING.md), which covers the development environment, the Conventional Commits requirement, and the review checklist. Bug reports and feature requests go through the [issue templates](https://github.com/ansaribilal14/zerium-browser/issues/new/choose). Security vulnerabilities are handled privately per [SECURITY.md](SECURITY.md). All participants agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

- Zerium code: **GPL-3.0** (see [`LICENSE`](LICENSE)).
- Bundled hosts list: [StevenBlack/hosts](https://github.com/StevenBlack/hosts), MIT.
- Android, androidx, Material Components: Apache 2.0 / their respective licenses.

Credits and the detailed license matrix: [`docs/RESEARCH_SUMMARY.md`](docs/RESEARCH_SUMMARY.md).

---

## Project status

**Completed project** — verified in the portfolio audit of **7 November 2026** (README, codebase and project state reviewed).

_Last verified: 7 November 2026_
