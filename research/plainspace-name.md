# Is the name "Plainspace" available?

Research for [#2](https://github.com/ayv4zyan/Plainspace/issues/2), under map [#1](https://github.com/ayv4zyan/Plainspace/issues/1). All checks were run on **2026-12-21**. Registries change, so re-check anything here before buying or filing.

## Answer

**Reconsider the name.** No registered trademark for "PLAINSPACE" shows up in the USPTO index, and some domains are still unregistered. The real problem is that **an active, open-source product called Plainspace already exists in the same category.** It is a shared, live-syncing PWA organised around "Spaces", it is hosted at `plainspace.org`, it was launched in 2026, and it already uses the `@plainspace/*` package names. A second, smaller project uses "Plainspace" for an *agent-first, plain-Markdown knowledge folder* format, which is almost exactly how our product is positioned. Adding a qualifier (for example "Plainspace Files") would not remove the confusion, because both conflicts sit right next to our product: collaborative Spaces, and agent-first plain-text files.

If the owner still wants the name, it can only be used as a private codename or for the owner's own instance. Before any public launch, get a professional clearance search (USPTO + EUIPO/WIPO, plus common-law use).

## Existing products using the name

| Who | What | Evidence | Conflict level |
|---|---|---|---|
| **Super Productivity Org** (`super-productivity/plainspace`) | "A small shared workspace for tasks, notes, polls, and planning — self-hostable and touch-first." SolidJS PWA, live updates, organised into **Spaces**, MIT, hosted at plainspace.org. Repo created 2026-07-11, 146 stars, last push 2026-12-19. npm workspace packages are named `plainspace`, `@plainspace/web`, `@plainspace/server`, `@plainspace/shared`, `@plainspace/e2e` (private, not published). | `gh api repos/super-productivity/plainspace`; its [README](https://github.com/super-productivity/plainspace) and `package.json` files; [AlternativeTo listing](https://alternativeto.net/software/plainspace/about/) (added 2026-09-14); plainspace.org meta description: "Plainspace puts your group's plan on one shared page: tasks, notes, polls, and reminders." | **High.** Same name and same broad category (collaborative web app, live sync, PWA, self-hostable), and it even uses "Space" as its core noun. It is active and established first. The org also maintains Super Productivity, a well-known app, so it has an audience. |
| `RP0-undefined/plainspace` | "A plain-text format for giving an AI agent durable knowledge and multi-step workflows as a folder of markdown files — readable by humans, but written for agents first." Created 2026-06-28, 3 stars. | [README](https://github.com/RP0-undefined/plainspace) via `gh api` | **Medium.** It is small, but its positioning (agent-first, plain Markdown files) is almost the same as ours. |
| plainspace.dev | A Japanese personal blog ("単純な場所 … plain space"), 670 pages of posts, registered via Cloudflare 2024-12-28. | `curl https://plainspace.dev`; RDAP | Low (different category), but the domain is taken. |
| GitHub user `plainspace` | Personal account ("Jared"), created 2008, 60 repos (mostly forks). | `gh api users/plainspace` | Low as a conflict, but the handle is not available. |
| Others | Small or dead hobby repos: `jeanahelver/plainspace` (love2D lib, 2018), `wkif/plainSpace` (2023), `Zahidkhan816/*plainspace*` (2023), and a few more. | `gh api search/repositories?q=plainspace` (12 results) | Negligible. |

## Domains

Checked with RDAP (`rdap.org` → registry RDAP) and registry WHOIS servers. "Not found" in a registry means the domain is unregistered. It does **not** guarantee that it can be bought at standard price (premium or reserved names exist), so confirm at a registrar.

| Domain | Status | Details |
|---|---|---|
| plainspace.com | **Taken** | Registered 2000-06-01, Gandi, expires 2028-06-01. No A record. MX at mailbox.org, so it is used for email. Not visibly for sale. (Verisign RDAP / `whois`) |
| plainspace.net | **Taken** | Registered 2001-08-14, Network Solutions, expires 2029. Charter/RR business DNS and MX. (RDAP) |
| plainspace.org | **Taken, used by the competing product** | Registered 2026-05-13, united-domains GmbH. Serves the Super Productivity Plainspace app. (RDAP, `curl`) |
| plainspace.dev | **Taken** | Registered 2024-12-28, Cloudflare. Japanese blog. (RDAP) |
| plainspace.xyz | **Taken, likely for sale** | Registered 2026-07-10 (Onamae). Nameservers `ns5/ns6.afternic.com`, a domain-marketplace parking setup. The site redirects to `/lander`. (RDAP, `dig`) |
| plainspace.app | **Unregistered** | Google Registry RDAP: "plainspace.app not found". |
| plainspace.io | **Unregistered** | `whois.nic.io`: "Domain not found." |
| plainspace.ai | **Unregistered** | `whois.nic.ai`: "Domain not found." (`rdap.org`: 404 object not found) |
| plainspace.co | **Unregistered** | `whois.registry.co`: "DOMAIN NOT FOUND". |
| plainspace.so | **Unregistered** | `whois.nic.so`: "No Object Found". |
| getplainspace.com | **Unregistered** | `whois.verisign-grs.com`: "No match". |

## Package registries and handles

- **npm `plainspace` (unscoped):** not published (`npm view plainspace` → E404).
- **npm `@plainspace` scope:** **exists** (claimed by some user or org). `registry.npmjs.org/-/org/plainspace/package` returns `200 {}`, while a nonsense control scope returns `404 "Scope not found"`. It has no public packages, so the owner can't be confirmed. Given that the competing repo already uses `@plainspace/*` package names, assume the scope is not available to us.
- **GitHub:** `plainspace` is taken (personal account since 2008). `plainspace-app`, `plainspacehq`, `getplainspace`, and `plainspace-dev` are all free (`gh api users/<name>` → 404).

## App stores

- **Apple App Store:** no app named Plainspace. The iTunes Search API (`itunes.apple.com/search?term=plainspace&entity=software`, US/GB/DE, plus `macSoftware`) returned only unrelated "space" games.
- **Google Play:** no app named Plainspace in the search results for `q=plainspace&c=apps`. The closest results were unrelated (Notespace, Penspace, Spacenote…).

## Trademarks

- **USPTO:** no live or dead mark for `PLAINSPACE`, `PLAIN SPACE`, or `PLAINSPACES`. Queried with the USPTO Trademark Search backend (`tmsearch.uspto.gov`), using term, phrase, and wildcard `*plainspace*` searches on the wordmark field. The nearest hit is **PLANSPACE** (serial 77169205, VeenendaalCave, Inc., IC 038, *cancelled under Section 8* in 2015), which is dead. Secondary mirrors agree: [Justia: PLANSPACE](https://trademarks.justia.com/771/69/planspace-77169205.html).
- **Not checked:** EUIPO, WIPO Global Brand Database, and national registries outside the US. Their search UIs could not be scripted reliably. Unregistered (common-law) rights matter more here: the Super Productivity Plainspace has been in public use since mid-2026, so it could claim prior use regardless of registrations.

## Recommendation

1. **Don't launch publicly as "Plainspace".** An established, actively developed, same-category product holds the name, the `.org` domain, and the `@plainspace` npm namespace, and it uses the same core noun ("Space"). A qualifier doesn't fix this.
2. **It's fine to keep "Plainspace" as an internal codename** for the owner's own instance while the spec is written. Renaming later only touches branding, not the domain model (Space / Folder / File stay).
3. **If a public name is needed, open a naming ticket.** Run every shortlisted candidate through the same checks used here: RDAP/WHOIS, `gh api users/…`, the npm scope endpoint, the iTunes Search API, and USPTO tmsearch. Then get a professional clearance search before committing.
4. **If the owner insists anyway,** the free assets today are `plainspace.app`, `plainspace.io`, `plainspace.ai`, `plainspace.co`, `getplainspace.com`, and the GitHub handles `plainspacehq` / `plainspace-app`. Registering a defensive `.app` costs little, but it does not remove the conflict.

## Sources

- RDAP: `https://rdap.org/domain/<name>` → Verisign, Google Registry, and other registry RDAP servers
- WHOIS: `whois.verisign-grs.com`, `whois.nic.io`, `whois.nic.ai`, `whois.registry.co`, `whois.nic.so`
- GitHub REST API: `users/plainspace`, `search/repositories?q=plainspace`, `repos/super-productivity/plainspace`, `repos/RP0-undefined/plainspace`
- npm registry: `npm view plainspace`, `registry.npmjs.org/-/org/plainspace/package`
- iTunes Search API: `itunes.apple.com/search?term=plainspace`
- Google Play search: `play.google.com/store/search?q=plainspace&c=apps`
- USPTO Trademark Search backend: `tmsearch.uspto.gov`
- https://plainspace.org, https://plainspace.dev (fetched directly)
- https://alternativeto.net/software/plainspace/about/
