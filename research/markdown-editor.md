# Which Markdown editor round-trips losslessly with live co-editing?

Research for [#9](https://github.com/ayv4zyan/Plainspace/issues/9). It feeds [#19](https://github.com/ayv4zyan/Plainspace/issues/19), which picks the editor. Researched 2026-12-21 against package versions current that day.

## Answer

**Use CodeMirror 6 with a custom live-preview layer (Obsidian's approach), bound to a plain-text CRDT (`Y.Text` via `y-codemirror.next`, or the Loro or Automerge CodeMirror bindings).**

Only this design is byte-for-byte lossless *by construction*. The Markdown text is both the editor document and the CRDT value, so nothing is ever re-serialized. Edits change only the bytes they touch, and an agent's MCP write becomes a text diff on the same shared string.

Every ProseMirror- or Lexical-family editor (Milkdown, Tiptap, BlockNote, Lexical, raw prosemirror-markdown) keeps a tree. It parses Markdown into the tree and serializes the tree back out, and its CRDT binding syncs the *tree*, not the Markdown. Formatting the tree cannot hold (`-` vs `*`, setext headings, reference definitions, table padding, raw HTML, unusual syntax) gets normalized away. The only serious exception is Milkdown's new `preserveSource` mode (December 2026). It reuses the original text of unedited top-level blocks, which is a large improvement, but it is per-editor memory that the collaborative state does not share, and an edited block is still normalized.

CodeMirror 6 also wins on the other two constraints. It renders only the viewport, so long documents stay fast, where ProseMirror renders the whole DOM. On phones it uses native selection and editing.

The cost is engineering. A Notion/Obsidian-quality live preview (hidden syntax, rendered tables, footnotes, embeds) has to be built as CodeMirror decorations and widgets. The brief says effort is not the constraint, so this is the right trade.

## Why the architecture decides fidelity

Two families exist, and the binding type tells you which family an editor is in.

| | Source-of-truth = Markdown text | Source-of-truth = document tree |
|---|---|---|
| Editors | CodeMirror 6 + live-preview decorations (Obsidian, SilverBullet) | ProseMirror, prosemirror-markdown, Milkdown, Tiptap, BlockNote, Lexical |
| CRDT binds to | a text type: `Y.Text`, Automerge string, Loro text | a tree: `Y.XmlFragment`, Automerge rich-text blocks/marks, Loro map/list tree, Lexical's Yjs XML text |
| Load / save | none; the document *is* the file | parse Markdown → tree; serialize tree → Markdown |
| Byte fidelity | exact, including syntax the editor doesn't understand | limited to what the schema plus serializer can represent |
| Agent writes Markdown via MCP | text diff → CRDT text ops; merges with concurrent typing character by character | parse → tree → diff the tree into the CRDT; anything the parser drops is lost; concurrent merges happen at tree level |

Sources: CodeMirror treats the document as a flat string, stored in a tree so updates anywhere are cheap, and its changes are text-range replacements ([CodeMirror guide, Data Model / Document Changes](https://codemirror.net/docs/guide/)). `y-codemirror.next` "binds a Y.Text to a CodeMirror editor" ([README](https://github.com/yjs/y-codemirror.next)). Milkdown's collab service binds `doc.getXmlFragment('prosemirror')` (`@milkdown/plugin-collab` 7.26.1, `src/collab-service.ts`). Milkdown, Tiptap and BlockNote all sit on y-prosemirror ([y-prosemirror](https://github.com/yjs/y-prosemirror)). Lexical collaboration uses `@lexical/yjs`, or `@lexical/y` for Yjs 14 ([Lexical collaboration docs](https://lexical.dev/docs/collaboration/react)).

## Per-candidate assessment

### CodeMirror 6 live preview (Obsidian / SilverBullet approach): recommended

- **Byte-for-byte round trip: yes, exact.** Nothing is ever serialized. Unknown syntax, frontmatter, HTML, footnotes, CRLF, trailing whitespace and odd list markers all survive, because the editor only shows them differently and never rewrites them. The document is a flat string and changes are range replacements ([guide](https://codemirror.net/docs/guide/)).
- **WYSIWYG mechanism:** decorations. "Replace decorations hide part of the document or replace it with a given DOM node", widgets insert DOM, and marks style ranges ([guide, Decorating the Document](https://codemirror.net/docs/guide/)). `EditorView.atomicRanges` makes "cursor motion skip the ranges" (hidden syntax behaves as one unit). Decorations that change vertical layout (block widgets such as rendered tables, images and embeds) "must be provided directly", meaning from a state field rather than a viewport plugin ([decoration example](https://codemirror.net/examples/decoration/)).
- **Proven in production:** Obsidian's Live Preview became the default in 0.13.8 together with its opened-up CodeMirror 6 API ("To deeply integrate with CodeMirror 6, you will be required to write an Extension") ([changelog](https://obsidian.md/changelog/2021-12-09-desktop-v0.13.8/)). Live Preview works "by only displaying Markdown syntax around the cursor" ([Obsidian blog](https://obsidian.md/blog/live-preview-update)). SilverBullet, a Markdown PKM that works on phones and offline, depends on `@codemirror/lang-markdown` and even patches `@codemirror/view` at build time ([package.json](https://github.com/silverbulletmd/silverbullet/blob/main/package.json), [silverbullet.md](https://silverbullet.md/)).
- **Parser:** `@lezer/markdown` (1.8.3) builds compact syntax trees with document offsets and "consumes fragments of such trees for its incremental parsing". It ships GFM (Table, TaskList, Strikethrough, Autolink), Subscript, Superscript and Emoji ([README](https://github.com/lezer-parser/markdown/blob/main/README.md)). **It has no footnote extension.** Footnotes need a custom `MarkdownConfig` extension, which is small work. YAML frontmatter is covered by `yamlFrontmatter()` in `@codemirror/lang-yaml`. Wikilinks, callouts and similar syntax are custom extensions too.
- **Long documents:** "CodeMirror doesn't render the entire document, when that document is big" (viewport rendering, [guide](https://codemirror.net/docs/guide/)). The [million-line demo](https://codemirror.net/examples/million/) shows the parser capping its work to save battery. The homepage claims it "Remains responsive even on huge documents and long lines" ([codemirror.net](https://codemirror.net/)).
- **Mobile:** "Use the platform's native selection and editing features on phones" ([codemirror.net](https://codemirror.net/)). The DOM is `contentEditable` plus a mutation observer, so IME and composition stay native ([guide](https://codemirror.net/docs/guide/)).
- **CRDT bindings (text):** `y-codemirror.next` 0.3.6 (sync, awareness cursors, per-client undo; [repo](https://github.com/yjs/y-codemirror.next)). `@automerge/automerge-codemirror` 0.4.0 (needs automerge-repo 2.x/3.x; [repo](https://github.com/automerge/automerge-codemirror)). `loro-codemirror` 0.3.3 (sync, cursors via EphemeralStore, undo; [repo](https://github.com/loro-dev/loro-codemirror)). CodeMirror also has its own OT-style `@codemirror/collab` ([example](https://codemirror.net/examples/collab/)). All three CRDTs offer a plain-text binding, so this choice leaves [#4](https://github.com/ayv4zyan/Plainspace/issues/4) (sync engine) open.
- **Costs and risks:**
  - The whole WYSIWYG layer has to be built: rendered tables (likely widget + nested editor), images/embeds, footnote rendering, task checkboxes, a slash menu and a mobile toolbar.
  - The *default* Obsidian behaviour shows syntax near the cursor. That is "live preview", not a raw mode. To feel more Notion-like you can hide syntax more aggressively with atomic replace decorations, at the price of harder cursor semantics; decide this per construct in #19.
  - Block-level rich structures (drag handles, column layouts) are harder than in a tree editor.
- **Note:** CodeMirror's canonical repos moved from GitHub (now archived) to `code.haverbeke.berlin` (e.g. [lang-markdown](https://code.haverbeke.berlin/codemirror/lang-markdown)). The npm packages are unaffected.

### Milkdown (ProseMirror + remark): best tree-based option, still not lossless under co-editing

- **Byte-for-byte round trip: only partially.**
  - By default the serializer normalizes: "`- a` becomes `* a`, a table gets padded, a setext heading becomes an ATX heading, a reference link becomes an inline link" ([PR #2557](https://github.com/Milkdown/milkdown/pull/2557)).
  - Three stacked PRs merged 2026-12-01 and shipped by 7.26.1 (published 2026-12-20) add an opt-in `preserveSourceCtx` (`new Crepe({ preserveSource: true })`):
    - An unedited document comes back "byte for byte"; the tests cover list markers, tables, setext, reference links, footnotes, HTML, CRLF and BOM ([#2557](https://github.com/Milkdown/milkdown/pull/2557)).
    - On edit, "the serializer writes only the top-level blocks that changed. Every other block keeps the text it had in the source". Each result is re-parsed to verify it, with a fallback to full normalization ([#2558](https://github.com/Milkdown/milkdown/pull/2558)).
    - Lists keep their `-`/`*`/`+` and `.`/`)` markers ([#2560](https://github.com/Milkdown/milkdown/pull/2560)).
  - **Stated limits:** an *edited* block is still normalized: "Not in this pull request: keeping parts of a changed block, for example the other items of a list", and keeping a reference link or bare URL in an edited block ([#2558](https://github.com/Milkdown/milkdown/pull/2558)).
  - **Cost:** an edited 116 KB document takes about 566 ms per `getMarkdown()` in jsdom (serialize plus verify-parse) ([#2558](https://github.com/Milkdown/milkdown/pull/2558)).
- **Co-editing:** `@milkdown/plugin-collab` binds a `Y.XmlFragment` via y-prosemirror ([docs](https://milkdown.dev/docs/guide/collaborative-editing)). The source memory lives in each editor's ctx ("Each editor keeps its own sources in its ctx", [#2557](https://github.com/Milkdown/milkdown/pull/2557)). *Inference:* the source memory is not in the Yjs document, and the collab plugin has no reference to it. So a client that joins from the Y.Doc has no source to preserve, and the bytes would have to be kept by a server-side headless Milkdown that writes the file. That is workable but fragile, and every remote edit to a block still normalizes it.
- **Long documents and mobile:** inherits ProseMirror (see below).

### Tiptap (ProseMirror) + `@tiptap/markdown`: lossy

- **Byte-for-byte round trip: no.** The official extension "integrates MarkedJS as its parser" and is labelled Beta, "a early release and can be subject to change". Comments are not supported, and table cells take one child node ([Tiptap Markdown docs](https://tiptap.dev/docs/editor/markdown)). It makes no fidelity claim and does not mention frontmatter or footnotes. The serializer regenerates from the tree; even the README notes that "spaces at the start or end of formatted text move outside its delimiters" (`@tiptap/markdown` 3.35.3 README).
- **Co-editing:** y-prosemirror via `@tiptap/extension-collaboration` ([docs](https://tiptap.dev/docs/editor/extensions/functionality/collaboration)). The tree is the source of truth.

### prosemirror-markdown (raw ProseMirror): lossy

- **Byte-for-byte round trip: no.** It "uses markdown-it to tokenize a file, and then runs the custom rules it is given over the tokens". The default parser handles "unextended CommonMark, without inline HTML" ([README](https://github.com/ProseMirror/prosemirror-markdown)). The serializer hard-codes its output style: `bullet_list` writes `node.attrs.bullet || "*"`, em is `*`, strong is `**` (`src/to_markdown.ts`, v1.14.3). The schema has no HTML, frontmatter or footnote nodes. The repo moved to [code.haverbeke.berlin](https://code.haverbeke.berlin/prosemirror/prosemirror-markdown).

### Lexical + `@lexical/markdown`: lossy

- **Byte-for-byte round trip: no.** Import and export go through explicit transformers ("allowing application-specific subset of markdown"). Escaping is careful (literal `<`, `&` and brackets "export as typed"), but the docs promise no round trip and do not cover HTML, frontmatter or footnotes ([lexical-markdown](https://lexical.dev/docs/packages/lexical-markdown)).
- **Co-editing:** `@lexical/yjs` tree binding. Initial content must be bootstrapped on the server, or two clients initialising at once can cause "document corruption" ([collaboration docs](https://lexical.dev/docs/collaboration/react)). That is awkward when agents create Files directly.

### BlockNote (Tiptap/ProseMirror, block model): lossy by its own documentation

- **Byte-for-byte round trip: no; the API names say so.** Import: "The functions to import from Markdown are considered 'lossy'". BlockNote "ships a minimal Markdown parser", and supporting all of Markdown "is not a goal of BlockNote" ([import docs](https://www.blocknotejs.org/docs/features/import/markdown)). Export via `blocksToMarkdownLossy`: "children of blocks which aren't list items are un-nested and certain styles are removed". Its recommended lossless format is `JSON.stringify(editor.document)` ([export docs](https://www.blocknotejs.org/docs/features/export/markdown)), which rules it out for a Markdown-file-first product.

### CRDT ProseMirror bindings (for completeness)

- `y-prosemirror` 1.3.7 (Yjs 13, `Y.XmlFragment`). Its `main` branch targets Yjs 14 as `@y/prosemirror` and warns that JSON "will not store collaboration history steps" ([repo](https://github.com/yjs/y-prosemirror)).
- `@automerge/prosemirror` 0.3.0: "beta quality software", with a schema that must be "a very specific subset … mapped to the Automerge rich text schema" ([repo](https://github.com/automerge/automerge-prosemirror)).
- `loro-prosemirror` 0.4.4: no stability statement ([repo](https://github.com/loro-dev/loro-prosemirror)).
- None of them carries Markdown bytes.

## Fidelity scorecard

| Candidate | Unedited File | Edited File, untouched blocks | Edited block itself | Unknown syntax / HTML / frontmatter / footnotes | CRDT carries the Markdown? |
|---|---|---|---|---|---|
| **CodeMirror 6 live preview** | exact | exact | exact (only typed bytes change) | exact (rendering is optional) | **yes** (text CRDT) |
| Milkdown + `preserveSource` | exact (per editor) | exact (per editor, verified) | normalized | preserved if untouched; supported in the GFM preset | no (XmlFragment) |
| Milkdown default | normalized | normalized | normalized | partly | no |
| Tiptap + `@tiptap/markdown` | normalized | normalized | normalized | not documented | no |
| prosemirror-markdown | normalized | normalized | normalized | HTML dropped by default schema | no |
| Lexical + `@lexical/markdown` | normalized | normalized | normalized | transformer subset only | no |
| BlockNote | lossy (documented) | lossy | lossy | dropped or turned into text | no |

## Mobile and long documents

- **CodeMirror 6:** viewport rendering plus incremental, work-capped parsing ([guide](https://codemirror.net/docs/guide/), [million-line demo](https://codemirror.net/examples/million/)). Native mobile selection ([codemirror.net](https://codemirror.net/)). Block widgets add layout cost, but only for rendered blocks near the viewport if built carefully ([decoration example](https://codemirror.net/examples/decoration/)).
- **ProseMirror family (Milkdown, Tiptap, BlockNote):** Marijn Haverbeke: "ProseMirror doesn't do viewporting. It may be possible to implement something like that on top of it but I'm not aware of anybody who's doing that" ([forum](https://discuss.prosemirror.net/t/improving-performance-loading-on-scroll/4972)). The whole document is live DOM, which is a real cost on phones with long Files. Milkdown's preserve-source verification adds a full re-parse per save of an edited document ([#2558](https://github.com/Milkdown/milkdown/pull/2558)).
- **Lexical:** the docs found describe no viewport rendering (not verified further).
- *Not measured here:* actual frame times on mid-range Android or iOS Safari. That belongs in the prototype for #19 / [#10](https://github.com/ayv4zyan/Plainspace/issues/10).

## Recommendation for #19

1. Editor core: **CodeMirror 6 + `@codemirror/lang-markdown` (Lezer GFM) + `yamlFrontmatter`**, plus custom Lezer extensions for footnotes and any Plainspace syntax (e.g. links to other Files).
2. WYSIWYG: an Obsidian-style live-preview extension set, with decisions per construct on how aggressively syntax hides at the cursor. Rendered tables, images and embeds come from block widgets provided by a state field, with atomic ranges.
3. Sync: a text CRDT binding; `y-codemirror.next`, `loro-codemirror` and `automerge-codemirror` all exist, so #4 decides. The stored Markdown File is exactly the CRDT's text.
4. Agent writes over MCP: diff the old text against the new text and apply the result as CRDT text ops, so live editors see a minimal, mergeable change.
5. Prototype before committing: a 5–10k-line File on a mid-range Android phone and on iOS Safari (typing latency, scroll, IME), two-client co-editing, and an agent rewrite landing mid-typing.

Fallback, only if the live-preview build-out proves too poor on mobile: Milkdown with `preserveSource`, accepting normalization of edited blocks and keeping a server-side headless instance as the File writer. This breaks the "byte-for-byte" requirement for co-edited blocks.
