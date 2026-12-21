# Can Cloudflare carry Plainspace v1?

Research for [#3](https://github.com/ayv4zyan/Plainspace/issues/3). Researched 2026-12-21. Every figure is from developers.cloudflare.com. The date after each source is that page's `dateModified`. Limits and prices change, so re-check before you commit to a number.

## Answer

**Yes. Nothing is a hard blocker.** Every v1 requirement maps onto a documented Cloudflare primitive. Five limits shape the design:

1. **Request bodies are capped at 100 MB on Free/Pro zones.** A 500 MB File cannot go through a Worker in one request. Uploads must be multipart, or presigned straight to R2.
2. **A Worker isolate has 128 MB of memory, and WASM counts toward it.** File bytes must be streamed, never buffered. Extracting text from a 500 MB PDF inside a Worker is not realistic. Do it on the client at upload time, or in a Container.
3. **Durable Object (DO) code deploys disconnect WebSockets.** The co-editing client must reconnect and resync without fuss.
4. **The Workers Paid plan is required in practice.** The Free plan allows 10 ms of CPU per request and 1 GB per DO. The Paid plan costs $5/month.
5. **The MCP stack is OAuth-first.** `McpAgent` is deprecated. Use stateless `createMcpHandler` over Streamable HTTP, with Workers OAuth Provider. The docs do not cover static "named key" bearer tokens. Plainspace would implement those itself, or model each agent key as a revocable OAuth grant.

**Cost:** about $5–7/month for an owner instance holding a few 10 GB Spaces. Egress is free.

---

## 1. Large File upload and download (R2 + Workers)

| Fact | Value | Source |
|---|---|---|
| Request body limit, by zone plan | Free/Pro **100 MB**, Business 200 MB, Enterprise up to 5 GB | [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) (2026-12-17) |
| Response body limit | None enforced. The CDN *cache* limit is 512 MB on Free/Pro/Business. | same |
| Memory per isolate | **128 MB**, including WASM allocations | same |
| R2 max object size | ~5 TiB. A single PUT can be up to 5 GiB. | [R2 limits](https://developers.cloudflare.com/r2/platform/limits/) (2026-12-15) |
| Multipart rules | Parts are 5 MiB–5 GiB, up to 10,000 of them. **All parts except the last must be the same size.** Incomplete uploads are aborted after 7 days by default. | [R2 multipart](https://developers.cloudflare.com/r2/objects/multipart-objects/) (2026-12-08) |
| Concurrent writes to one key | 1 per second, then HTTP 429 | [R2 limits](https://developers.cloudflare.com/r2/platform/limits/) |
| Presigned URLs | GET, HEAD, PUT and DELETE. Expiry up to 7 days. **They work only on the S3 endpoint (`<acct>.r2.cloudflarestorage.com`), not on custom domains.** Browser use needs bucket CORS. HTML-form POST uploads are **not supported**. The Worker binding cannot sign URLs, so use `aws4fetch`. | [Presigned URLs](https://developers.cloudflare.com/r2/api/s3/presigned-urls/) (2026-11-12) |
| S3 multipart API | Create, UploadPart, UploadPartCopy, Complete, Abort and ListParts are all implemented. `If-None-Match: *` on Complete gives create-only. The docs do not say whether UploadPart can be presigned. | [S3 API compatibility](https://developers.cloudflare.com/r2/api/s3/api/) (2026-11-10) |
| Multipart through a Worker | Documented pattern. The Worker is stateless; the client tracks `uploadId` and part etags. Parts upload in parallel. **Each part is still subject to the request body limit.** | [Workers multipart usage](https://developers.cloudflare.com/r2/api/workers/workers-multipart-usage/) (2026-12-08) |
| Binding `get()`/`put()` | Range reads (it parses the `Range` header). Conditional ops via `onlyIf` / etag. Streaming `put()` needs a **known length**; use `FixedLengthStream`. Checksums are supported. | [R2 Workers API](https://developers.cloudflare.com/r2/api/workers/workers-api-reference/) (2026-12-08) |

**Implications:**

- **Upload.** Use Worker-proxied multipart with fixed parts of about 10–50 MB, safely under 100 MB. The Worker handles auth and naming-conflict checks, and the transfer is resumable. The alternative is a presigned PUT direct to R2, up to 5 GiB, which skips the Worker entirely. It costs CORS setup, exposes the S3 hostname, and leaves presigned multipart unverified.
- **Download and viewing.** A Worker streams `get()` with ranges. PDF.js range requests can then open a 500 MB PDF without downloading all of it. There is no response-size limit, and egress is free.
- **Replace and keep-old flows.** Conditional puts and `If-None-Match: *` give atomic create-only and compare-and-swap.

## 2. Realtime co-editing (Durable Objects + WebSockets)

| Fact | Value | Source |
|---|---|---|
| Hibernation API | `ctx.acceptWebSocket()`. An idle DO is evicted while clients stay connected. In-memory state is lost and the constructor runs again on the next event. Ping/pong is answered automatically without waking the DO. | [DO WebSockets](https://developers.cloudflare.com/durable-objects/best-practices/websockets/) (2026-12-18) |
| Per-socket attachment | 16 KiB `serializeAttachment` | same |
| Connections per object | No hard cap; "thousands of clients". Batch messages every 50–100 ms. | same |
| **Deploys** | A code update disconnects attached WebSockets, after `max_delay` for deferred updates or immediately for immediate ones. | same |
| Received message size | 32 MiB | [DO limits](https://developers.cloudflare.com/durable-objects/platform/limits/) (2026-11-13) |
| Throughput | Soft limit of 1,000 requests/s per object. Each object is single-threaded. | same |
| Storage per object | **10 GB** SQLite on Paid, 1 GB on Free. Unlimited per account on Paid. Key+value or row is at most 8 MB. | same |
| SQL | 100 columns per table, 100 KB statements, 100 bound parameters | same |
| PITR | Restore to any point in the last 30 days | [SQLite storage API](https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/) (2026-12-17) |
| Billing | Duration is **not billed while idle or hibernatable**. Incoming WS messages are billed at 20:1. Outgoing messages are free. | [DO pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/) (2026-12-11) |

**Implications:**

- Use one DO per text File, or per Space, as the CRDT room. Text Files are small, so the 10 GB per object is ample.
- The DO's SQLite can hold the update log and snapshots. With PITR, that also covers part of the version history.
- Design the client to reconnect and resync on every deploy.

## 3. Remote MCP server

| Fact | Value | Source |
|---|---|---|
| API | `createMcpHandler` (Agents SDK) is **stateless** and gives each request a fresh `McpServer`. **`McpAgent` is deprecated.** | [Remote MCP guide](https://developers.cloudflare.com/agents/model-context-protocol/guides/remote-mcp-server/) (2026-12-01) |
| Transport | Streamable HTTP only. SSE is deprecated and unsupported by `createMcpHandler`. Persistent state is keyed by the authenticated user, not by MCP session. | [Transport](https://developers.cloudflare.com/agents/model-context-protocol/protocol/transport/) (2026-10-27) |
| Auth | Workers OAuth Provider supplies `OAuthAuthorizationServer` (discovery, registration, tokens) and `OAuthResourceServer`, which wraps the handler and returns 401. You build the `/authorize` page yourself. DCR is optional, and CIMD is supported. Sign-in can be upstream (GitHub, Google) or via Cloudflare Access. Grants are stored in KV. `requiredScopes` is **advertised but not enforced**, so the handler must check scopes. | [Authorization](https://developers.cloudflare.com/agents/model-context-protocol/authorization/) (2026-10-27) |
| Static API keys | Not covered in the docs | same |
| Best practice | Expose a large API as small search/execute tools (Code Mode). Give every tool `outputSchema` and `structuredContent`. | [MCP overview](https://developers.cloudflare.com/agents/model-context-protocol/) (2026-10-27) |

**Implication:** the map's "each agent gets its own named, revocable key" fits OAuth grants, since each client is a revocable grant. A plain bearer-token check in the Worker is also possible, as ordinary app code. A grilling ticket should decide which.

## 4. Rust/WASM in Workers

| Fact | Value | Source |
|---|---|---|
| Rust | `workers-rs` compiles to `wasm32-unknown-unknown` and has bindings for KV, R2, Queues and DO. Raw `wasm-bindgen` modules can also be imported into a JS Worker, with some glue patching. | [Rust on Workers](https://developers.cloudflare.com/workers/languages/rust/) (2026-11-27) |
| Size | 64 MiB uncompressed script limit. Unoptimized Rust WASM "may exceed" it, so use `lto` and `codegen-units = 1`, and keep `wasm-opt`. | same; [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) |
| Memory and CPU | 128 MB including WASM. CPU is 30 s per request by default on Paid, up to 5 min. | [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) |

**Implication:** Rust/WASM is viable for the CRDT merge, format parsing or the search index, both server-side and client-side. Memory is the ceiling, not CPU.

## 5. Full-text search options

| Option | Notes | Source |
|---|---|---|
| **SQLite FTS5 in a per-Space DO** | Supported, including `fts5vocab`. Writes to virtual tables count as rows written. 10 GB per object. It sits next to the Space's metadata. | [SQLite storage API](https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/) |
| SQLite FTS5 in D1 | Supported. Max 10 GB per DB. Single-threaded, one query at a time. 30 s max query time; 50 MB max result. | [D1 SQL statements](https://developers.cloudflare.com/d1/sql-api/sql-statements/) (2026-12-08); [D1 limits](https://developers.cloudflare.com/d1/platform/limits/) (2026-11-30) |
| AI Search (managed) | Hybrid semantic + keyword search, on by default. Metadata filtering. OCR for scanned PDFs. Queryable from a binding, REST or MCP. File-size limits and pricing are not stated. | [AI Search](https://developers.cloudflare.com/ai-search/) (2026-10-01) |
| Vectorize | Semantic only; the docs mention no keyword search. 20M vectors per index, ≤1536 dimensions, topK ≤ 100. | [Vectorize limits](https://developers.cloudflare.com/vectorize/platform/limits/) (2026-10-30) |
| Containers (for extraction) | Up to 4 vCPU, 12 GiB RAM and 20 GB disk per instance. Can run full PDF text extraction that won't fit in a 128 MB isolate. | [Containers limits](https://developers.cloudflare.com/containers/platform-details/limits/) (2026-12-03) |

**Implication:** keyword search over Markdown, Board and Canvas is cheap with FTS5 in DO or D1. The awkward part is **PDF text layers**. Extract them on the client at upload (PDF.js), or in a Container, then index the text. The open "Search architecture" question should pick between a server-side FTS5 index and a client-side index.

## 6. Pricing for about 10 GB per Space

| Item | Price | Source |
|---|---|---|
| Workers Paid | **$5/month** base. Includes 10M requests and 30M CPU-ms, then $0.30 per million requests and $0.02 per million CPU-ms. No egress charge. | [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/) (2026-12-21) |
| R2 Standard | **$0.0185/GB-month** for new subscriptions from 2027-01-01. The old rate of $0.015 holds for existing subscriptions until 2027-03-15. Class A $4.50/M, Class B $0.36/M. **Egress free.** Free tier: 10 GB-month, 1M Class A and 10M Class B. | [R2 pricing](https://developers.cloudflare.com/r2/pricing/) (2026-12-15) |
| R2 Infrequent Access | $0.01/GB-month, plus $0.01/GB retrieval and a 30-day minimum. Possible tier for trash and old versions. | same |
| DO | $0.15 per million requests and $12.50 per million GB-s, beyond what's included. SQLite: 5 GB-month included, then $0.20/GB-month. Rows written: 50M included, then $1/M. | [DO pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/) |
| D1 | 5 GB included, then $0.75/GB-month. Same row pricing as DO. | [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/) |
| KV | 1 GB included; 10M reads and 1M writes. Used for OAuth grants. | same |

**Worked estimate** for an owner instance with 3 Spaces of 10 GB each (30 GB in R2), plus version history at about 2× (60 GB total). Moderate egress, say 200 GB/month:

- R2 storage: (60 − 10 free) × $0.0185 ≈ **$0.93**
- R2 operations: well inside the free tier for a small team. Range reads of a 500 MB PDF in 64 KB chunks come to about 8k Class B ops, roughly $0.003.
- Egress: **$0**
- Workers base: **$5.00**. DO, D1 and KV stay within the included amounts.
- **Total ≈ $6/month.** Storage is the only cost that grows with size: about $0.19 per 10 GB-month.

## Hard blockers

**None.** Watch-items, roughly in order of design impact:

1. A 500 MB File can never be one Worker request. Multipart or presigned upload is mandatory (§1).
2. 128 MB isolate memory, so stream everything. PDF text extraction runs on the client or in a Container (§1, §5).
3. DO deploys drop WebSockets (§2).
4. MCP auth is OAuth-shaped, and scopes are not enforced for you (§3).
5. Presigned URLs work only on the S3 endpoint, not a custom domain. Presigned multipart is unverified (§1).
6. R2 storage price rises on 2027-01-01. The effect is small at this scale (§6).
