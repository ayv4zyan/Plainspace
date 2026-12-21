# Which sync engine fits Plainspace's text-based Files?

Research for [#4](https://github.com/ayv4zyan/Plainspace/issues/4). Researched 2026-12-21. Sources are official docs, the engines' own source code (read through `gh api`), npm metadata, and published benchmarks. Lines marked **Inference** are my reasoning, not a sourced fact. loro.dev returned HTTP 403 to automated fetches, so Loro facts come from its GitHub repo (source code, doc comments, README, in-repo docs) rather than the website.

## Answer

**Use Loro (`loro-crdt`, Rust core, WASM in browser and Worker).** Keep Yjs as the fallback. Automerge 3 is a credible third choice.

Why Loro wins for Plainspace specifically:

1. **It turns a whole-file agent write into CRDT ops natively.** `LoroText.update(newText)` runs a Myers diff with an optional timeout. `updateByLine` does a cheaper line-level diff for large Files. Yjs has no comparable API.
2. **It can apply that diff against the version the agent read.** `fork_at(frontiers)` or detached editing lets the server diff the agent's File against the agent's *base*, then merge. A concurrent human edit then survives instead of being reverted. Automerge can do the same (`changeAt`). Yjs cannot.
3. **It has the structured types that Board and Canvas need.** Loro has a movable list and a movable tree, with real move operations. Yjs and Automerge have neither.
4. **History is built in.** It offers `checkout`, `fork_at`, `diff(a, b)`, `revert_to`, and shallow snapshots. That covers version history and trash without a second system.
5. **It was the fastest engine in the shared benchmark.** Loro led crdt-benchmarks' real-world trace (B4 and B4×100). The published numbers use old versions, so re-measure.

Where Loro is weaker: Yjs has a larger ecosystem, and its Cloudflare server is ready-made (`y-partyserver`). Loro's protocol needs a small Durable Object adapter that we write ourselves. `loro-codemirror` has been quiet since October 2025.

**The Markdown decision this forces (Inference):** store each Markdown File as a *plain-text* CRDT of the Markdown source (`LoroText`). Do not store it as a rich-text or ProseMirror tree. That is the only model where serialising back to a File is just `toString()`, byte for byte. It is also the only way to honour the map's rule of "lossless round-trip; frontmatter, HTML, footnotes untouched", and it is the case `update()` is built for. Either way, the WYSIWYG editor (no raw mode) has to bind to Markdown *source*: a CodeMirror 6 live-preview editor, or a ProseMirror layer that maps to source ranges. That belongs to the editor ticket.

---

## 1. Comparison

| Criterion | **Loro** | **Yjs / yrs** | **Automerge 3** |
|---|---|---|---|
| Core / languages | Rust core; JS through WASM; Swift. An experimental pure-TS port, `loro.js`, also exists. | JS (`yjs`), plus the Rust port `yrs` with `ywasm` and other bindings | Rust core; JS through WASM |
| Latest release | `loro-crdt` 1.21.2 (2026-12-19) | `yjs` 13.6.33 (2026-09); **v14.0.0-rc.31** (2026-12-14); `ywasm` 0.28.2 (2026-11-19) | `@automerge/automerge` 3.6.0 (2026-12-18) |
| WASM size | 2.46 MB | 1.0 MB (`ywasm`). `yjs` is pure JS and has no WASM. | 4.72 MB, with a dedicated `workerd` build |
| Text CRDT | Fugue | YATA | RGA-style, with a grapheme-aware Myers diff |
| Rich text | Peritext-style marks with style anchors and configurable expand behaviour | Y.Text formatting attributes and Y.XmlFragment | Marks plus block markers (`splitBlock` and others) |
| Structured types | LWW Map, List, **Movable List**, **Movable Tree**, Counter | Map, Array, XML. **No move op.** A third-party `yjs-orderedtree` adds one. | Map, List, Counter. **No move op.** |
| Whole-string → ops | **`update` (Myers, `timeout_ms`), `updateByLine`** | None in Yjs. lib0 has `simpleDiffString` (one prefix/suffix splice) and an experimental patience diff. | **`updateText`** (Myers); `updateSpans` for blocks; `update_object` (Rust) for nested values |
| Edit at a past version | **`fork_at`, or `checkout` + `set_detached_editing`** | No | **`changeAt(doc, heads, fn)`** |
| History / time travel | **`checkout`, `fork_at`, `diff`, `revert_to`, shallow snapshots** | Snapshots need `doc.gc = false`. v14 adds attribution and diff-attribution managers (RC). | Full history is always kept. `view(heads)`, `diff`, `getHistory`. |
| CodeMirror 6 | `loro-codemirror` 0.3.3 (2025-10) | `y-codemirror.next` 0.3.6 (2026-08) | `@automerge/automerge-codemirror` 0.4.0 (2026-12) |
| ProseMirror / Tiptap | `loro-prosemirror` 0.4.4 (2026-08): sync, undo, cursors | `y-prosemirror` 1.3.7, plus the Tiptap Collaboration ecosystem | `@automerge/prosemirror` 0.3.0 (2026-12) |
| Cloudflare DO server | None ready-made. The Loro Protocol and `loro-websocket` (Node SimpleServer, Rust skeleton) are adaptable. | **`y-partyserver`** (cloudflare/partykit), `y-durableobjects` | No DO server. The WASM ships a `workerd` build, and automerge-repo has a `/slim` entry for Workers. |
| GitHub stars (2026-12-21) | 6.4k | 23.2k (yjs), 2.2k (y-crdt) | 6.8k |

Sources: release and npm data from `gh api repos/*/releases` and `npm view` (2026-12-21). WASM sizes from `npm pack --dry-run`. [Loro README](https://github.com/loro-dev/loro), [Yjs README](https://github.com/yjs/yjs), [Automerge rich text](https://automerge.org/docs/reference/documents/rich-text/), [Automerge 3.0 post](https://automerge.org/blog/automerge-3/), [cloudflare/partykit y-partyserver](https://github.com/cloudflare/partykit/tree/main/packages/y-partyserver), [napolab/y-durableobjects](https://github.com/napolab/y-durableobjects), [loro-dev/protocol](https://github.com/loro-dev/protocol).

### Other contenders, and why not

- **Diamond Types / Eg-walker.** Eg-walker (Gentle & Kleppmann, EuroSys 2025) claims about 10× less steady-state memory than CRDTs and orders-of-magnitude faster loading ([arXiv:2409.14252](https://arxiv.org/abs/2409.14252)). But [Diamond Types](https://github.com/josephg/diamond-types) "only supports plain text editing". Its README also says the cargo package is "quite out of date", and `diamond-types-web` was last published in 2023. That rules it out for Board and Canvas. Loro's README credits the Eg-walker work, so we get much of the benefit through Loro.
- **json-joy** (v18.30, 2026-09) has a JSON CRDT and Peritext-style rich text. It is essentially one maintainer, and it has no Cloudflare or editor ecosystem comparable to the big three. Not pursued.

## 2. Performance and memory

[dmonad/crdt-benchmarks](https://github.com/dmonad/crdt-benchmarks) is maintained by the Yjs author. Its current table covers **yjs 13.6.11, ywasm 0.9.3, loro 0.10.1 and automerge 2.1.10**. All four versions are now old. The test machine was an i5-8400 running Node 20.5.

| B4: a real editing trace (~260k ops) | time | encode | docSize | parse |
|---|---|---|---|---|
| yjs | 5,714 ms | 11 ms | 159,929 B | 39 ms |
| ywasm | 28,675 ms | 3 ms | 159,929 B | 16 ms |
| **loro** | **3,089 ms** | 77 ms | 258,228 B | **13 ms** |
| automerge 2.1 | 14,326 ms | 185 ms | **129,116 B** | 1,805 ms |

| B4×100 (≈ a 100× larger doc) | time | encode | docSize | parse |
|---|---|---|---|---|
| yjs | 608,908 ms | 365 ms | 15.99 MB | 2,622 ms |
| ywasm | 2,829,633 ms | 186 ms | 15.99 MB | 1,328 ms |
| **loro** | **309,689 ms** | 14,429 ms | 25.8 MB | **1,304 ms** |
| automerge 2.1 | skipped | | | |

Caveats:

- `memUsed` is a JS heap delta, and it **does not measure WASM memory**. The 0 B figures for Loro and ywasm are therefore meaningless.
- Automerge had to run B4 in one transaction because it was "running out of memory".
- **Automerge 3 (July 2025) changed the picture.** It cut memory "by over 10x". Pasting Moby Dick used to take about 700 MB and now takes about 1.3 MB. A document that had not loaded after 17 hours now loads in 9 s ([Automerge 3.0](https://automerge.org/blog/automerge-3/)). The benchmark table predates this release.
- In B4, ywasm (Rust through WASM) is about 5× *slower* than pure-JS Yjs. Rust/WASM does not win automatically; the JS↔WASM boundary costs something.

**Inference:** relative to Plainspace's size, all three are fast enough. Even a long Markdown File is far smaller than B4×100. What matters is **load/parse time** (opening a File, waking a DO) and **memory** (the DO isolate is capped at 128 MB including WASM, per [Workers limits](https://developers.cloudflare.com/workers/platform/limits/)). On those two, Loro is best on parse and Automerge 3 is best on memory. Before locking in, re-run crdt-benchmarks with current versions, plus a Plainspace-shaped trace: a 5k-line Markdown File and a 2k-card Board. That is a prototype ticket.

Loro has a configurable WASM memory budget (`maxWasmLinearBytes`, soft backoff, `tryCommit` rollback). It exists to keep large inserts from trapping the WASM heap, which helps inside a 128 MB DO ([loro `context/memory-budget.md`](https://github.com/loro-dev/loro/blob/main/context/memory-budget.md)).

## 3. Agent whole-file writes → CRDT ops

An MCP agent sends a complete new File, and the engine has to turn that into minimal edits.

**Loro.** `LoroText::update(&self, text, UpdateOptions)` "will calculate the minimal difference and apply it to the current text. It uses Myers' diff algorithm". The doc comment adds that it "could take a long time for large texts (e.g. > 50_000 characters). In that case, you should use `updateByLine` instead". `UpdateOptions { timeout_ms: Option<f64>, use_refined_diff: bool }` returns `UpdateTimeoutError::Timeout` when the timeout passes. `update_by_line` is "line-based, which will be more efficient but less precise." Source: [`crates/loro/src/lib.rs`](https://github.com/loro-dev/loro/blob/main/crates/loro/src/lib.rs) and [`crates/loro-internal/src/diff/diff_impl.rs`](https://github.com/loro-dev/loro/blob/main/crates/loro-internal/src/diff/diff_impl.rs).

**Automerge.** `updateText(doc, path, newValue)` "will calculate a diff between the current value and the new value and then convert that diff into calls to splice". The diff is Myers, adapted from `similar`, and it is grapheme-aware (`rust/automerge/src/text_diff/myers.rs`). The docs warn that a large change "will not merge well with concurrent changes" ([text docs](https://automerge.org/docs/reference/documents/text/), [`transactable.rs`](https://github.com/automerge/automerge/blob/main/rust/automerge/src/transaction/transactable.rs)). `updateSpans` diffs block structure, but it "does not yet update the formatting spans" ([rich text docs](https://automerge.org/docs/reference/documents/rich-text/)).

**Yjs.** Yjs has no whole-string update. Its helper library lib0 offers `simpleDiffString(a, b)`, a single prefix/suffix splice that is "highly efficient, but not very sophisticated". It also has an experimental patience diff (`src/diff/patience.js`, "This API will likely change") ([dmonad/lib0](https://github.com/dmonad/lib0/blob/main/src/diff.js)). A single splice turns "agent fixed a typo on line 10 and another on line 900" into one delete and reinsert of 890 lines. That destroys concurrent human edits inside the span. We would have to bring our own diff library (for example `diff-match-patch`) and translate its output into `Y.Text` inserts and deletes. That is doable, but it is ours to own.

### Diff against the base, not the head (Inference; the APIs cited are real)

If the agent read version V, the server must not diff its write against the *current* state. Humans may have edited since V, and that diff would silently revert their work. The correct shape is a three-way merge that the CRDT does for free:

1. The MCP `read` returns the File plus a version token: Loro frontiers or Automerge heads.
2. The MCP `write(text, baseVersion)` handler takes the doc **at `baseVersion`** and diffs the agent's text against that. It applies the resulting ops there and merges them into head.
   - **Loro:** `fork_at(&frontiers)`, then `text.update(new)`, then export updates and `import` them into the live doc. Alternatively, use `checkout(frontiers)` with `set_detached_editing(true)`.
   - **Automerge:** `changeAt(doc, heads, d => updateText(d, path, new))`. Its doc comment describes exactly this reconciliation workflow ([`implementation.ts`](https://github.com/automerge/automerge/blob/main/javascript/src/implementation.ts)).
   - **Yjs:** there is no native way to edit at a past state. The only option is to diff against head, which is lossy when writes race.
3. If no base is given (a blind overwrite), fall back to diffing against head, and record the write as an agent change in history.

This is the single strongest argument against Yjs for an agent-first product.

## 4. Serialising back to a plain-text File

| File kind | Recommended CRDT shape | Serialise | Agent write path |
|---|---|---|---|
| **Markdown** | One `LoroText` holding the Markdown source | `text.toString()`: exact bytes, nothing to normalise | `update` / `updateByLine` against base |
| **Board** | Lists, cards and fields in a `LoroMovableList`/`LoroMap`, with each card body a `LoroText` | A deterministic serialiser into the Board plain-text format | Parse the File, reconcile keyed by **stable item IDs in the format**, then emit move/insert/delete ops plus `update()` on changed bodies |
| **Canvas** | Nodes in a `LoroMap` keyed by ID (or a `LoroTree` for grouping), with geometry as LWW fields and text as `LoroText` | A deterministic serialiser into the Canvas format | Same keyed reconcile |

Facts behind this table: `toJSON()` and `toString()` return plain text; `toDelta()` preserves marks ([loro `skills/loro/references/richtext-and-editors.md`](https://github.com/loro-dev/loro/blob/main/skills/loro/references/richtext-and-editors.md)). Loro supports movable list and tree ([README](https://github.com/loro-dev/loro)). Automerge reads text back as a plain JS `string` ([text docs](https://automerge.org/docs/reference/documents/text/)).

**Inference (design constraints for the Board/Canvas format tickets):**

- **Why not store Board and Canvas as plain text too?** It is simpler, and it serialises trivially. But two concurrent structural edits can produce a syntactically broken File: for example, two people moving the same card, or one person deleting a list while another adds a card to it. A structured CRDT keeps the File valid under any merge. The serialiser is the only place that knows the syntax.
- **The formats must carry a stable ID per item** (card, list, node, edge). Without IDs, reconciling an agent's rewrite is guesswork: a moved card looks like a delete plus an insert, and concurrent edits to that card are lost. With IDs, reconciliation is an exact keyed diff.
- **Serialisation must be deterministic and canonical.** It needs a stable key order and fixed formatting, so that re-serialising an unchanged doc yields identical bytes. Otherwise every save looks like a change, which breaks history, search indexing and agent diffs.
- **Markdown should not use a rich-text CRDT as its canonical store.** Yjs XmlFragment, `loro-prosemirror` and Automerge marks/blocks all store a parsed tree. Markdown → tree → Markdown normalises the source: `*` becomes `_`, list markers change, whitespace shifts, unknown HTML gets reshaped. That violates the lossless requirement on the map, and it turns an agent write into a lossy parse-then-tree-diff instead of a byte diff.

## 5. Offline merge and history

- All three engines merge arbitrary offline divergence; that is what a CRDT is for. Eg-walker-style engines (Loro, Diamond Types) also keep merges of long-diverged branches fast ([Eg-walker paper](https://arxiv.org/abs/2409.14252)).
- **Loro:** `checkout(frontiers)` time-travels, and leaves the doc detached and read-only unless detached editing is on. `fork_at` creates a doc that "will only contain the history before the specified frontiers". `diff(a, b)` and `apply_diff` compute and apply changes between versions. `revert_to(version)` restores a version as a new change. Shallow snapshots work "like Git shallow clone" for trimming old history ([`crates/loro/src/lib.rs`](https://github.com/loro-dev/loro/blob/main/crates/loro/src/lib.rs), [README](https://github.com/loro-dev/loro)). This maps directly onto "version history + trash are the safety net" for agent writes.
- **Automerge:** it keeps full history by design. `view(doc, heads)` and `diff(before, after)` cover browsing and restore ([Automerge 3](https://automerge.org/blog/automerge-3/)).
- **Yjs:** history requires `doc.gc = false` ("in order to disable gc and be able to restore old content"), and it is snapshot-based ([Yjs README](https://github.com/yjs/yjs)). v14 adds attribution and "blame", but v14 is still a release candidate after more than a year of RCs (v14.0.0-19 shipped 2025-12-17; rc.31 shipped 2026-12-14).

## 6. Server side on Cloudflare Durable Objects

Constraints (from [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) and [DO limits](https://developers.cloudflare.com/durable-objects/platform/limits/)):

- 128 MB memory per isolate, WASM included.
- A 64 MiB uncompressed bundle.
- SQLite-backed DO storage of 10 GB per object, with keys plus values capped at 8 MB per row.
- Incoming WebSocket messages up to 32 MiB.
- 30 s of CPU per message by default, configurable to 5 min.
- Hibernation resets in-memory state, so a doc must reload from storage on wake.

- **Loro:** its 2.46 MB WASM fits easily. The [Loro Protocol](https://github.com/loro-dev/protocol) multiplexes rooms over one WebSocket and caps messages at 256 KiB, fragmenting larger updates. It defines magic bytes for Loro docs, Loro ephemeral state (cursors) and also Yjs/Yjs-Awareness. Its optional E2EE (`%ELO`) means the server "never decrypts". The reference servers are a Node `SimpleServer` (with `onLoadDocument`/`onSaveDocument` hooks) and the Rust `loro-websocket-server` 0.1.0 skeleton. **No Durable Object adapter exists; we write one.** The pattern: load the snapshot from DO SQLite in the constructor, apply updates, append update blobs to SQLite, and compact periodically into a snapshot. Snapshots must be chunked across rows because of the 8 MB row limit.
- **Yjs:** [`y-partyserver`](https://github.com/cloudflare/partykit/tree/main/packages/y-partyserver) is maintained under the Cloudflare org. It provides `onLoad`/`onSave` with debounce settings, and its default keeps the doc only "as long as at least one client is connected". [`y-durableobjects`](https://github.com/napolab/y-durableobjects) is an alternative. This is the most turnkey option.
- **Automerge:** the WASM package ships a `workerd` target, and the Automerge docs list Cloudflare Workers as supported, with `/slim` entry points plus `initializeWasm` ([library initialization](https://automerge.org/docs/reference/library-initialization/)). No DO sync server exists. automerge-repo would need a custom network and storage adapter.

**Inference:** whichever engine we pick, run the **same Rust core on the client (WASM), in the DO (WASM) and in the MCP handler**. One implementation of parse, serialise and diff then exists everywhere. Loro and Automerge give us that for free. With Yjs we would mix `yjs` and `yrs`, which are byte-compatible but separate implementations.

## 7. Maturity and maintenance (as of 2026-12-21)

- **Yjs** is the most adopted, with the largest editor and provider ecosystem. Day-to-day work is on v14 RCs, while the stable line (13.6.x) receives fixes.
- **Loro** is 1.x and releases very actively; 1.21.2 came out two days ago. Its bindings are first-party (ProseMirror, CodeMirror, protocol), but `loro-codemirror` has not had a release since 2025-10. The team is smaller than Yjs's.
- **Automerge** is backed by Ink & Switch and releases actively (3.6.0 came out three days ago). Its first-party ProseMirror and CodeMirror bindings were both updated this month.

## 8. Risks and what to verify next

1. **Re-benchmark with current versions** (Loro 1.21, Automerge 3.6, Yjs 13.6/14) on Plainspace-shaped traces. Measure load time, memory inside a real DO, and `update()` latency on a 5k-line File rewritten by an agent.
2. **Prototype the Markdown editor on `LoroText`** (CodeMirror 6 + `loro-codemirror`, with live-preview decorations) to confirm that "WYSIWYG without raw mode" is achievable over source text. If it is not, the Markdown storage model must be reopened.
3. **The Loro DO adapter** is our code: protocol, persistence, compaction and hibernation reload.
4. **Fallback plan:** if Loro disappoints, choose Automerge 3 over Yjs for an agent-first product. It has `updateText` plus `changeAt`, which give the base-version diff. Choose Yjs only if editor and ecosystem maturity outweighs agent-write correctness.
