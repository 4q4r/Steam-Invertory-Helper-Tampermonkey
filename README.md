<div align="center">

<h1>🧩 Steam Inventory Helper</h1>

Source snapshot of the **Steam Inventory Helper** Manifest V3 browser extension: inventory pricing, trade-offer tooling, market helpers and integrations for third-party skin marketplaces.

![Manifest V3](https://img.shields.io/badge/Manifest-V3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)
![Version](https://img.shields.io/badge/Version-2.4.15-informational?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Steam-1B2838?style=for-the-badge&logo=steam&logoColor=white)
![Language](https://img.shields.io/badge/Language-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Runtime](https://img.shields.io/badge/Runtime-Chromium-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)
![License](https://img.shields.io/badge/License-No%20license%20file-red?style=for-the-badge)

[Overview](#-overview) · [Feature surface](#-feature-surface) · [Architecture](#-architecture-and-data-flow) · [Permissions](#-permissions-and-network-access) · [License](#-license)

</div>

## 🧭 Overview

This repository contains a tracked source snapshot of the published **Steam Inventory Helper** browser extension, version `2.4.15`, declared as Manifest V3. The manifest names the extension `Steam Inventory Helper`, uses the short name `SIH`, defaults to English, and points its `homepage_url` at the Chrome Web Store listing for the product.

The extension is assembled from four moving parts:

- a background service worker that imports two prebuilt bundles;
- 44 declared content-script entries with 71 URL match patterns;
- a prebuilt options application under `dist/` and a popup page under `html/`;
- 164 JavaScript source files under `js/`, plus vendored libraries and 23 locale directories.

The manifest's localized description states that the extension enhances Steam with "auto-selling skins, affordable items from various sources, and much more." The code supports inventory price overlays, quick-sell and auto-sell controls, trade-offer helpers, market tooling and cross-marketplace price comparison; it does not contain an unattended background seller in the unminified source.

## 📑 Table of Contents

- [Overview](#-overview)
- [Feature Surface](#-feature-surface)
- [Architecture and Data Flow](#-architecture-and-data-flow)
- [Module Map](#-module-map)
- [Permissions and Network Access](#-permissions-and-network-access)
- [Runtime and Installation](#-runtime-and-installation)
- [Repository State and Provenance](#-repository-state-and-provenance)
- [Known Defects and Risks](#-known-defects-and-risks)
- [Project Tree](#-project-tree)
- [License](#-license)

## 🧱 Feature Surface

The content-script declarations define the actual reach of the extension. They cover four groups of pages.

| Area | Declared coverage | What the source does there |
| :-- | :-- | :-- |
| Steam Community | Trade offers, trade pages, inventories, profiles, market listings, market pages, badges, game cards, groups, invites, inventory history, trade-offer history | Adds price overlays, item rarity and knife-phase colouring, trade-offer summaries, market quick-buy and listing helpers, badge and level helpers |
| Steam Store | App, bundle and package pages, search, cart, wishlist, explore, points, account and transaction pages, checkout | Adds price and statistic blocks, spent-money summaries, store-page highlighting and checkout helpers |
| External skin markets | 20 adapters under `js/otherMarkets/`, including Waxpeer, market.csgo.com, BUFF, Skinport, Lis-Skins, HaloSkins, Shadowpay, BitSkins, White.Market, SkinOut, GamerPay, Mannco.Store, IGXE, DMarket, CS.Money, Tradeit, Skinbaron, CSFloat, Avan.Market and Skin.Place | Compares listings against Steam prices and exposes the same helper controls on marketplace pages |
| Epic Games Store | `store.epicgames.com` | Adds a free-game claim button, as described in the bundled release notes |

The inventory pricing script also carries a price queue (`js/PriceQueue.js`) that serializes provider requests, caches responses, retries failures after a delay and rotates through providers. The release-note fragment in `latestchanges/en.html` lists the last advertised changes: performance work, Skin.Place integration, TF2 key fixes, item grouping, an auto-trade settings button, free-item notifications, a Steam Desktop Authenticator shortcut and the Epic free-game button.

## 🗺️ Architecture and Data Flow

```mermaid
flowchart TD
  M["manifest.json"] --> CS["44 content-script entries"]
  CS --> PAGE["Steam, Epic and marketplace pages"]
  PAGE --> ISO["Content-script isolated world"]
  ISO --> INJ["Injected page-context scripts"]
  INJ --> PQ["PriceQueue and provider requests"]
  ISO --> ST["chrome.storage settings"]
  M --> SW["service-worker.js"]
  SW --> BG["bundle/js/background.js"]
  BG --> ST
  BG --> API["Vendor API hosts"]
```

The injection pattern is consistent across the source tree. A content script creates a `<script>` element whose `src` is a `chrome.runtime.getURL(...)` address, appends it to the page, and removes the element after load. `manifest.json` exposes those files through `web_accessible_resources`. This is how the extension reaches Steam page globals such as `g_rgAssets` and how the `.script.js` companions run in page context rather than in the isolated content-script world.

Settings travel through `chrome.storage.sync`. Content scripts read defaults inline, for example `js/market.js` reads keys such as `quickbuybuttons`, `totalrow`, `overallsum`, `highlight`, `bookmarkscategories` and `lang` before rendering controls. The background service worker imports `bundle/js/common.js` and `bundle/js/background.js`; the two content scripts that need cross-page state send runtime messages to it.

## 🧩 Module Map

| Path | Role | Notes |
| :-- | :-- | :-- |
| `manifest.json` | Extension declaration | Manifest V3, version `2.4.15`, 44 content-script entries, 71 match patterns, broad permissions |
| `service-worker.js` | Background entry point | Registers empty `install`, `activate` and `fetch` listeners, then imports two prebuilt bundles inside a `try/catch` |
| `rules.json` | Declarative Net Request ruleset | Contains an empty JSON array; no rules are defined |
| `js/common/settings.js` | Settings bridge | Listens for extension-colour and simplified-UI messages, applies inline CSS |
| `js/tradeoffer.js` | Trade-offer page entry | Injects `priceutils`, Steam globals, knife-phase and rarity scripts plus styles |
| `js/inventprice.js` | Inventory pricing entry | Loads the price queue, request cacher, Steam globals and inventory UI |
| `js/PriceQueue.js` | Provider request queue | Serializes price lookups, caches results, retries after 3 s and 30 s delays |
| `js/steam/global.js` | Steam page utilities | Vendored Steam page helpers, modal handlers and notification helpers |
| `js/otherMarkets/` | Marketplace adapters | 20 per-market scripts driven by the shared `externalMarketHandler` bundle |
| `js/siteExt/` | Per-page bundles and styles | Prebuilt page bundles plus the matching CSS files |
| `bundle/` | Prebuilt runtime bundles | Includes `background.js` (about 2.1 MB) and `common.js`; no source or source maps for these bundles |
| `dist/` | Prebuilt options application | `index.html` loads hashed application bundles from `dist/assets/` |
| `html/tradeoffers.html` | Action popup | Loads the popup bundle, jQuery, `bundle/js/common.js`, localization and Steam globals |
| `_locales/` | Localization | 23 locale directories, English is the default |

## 🔐 Permissions and Network Access

| Permission or field | Declared value | Observation from the tracked source |
| :-- | :-- | :-- |
| `host_permissions` | `<all_urls>` | Grants access to every origin, far beyond the Steam and marketplace pages the extension targets |
| `cookies` | Granted | No cookie-specific call is visible in the unminified source; the permission is still declared |
| `webRequest` | Granted | No unminified call is visible; the extension also declares `declarativeNetRequest` |
| `declarativeNetRequest` | Granted | `rules.json` is empty, so no declarative rule is active |
| `declarativeNetRequestFeedback` | Granted | No feedback listener is present in the unminified source |
| `management` | Granted | No `chrome.management` call is visible in the unminified source |
| `storage`, `unlimitedStorage` | Granted | Used for settings and cached data |
| `notifications`, `alarms`, `background`, `activeTab` | Granted | Used for reminders, scheduling and popup activation |
| `externally_connectable` | Three vendor hosts under `steaminventoryhelper.com`, plus Steam Community, Steam Store and Epic Games Store origins | Limits extension messaging to the vendor API hosts and the supported site origins |
| `content_security_policy.extension_pages` | `script-src 'self'; object-src 'self'` | Blocks remote script loading in extension pages |
| `web_accessible_resources` | `_locales/*`, `assets/*`, `js/*.js`, `css/*.css`, fonts and bundles, matched against `<all_urls>` | Makes a large part of the extension readable by any web page |

The declared privilege set is wider than the product surface. `<all_urls>`, `cookies`, `webRequest` and `management` together allow the extension to observe and act on every site, while the unminified source only demonstrates Steam, Epic and marketplace work.

## 🚀 Runtime and Installation

The extension targets Chromium browsers that support Manifest V3. To load the snapshot locally:

1. Open `chrome://extensions` in a Chromium-based browser.
2. Enable **Developer mode**.
3. Choose **Load unpacked** and select the repository root, the directory that contains `manifest.json`.
4. Open the options page from the extension card; it loads `dist/index.html`.

No package manager, dependency install or build step is required to load the checked-in extension, because `bundle/` and `dist/` are already built. There is no `package.json`, lockfile or build configuration in the repository, so the prebuilt artifacts cannot be regenerated from the tracked source as published.

Runtime expectations visible in the manifest:

- `incognito` is set to `split`, so the extension runs as a separate incognito instance.
- `options_ui` opens in a tab.
- The action popup is the trade-offers page, not a general settings surface.
- The background service worker is the only always-on component.

## 🗃️ Repository State and Provenance

The repository is a source snapshot, not an upstream development repository. Its history is a single commit, `cb41388`, dated 2025-06-29, with the message "Upload last extension version". There are no earlier commits, tags or branches that establish original authorship.

The manifest identifies the product as `Steam Inventory Helper` and links its `homepage_url` to the Chrome Web Store listing for that extension. The snapshot includes store artwork, 23 locales, prebuilt bundles and release notes, which is consistent with a packaged build being committed as-is. The repository does not claim authorship and does not carry a contributor history.

The tracked checkout is about 60 MB. Most of the size is binary and vendored material: `assets/` is about 57 MB, `js/` about 31 MB, `dist/` about 15 MB and `bundle/` about 3.6 MB. The extension ID is hard-coded in several scripts so that page-context code can resolve extension URLs.

## ⚠️ Known Defects and Risks

- **Overbroad host access.** `host_permissions` is `<all_urls>`, and `web_accessible_resources` exposes extension files to `<all_urls>`. Combined with `cookies`, `webRequest` and `management`, this is a high-privilege extension for a Steam-focused tool.
- **Empty network ruleset.** `manifest.json` enables `declarativeNetRequest` and `declarativeNetRequestFeedback`, but `rules.json` is an empty array. The configuration is inert.
- **Unused or opaque permissions.** `management` is declared, yet no `chrome.management` call appears in the unminified source. It may be used inside the prebuilt bundles, but that cannot be verified from tracked source.
- **Background failure is quiet.** `service-worker.js` wraps `importScripts` in `try/catch` and only logs the error. The `install`, `activate` and `fetch` listeners are empty. A failed bundle import leaves a live worker with no functionality and no retry.
- **Stale vendored runtime.** The extension ships jQuery `1.10.2`, a 2013 release. Other vendored libraries include Highcharts, Chart.js, Flicking, jqPlot and DOMPurify `3.2.5`. No dependency manifest or automated update path exists in the repository.
- **Unrebuildable artifacts.** `bundle/` and `dist/` are checked-in build output without source maps or build scripts. The tracked JavaScript cannot reproduce them.
- **Dead tracked file.** `bundle/js/controls.js` is a zero-byte file.
- **Claim and code differ on selling.** The localized description advertises "auto-selling skins"; the unminified source exposes quick-sell and auto-sell controls that post after user confirmation, but no unattended selling loop.
- **No license file.** See the License section: the snapshot grants no rights by default.

## 🌳 Project Tree

```text
Steam-Invertory-Helper-Tampermonkey/
├── manifest.json              # Manifest V3 declaration: version 2.4.15, 44 content-script entries
├── service-worker.js          # Background entry: empty lifecycle listeners, imports two bundles
├── rules.json                 # Declarative Net Request ruleset, currently an empty array
├── js/                        # 164 JavaScript source files
│   ├── common/settings.js     # Extension-colour and simplified-UI message handler
│   ├── tradeoffer.js          # Trade-offer page entry and script injection
│   ├── inventprice.js         # Inventory pricing entry and script injection
│   ├── PriceQueue.js          # Serialized provider requests with retry delays
│   ├── steam/global.js        # Vendored Steam page utilities
│   ├── otherMarkets/          # 20 marketplace adapters
│   ├── siteExt/               # Per-page bundles and styles
│   └── pages/                 # Popup and auxiliary page scripts
├── bundle/                    # Prebuilt runtime bundles, no source maps
├── dist/                      # Prebuilt options application
├── html/                      # Popup, FAQ, changelog, bookmarks and graph pages
├── _locales/                  # 23 locale directories
├── assets/                    # Icons, item data and imagery (about 57 MB)
├── css/ and font/             # Extension styles and the icon font
└── latestchanges/             # Release-note fragments
```

## 📄 License

This repository contains **no LICENSE file**. No license, terms or grant of rights are provided by the repository. Under default copyright rules, the source and assets are all rights reserved by their respective owners: no permission is granted to use, copy, modify or redistribute them.

The snapshot also contains third-party vendored code with its own notices, including jQuery, Highcharts, Chart.js, Flicking, jqPlot and DOMPurify. Those components remain under their respective licenses, which are not bundled as standalone license files in this repository.
