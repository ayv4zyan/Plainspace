# Can Plainspace v1 run entirely on Cloudflare's free plan?

Research for [#20](https://github.com/ayv4zyan/Plainspace/issues/20). Researched 2026-12-21. This builds on [research/cloudflare-fit.md](https://github.com/ayv4zyan/Plainspace/blob/research/cloudflare-fit/research/cloudflare-fit.md) (#3) and does not repeat it. Cloudflare figures come from developers.cloudflare.com. The date after each source is that page's `dateModified`. Loro figures come from Loro's own docs and source, plus a local benchmark run for this research (§3).

## Answer

**Viable with compromises.** #3 said Paid is needed "in practice". That holds only if the server runs CRDT logic. It does not hold for a thin server.

- **10 ms CPU.** It counts CPU only, and waiting on I/O is excluded. A Durable Object (DO) that relays and appends Loro updates *as opaque bytes* uses far less than 1 ms per message.
- **1 GB per DO.** The per-object cap does not matter for text Files.

The limits that actually bind are:

1. **Storage.** R2's free 10 GB-month covers the **whole account**, not each Space. The ~10 GB-per-Space target cannot be met in the cloud.
2. **R2 is a billed product with a free allowance.** You subscribe at checkout, and usage past the allowance is **billed, not refused**. Every other Free-plan product fails with an error instead. The app must enforce its own storage cap.
3. **The server must stay thin.** Clients do the merging, compaction, Markdown materialization, PDF text extraction and indexing. The server only runs Loro for agent writes over MCP, and those must stay small.
4. **Daily quotas** (100k Worker requests, 100k DO requests, 100k SQLite rows written) are enough for one owner, a few Members and a couple of agents. That holds only if clients **batch** co-editing messages and the server **batches** log writes.

Compromises are listed at the end (§7).

---

## 1. Exact Free-plan limits

### Workers ([limits](https://developers.cloudflare.com/workers/platform/limits/) 2026-12-17; [pricing](https://developers.cloudflare.com/workers/platform/pricing/) 2026-12-21)

| Limit | Free | Notes |
|---|---|---|
| Requests | **100,000/day**, reset 00:00 UTC | Over the limit: Error 1027. A route can *fail open* (bypass the Worker) or *fail closed* (1027 page). |
| CPU per HTTP request / Cron run | **10 ms** | Paid: 30 s default, up to 5 min. The docs describe raising `cpu_ms` only for Paid. |
| Wall-clock duration | HTTP: **no limit** | `waitUntil()` can extend up to 30 s after the response |
| Startup (global scope) | 1 s | Error 10021 on deploy |
| Memory | 128 MB per isolate, WASM included | |
| Script size | 64 MiB uncompressed. No compressed limit. | Listed the same for Free and Paid |
| Subrequests per invocation | **50** (Paid 10,000) | Includes fetches and "Cloudflare services like R2, KV, or D1". There is a separate "subrequests to internal services" row: 1,000 on Free. |
| Simultaneous outgoing connections | 6 | |
| Workers per account | 100 | |
| Cron Triggers | 5 per account | |
| Static assets | 20,000 files per version, 25 MiB each. **Asset requests are "free and unlimited."** | |
| Request body | 100 MB, set by the zone plan | Unchanged from #3 |

**What the 10 ms counts.** "CPU time measures how long the CPU spends executing your Worker code. Waiting on network requests (such as fetch() calls, KV reads, or database queries) does not count toward CPU time." The DO FAQ says the same: "CPU time is active processing time: not time spent waiting on network requests, storage calls, or other general I/O" ([DO FAQ](https://developers.cloudflare.com/durable-objects/reference/faq/)).

The limit is **not a time-averaged budget**. The runtime has "some built-in flexibility to allow for cases where your Worker infrequently runs over the configured limit." A Worker that exceeds it consistently is terminated with Error 1102 (`exceededCpu`). For reference, Cloudflare gives the average Worker as ~2.2 ms per request, and auth, SSR or large payload parsing as 10–20 ms.

Two consequences follow:

- **Streaming bytes through costs almost no CPU.** Wall time is unlimited and I/O waits are free. Returning an R2 body stream, or piping a request body into R2, takes wall time but very little CPU, because no JS touches each byte. This is inferred from the definition; spike it with a 50 MB part.
- **Synchronous work counts in full.** JSON parsing, crypto, WASM (Loro) and, in a DO, SQLite statements (SQLite runs in-process and synchronously) all count against the 10 ms. The FAQ's "storage calls" exclusion plainly covers async storage. Whether it covers in-process SQLite is not stated, so assume SQLite counts.

### Durable Objects ([limits](https://developers.cloudflare.com/durable-objects/platform/limits/) 2026-11-13; [pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/) 2026-12-11)

DOs have been on the Free plan since 2025-04-07 ([changelog](https://developers.cloudflare.com/changelog/2025-04-07-durable-objects-free-tier/)). Free supports **SQLite-backed objects only**.

| Limit | Free |
|---|---|
| Requests | **100,000/day**. "If you exceed any one of the free tier limits, further operations on your Durable Objects may fail with an error." |
| Duration | **13,000 GB-s/day**. Billed at the 128 MB allocation "regardless of actual usage", which works out to ≈ **28 object-hours of active time per day**. Hibernating idle objects are not billed. |
| SQLite rows read / written | **5M/day / 100k/day**. Each `setAlarm()` counts as one row written. |
| Storage | **5 GB per account**. **1 GB per object** (FAQ: "10 GB on Workers Paid, or 1 GB on the Free plan"). At the cap, writes fail with `SQLITE_FULL`, while reads and deletes still work. The limits table shows 10 GB with no plan split, so the page is inconsistent; assume 1 GB. |
| Classes | 100 |
| CPU per invocation | **Assume 10 ms on Free.** The table shows "30 seconds (default)", with no plan split. The same page says "Durable Objects are a special kind of Worker, so Workers limits also apply", and that they "have the same per invocation CPU limits as any Workers do". Each incoming HTTP request, RPC call, WebSocket message or alarm is its own invocation, and each one resets the budget. **Not stated explicitly; verify in a spike.** |
| WebSocket messages | Received messages up to 32 MiB. The Hibernation API is not plan-gated ([WebSockets](https://developers.cloudflare.com/durable-objects/best-practices/websockets/) 2026-12-18). Outgoing messages and protocol pings are not charged. Auto-responses incur no duration. |
| WS request counting | The 20:1 ratio for incoming messages is stated as a *billing* rule. The Free column lists only "100,000 / day". **Assume each incoming WebSocket message counts as 1 request against the Free 100k.** |
| RPC | Each stub method call is one request. Calls on a returned stub share that request. |

### Storage, data and other products

| Product | Free allowance | Source |
|---|---|---|
| **R2** | **10 GB-month**, 1M Class A/month, 10M Class B/month, egress free. Standard class only. Delete and Abort operations are free. **Needs an "R2 subscription" through checkout. Usage is "billed … on a monthly basis."** The pricing page doesn't say whether the free tier is per account. Its monthly allowance is account-level in practice, since each account has one R2 subscription. | [R2 pricing](https://developers.cloudflare.com/r2/pricing/) 2026-12-15; [R2 get started](https://developers.cloudflare.com/r2/get-started/) 2026-11-12 |
| **D1** | 10 databases, **500 MB per database**, 5 GB per account, 5M rows read and 100k rows written per day, **50 queries per invocation**, 30 s per query | [D1 limits](https://developers.cloudflare.com/d1/platform/limits/) 2026-11-30 |
| **KV** | 100k reads/day, **1,000 writes/day**, 1,000 deletes/lists per day, 1 GB stored, 1 write per second per key | [KV limits](https://developers.cloudflare.com/kv/platform/limits/) 2026-10-30 |
| **Queues** | Available on Free. 10,000 operations/day; each 64 KB written, read or deleted is one operation. Retention is 24 h, fixed. | [Queues pricing](https://developers.cloudflare.com/queues/platform/pricing/) 2026-10-30 |
| **Workers AI** | 10,000 Neurons/day. Over the limit, operations fail. | [Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/) 2026-12-14 |
| **Vectorize** | 30M queried dimensions/month, 5M stored dimensions | [Vectorize pricing](https://developers.cloudflare.com/vectorize/platform/pricing/) 2026-12-08 |

**What happens at a limit:**

- Workers, DO, D1, KV, Queues and Workers AI on Free **fail with errors**. They never bill.
- **R2 bills** for usage past its allowance.

That asymmetry is the main way the "no paid products" rule could be broken by accident.

## 2. Is "Paid is needed in practice" true for Free?

#3 gave two reasons.

| Claim from #3 | Against the Free plan |
|---|---|
| "10 ms CPU per request" | Binding **only** if the server parses, merges or compacts CRDTs, extracts PDF text, or diffs large agent writes. A relay-and-store server stays well under it (§3, §4). |
| "1 GB per DO" | **Not binding.** Text Files are KB to low-MB in size. A per-File (or per-Space) DO holding an update log plus periodic snapshots stays orders of magnitude below 1 GB. The binding storage limits are the **5 GB DO account cap** (all text, all Spaces) and **R2's 10 GB**. |

Conclusion: "Paid needed" was a consequence of a *fat server*. It is not a property of the product.

## 3. Loro CPU cost

Published numbers come from Loro's docs: [performance page source](https://github.com/loro-dev/loro-docs/blob/main/pages/docs/performance/index.md) (last commit 2026-06-16) and the [v1.0 blog](https://loro.dev/blog/v1.0). They were measured on a MacBook Pro M1:

- **B4 trace** (260k single-character ops; final doc 105k chars, 230 KB): encode 11 ms, parse 6 ms. Replaying all 260k ops took 2,271 ms. The server never does that replay; clients do.
- **B4×100** (26M ops, 10.5M chars): encode 743 ms, parse 66 ms.
- **Snapshot of a 1.66M-op real document** (Loro 1.0): import 1.15 ms; import + get-all-values + edit + export 5.46 ms. With a shallow snapshot, import 0.375 ms and the full round trip 0.844 ms.
- **`LoroText.update(text)`** (whole-string diff, Myers): "could take a long time for large texts (e.g. > 50_000 characters). In that case, you should use `updateByLine` instead." Source: [loro-wasm source](https://github.com/loro-dev/loro/blob/main/crates/loro-wasm/src/lib.rs).

**Local benchmark** for this research: loro-crdt 1.21.2 (latest, published 2026-12-19), Node 26, Apple M4, median of 10–30 runs. Each document is text plus N random single-character edits.

| Doc | Snapshot | Import | Import + toString | **Agent whole-File write**: import → `update(newText)` → commit → export delta | Same with `updateByLine` | Export snapshot |
|---|---|---|---|---|---|---|
| 10k chars, 2k edits | 23 KB | 0.06 ms | 0.09 ms | **0.56 ms** | 0.65 ms | 0.01 ms |
| 50k chars, 10k edits | 132 KB | 0.09 ms | 0.31 ms | **2.3 ms** | 2.4 ms | 0.03 ms |
| 200k chars, 20k edits | 305 KB | 0.21 ms | 0.80 ms | **5.3 ms** | 5.5 ms | 0.06 ms |

Compiling Loro's 2.4 MB WASM took ~3 ms in Node. On Workers, do it at global scope, where the 1 s startup budget covers it rather than the request's 10 ms.

**Caveat.** Cloudflare's edge CPUs are not Apple M4 cores. Budget roughly 2–4× these times; that is an estimate, not a measurement. On that basis:

- Agent writes to Files up to ~50k chars (~2.3 ms × 4 ≈ 9 ms) fit, but only barely at the high end.
- 200k-char Files do not fit reliably.

## 4. Which server duties fit 10 ms

| Duty | Fits? | How |
|---|---|---|
| **Relay CRDT updates** for live co-editing | **Yes, easily** | The DO treats Loro updates as **opaque bytes**: authenticate, then broadcast to the other sockets (`ws.send` is free), then append one SQLite row. No Loro on the server. Use the Hibernation API so idle rooms cost no duration. |
| **Persist the update log** | Yes | One row per batched message. Watch the **100k rows/day** quota (§6). |
| **Compact the log** | **Move to clients** | When a client finishes a sync, it exports a snapshot (≈0.03 ms export) and uploads it. The DO stores it and deletes the log rows it covers. Whether row deletes count toward rows written is not stated; spike it. The server never imports. Optionally, the DO can import a small snapshot to sanity-check it (~0.1–0.3 ms for ≤50k chars). |
| **Multipart uploads to R2** | Yes | Worker-proxied `createMultipartUpload` / `uploadPart` / `complete`. Each part is one Worker request, streamed (I/O, not CPU). A 500 MB File in 50 MB parts is ~12 requests and ~12 Class A ops. Alternative: **presigned** PUT to the S3 endpoint (single PUT up to 5 GiB). It costs no Worker request at all, just an HMAC (WebCrypto, well under 1 ms) to sign. |
| **Range reads of large PDFs** | Yes | Prefer **presigned GET URLs**. The Worker signs once per open; PDF.js's range requests then go straight to R2. Each is one Class B op and no Worker request. Proxying `obj.body` with `Range` also fits within CPU, but every range request then costs one of the 100k daily Worker requests. |
| **MCP server: reads, lists, metadata** | Yes | JSON-RPC parsing, auth, D1/DO lookups (I/O). To read text, serve a **materialized plain-text copy** that the client writes alongside each snapshot, so the server does no Loro work. Import + `toString` (≤0.8 ms at 200k chars on M4) also fits. |
| **MCP whole-File write → CRDT ops** | **Yes up to ~50k chars; no for large Files** | Run Loro in the File's DO: import snapshot + log, `updateByLine(newText)`, export the delta, broadcast it. That is ≤2.4 ms on M4 at 50k chars. **Compromise:** cap whole-File writes (e.g. 50k chars). Offer patch-style tools (`str_replace`, insert-at-line). These map to `LoroText.splice` with no diff, which is cheaper. Keep the room DO warm while agents write, so the doc stays in memory. Pushing the diff to clients ("a pending write applied by the next online client") breaks agent writes when nobody is online, so avoid it. |
| **Search** | **Client-side for humans; D1 FTS5 for agents** | Clients already hold text Files locally (local-first), so the UI search index runs in the browser. For MCP search, clients (or the File's DO on snapshot upload) write extracted text into **D1 FTS5**. D1 queries run **off the Worker's CPU**, because they are network I/O. Watch D1's 500 MB per database (shard per Space; 10 databases), 100k rows written/day and 50 queries per invocation. |
| **PDF text extraction** | **Client only** | Already recommended in #3 because of memory. On Free it is also far beyond 10 ms. |

**Architecture that fits Free.** The **server is relay + storage + auth**: Worker routes, a DO per text File (or per Space) as relay and log, R2 for blobs, D1 for metadata and the agent search index. **Clients do all CRDT merging, compaction, materialization, PDF extraction and indexing.** The only CRDT code on the server is the bounded MCP-write path.

## 5. Storage ceiling

The working target was ~10 GB per Space. On Free the **total** is:

| Store | Free capacity | Fit for |
|---|---|---|
| R2 | **10 GB-month per account** (about 10 GB stored on average) | Binaries (PDFs, images, media) |
| DO SQLite | 5 GB per account, 1 GB per object | Text File CRDT logs and snapshots, version history for text |
| D1 | 5 GB per account, 500 MB per database | Metadata, search index |
| KV | 1 GB | Auth grants (only 1,000 writes/day) |

So all Spaces together get **~10 GB of binaries plus ~5 GB of text**. Version history and trash for binaries count against the same 10 GB.

Options for more, without paying:

- **Device-pinned binaries.** Large Files (e.g. over 100 MB) live only on the uploading device (OPFS or the File System Access API). Only metadata and a hash sync. This breaks "open anywhere" and agent access for those Files.
- **Content-hash dedupe** of binaries across Spaces and versions (store by SHA-256 key). Re-uploads and "replace-and-keep-old" of an identical file then cost nothing.
- **No cloud history for binaries**, or history that expires. Trash is purged by a cron sweep (5 Cron Triggers allowed).
- **Third-party free object storage.** It sits outside the "Cloudflare free plan" scope, and its terms were not researched here. Separate Cloudflare accounts per Space were not considered: they multiply operational and ToS risk.

**The app must enforce the quota.** R2 bills past 10 GB rather than refusing. Track bytes stored in D1 and refuse uploads at a safety margin (e.g. 9 GB). Also enable Cloudflare billing notifications.

## 6. Daily quotas against realistic use

Scenario: owner + 3 Members + 2 agents, all heavy.

| Quota | Estimate per day | Verdict |
|---|---|---|
| Worker requests (100k) | App shell from static assets is free. API and metadata: ~2–5k. WS upgrades: a few hundred. MCP: an agent session of ~200 tool calls × 10 sessions ≈ 2k. Uploads: tens. PDF ranges via presigned URLs: 0. **≈ 5–10k** | Fits |
| DO requests (100k) | Incoming WS messages, assumed 1:1. Batch edits to **≤ 1 message/s per active typist**. 4 people × 2 h of active typing ≈ 29k. Throttle presence/cursor traffic, or piggyback it on edit batches. Add MCP writes and RPC calls. **≈ 30–40k** | Fits **only with batching**. Unbatched per-keystroke messages (~5/s) would exhaust it in ~1.4 h of four-person typing. |
| DO rows written (100k) | One append per incoming batch ≈ the message count (~30k), plus snapshots and alarms. Coalesce: buffer in memory and flush every few seconds, or on the last disconnect. | Fits with coalescing |
| DO duration (13,000 GB-s ≈ 28 object-hours) | Rooms hibernate when idle. Only active editing counts: ~8–15 object-hours. Pending I/O can keep an object awake for up to 15 min. | Fits |
| R2 Class A (1M/month) / B (10M/month) | Uploads and PDF range reads: thousands per month | Fits |
| D1 rows written (100k) | Metadata plus FTS index updates on snapshot | Fits, but FTS row write amplification is unmeasured; spike it |
| KV writes (1,000) | OAuth grants and token refreshes (workers-oauth-provider stores grants in KV) | Fits for a few agents. Static bearer keys belong in D1. |

## 7. Verdict and compromises

**Viable with compromises:**

1. **Cloud storage ~10 GB of binaries in total across all Spaces**, plus ~5 GB of text (DO). It is not 10 GB per Space. Use dedupe, device-pinned large binaries and limited binary history to stretch it.
2. **R2 requires a checkout subscription and bills overages.** Keep a payment method on file, use an app-enforced storage cap and turn on billing alerts. Every other product fails closed.
3. **The server is relay + storage only.** Clients do CRDT merging, compaction, Markdown materialization, PDF text extraction and the UI search index.
4. **MCP whole-File writes are capped** at ~50k chars per write; patch-style tools cover larger Files.
5. **Co-editing traffic must be batched** (≤ ~1 message/s per typist, throttled presence) and the server must coalesce log writes, to stay inside 100k DO requests and 100k rows written per day.
6. **Agent search runs on D1 FTS5** (per-Space DBs ≤ 500 MB), fed by client-extracted text. Human search is client-side.
7. **No headroom for a fat server feature later.** Examples: server-side AI or OCR, server PDF extraction, large-File diffs. Those would need Paid (or the 10k Neurons/day of Workers AI).

**Spike before committing** (cheap, one Worker + one DO):

- DO CPU on Free: is it 10 ms per WebSocket message?
- Do incoming WS messages count 1:1 against the Free 100k?
- Loro `updateByLine` timing at 50k chars on the real edge.
- CPU cost of streaming a 50 MB part into R2.
- FTS5 rows written per indexed File.
