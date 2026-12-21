# How should Plainspace's remote MCP server authenticate, and what shape should it take?

Research for ticket #8. Sources checked 2026-12-21. All claims cite primary sources: the MCP spec, each client's own docs or source, Cloudflare's docs and repos, and the reference servers' READMEs.

## TL;DR

- **Spec revision:** the current MCP spec is **2026-07-28** (the one before was 2025-11-25). Authorization is **OPTIONAL**. When an HTTP server does use it, the spec's profile is OAuth 2.1. The server MUST publish Protected Resource Metadata (RFC 9728). Clients register with **Client ID Metadata Documents (CIMD, SHOULD)**, pre-registration, or **Dynamic Client Registration (DCR, MAY, now deprecated)**. Token rules: PKCE, the `resource` parameter (RFC 8707), audience-bound tokens, `Authorization: Bearer` on every request, never a token in the query string, no token passthrough. The transport is now **stateless Streamable HTTP**: no sessions, no `initialize`, no GET stream.
- **Client support:** all six named clients can reach a remote Streamable HTTP server, and all six can authenticate with **either OAuth or a static `Authorization: Bearer` header**. CIMD is documented by Claude (Code and the hosted apps), Codex, OpenCode and Pi. Cursor documents only DCR and pre-registered clients. A Plainspace authorization server therefore has to offer **CIMD and DCR**.
- **Recommendation:**
  - **Auth:** one Worker acts as both the OAuth 2.1 authorization server and the resource server, built on `@cloudflare/workers-oauth-provider` with CIMD and DCR on. **Each OAuth grant is one named, revocable "agent key"**. Alongside that, **personal agent keys the user mints in the UI** are accepted as static bearer tokens on the same endpoint, and both kinds live in one agent-key list.
  - **Transport:** stateless `createMcpHandler` at `/mcp`. It serves 2026-07-28 and 2025-era clients from one endpoint.
  - **Tools:** a small tool set built around paths. Use `str_replace`-style edits with optimistic concurrency (a version token). Page every list or search result with a cursor and budget it to fit client output caps. Don't push large binaries through tool results: return a short-lived URL or a resource link instead. Tools are the main surface, and a resource template is an optional extra.

## 1. What the current spec requires (revision 2026-07-28)

Revision: `/specification/latest` resolves to **2026-07-28**. Its changelog lists changes "since the previous revision, 2025-11-25" ([changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)).

### Authorization ([spec](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization))

