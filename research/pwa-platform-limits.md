# What can an installed web app do on iOS, Android and desktop?

Research for [#7](https://github.com/ayv4zyan/Plainspace/issues/7) (map: [#1](https://github.com/ayv4zyan/Plainspace/issues/1)). Researched 2026-12-21.

Version numbers from caniuse and MDN browser-compat-data (BCD) were read on 2026-12-21. At that point the newest releases listed were Chrome 162, Safari 27.x and Firefox 165. "Safari" means WebKit, and on iOS/iPadOS that covers every browser outside the EU.

## Short answer

A PWA can carry Plainspace v1 on every target platform. Nothing in v1's stated scope *requires* a native wrapper. The weak spot is **iOS/iPadOS**, and on iOS the weakness is about **lifecycle**, not capability:

- **Storage is big enough.** On iOS 17+, a Home Screen web app gets the same quota as Safari, about 60% of total disk per origin. So 10 GB per Space fits on most devices. Data is still evictable unless `persist()` is granted, and on Apple platforms that is granted by heuristic, never by a prompt.
- **Large Files are fine if streamed.** OPFS with sync access handles in a worker works everywhere. From Safari 26, `createWritable()` streaming writes work as well. Do not load a 500 MB PDF into memory on iOS, where WebContent processes hit memory limits around 1.5 GB or less.
- **WebGPU now ships on every target except Firefox on Android, Linux and Intel Mac.** It arrived on iOS/iPadOS/macOS in Safari 26 and on Android Chrome 121+ (Android 12+, Qualcomm/ARM GPUs). OffscreenCanvas (WebGL in workers since Safari 17) and SharedArrayBuffer (with COOP/COEP) work everywhere.
- **No background work on iOS or Firefox.** There is no Background Sync, Periodic Sync or Background Fetch. Sync and uploads run only while the app is in the foreground, plus Web Push.
- **No OS integration on iOS.** There is no Share Target, File Handling or `beforeinstallprompt`. Install is manual (Share → Add to Home Screen).

**Recommendation:** Build v1 as a PWA. Treat iOS/iPadOS as the platform that sets the limits. Design sync and uploads to be foreground-only and resumable. Storage must survive eviction: the server is the source of truth, and the local store is a cache plus an outbox of unsynced edits. Only consider a thin native shell (for example Capacitor/WKWebView or a TWA) later, and only if one of the "would force a wrapper" items below becomes a hard requirement.

---

## 1. Storage quotas and eviction (OPFS, IndexedDB, Cache)

| Platform | Per-origin quota | Overall cap | `persist()` |
|---|---|---|---|
| Chrome / Edge (desktop and Android) | up to 60% of total disk | 80% of total disk | Auto-granted or denied by heuristic: engagement, installed/bookmarked, notification permission. No prompt |
| Firefox | best-effort: the smaller of 10% of disk or a 10 GiB group limit per site. Persistent: up to 50% of disk (max 8 TiB) | — | Firefox shows a **user prompt** |
| Safari 17+ (macOS 14+ / iOS 17+), browser and Home Screen/Dock web apps | about 60% of total disk | 80% of total disk | Granted by heuristic, for example "whether the site is opened as a Home Screen Web App". No prompt |
| WKWebView inside a non-browser app (i.e. a native wrapper) | about 15% of total disk | 20% | — |
| Safari before 17 | 1 GiB, then prompts | — | — |

Sources: [MDN, Storage quotas and eviction criteria](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria) (last modified 2026-01-05); [WebKit, Updates to Storage Policy](https://webkit.org/blog/14403/updates-to-storage-policy/) (2023-08-10, Safari 17); [web.dev, Persistent storage](https://web.dev/articles/persistent-storage) (undated); [web.dev, Storage for the web](https://web.dev/articles/storage-for-the-web) (content updated 2024).

Facts that matter for the design:

- **OPFS shares the same quota and eviction as IndexedDB and Cache** (MDN). Quotas are computed from *total* disk, not free disk, so a device that is nearly full can hit `QuotaExceededError` well below the quota. Every write must handle that error.
- **Eviction is all-or-nothing per origin and LRU.** Under storage pressure, a browser deletes every best-effort origin's IndexedDB, Cache and OPFS together. Persisted origins are skipped (MDN; WebKit 2023).
- **Safari's 7-day rule.** With tracking prevention on, Safari deletes all script-writable storage of an origin after 7 days of Safari use with no user interaction on that origin. Home Screen web apps "are not part of Safari and thus have their own counter of days of use". Apple calls deletion of a web app's first-party data "a serious bug" ([WebKit, Full third-party cookie blocking and more](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/), 2020-03-24). So an installed web app is effectively safe as long as it is used. **In a Safari tab, a user who stays away for a week loses the offline cache.**
- **Installed apps have separate storage.** An installed web app does not share storage with the browser tab. On macOS, "Add to Dock" copies only cookies, not other local storage ([WebKit, Safari 17.0 features](https://webkit.org/blog/14445/webkit-features-in-safari-17-0/), 2023-09-18). web.dev reports the same separate container for iOS Home Screen apps. Offline content cached in a Safari tab does not carry over on install.
- **OPFS has a fast synchronous path.** `createSyncAccessHandle()` gives synchronous read and write in workers: Chrome 102, Firefox 111, Safari 15.2 (caniuse, `mdn-api_filesystemfilehandle_createsyncaccesshandle`). `navigator.storage.getDirectory()`: Chrome 86, Chrome Android 109, Firefox 111, Safari 15.2 (BCD). [MDN, OPFS](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system) (last modified 2025-07-14). web.dev recommends OPFS for file content, Cache for app shell, and IndexedDB for structured data.

## 2. Opening and storing large Files (up to 500 MB)

- **Picking a local file works everywhere.** `<input type="file">` returns a `File`. `File.slice()` and `.stream()` allow ranged or streamed reads without loading the whole file into memory.
- **Writing it to OPFS by streaming:**
  - `FileSystemFileHandle.createWritable()` (`file.stream().pipeTo(writable)`): Chrome/Edge 86, Firefox 111, **Safari/iOS 26.0** (caniuse `mdn-api_filesystemfilehandle_createwritable`; [WebKit, Safari 26 beta](https://webkit.org/blog/16993/news-from-wwdc25-web-technology-coming-this-fall-in-safari-26-beta/), 2025-06-09).
  - On Safari 15.2–18.x, the only option is to chunk through a sync access handle in a worker.
- **The File System Access pickers do not work on iOS.** `showOpenFilePicker()`, which keeps a persistent handle to a user-visible file, is supported in Chrome 86, Chrome Android 132 and Samsung 29. It is **not supported in Safari (any platform) or Firefox** (BCD; [caniuse](https://caniuse.com/mdn-api_window_showopenfilepicker)). Plainspace stores Files in OPFS anyway (an on-disk sync folder is out of scope), so this only matters for "open in place".
- **iOS memory is the real ceiling.** WebKit engineers describe the iPhone WebContent process as having a *soft* memory limit of about 1.5 GB, lower on low-RAM devices, with jetsam (OS kill) under pressure. One open report says only about 300 MB is reliably available to WebAssembly pages ([WebKit bug 221530](https://bugs.webkit.org/show_bug.cgi?id=221530), [WebKit bug 269777](https://bugs.webkit.org/show_bug.cgi?id=269777); bug tracker, so medium trust, 2021–2024). Consequences:
  - A 500 MB PDF must be rendered by range or page (for example PDF.js range reads over an OPFS- or HTTP-Range-backed source), never as one `ArrayBuffer`.
  - A Rust/WASM renderer should keep linear memory small and avoid big `memory.grow()` spikes.
  - Measure on a real low-RAM iPhone.

## 3. Background sync and background work

| API | Chrome/Edge (desktop and Android) | Firefox | Safari macOS / iOS |
|---|---|---|---|
| Background Sync (`SyncManager`) | yes (Chrome 49) | no | **no** |
| Periodic Background Sync | yes (Chrome 80, installed apps) | no | **no** |
| Background Fetch | yes (Chrome 74) | no | **no** |
| Web Push | yes | yes | yes. iOS 16.4+ **only for Home Screen web apps** |

Sources: [caniuse background-sync](https://caniuse.com/background-sync); BCD `api.SyncManager`, `api.PeriodicSyncManager`, `api.BackgroundFetchManager`; [WebKit, Web Push for Web Apps on iOS and iPadOS](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/) (2023-02-16).

Implications:

- On iOS and in Firefox, nothing runs once the app is closed or suspended, except handling a push. Offline edits sync on the next foreground launch. A 500 MB upload stops when the user switches apps.
- So uploads must be chunked and resumable (for example R2 multipart), and the outbox must be persisted.
- On Chromium, Background Sync and Fetch can be added as a progressive enhancement.

## 4. Install flow and OS integration

| Capability | Chrome/Edge desktop | Chrome Android | Safari iOS/iPadOS | Safari macOS | Firefox |
|---|---|---|---|---|---|
| Install | Address-bar button or menu. `beforeinstallprompt` (Chrome 44) | Banner or menu. `beforeinstallprompt` | Manual: Share → Add to Home Screen. **No `beforeinstallprompt`**. Since iOS 26, every site added to the Home Screen opens as a web app by default | File → Add to Dock (Safari 17, macOS Sonoma) | Windows only: "taskbar tabs" web apps, on by default from Fx 143 (non-MSIX). No `beforeinstallprompt` |
| Share Target (receive shares from other apps) | Chrome 89 | Chrome 76 | **no** | **no** | no |
| File Handling (`file_handlers`, open `.md`/`.pdf` from the OS) | Chrome/Edge 102, desktop only | **no** | **no** | **no** | no |
| `launch_handler` | Chrome 110 | — | no | no | no |
| Badging | Chrome 81 (Win/mac) | no | 16.4 (Home Screen apps) | 17 (Dock apps) | no |
| Screen Wake Lock | 84 | yes | 18.4 | 16.4 | 126 |

Sources: [web.dev, Install criteria](https://web.dev/articles/install-criteria) (undated); BCD `api.BeforeInstallPromptEvent`, `manifests.webapp.share_target`, `.file_handlers`, `.launch_handler`, `api.Navigator.setAppBadge`, `api.Navigator.wakeLock`; [Chrome, File Handling](https://developer.chrome.com/docs/capabilities/web-apis/file-handling) ("limited to desktop operating systems"); [Chrome, Web Share Target](https://developer.chrome.com/docs/capabilities/web-apis/web-share-target) (the app must be installed); [WebKit, Safari 26 beta](https://webkit.org/blog/16993/news-from-wwdc25-web-technology-coming-this-fall-in-safari-26-beta/) (2025-06-09); [WebKit, Safari 17.0](https://webkit.org/blog/14445/webkit-features-in-safari-17-0/) (2023-09-18); [Mozilla dev-platform, Intent to ship web apps in Firefox for Windows](https://groups.google.com/a/mozilla.org/g/dev-platform/c/zCyXEVgXJwc) (2025-08-22).

Notes:

- **iOS install is manual.** Since iOS 16.4, third-party iOS browsers can also offer Add to Home Screen (WebKit 2023-02-16). On iOS the app needs an in-app "how to install" hint, because no install prompt exists.
- **EU.** Apple first planned to remove Home Screen web apps in the EU in iOS 17.4, then reversed this on 2024-03-01. They remain in the EU, still built on WebKit. This comes from press reports of Apple's developer notice, e.g. [MacRumors 2024-03-01](https://www.macrumors.com/2024/03/01/apple-walks-back-decision-to-disable-eu-web-apps/). The Apple page itself was not retrieved. This is a platform-policy risk to watch.
- **Firefox desktop is a secondary install target.** It can run the app in a tab, and on Windows as a taskbar web app. Recommend Chrome, Edge or Safari for installing on desktop.

## 5. WebGPU, OffscreenCanvas, SharedArrayBuffer (COOP/COEP)

| Feature | Chrome/Edge | Chrome Android | Safari macOS / iOS / iPadOS | Firefox |
|---|---|---|---|---|
| WebGPU | 113 (Win/mac/ChromeOS). Linux: Intel Gen12+ since 144, NVIDIA+Wayland since 147 | 121 on Android 12+ with Qualcomm/ARM (and Intel) GPUs. Imagination on Android 16+ since 139. Samsung Xclipse TBD | **26** (macOS Tahoe, iOS/iPadOS 26) | Windows 141. Apple Silicon Mac 145 (macOS 26), all macOS versions 147. Linux, Android, Intel Mac: not shipped |
| OffscreenCanvas 2D | 69 | yes | 16.4 | 105 |
| OffscreenCanvas WebGL/WebGL2 | 69 | yes | 17 | 105 |
| OffscreenCanvas `webgpu` context | 113+ (BCD 144 incl. Linux) | 121 | 26 | 141 (Windows) |
| SharedArrayBuffer (cross-origin isolated) | 68 (desktop), 89 (Android) | 89 | 15.2 | 79 |
| COEP `require-corp` | 83 | yes | 15.2 | 79 |
| COEP `credentialless` | 96 | yes | **no** | 119 |

Sources: [web.dev, WebGPU is now supported in major browsers](https://web.dev/blog/webgpu-supported-major-browsers) (2025-11-25); [gpuweb implementation status wiki](https://github.com/gpuweb/gpuweb/wiki/implementation-status) (edited 2026-10-02); [Chrome, New in WebGPU 121](https://developer.chrome.com/blog/new-in-webgpu-121); [WebKit, Safari 26 beta](https://webkit.org/blog/16993/news-from-wwdc25-web-technology-coming-this-fall-in-safari-26-beta/) (2025-06-09); [WebKit, Safari 17.0](https://webkit.org/blog/14445/webkit-features-in-safari-17-0/); [caniuse webgpu](https://caniuse.com/webgpu), [offscreencanvas](https://caniuse.com/offscreencanvas), [sharedarraybuffer](https://caniuse.com/sharedarraybuffer); BCD `api.Navigator.gpu`, `api.OffscreenCanvas.getContext.*`, `http.headers.Cross-Origin-Embedder-Policy`.

Implications:

- **WebGPU needs a fallback.** It is not universal: older iOS (<26), Android devices with unsupported GPUs, Linux on most GPUs, and Firefox outside Windows and Apple Silicon all lack it. A canvas or WebGPU renderer needs a WebGL2 (or Canvas2D) fallback path.
- **Safari has no COEP `credentialless`.** For SharedArrayBuffer (WASM threads), the app must use `COEP: require-corp`. Every cross-origin subresource then needs `Cross-Origin-Resource-Policy` or CORS. This includes R2 or CDN URLs on another host, avatars and embeds. The simplest approach is to serve everything (app, API and File bytes) from the instance's own origin, or set CORP on R2/Workers responses. Cross-origin isolation can also break third-party iframes and popups, such as OAuth.

## 6. Anything that would force a native wrapper

None of these are v1 requirements as written in #1. Each one would force a wrapper (or be accepted as a gap) **if it became a requirement**:

1. **Background upload or sync on iOS** (finishing a 500 MB upload, or pulling changes, while the app is closed). Not possible on iOS or Firefox. Needs a native `URLSession` background transfer.
2. **"Share to Plainspace" from other iOS apps** (share sheet target). Web Share Target is not supported in Safari. Needs a native share extension. Works on Android and Chromium desktop.
3. **"Open with Plainspace" for `.md`/`.pdf` from the OS file browser on iOS or Android.** File Handling is Chromium-desktop only. Needs a native document handler.
4. **Guaranteed local storage on iOS.** `persist()` is heuristic-only. If "offline Files must never be evicted" becomes a hard guarantee, the web can't promise it. Note that a WKWebView wrapper actually gets a *smaller* quota (about 15% of disk vs 60%), so wrapping makes storage worse unless the native side stores Files itself.
5. **Open-in-place access to user-visible files on iOS/macOS Safari or Firefox** (`showOpenFilePicker` handles). Not supported. Plainspace keeps Files in OPFS, so this matters only if an on-disk folder comes back into scope.
6. **App Store or Play Store presence or discoverability.** PWAs are not in the App Store. A Play Store listing is possible via a Trusted Web Activity (TWA) without rewriting the app.
7. **EU policy risk.** Home Screen web apps in the EU survive only by Apple's March 2024 reversal. If Apple changes course again, a wrapper becomes the fallback.

Things that do **not** force a wrapper: 10 GB storage, offline reading and editing, 500 MB Files (if streamed), WebGPU/WASM rendering (with fallback), Web Push (iOS 16.4+ when installed), badging, and installability on all five targets.

## Open questions and things to measure

- Real memory headroom for PDF and WASM rendering on a low-RAM iPhone and iPad, in Safari 26+ (prototype ticket).
- How reliably `persist()` is granted on iOS Home Screen web apps and on Android Chrome installed apps. Read `navigator.storage.persisted()` in the field.
- OPFS write throughput for 500 MB imports on iOS (streaming `createWritable` vs sync handle in a worker).
- Whether to set iOS 26 / Safari 26 as the minimum, which brings WebGPU and `createWritable`, or to support iOS 17–18 with fallbacks.
