# What rendering strategy makes Plainspace fastest?

Research for ticket [#6](https://github.com/ayv4zyan/Plainspace/issues/6) (map: [#1](https://github.com/ayv4zyan/Plainspace/issues/1)). Researched 2026-12-21. Sources were accessed on that date; publication dates are given where the source states one.

Criteria, in order: perceived speed (cold start, input latency, scroll feel, frame time) on phone, tablet and desktop. Then text input/IME and accessibility, which are also speed problems: a canvas editor that lags on autocorrect or drops the iOS selection handles feels slow. Engineering effort was **not** used to rule anything out.

## Answer (TL;DR)

**Go hybrid, chosen per surface.** Use a DOM app shell built with a fine-grained-reactive framework (SolidJS). Markdown and Board are DOM surfaces. Canvas is a GPU-rendered surface (WebGPU with a WebGL2 fallback) running in an OffscreenCanvas worker. PDF uses a WASM engine (PDFium) in a worker that reads only the bytes it needs, with a DOM text layer on top.

An all-canvas Rust UI (egui, Makepad, Xilem/Vello, Flutter-web style) loses on merit, not on effort:

- **Cold start:** 2.3–3.6 MB brotli of WASM before any app code, against 4.5 kB for SolidJS.
- **Text input:** no EditContext API in Safari or Firefox.
- **Accessibility:** egui on the web has only an experimental built-in screen reader.
- **Scrolling:** you lose compositor-threaded native scrolling.
- **Text-heavy UI:** Flutter itself says it is not suited to text-rich content.

The all-DOM option loses only on the freeform Canvas, where GPU rendering is what Figma, Google Docs and Zed all chose for big scenes.

| Surface | Recommendation | Why (key numbers below) |
|---|---|---|
| App shell, Space switcher, Folder tree, lists, dialogs | **DOM + SolidJS** (Svelte 5 is a close second). Virtualize long lists. | Solid scores 1.14 in js-framework-benchmark (React hooks 1.57), with 4.5 kB brotli and 47.5 ms first paint (React 51 kB, 229 ms). Native scroll, a11y and IME come free. |
| Markdown editor (WYSIWYG, no raw mode) | **DOM contenteditable-based editor.** Parse and serialize in a worker; `content-visibility` / virtualize long documents. | Only the DOM gets native IME, autocorrect, spellcheck, iOS selection handles and VoiceOver on every browser. EditContext is Chromium-only (74.6% global, no Safari). |
| Board (~2,000 cards) | **DOM + SolidJS**, columns virtualized, drag via compositor-only `transform`. | 2,000 cards is small for a fine-grained framework once off-screen cards are not mounted. Cards hold editable text, which needs DOM input and a11y. |
| Canvas (freeform, zoom/pan) | **GPU renderer (WebGPU with WebGL2 fallback) in an OffscreenCanvas worker**, Rust→WASM or TS. DOM overlay only for the element being edited and a hidden a11y tree. Gate it with a prototype against a tldraw-style DOM-with-culling baseline. | This is the one surface where a frame is many thousands of primitives under pan and zoom: Figma, Google Docs and Zed's model. OffscreenCanvas has 96.9% support (iOS 17+). WebGPU has 88.5% (iOS 26+), so the WebGL2 fallback is required. |
| PDF viewer (up to ~500 MB) | **PDFium-WASM in a worker**, opened with `FPDF_LoadCustomDocument` over an OPFS sync handle or range reads. Render tiles to `ImageBitmap`. Build a DOM text layer from PDFium character boxes. Keep **pdf.js as a measured alternative**. Avoid MuPDF.js unless AGPL is acceptable. | On a 507 MB, 1,000-page file (measured here), PDFium opened in 3 ms with 89 MB peak RSS after reading 1.3 MB. pdf.js with range loading took 93 ms and 465 MB peak RSS, and read 63.5 MB. Loading the whole buffer costs about 1.05–1.5 GB RSS in every engine. |

Before this becomes a spec decision, measure on a real iPhone (Safari 26) and a mid-range Android. See "What to prototype" at the end.

---

## 1. DOM with a fast framework

### js-framework-benchmark (Chrome 158, published 2026-11-22)

Source: the [Chrome 158 results release](https://github.com/krausest/js-framework-benchmark/releases/tag/chrome158) (2026-11-22, 213 implementations, keyed only) and the raw data in [`webdriver-ts-results/src/results.ts`](https://github.com/krausest/js-framework-benchmark/blob/master/webdriver-ts-results/src/results.ts). The interactive table ([current.html](https://krausest.github.io/js-framework-benchmark/current.html)) is rendered by JavaScript. I recomputed the official **weighted geometric mean** of median "total" durations across the 9 CPU benchmarks, using the weights and method in [`Common.ts`](https://github.com/krausest/js-framework-benchmark/blob/master/webdriver-ts-results/src/Common.ts). 1.00 is the fastest result per benchmark; lower is better.

| Implementation | CPU geomean | Brotli size (kB) | First paint (ms) | Memory after 1k rows (MB) |
|---|---|---|---|---|
| vanillajs-keyed | 1.03 | 2.5 | 58.7 | 1.86 |
| inferno 10 | 1.11 | 9.3 | 67.7 | 2.57 |
| vue-vapor 3.6 rc | 1.12 | 18.7 | 85.1 | 3.09 |
| ivi 5.1 | 1.14 | 4.0 | 48.4 | 2.23 |
| **solid 1.9.3** | **1.14** | **4.5** | **47.5** | 2.67 |
| solid-next 2.0 rc | 1.15 | 20.3 | 86.6 | 2.87 |
| svelte 5.42 | 1.19 | 9.7 | 61.8 | 2.86 |
| lit 3.2 | 1.28 | 7.3 | 58.6 | 2.76 |
| vue 3.5 | 1.30 | 23.3 | 94.8 | 3.91 |
| dioxus 0.7 (Rust/WASM, DOM) | 1.31 | 114.9 | 535.5 | 2.08 |
| sycamore 0.9 (Rust/WASM, DOM) | 1.31 | 47.2 | 219.3 | 2.09 |
| leptos 0.7 (Rust/WASM, DOM) | 1.32 | 48.8 | 232.6 | 2.63 |
| angular 22 (cf, signals, nozone) | 1.57 | 33.8 | 127.6 | 3.62 |
| react-hooks 19.2 | 1.57 | 51.4 | 228.9 | 4.39 |
| yew 0.23 (Rust/WASM, DOM) | 1.55 | 56.8 | 259.8 | 2.26 |

What this shows:

- **Solid is within about 11% of hand-written vanilla JS** on DOM updates. It ships the smallest bundle and has the fastest first paint of any mainstream framework. React is 38% slower on CPU and about 5× slower to first paint here.
- **Rust→WASM DOM frameworks (Leptos, Sycamore, Dioxus) are not faster than JS for DOM work.** Every DOM call still crosses into JS. They also add 47–115 kB and 220–535 ms first paint. If Plainspace uses Rust, it belongs in compute and GPU rendering, not in DOM manipulation.

### Where DOM costs come from (and the mitigation)

Zed's team left Electron/DOM because "there was always something in the way of delivering frames on time": GC pauses and expensive relayouts. At 120 fps the budget is 8.33 ms per frame ([Zed blog, 2023-03-07](https://zed.dev/blog/videogame)). That is a real risk for big, constantly changing scenes, which here means the Canvas. For shell, Markdown and Board it is handled by:

- not mounting off-screen content (virtualization / `content-visibility`);
- keeping parsing, sync, search and PDF work in workers;
- animating only `transform`/`opacity`.

### Scroll feel

When no blocking input listeners are attached, the browser compositor thread "can create a new composite frame completely independent of the main thread". Non-passive listeners force it to wait on the main thread ([Chrome "Inside look at modern web browser" part 4](https://developer.chrome.com/blog/inside-browser-part4)). DOM scrolling also gets the platform's own momentum and rubber-banding on iOS and Android. A full-canvas UI has to reimplement those physics, and every scroll frame then depends on its own main- or worker-thread frame time. This is the strongest "feel" argument for DOM on list-like surfaces.

## 2. All-canvas Rust/WASM UI (egui, Makepad, Xilem/Vello, Flutter-web style)

### Cold-start cost (measured here, brotli -q 11)

| Payload | Raw | Brotli | Notes |
|---|---|---|---|
| egui demo app WASM ([egui.rs](https://www.egui.rs/), `egui_demo_app_bg.wasm`, last-modified 2026-12-15) | 12.1 MB | **3.11 MB** | Full demo app. A minimal eframe app is smaller, but text shaping, fonts and the renderer are always included. |
| CanvasKit (Skia) `canvaskit.wasm`, npm `canvaskit-wasm` 0.42.0 | 7.3 MB | **2.27 MB** | Flutter web's CanvasKit renderer downloads this before any app code. The "full" variant is 8.2 MB raw / 2.54 MB brotli. |
| SolidJS app (js-framework-benchmark) | — | **0.0045 MB** | For comparison. |

On a phone, 2–3 MB of WASM must be downloaded, compiled and instantiated, then fonts loaded, before the first pixel. That is on top of app code. A service worker and code caching make later starts cheaper, but the first start and every update pay again. A DOM shell can paint in well under 100 ms.

### Text, fonts, IME, accessibility

- **Text-rich content:** Flutter's own FAQ says "Flutter is not suitable for static websites with text-rich flow-based content … blog articles benefit from the document-centric model that the web is built around" ([Flutter web FAQ](https://docs.flutter.dev/platform-integration/web/faq), Flutter 3.50 docs). Plainspace's Markdown Files are exactly that kind of content.
- **Fonts:** canvas UIs cannot use browser text layout. They ship shaping plus fonts, and fetch fallback fonts at runtime. Flutter's `fontFallbackBaseUrl` defaults to `https://fonts.gstatic.com/s/` ([Flutter web initialization](https://docs.flutter.dev/platform-integration/web/initialization)). That adds latency and a network dependency the first time CJK, emoji or math glyphs appear.
- **IME and text input:** a canvas editor needs a hidden textarea proxy, or the [EditContext API](https://caniuse.com/mdn-api_editcontext). EditContext is supported in Chrome/Edge 121+ only, with **no support in Firefox or Safari, including iOS**: 74.59% global. On iOS that means proxy hacks for autocorrect, dictation, marked text and selection handles.
- **Accessibility:** egui's README says AccessKit covers native Windows/macOS only. For "unsupported platforms … including web" it offers an "experimental built-in screen reader" ([egui README](https://github.com/emilk/egui)). The Makepad README does not mention accessibility or IME at all ([Makepad](https://github.com/makepad/makepad)).
- **HTML-in-Canvas** ([WICG explainer](https://github.com/WICG/html-in-canvas)) would let canvas apps draw real DOM, with hit-testing and focus rings synced. It is a Chrome origin trial only (extended to Chrome 160 per the [Chrome blog](https://developer.chrome.com/blog/html-in-canvas-ot-changes)). Not usable on iOS.

### Engine maturity and threading

- **egui:** "For most cases you can expect egui to take up 1-2 ms per frame". But immediate mode does "a full layout each frame", and "having a very large UI in a scroll area … can be slow" ([egui README](https://github.com/emilk/egui)). That is a poor fit for a 2,000-card Board or a long document.
- **Vello:** the repo now has three renderers. "Vello CPU is currently overall more mature". Vello GPU (sparse strips) has WebGL2 and wgpu backends "without requiring compute shaders". The original compute renderer "remains an experimental implementation" ([linebender/vello](https://github.com/linebender/vello)). It is a strong candidate for the vector core of the Canvas surface, not for the whole app.
- **Flutter web (skwasm):** multithreaded rendering moves rasterization to a worker with OffscreenCanvas only when `crossOriginIsolated` is true. Safari needs `COEP: require-corp` because it does not support `credentialless`. WASM mode needs Safari 26.2+, and WebKit is off by default in `wasmAllowList`, falling back to dart2js + CanvasKit ([Flutter WASM docs](https://docs.flutter.dev/platform-integration/web/wasm)). So on iOS, Flutter web today runs its slower fallback path.

**Verdict:** whole-app canvas loses on cold start, text input, a11y and scroll feel. Those are performance and quality reasons, not effort. Keep GPU rendering for the one surface where it wins.

## 3. Hybrid: DOM shell + GPU surfaces in workers

### Prior art

- **Figma** (C++→WASM renderer) moved from WebGL to WebGPU. The result: "a performance improvement when using WebGPU on some classes of devices", neutral on others, no regressions. They start every session on WebGPU and **fall back to WebGL mid-session** on device loss or errors. Load-time capability tests were dropped because async readback "could add hundreds of milliseconds to load", and they blocklist devices by fallback rate ([Figma blog, 2025-09-18](https://www.figma.com/blog/figma-rendering-powered-by-webgpu/)). Plainspace should copy that fallback design.
- **Google Docs** moved from HTML to canvas rendering "to improve performance and make content look more uniform across platforms", while keeping screen readers working ([Workspace Updates, 2021-05-11](https://workspaceupdates.googleblog.com/2021/05/Google-Docs-Canvas-Based-Rendering-Update.html)). It shows canvas text editing is possible. It also shows the scale of hidden-DOM accessibility and IME machinery needed, and Docs is a paginated layout engine, not a Markdown WYSIWYG editor.
- **Zed / GPUI** draws a handful of primitives (rects via SDF, shadows, glyphs, icons, images) with custom shaders. Glyphs are cached in an atlas and drawn in one instanced call ([Zed blog, 2023-03-07](https://zed.dev/blog/videogame)). That is a good blueprint for a Canvas renderer: few primitive types, instanced, glyph atlas.
- **tldraw** (the DOM baseline for a canvas) renders shapes as DOM elements. A spatial index culls off-screen shapes with `display: none` ([tldraw performance docs](https://tldraw.dev/sdk-features/performance), [culling](https://tldraw.dev/sdk-features/culling)). It is the realistic all-DOM competitor the GPU Canvas prototype must beat.

### Platform availability

| API | Support | Source |
|---|---|---|
| **WebGPU** | Chrome/Edge 113+ on Windows (D3D12), macOS, ChromeOS. Chrome Android 121+ on Android 12+ with Qualcomm/ARM GPUs. **Not on Chrome Linux yet.** Firefox 141+ on Windows, 145+ on Apple-silicon macOS (Linux/Android in progress). **Safari 26 on macOS Tahoe, iOS 26, iPadOS 26, visionOS 26.** | [web.dev, 2025-11-25](https://web.dev/blog/webgpu-supported-major-browsers); [WebKit WWDC25 post, 2025-06-09](https://webkit.org/blog/16993/news-from-wwdc25-web-technology-coming-this-fall-in-safari-26-beta/) |
| WebGPU global | 86.74% + 1.72% = **88.46%**. Safari desktop 26.0–27.4 shown as partial; iOS Safari 26.0–27.3 supported. | [caniuse webgpu](https://caniuse.com/webgpu) |
| **OffscreenCanvas** | **96.94%** global. iOS Safari **17.0+** full (16.2–16.7 partial). Firefox 105+, Chrome 69+. | [caniuse offscreencanvas](https://caniuse.com/offscreencanvas) |
| EditContext | Chrome/Edge 121+ only, 74.59% | [caniuse](https://caniuse.com/mdn-api_editcontext) |

Implications:

- WebGPU alone would leave out iOS ≤18, Linux Chrome, Firefox on Android/Linux and older Android GPUs. **A WebGL2 backend is mandatory.** Vello GPU already has one.
- WebGPU in iOS Safari is new (a post-26.2 canvas flicker fix was in Technology Preview only; [WebKit bug 301627](https://bugs.webkit.org/show_bug.cgi?id=301627)). Plan on Figma-style runtime fallback.
- Threads in WASM (SharedArrayBuffer) need cross-origin isolation. Safari needs `COEP: require-corp`, so every cross-origin subresource needs CORP/CORS headers ([Flutter WASM docs](https://docs.flutter.dev/platform-integration/web/wasm)). That is easy on our own Cloudflare origin, but it is a spec requirement.

## 4. PDF engines for huge documents

### Sizes (measured here from npm tarballs, brotli -q 11)

| Engine (license) | Main payload | Raw | Brotli |
|---|---|---|---|
| **pdf.js** `pdfjs-dist` 6.5.438 (Apache-2.0) | `pdf.worker.min.mjs` + `pdf.min.mjs` | 1.27 MB + 0.47 MB | **0.31 MB + 0.11 MB** (optional wasm decoders: openjpeg 59 kB, jbig2 33 kB, qcms 29 kB) |
| **PDFium** `@embedpdf/pdfium` 2.15.1 (MIT) | `pdfium.wasm` | 4.65 MB | **1.65 MB** |
| **MuPDF.js** `mupdf` 1.28.6 (**AGPL-3.0-or-later** or commercial) | `mupdf-wasm.wasm` | 10.4 MB | **3.61 MB** |

The PDF engine loads lazily, only when a PDF is opened, so this does not hurt app cold start. It does affect time to first page the first time any PDF is opened, before the service worker has cached the engine.

### Benchmark run for this ticket (Node, single machine)

Method: a synthetic **507 MB, 1,000-page, non-linearized PDF**. Each page has 30 lines of Type1 text plus a 400×420 uncompressed RGB noise image, and the xref table sits at the end of the file, like most exported textbooks. Hardware: Apple M4, 16 GB, Node 26.15.1. Each mode ran in a fresh process, median of 3 runs. Steps: open the document → render page 1 at 1.5× → extract page-1 text → render page 500. "Buffer" means read the whole file into memory first. "Stream/custom/range" means the engine pulls byte ranges from the file through its API:

- MuPDF: `new mupdf.Stream({fileSize, read})`
- PDFium: `FPDF_LoadCustomDocument` with a `GetBlock` callback
- pdf.js: `PDFDataRangeTransport` with `disableAutoFetch`

pdf.js rendered to `@napi-rs/canvas`; the others rendered to their own bitmaps.

| Mode | Engine init | Open (ms) | Render p1 (ms) | Text p1 (ms) | Render p500 (ms) | Total (ms) | Peak RSS (MB) | Bytes read |
|---|---|---|---|---|---|---|---|---|
| **PDFium custom (ranged)** | 13 | **3** | **18** | 2 | 8 | **44** | **89** | **1.3 MB** |
| **MuPDF stream (ranged)** | 13 | **2** | 23 | 2 | 3 | **44** | 114 | (ranged) |
| pdf.js range transport | 85 | 93 | 70 | 3 | 9 | 261 | 465 | 63.5 MB |
| PDFium whole buffer | 13 | 81 | 19 | 2 | 7 | 123 | 1,056 | 507 MB |
| MuPDF whole buffer | 13 | 135 | 24 | 2 | 3 | 176 | 1,541 | 507 MB |
| pdf.js whole buffer | 86 | 115 | 69 | 3 | 10 | 284 | 1,050 | 507 MB |

Findings:

1. **Never load a 500 MB PDF as one buffer.** Every engine then peaks at about 1.05–1.5 GB RSS, because the bytes are copied into the WASM heap or held as a JS buffer. On iOS that is a likely tab kill. The ranged modes stay at 89–465 MB.
2. **PDFium and MuPDF ranged opens are about instant** (2–3 ms) and read only what the page needs (PDFium: 1.3 MB for xref + 2 pages).
3. **pdf.js read 63.5 MB to show two pages.** Its default 64 KB `rangeChunkSize` plus a page-tree walk touched about one chunk per page object. Its open was 93 ms and its page render 3–4× slower than PDFium/MuPDF in this Node setup.
4. Caveat: Node with `@napi-rs/canvas` is not a browser. In browsers pdf.js uses the native canvas and native image decoding, which may favor it on scanned/JPEG-heavy pages. That needs measuring on real textbooks.

The ranged APIs are synchronous (PDFium `GetBlock`, MuPDF `StreamHandle.read(memory, offset, length, position)` in [`mupdf.d.ts`](https://www.npmjs.com/package/mupdf)). In the browser that means running the engine **in a worker**, fed by one of:

- an **OPFS `FileSystemSyncAccessHandle`** for cached, local-first Files (matches the map's local-first decision);
- synchronous range `XMLHttpRequest`s inside the worker for not-yet-cached Files on R2;
- `Atomics.wait` on a SharedArrayBuffer, which requires cross-origin isolation.

The `@embedpdf/pdfium` build exports `FPDF_LoadCustomDocument` and the `FPDFAvail_*` progressive-loading functions (checked in its `index.browser.js`).

### Independent browser data (third party, lower trust)

A [PDF engine spike](https://github.com/alexcastrodev/my-university/pull/194) (merged 2026-10-31; Apple M4 Max, Chromium 153) rendered 15 pages on the main thread:

| Engine | Time (15 pages) | Gzip download |
|---|---|---|
| pdf.js 6.4 | 471 ms | 0.48 MB |
| MuPDF.js 1.28 | 220 ms | 4.56 MB |
| PDFium (embedpdf) | 218 ms | 2.09 MB |
| PDFium (hyzyla) | 296 ms | 2.40 MB |

The WASM engines stalled the main thread for 203–211 ms unless run in a worker (8 ms in a worker). Its summary: "WASM engines render about twice as fast but cost 4 to 10 times the bytes". The WASM engines also need CSP `'wasm-unsafe-eval'` and leave the text layer to the app. That agrees with this ticket's Node numbers.

### Text layer, a11y, large-file guidance

- **pdf.js** ships a DOM text layer (selection, find, screen readers) and HTTP range loading out of the box. Its FAQ says "PDF.js may automatically start using HTTP Range Requests", and the demo viewer "creates, renders, and holds canvases only for visible pages". A letter page at 96 DPI is about 3.5 MB of canvas, about 4× that on HiDPI ([pdf.js FAQ](https://github.com/mozilla/pdf.js/wiki/Frequently-Asked-Questions)).
- **PDFium / MuPDF** give character boxes (`FPDFText_*`, MuPDF `StructuredText`). Plainspace builds its own transparent DOM span layer over each tile, which is the same thing pdf.js does internally. That layer also feeds full-text search indexing of text-layer PDFs.
- **MuPDF.js license:** AGPL-3.0-or-later, so network users must be offered source unless Plainspace is AGPL or buys a commercial license. Its memory model also needs explicit `destroy()` on objects.

**PDF recommendation:** use PDFium-WASM in a dedicated worker with ranged loading and tile rendering to `ImageBitmap`/OffscreenCanvas, plus our own DOM text layer. It is the fastest ranged engine measured here, MIT, and the engine Chrome's own viewer uses. Keep pdf.js as the comparison point in the prototype; with a larger `rangeChunkSize` it might win on JPEG-heavy scans. MuPDF matches PDFium on speed; choose it only if AGPL is acceptable.

## What to prototype before the spec locks this in

1. **Canvas surface on iPhone (Safari 26) and a mid-range Android:** a GPU renderer (WebGPU + WebGL2 fallback, in an OffscreenCanvas worker) against tldraw-style DOM-with-culling, with 5k and 20k objects. Measure p95 frame time during pinch-zoom/pan, time to first frame, and memory. Also measure the cost of a DOM overlay for text editing.
2. **PDF time to first page on device:** PDFium ranged vs pdf.js range (with `rangeChunkSize` tuned to 512 KB–1 MB) on 3 real textbooks (vector text, scanned JPEG, mixed) of 200–500 MB, from OPFS and from R2. Measure first-page ms, scroll blank-frame rate and peak memory (Safari Web Inspector).
3. **Board with 2,000 cards in Solid:** check that initial render is under 100 ms and drag stays under 8 ms per frame on the phone. Fall back to virtualization only if needed.

## Sources

- js-framework-benchmark: [Chrome 158 release, 2026-11-22](https://github.com/krausest/js-framework-benchmark/releases/tag/chrome158); [results.ts](https://github.com/krausest/js-framework-benchmark/blob/master/webdriver-ts-results/src/results.ts); [Common.ts (geomean weights)](https://github.com/krausest/js-framework-benchmark/blob/master/webdriver-ts-results/src/Common.ts)
- [Figma: Figma rendering, powered by WebGPU (2025-09-18)](https://www.figma.com/blog/figma-rendering-powered-by-webgpu/)
- [Google Workspace Updates: Google Docs canvas-based rendering (2021-05-11)](https://workspaceupdates.googleblog.com/2021/05/Google-Docs-Canvas-Based-Rendering-Update.html)
- [Zed: Leveraging Rust and the GPU to render user interfaces at 120 FPS (2023-03-07)](https://zed.dev/blog/videogame)
- [egui README](https://github.com/emilk/egui); [egui demo WASM](https://www.egui.rs/egui_demo_app_bg.wasm) (last-modified 2026-12-15)
- [Makepad README](https://github.com/makepad/makepad); [Vello README](https://github.com/linebender/vello)
- Flutter docs (3.50, updated 2026-10-24): [renderers](https://docs.flutter.dev/platform-integration/web/renderers), [WASM](https://docs.flutter.dev/platform-integration/web/wasm), [initialization](https://docs.flutter.dev/platform-integration/web/initialization), [FAQ](https://docs.flutter.dev/platform-integration/web/faq); `canvaskit-wasm` 0.42.0 on npm
- [web.dev: WebGPU is now supported in major browsers (2025-11-25)](https://web.dev/blog/webgpu-supported-major-browsers); [WebKit: Safari 26 beta (2025-06-09)](https://webkit.org/blog/16993/news-from-wwdc25-web-technology-coming-this-fall-in-safari-26-beta/); [WebKit bug 301627](https://bugs.webkit.org/show_bug.cgi?id=301627)
- caniuse: [WebGPU](https://caniuse.com/webgpu), [OffscreenCanvas](https://caniuse.com/offscreencanvas), [EditContext](https://caniuse.com/mdn-api_editcontext)
- [Chrome: HTML-in-Canvas origin trial updates](https://developer.chrome.com/blog/html-in-canvas-ot-changes); [WICG html-in-canvas](https://github.com/WICG/html-in-canvas)
- [Chrome: Inside look at modern web browser, part 4](https://developer.chrome.com/blog/inside-browser-part4)
- tldraw docs: [performance](https://tldraw.dev/sdk-features/performance), [culling](https://tldraw.dev/sdk-features/culling)
- [pdf.js FAQ](https://github.com/mozilla/pdf.js/wiki/Frequently-Asked-Questions); npm: [pdfjs-dist 6.5.438](https://www.npmjs.com/package/pdfjs-dist), [mupdf 1.28.6](https://www.npmjs.com/package/mupdf), [@embedpdf/pdfium 2.15.1](https://www.npmjs.com/package/@embedpdf/pdfium); [EmbedPDF docs](https://www.embedpdf.com/docs); [MuPDF JS guide](https://mupdf.readthedocs.io/en/latest/guide/using-with-javascript.html)
- Third-party: [alexcastrodev/my-university PR #194, PDF engine spike (2026-10-31)](https://github.com/alexcastrodev/my-university/pull/194)
- Measurements by this ticket (2026-12-21, Apple M4): WASM/JS payload sizes from npm tarballs and egui.rs, and the 507 MB PDF benchmark above. The scripts generated the PDF by streaming raw objects, then ran each engine mode in a fresh Node process.