- "Authorization is **OPTIONAL** for MCP implementations." HTTP transports that implement it **SHOULD** conform to the spec's profile. STDIO **SHOULD NOT** use it and reads credentials from the environment instead.
- Roles: the MCP server is an OAuth 2.1 **resource server**. The authorization server (AS) "may be hosted with the resource server or a separate entity".
- MUSTs and SHOULDs:
  - MCP servers **MUST** implement OAuth 2.0 Protected Resource Metadata (RFC 9728), and clients MUST use it to discover the AS.
  - Authorization servers MUST offer RFC 8414 AS metadata or OIDC Discovery, and clients MUST support both.
  - Clients **MUST** obtain a client ID through **CIMD, pre-registration, or DCR**. CIMD is **SHOULD** and DCR is **MAY**, and "Dynamic Client Registration is deprecated and retained for backwards compatibility". DCR stays in the spec for at least 12 months after 2026-07-28 ([client registration](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration)).
  - Client priority order: pre-registered client, then CIMD if the AS advertises `client_id_metadata_document_supported`, then DCR if a `registration_endpoint` exists, then prompting the user.
  - Clients **MUST** send `resource` (RFC 8707, the server's canonical URI) in both the authorization and the token request. Servers **MUST** check that a token was issued for them as the audience.
  - `Authorization: Bearer <token>` **MUST** be on every HTTP request. Tokens **MUST NOT** appear in the query string. Invalid or expired tokens get **401**, and insufficient scope gets 403 with `error="insufficient_scope"`.
  - "MCP servers **MUST** only accept tokens that are valid for use with their own resources" and "**MUST NOT** accept or transit any other tokens" (the token-passthrough ban).
  - Servers **SHOULD** put `scope` in the `WWW-Authenticate` challenge. The 401 carries `resource_metadata="…/.well-known/oauth-protected-resource"`.
  - New in 2026-07-28: authorization servers **SHOULD** send `iss` in authorization responses (RFC 9207), and clients MUST validate it when present.

**Static API keys under the spec.** The spec doesn't forbid a static bearer key, because authorization as a whole is optional. It doesn't describe one either. What it forbids is accepting tokens that *another* party issued (passthrough). Cloudflare's provider docs draw the same line. Their warning is aimed at "an API key minted by an **upstream** API", and they describe the preferred design as issuing "a local, audience-bound access token for the MCP server" ([workers-oauth-provider advanced config](https://github.com/cloudflare/workers-oauth-provider/blob/main/docs/advanced-configuration.md#external-token-resolution)). A Plainspace agent key would be minted by Plainspace for Plainspace's own `/mcp` resource, so it's a first-party token delivered outside OAuth, much like a GitHub PAT on GitHub's server. It isn't passthrough.

### Transport ([Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http))

- There's one MCP endpoint, and it accepts POST. Each JSON-RPC request is its own POST. The server answers with JSON or with an SSE stream scoped to that request.
- 2026-07-28 **removed** protocol sessions (`Mcp-Session-Id`), the `initialize` handshake, the GET stream, SSE resumability, and server-initiated requests. Elicitation and sampling now go through `InputRequiredResult` (multi round-trip requests, MRTR). Servers MUST implement `server/discover`. Change notifications arrive over `subscriptions/listen` ([changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)).
- Every POST MUST carry `MCP-Protocol-Version`, `Mcp-Method` and, for `tools/call` and `resources/read`, `Mcp-Name`. The server MUST reject a header that doesn't match the body with 400 / `-32020 HeaderMismatch`.
- Servers **MUST** validate `Origin` and return 403 when it's invalid.
- Backwards compatibility: a server that speaks only 2026-07-28 answers GET or DELETE with 405 and ignores `Mcp-Session-Id`. Older clients fall back to `initialize`. HTTP+SSE (2024-11-05) is Deprecated, and new implementations SHOULD NOT adopt it.
- The Roots, Sampling and Logging features are deprecated.

Consequence for Plainspace: clients in the field are a mix of 2026-07-28 and 2025-era (see the matrix), so the server has to answer both. Cloudflare's `createMcpHandler` does that from a single endpoint (§3).

## 2. Client support matrix

| Client | Remote transport | OAuth | Static bearer header | Notes |
|---|---|---|---|---|
| **Claude Code** | Streamable HTTP (`--transport http`). Falls back to SSE (deprecated); also stdio and `ws` | Yes. **DCR by default, CIMD discovered automatically**, pre-registered `--client-id`/`--client-secret`, `--callback-port`, `claude mcp login` | Yes. `--header "Authorization: Bearer …"`, a `headers` field, or a dynamic `headersHelper` command | Supports **2026-07-28** from v2.1.323 and negotiates down for older servers. If a configured `Authorization` header is rejected, Claude Code doesn't fall back to OAuth. Loopback redirect on an ephemeral port ([docs](https://code.claude.com/docs/en/mcp)) |
| **Claude Desktop / claude.ai / mobile / Cowork** (custom connectors) | Streamable HTTP. A URL ending in `/sse` selects the old SSE transport. **Claude connects from Anthropic's cloud**, so the server has to be reachable on public 443 | Yes. **CIMD** ("recommended"), **DCR**, or the user's own client ID/secret. Callback `https://claude.ai/api/mcp/auth_callback`. Uses only the **first** `authorization_servers` entry. Requires a **401** to start sign-in. Endpoints get **10 s** to respond (refresh gets 30 s). Uses CIMD only when the AS advertises `client_id_metadata_document_supported: true` **and** `"none"` in `token_endpoint_auth_methods_supported` | Yes, **on all plans**. Use "API key" or "Request headers" (up to 4 headers; `authorization`, `x-api-key` and `x-auth-token` are pre-approved). On Team/Enterprise, one shared value covers the whole org | Desktop's remote servers go through the same connectors infrastructure. Protocol revision isn't stated ([auth](https://claude.com/docs/connectors/building/authentication.md), [custom connectors](https://claude.com/docs/connectors/custom/remote-mcp.md)) |
| **Codex** (CLI/IDE) | Streamable HTTP (`url`), also stdio | Yes. `codex mcp login`. **CIMD and DCR** (default `auto`), a configured `client_id` skips registration, `scopes` (falls back to the `WWW-Authenticate` scope), callback port configurable | Yes. `bearer_token_env_var`, `http_headers`, `env_http_headers`, `http_headers_helper` | Per-tool `output_token_limit`. `tool_timeout_sec` defaults to 60. Resources are read through a `read_mcp_resource` tool (in [source](https://github.com/openai/codex/tree/main/codex-rs/core/src/tools/handlers/mcp_resource)). Protocol revision isn't stated ([docs](https://learn.chatgpt.com/docs/extend/mcp?surface=cli); `developers.openai.com/codex/mcp` redirects there) |
| **Cursor** | stdio, SSE, Streamable HTTP | Yes. **DCR** as a public client, or a static `auth: {CLIENT_ID, CLIENT_SECRET, scopes}`. PKCE, RFC 9728, RFC 8707. Fixed redirects `https://www.cursor.com/agents/mcp/oauth/callback` (web) and `http://localhost:8787/callback` (desktop). **CIMD isn't documented** | Yes. `headers` with `${env:NAME}` interpolation | Supports resources, prompts, elicitation, roots and images. `cursor.com/docs/context/mcp` now 308-redirects to `docs.grok.com/build/agents-window/mcp`, which is branded "Grok Build" but documents `.cursor/mcp.json` ([docs](https://docs.grok.com/build/agents-window/mcp)). Cloudflare's provider notes that Cursor registers `cursor://anysphere.cursor-mcp/oauth/callback` beside its https and loopback callbacks ([AS reference](https://github.com/cloudflare/workers-oauth-provider/blob/main/docs/authorization-server.md)) |
| **OpenCode** | Streamable HTTP (`type: remote`). SSE isn't mentioned | Yes, **on by default**. Tries a pre-registered client, then **CIMD**, then **DCR**. PKCE, refresh. `opencode mcp auth`. A paste-the-callback flow covers SSH sessions | Yes. `headers` with `{env:NAME}`; set `oauth: false` for key-only servers | `protocol: auto` probes for 2026-07-28 and falls back to `initialize` ([docs](https://opencode.ai/docs/mcp-servers/)) |
| **Pi** (pi-mono coding agent) | stdio and Streamable HTTP; **SSE is rejected** | Yes. **CIMD** (`https://pi.dev/oauth/client.json`, redirect `http://127.0.0.1:<port>/callback`) or **DCR**, `clientId`/`clientSecret`, `callbackPort`, `pi mcp login`. Paste-the-redirect flow for SSH | Yes. `headers` with `${VAR}` or `!command`; `pi mcp add --url … --bearer-token-env-var` | Built-in MCP support. Starts with `initialize` and uses 2026-07-28 only when the server rejects it or `protocol` says so. Doesn't support elicitation or sampling. Tools default to **`codemode` exposure**: the model doesn't see their declarations and scripts discover them ([docs/mcp.md](https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/docs/mcp.md)) |

Takeaways:

1. Static bearer header support is **universal**. OAuth support is **universal** too.
2. Registration: **CIMD covers 5 of the 6 clients**, but Cursor needs **DCR** (or a pre-registered client), so Plainspace keeps DCR on even though the spec deprecated it.
3. Claude's hosted apps have extra requirements:
   - a public endpoint;
   - a 401 with a `resource_metadata` pointer;
   - `"none"` in `token_endpoint_auth_methods_supported` for CIMD;
   - accept `https://claude.ai/api/mcp/auth_callback`;
   - match loopback redirects port-agnostically for both `localhost` and `127.0.0.1` (Claude Code);
   - fast token endpoints.
4. The hosted Claude apps are the only clients that can't run a local helper command. Every CLI client can also read the key from an env var.

## 3. Cloudflare fit

- **Server:** `createMcpHandler` from `agents/mcp/server` is stateless. Every request gets a fresh `McpServer`, with "no Durable Object, session, or WebSocket to manage". It "serves draft MCP `2026-07-28` and stateless 2025-era clients from the same endpoint". The 2025-era lane covers tools, resources and prompts. Server-to-client requests (sampling, pushed elicitation, roots) fail on that lane, and standalone SSE isn't served. `McpAgent` is deprecated ([agents docs: mcp-servers](https://github.com/cloudflare/agents/blob/main/docs/agents/mcp-servers.md), [mcp-transports](https://github.com/cloudflare/agents/blob/main/docs/agents/mcp-transports.md), [CF transport page](https://developers.cloudflare.com/agents/model-context-protocol/transport/)).
- **Auth:** `@cloudflare/workers-oauth-provider` (v1.5.0, 2026-12-17) targets **MCP authorization 2026-07-28** ([README](https://github.com/cloudflare/workers-oauth-provider)). Features:
  - Ships `OAuthAuthorizationServer` + `OAuthResourceServer` (split Workers), or `OAuthProvider` for one Worker that plays both roles.
  - `clientIdMetadataDocumentEnabled` turns on CIMD (needs the `global_fetch_strictly_public` compatibility flag) and `clientRegistrationEndpoint` turns on DCR. Also covers PKCE, RFC 8707 audience binding, RFC 9207 `iss`, and revocation (RFC 7009).
  - Stores grants in KV (`OAUTH_KV`), keeping only hashes of tokens and secrets. `props` are encrypted and reach the MCP handler as `ctx.props`.
  - You write the `/authorize` page yourself, with consent helpers provided.
  - `listUserGrants()` / `revokeGrant()` support per-grant revocation.
  - Grants last `refreshTokenTTL` (30 days by default, absolute). `refreshTokenIdleTTL` makes that lifetime slide instead ([AS reference](https://github.com/cloudflare/workers-oauth-provider/blob/main/docs/authorization-server.md)).
  - `resolveExternalToken` accepts "an external OAuth access token, opaque API key, or personal access token". It runs only after the internal token lookup fails ([advanced config](https://github.com/cloudflare/workers-oauth-provider/blob/main/docs/advanced-configuration.md#external-token-resolution)).
- **Limits that matter for File I/O** ([Workers limits](https://developers.cloudflare.com/workers/platform/limits/)):
  - Request body: 100 MB on Free/Pro, 200 MB on Business.
  - Memory: 128 MB per isolate.
  - CPU: 30 s per request by default on Paid, raisable to 5 min.
  - R2 presigned URLs support GET/HEAD/PUT/DELETE and expire after 1 s to 7 days. They work only on the S3 endpoint, not on custom domains ([R2 presigned](https://developers.cloudflare.com/r2/api/s3/presigned-urls/)).
  - So a ~500 MB PDF can't travel through an MCP tool call.

## 4. Prior art: tool shapes for file-oriented agents

### Reference filesystem server ([README](https://github.com/modelcontextprotocol/servers/blob/main/src/filesystem/README.md))

- **18 tools.** Reads: `read_text_file` (`head`/`tail`), `read_media_file` (returns base64 image/audio content or an embedded resource), `read_multiple_files`. Writes: `write_file`, `append_file`, `edit_file`. Directories and paths: `create_directory`, `list_directory`, `list_directory_with_sizes` (sortable), `directory_tree`, `move_file` (fails if the destination exists), `copy_file` ("without its content passing through the conversation"), `delete_file`, `delete_directory` (empty only). Lookup: `search_files` (glob over names only), `get_file_info`, `list_allowed_directories`.
- **`edit_file` takes `edits: [{oldText, newText}]` plus `dryRun`.**
  - A match is exact, except that line endings are ignored and, as a fallback, whole lines may differ in leading/trailing whitespace.
  - If any edit fails to match, *no* edit is applied, and the error quotes the closest lines.
  - It returns a git-style diff.
  - It refuses to write when the file changed after it was read.
- **Every tool carries `readOnlyHint` / `idempotentHint` / `destructiveHint` / `openWorldHint` annotations.** A read-only mode registers only the `readOnlyHint: true` tools.
- **Resources:** files are also available through a `file://{+path}` **resource template**, but `resources/list` "returns nothing: the server never enumerates the disk". Results carry `ttlMs: 0, cacheScope: "private"`.

### GitHub MCP server ([README](https://github.com/github/github-mcp-server))

- The remote server at `https://api.githubcopilot.com/mcp/` takes **either OAuth or a PAT sent as `Authorization: Bearer`**. That's the same dual model proposed here, and the README notes "Any host application that supports remote MCP servers should support the remote GitHub server with PAT authentication."
- `--toolsets`, `--tools` and `--read-only` cut the number of tools "to help the LLM with tool choice and reduce the context size". Each tool lists its "OAuth Challenge Scopes".
- `create_or_update_file` **requires the blob `sha` of the file being replaced** (optimistic concurrency) and takes raw content: "Do not base64-encode it".
- `push_files` writes many files in one commit. `get_file_contents` handles a file or a directory, with a `fields` filter to shrink directory listings. `search_code` pages with `page`/`perPage` (max 100) and also has a `fields` filter.

### Notion hosted MCP ([local server README](https://github.com/makenotion/notion-mcp-server), [pages tool reference](https://developers.notion.com/guides/mcp/tools-pages-reference.md))

- Notion stopped maintaining its local server, which mirrored the API ("Basic API-derived tools"). It points everyone to the hosted server, which is "purpose-built to give AI agents **faster results using far fewer tokens**". The hosted server offers semantic search, reads and edits pages **in Markdown**, and uses **OAuth** with the user's own permissions, "without API tokens".
- `notion-update-page` `update_content` takes `[{old_str, new_str}]`. Each `old_str` "must… match exactly one location" unless `replace_all_matches` is set. There's also a `replace_content` command.
- The result carries a `warnings` array (`no_match`, `fuzzy_match`, …). `allow_async` with `notion-get-async-task` handles big writes.
- Very large pages come back with unloaded parts shown as `<unknown>` tags, and edits that target those parts fail.

### Client-side constraints a tool designer has to respect

- **Claude Code** ([docs](https://code.claude.com/docs/en/mcp)):
  - The default MCP output cap is **25,000 tokens** (`MAX_MCP_OUTPUT_TOKENS`), with a warning above **10,000**. A text result over **50,000 chars** is saved to a file and replaced in the conversation by its path. A per-tool `anthropic/maxResultSizeChars` overrides this.
  - Images are shown inline, possibly scaled down.
  - **Tool search** defers tool definitions by default, so the server `instructions` and the first words of each description carry the discovery load. Description limits: 4,096 chars upfront, 16,384 when deferred.
  - Resources can be attached with `@server:uri`, and Claude Code adds tools to list and read them.
- **Codex:** per-tool `output_token_limit`; `tool_timeout_sec` defaults to 60 s.
- **Pi:** tools default to `codemode` exposure. The model doesn't see their declarations, and scripts call them, so clear names and schemas matter more than prose.
- **Spec:**
  - `tools/list` "MUST NOT vary per-connection" but MAY vary by the authorization presented, and SHOULD come back in deterministic order (for caching).
  - With sessions gone, cross-call state uses **explicit server-minted handles passed as arguments**.
  - Use `isError: true` for errors the model can act on.
  - Tools may return **`resource_link`** content instead of the bytes.
  - Tool annotations are untrusted hints ([tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)).
  - Resources are "application-driven": the host decides whether to include them. Lists use cursor pagination, templates follow RFC 6570, and custom URI schemes are allowed ([resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)).

**Resources or tools?** Tools work in every client. Resource support is uneven:

| Client | Resource support |
|---|---|
| Claude Code | Yes |
| Codex | Yes, through a tool |
| Cursor | Yes |
| Pi | Yes |
| OpenCode | Not documented |
| Claude hosted apps | Not documented for connectors |

So build the agent workflow entirely on tools, and add a resource template plus `resource_link`s for the clients that can use them.

## 5. Recommendation

### Auth: one "agent key" concept, minted two ways

1. **OAuth 2.1, the primary path and zero copy-paste.**
   - **Setup:** the Plainspace Worker runs `OAuthProvider` (one Worker in both roles) at `https://<instance>/mcp`.
   - **Registration:** turn on CIMD (with the `global_fetch_strictly_public` flag) **and** DCR, the latter for Cursor and older clients.
   - **AS metadata:** advertise `token_endpoint_auth_methods_supported` including `"none"`, `code_challenge_methods_supported: ["S256"]`, and `iss` support.
   - **Redirects:** match loopback redirects for `localhost` and `127.0.0.1` on any port, and allow Cursor's custom scheme (`allowPrivateUseRedirectUris`).
   - **Consent:** the `/authorize` page reuses the Plainspace web session. It shows the client's `client_name` (from CIMD or DCR, for example "Claude Code", "pi", "Cursor") and lets the user rename it.
   - **Grants as agent keys:** each grant *is* one agent key. Settings list them (`listUserGrants`) and revoke them (`revokeGrant`).
   - **Token lifetimes:** short access tokens plus `refreshTokenIdleTTL`, so an agent in active use stays signed in and an idle one expires.
   - **Scopes:** agents get full access (a standing decision), so a single scope such as `plainspace` is enough, with no step-up logic. The handler receives `props.userId` and acts as that user.
   - **401 responses:** carry `WWW-Authenticate: Bearer resource_metadata="https://<instance>/.well-known/oauth-protected-resource/mcp"`, and serve the PRM at both well-known paths.
2. **Personal agent keys, the static fallback.**
   - The user creates a named key in the Plainspace UI. It's shown once and stored hashed.
   - The client sends it as `Authorization: Bearer ps_…`. It's accepted through `resolveExternalToken` (a lookup in D1 or KV), which returns the same `props` as an OAuth grant.
   - It appears in the same agent-key list with the same revoke button.
   - Use it for headless and CI agents, SSH sessions where the OAuth callback is awkward, and any client whose OAuth flow breaks. Every named client supports a static header.
   - This is first-party, not passthrough (§1). Still record in the code that it falls outside the spec's OAuth profile, as Cloudflare's guide recommends.
3. **Don't** use Cloudflare Access as the MCP auth layer. MCP clients need a spec-conformant AS with CIMD and DCR. Access can still sit in front of the web app or act as the upstream sign-in.

Security details to carry into the build tickets:
- Validate `Origin`.
- Never accept tokens in query strings.
- Rate-limit `/token` and `/register`.
- Keep token endpoints well under Claude's 10 s limit.
- Make an MCP-audit log entry name the agent key so version history can attribute edits to "Claude Code (Artur's laptop)".

### Transport

- **Endpoint:** Streamable HTTP only, at `/mcp`, through `createMcpHandler` with the default `legacy: "stateless"` lane. That covers 2026-07-28 and 2025-era clients. Skip SSE: Pi rejects it and Claude Code, OpenCode and Codex don't need it.
- **State:** no Durable Object is needed for MCP itself. Tool handlers call into whatever storage the sync and storage tickets decide on.
- **Reachability:** keep the instance publicly reachable on 443, because claude.ai connects from Anthropic's IP ranges.
- **Server features:** don't depend on elicitation or sampling (Pi doesn't support them, and on the 2025 lane they fail). Use deterministic tool order and the `instructions` field.

### Tool shape (a sketch for the build tickets)

Design rules drawn from the prior art:

- **Few tools tailored to agents** (the Notion lesson), not an API mirror.
- **Addressing:** use Space-relative paths (`space`, `path` = `/Folder/File.md`), and also return stable File IDs.
- **Edits:**
  - Exact-match `str_replace` edits, all or nothing, with a diff in the result (filesystem server and Notion).
  - **Optimistic concurrency**: every read returns a `version`, and writes take an optional `if_version` (GitHub's `sha`).
  - Edits to Markdown, Board and Canvas Files go through the same live co-editing merge path as human edits, so other Members see them at once.
- **Bounded output:**
  - Every list or search takes `cursor` + `limit`.
  - Text reads take a line or byte range (and a page range for PDF text layers).
  - Defaults keep a result well under about 10k tokens, Claude Code's warning threshold (its hard default is 25k).
  - Big results return a cursor and a "truncated" note rather than failing.
- **Binaries out of band:**
  - Images come back as `image` content, scaled down.
  - PDFs return the text layer by page range.
  - Media and anything large return metadata plus a short-lived download URL. That URL is a presigned R2 URL or a signed Worker route, since presigned R2 URLs don't work on custom domains.
  - Uploads take inline base64 only below a small cap; otherwise they go through an upload URL. This follows from the 100 MB request body and 128 MB isolate limits.
- **Deletes go to Trash**, never hard-delete. The result says how to restore, and version history makes `destructiveHint` less frightening.
- **Annotations:** set `readOnlyHint` / `destructiveHint` / `idempotentHint` on every tool (filesystem server).
- **Resources:** expose a resource template `plainspace://{space}/{+path}`, return `resource_link` from search and list results, and leave `resources/list` empty (filesystem server).

Candidate v1 tools, about 12. Exact names are for the build ticket.

| Tool | Purpose |
|---|---|
| `list_spaces` | Spaces the user can reach |
| `list_folder` | Entries (type, size, modified, version), with `depth`, `cursor`, `limit` |
| `search` | Full-text search over a Space (Markdown, Board, Canvas, PDF text), or match by name. Returns snippets, line or page numbers, and `resource_link`s, with a cursor |
| `read_file` | Text with a range, PDF text by pages, images inline, otherwise metadata plus a download URL. Always returns a `version` |
| `write_file` | Create or replace a whole text File, with `if_version` and `on_conflict` (ties to the upload-conflict decision) |
| `edit_file` | `edits[{old_text,new_text,replace_all?}]`, `if_version`, `dry_run`. Returns a diff and the new version |
| `create_folder` | Creates missing parents too |
| `move` | Rename or move a File or Folder; fails if the target exists unless `on_conflict` says otherwise |
| `copy` | Server-side copy, so no bytes pass through the conversation |
| `delete` | Move to Trash and return a restore hint |
| `get_upload_url` | For large or binary uploads |
| `get_file_info` / `list_versions` / `restore` | Metadata and the version-history safety net |

Also needed: a short server `instructions` text covering the Space → Folder → File model and pointers to the Board/Canvas format specs. Serve those specs as a resource and also as a `read_file`-able path, because not every client supports resources.

## Open questions and caveats

- **Cursor CIMD support** isn't documented, so keep DCR on until someone verifies it. Cursor's docs now redirect to a "Grok Build"-branded domain, so re-check the URL before quoting it.
- **Protocol revision** isn't documented for Codex, Cursor or the Claude hosted apps. The stateless 2025 lane in `createMcpHandler` covers them, but test each client end to end.
- Claude's hosted apps share **one static header value across a Team/Enterprise org**. This only matters if Plainspace Members use a shared Claude org. OAuth gives each person their own identity either way.
- Which `instructions` and description wording works best with deferred tool search (Claude Code) and codemode (Pi) needs measuring with real agents.
