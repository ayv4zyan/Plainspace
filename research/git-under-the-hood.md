# Could a Space be a Git repository under the hood?

Research for [#5](https://github.com/ayv4zyan/Plainspace/issues/5), part of the [v1 spec map (#1)](https://github.com/ayv4zyan/Plainspace/issues/1). Researched 2026-12-21.

## Verdict

**You could build it, but it isn't a good idea. Don't make Git the storage or history engine of a Space.** History should come from the sync engine itself: per-File CRDT history plus periodic snapshots, with binaries kept as content-addressed blobs in R2. That design already borrows Git's best idea (immutable, content-addressed snapshots). Keep Git as an **optional one-way export or mirror** to add later (for example "push this Space to a Git remote", or an Artifacts mirror agents can `git clone`). It should not be the system of record.

Why, in short:

1. **Git can't be where live co-editing happens.** Merges have to come from the CRDT. Git could only sit *downstream* as a snapshot layer, which means a second history beside the CRDT's own, plus a translation step between them.
2. **The 500 MB PDFs need an LFS-style pointer scheme anyway.** Every Git option on Cloudflare caps file size far below 500 MB. Once binaries live outside Git as hash pointers into R2, Git is only versioning small text Files, and the CRDT already versions those more precisely.
3. **Git's shape doesn't fit the product.** Git snapshots the whole repo and merges line by line. Plainspace's safety net is *per-File* history + trash, and its merges are character-level CRDT merges. Git's merge machinery would never run, and per-File history would mean walking commits with path filters.
4. **The tools are immature in exactly the places we'd depend on them.** Browser Git is fragile on mobile. gitoxide has no clear wasm story. Cloudflare's Git-on-Workers product (Artifacts) is in beta and has hard limits below the Space scale targets.

## Findings

### Git engines in the browser and on Workers

- **isomorphic-git** (pure JS). It can read and write repos and fetch and push to remotes ([README](https://github.com/isomorphic-git/isomorphic-git)). The original author has left, and the project is "still maintained by two volunteers" whose stated goal is that "they just don't want the project to die" ([README](https://github.com/isomorphic-git/isomorphic-git)). In the browser it needs an emulated `fs` (LightningFS or BrowserFS over IndexedDB), and the docs warn you may "hit a storage limit or performance bottleneck in the IndexedDB backend" ([fs docs](https://isomorphic-git.org/docs/en/fs)). Its merge "will fail if multiple candidate merge bases are found", "doesn't yet implement the recursive merge strategy", and throws `MergeNotSupportedError` on conflict by default ([merge docs](https://isomorphic-git.org/docs/en/merge)). Browser clones from GitHub, GitLab or Bitbucket need a CORS proxy ([README](https://github.com/isomorphic-git/isomorphic-git)).
- **Real-world evidence: Obsidian Git**, which uses isomorphic-git on mobile. Its README says: "The Git implementation on mobile is very unstable!" It lists "Limited repo size, because of memory restrictions", and warns Obsidian may "crash on clone/pull" or "run indefinitely" because "the underlying git implementation on mobile ... is not efficient" ([obsidian-git README](https://github.com/Vinzent03/obsidian-git)). This is the closest prior art to "a notes app that is secretly Git", and it ships with mobile labelled experimental.
- **wasm-git** (libgit2 1.9.x compiled with Emscripten). It works in the browser with MEMFS, IDBFS or OPFS backends. The OPFS builds have to run in a Web Worker, are about 0.8–1.5 MB of wasm, and the pthreads variant needs cross-origin isolation. Its `lg2` CLI "covers a subset of git's commands and options", and "HTTP authentication and redirects are not supported yet" in the WASI build ([wasm-git README](https://github.com/petersalomonsen/wasm-git)).
- **gitoxide** (Rust). Commit creation and three-way blob merge exist. `push` and `merge` are still listed among workflows that "still need plumbing across crates". LFS is only a stated goal ([crate-status.md](https://github.com/GitoxideLabs/gitoxide/blob/main/crate-status.md)). wasm support is coming crate by crate: `gix-pack` has a wasm feature toggle, and recent releases of `gix-path`, `gix-index` and `gix-fs` add `wasm32-wasip2` ([gix-path v0.11.3 release](https://newreleases.io/project/github/GitoxideLabs/gitoxide/release/gix-path-v0.11.3), [PR #1545](https://github.com/GitoxideLabs/gitoxide/pull/1545)). I found no first-party statement that the full `gix` crate builds for browser wasm.

### Git on Cloudflare: Artifacts

Cloudflare now runs a hosted Git product on Workers. **Artifacts** is "a versioned file system that speaks Git" ([launch blog](https://blog.cloudflare.com/artifacts-git-for-agents-beta/)):

- Each repo is a Durable Object. Objects live in the DO's SQLite database, and large objects are chunked across rows because of the 2 MB row limit. R2 holds snapshots. The Git engine is about 100 KB of Zig compiled to wasm. It supports protocol v1/v2, shallow clones and incremental fetch. LFS is named only as an extensibility target ([blog](https://blog.cloudflare.com/artifacts-git-for-agents-beta/)).
- Workers binding: `create`, `import`, `fork`, and reads (`listRefs`, `readTree`). Writes still require a Git push: "pushing commits still requires the Artifacts Git remote" ([docs llms-full](https://developers.cloudflare.com/artifacts/llms-full.txt)).
- **Limits** ([platform limits](https://developers.cloudflare.com/artifacts/platform/limits/)): **32 MiB per file**, 64 MiB per push, 50,000 objects per push, **1 GB per repo** on Paid for repos created on or after 2026-09-29 (10 GB for older repos).
- Status: launched as a private beta in April 2026, with a public beta targeted for May 2026. Pricing is $0.50/GB-month plus $0.15 per 1,000 operations, and "may change" ([blog](https://blog.cloudflare.com/artifacts-git-for-agents-beta/)).

Against Plainspace's targets (~10 GB per Space, PDFs up to ~500 MB), Artifacts can't hold a Space whole. Binaries would have to live in R2 behind pointers no matter what. Rolling our own Git on R2 runs into the same wall: a Worker isolate gets 128 MB of memory including wasm ([Workers limits](https://developers.cloudflare.com/workers/platform/limits/)). Hashing, zlib-compressing and delta-packing a 500 MB blob as a Git object would need streaming plumbing that no Git engine above provides.

### Large binaries: LFS-like pointers

Git LFS replaces each large file with a pointer under 1024 bytes (`version`, `oid sha256:…`, `size`) and keeps the bytes in a separate content-addressed store that is uploaded on push ([LFS spec](https://github.com/git-lfs/git-lfs/blob/main/docs/spec.md)). For Plainspace, "LFS on R2" comes down to *R2 objects keyed by SHA-256, referenced from metadata*. We would build exactly that without Git. Git adds nothing for binaries except a commit graph over pointer files.

### Git versus keystroke-level co-editing

- Ink & Switch: "Git has no capability for real-time, fine-grained collaboration", and non-text formats "are treated as binary blobs that cannot meaningfully be edited or merged" ([Local-first software](https://www.inkandswitch.com/essay/local-first/)).
- Upwelling (Ink & Switch): "Git supports asynchronous collaboration only" and "cannot compare or merge files from WYSIWYG editors". They built a new model that "unifies real-time and asynchronous collaboration" (layers and drafts on a CRDT), not one layered on Git ([Upwelling](https://www.inkandswitch.com/upwelling/)).
- Patchwork (Ink & Switch): version control is built *on the CRDT itself*. "Automerge never deletes anything. It stores every change made to a document with efficient compression." It "can compute an exact difference between two points in history", with no heuristics because "the full edit history is tracked". Branch and merge come from the CRDT algorithm ([Patchwork notebook](https://www.inkandswitch.com/patchwork/notebook/2024-version-control/), [entry 08](https://www.inkandswitch.com/patchwork/notebook/2024-version-control/08/)). Yjs supports the same pattern through `doc.gc = false` "to be able to restore old content" ([Y.Doc docs](https://docs.yjs.dev/api/y.doc)).

The only workable hybrid is **CRDT on top, Git underneath as a snapshot layer**: every N seconds or on idle, serialize each changed File to text and commit. That has costs:
- Two histories that can disagree. Restoring a Git snapshot means writing a new CRDT op that replaces the content. It is not a native revert.
- Snapshot-level diffs. Git's line diff of serialized Markdown, Board or Canvas text is coarser than the CRDT's exact per-character diff.
- Commits on every Space-wide snapshot. Per-File history ("versions of this File") becomes `git log -- path`, a commit walk. A per-File version table answers it with one indexed query.
- Offline merge still happens in the CRDT. Git's merge would only ever fast-forward over CRDT-resolved content.

### Prior art beyond Git

- **Jujutsu.** Its lock-free *operation log* records every repo mutation as a content-addressed operation. Concurrent operations are merged three-way, and conflicts are stored as first-class data rather than blocking. Repos synced by Dropbox or rsync lose no commits ([concurrency docs](https://docs.jj-vcs.dev/latest/technical/concurrency/)). This is worth copying as an idea: a **Space-level operation log** (who or which agent did what, undo of a whole agent action) sitting above per-File history. Even jj notes that on the Git backend "repository corruption is possible because the backend is not entirely lock-free" ([same](https://docs.jj-vcs.dev/latest/technical/concurrency/)).
- **Pijul.** It is change-based: changes commute, merges are associative, and conflicts are first-class ("no information ever gets lost") ([Why Pijul](https://pijul.org/manual/why_pijul.html)). It is conceptually closer to CRDTs than Git is, but its docs make no browser/wasm or large-file claims, so it isn't a practical engine here.

## Trade-off: Git under the hood versus sync-engine-native history + snapshots

| | Git as Space backend | Sync-engine-native history + snapshots |
|---|---|---|
| Live co-editing | Can't host it; CRDT needed on top anyway | Native: history is the CRDT op log |
| Offline merge | Done by the CRDT; Git merge unused | Done by the CRDT |
| Per-File history / restore | `git log -- path` walk; restore = new CRDT op | Indexed per-File versions; exact diffs; native revert |
| 500 MB PDFs | Needs LFS-style pointers to R2 anyway | Content-addressed R2 blobs (same thing, minus Git) |
| Cloudflare fit | Artifacts: beta, 32 MiB/file, 1 GB/repo; or build Git-on-R2 ourselves within 128 MB isolates | DO SQLite + R2, already the planned stack |
| Client weight | 0.8–1.5 MB wasm (libgit2) or isomorphic-git; fragile on mobile | Only the sync/CRDT library we ship anyway |
| Interop / export | `git clone` for free | Needs an export or mirror adapter |
| Agent access | Agents could `git clone`, but the map says agents use MCP only | MCP (as decided) |
| Moving parts | Two histories plus a translator | One history |

What Git really gives you is **interop** (clone, standard tooling). That fits better as a one-way **export or mirror** (a later "Export & backup" concern on the map): project each Space's snapshot timeline into commits and push it to Artifacts, GitHub or a zip. You get the benefit without Git sitting on the hot path or constraining sync.

## Recommendation for the spec

- **System of record:** sync-engine-native per-File history (CRDT update log with periodic compacted snapshots, stored per Space in DO SQLite with snapshots in R2) plus trash. Binaries stay immutable R2 objects keyed by SHA-256. Replacing a binary creates a new version pointing at a new blob.
- **Borrow Git's ideas, not Git:** content addressing, immutable snapshots, and a jj-style Space operation log to audit and undo agent actions.
- **Git as an optional adapter later:** a one-way mirror or export of a Space's snapshot history to a Git remote (Cloudflare Artifacts is a natural target once it leaves beta and if its limits fit text-only mirrors). Not in the v1 core.
- **Unblocks:** [#13](https://github.com/ayv4zyan/Plainspace/issues/13) (how history is stored and shown) can drop the "Git under the hood" option and design on sync-engine history + snapshots.

## Open questions

- Artifacts limits and pricing are beta values and may change. Revisit if a Git mirror becomes a v1 feature.
- CRDT history growth for long-lived, heavily edited Files (compaction and snapshot policy) belongs with the sync-engine choice, not this ticket.
