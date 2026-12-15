# Independent Competitor Evaluation: Postiz Docs (`docs.postiz.com`)

Evaluated on 2026-12-14 against `https://docs.postiz.com/sitemap.xml` (176 URLs) and the live Mintlify repo `gitroomhq/postiz-docs` (`docs.json` and 14 representative MDX pages across Guide, Cloud, MCP, Public API, CLI, and Troubleshooting).

Purpose: establish an objective competitor bar and checkable scorecard BEFORE designing A1 Lane's final documentation structure, new pages, enhancement pass, and SEO pass. Postiz is the bar to beat, not a template to copy. Every A1 Lane claim stays strictly grounded in verified A1 Lane sources; anything requiring a new product claim is flagged to HQ instead.

## 1. What Postiz Does Well (the bar to match and exceed)

1. **Persona-first landing page (`general/introduction.mdx`):** Opens with "Pick your path" cards splitting Web Guide, Cloud/Billing, Self-Hosting, and Developer surfaces (Public API, CLI & MCP). A new non-developer user immediately knows where to click.
2. **Task-ordered Guide navigation (`Guide` tab, 10 groups, 39 pages):** Walks users linearly through Get started (including a dedicated `Concepts` glossary), Channels, Creating posts, Calendar & posts (including `Approvals`), Insights (Analytics + Media Library), Automation (`Webhooks`, `Agents`), Settings, Platforms, Troubleshooting (5 pages), and Help (`Support`).
3. **Dedicated operational hubs:** Separate, scannable entry points for `Concepts`, `Troubleshooting`, `Webhooks`, `Approvals`, and `Support` instead of burying operational guidance inside API reference pages.
4. **Mintlify scannability primitives:** Uses `sidebarTitle`, `keywords` (on select pages), `icon`, `<Steps>`, `<Tabs>`, and `<AccordionGroup>` cleanly.
5. **CLI task guides:** Splits CLI docs into task-oriented pages (authentication, managing posts, media upload, integrations, analytics, platform examples).

## 2. Postiz's Weaknesses, Gaps, and Blind Spots (where A1 Lane can decisively beat them)

1. **Zero delivery-verification or post-confirmation documentation:**
   - Postiz's `general/troubleshooting/overview.mdx` reduces delivery outcomes to: "Failed posts get a red ring on the calendar with the reason in a tooltip."
   - No documentation of read-back verification, visibility mismatch detection, anti-duplicate publish anchors, lost-response handling (`Unconfirmed`), or dated real-world verification tests.
   - **A1 Lane advantage:** 6 deep, evidence-backed verification pages (`delivery`, `prove-it-published`, `receipts-by-platform`, `how-publishing-works`, `unconfirmed`, `read-back-experiments`) with exact platform API calls and public receipt links.
2. **Insecure, thin, monolithic MCP documentation (`mcp/` = 4 pages):**
   - `mcp/setup.mdx` (268 words) instructs users to put their API key directly in the URL path (`https://mcp.postiz.com/mcp/your-api-key`) across Claude Desktop, Claude Code, Cursor, and Other MCP Clients. No OAuth 2.1, no PKCE, no scoped permissions, no draft-first guardrails.
   - Only 4 MCP clients are documented on one short page; all 8 tools are dumped into a single 4,224-word `mcp/tools.mdx` page, hurting both search intent matching and agent retrieval.
   - **A1 Lane advantage:** OAuth 2.1 with PKCE + workspace-scoped permissions (`read`, `write`, `publish`, `accounts`), draft-first defaults, **22 dedicated client setup guides** (`clients/*`), **19 individually indexable per-tool pages** (`mcp/tools/*`) grouped by job, plus a dedicated MCP error codes + `fix_hint` reference (`mcp/errors`).
3. **Shallow, under-specified Webhooks documentation (`general/automations/webhooks.mdx`, 344 words):**
   - Does not document event types, JSON envelope fields, cryptographic signature verification, secret rotation, retry intervals, or replay APIs. Literally tells developers: "Always Send Test first and capture the body: that is the contract, and it is more reliable than any description here."
   - **A1 Lane advantage:** A1 Lane's verified live `/docs/api` page already documents HMAC-SHA256 signing (`X-A1Lane-Signature`, `t=...,v1=...`, 5-minute replay window), 24-hour dual-secret rotation, 7-attempt retry backoff over 20.6 hours, 5 typed events (`post.delivered`, `destination.verified`, `destination.failed`, `destination.uncertain`, `attention.raised`), up to 50 API-managed subscriptions, delivery ledger, and replay (`409 already_delivered`). Extracting this into a dedicated `webhooks.mdx` page beats Postiz overwhelmingly.
4. **No end-user per-platform setup guides for hosted users:**
   - Postiz puts individual platform guides only under `Self-Hosting -> Provider API keys` (creating OAuth developer apps and client secrets). Hosted users get only one long `general/platforms/overview.mdx` table, with no per-platform connection walkthrough, permissions breakdown, or per-platform error fixes.
   - **A1 Lane advantage:** `setup.mdx` + **13 dedicated end-user setup guides** (`setup/youtube` through `setup/wordpress`), each explaining prerequisites, what permissions A1 Lane requests and why, what happens after connecting, and platform-specific troubleshooting.
5. **No OpenAPI specification and no documented API deprecation policy:**
   - Postiz lists 66 manual API endpoint pages with no downloadable OpenAPI 3.1 spec and no versioning/deprecation commitment.
   - **A1 Lane advantage:** Validated OpenAPI 3.1 spec (`api-reference/openapi.json`, scoped to the live `/docs/api` page) + binding deprecation policy on `changelog.mdx` (additive-only within a version, 12-month successor support, 90-day advance notice, `Deprecation`/`Sunset` headers).
6. **Weak global SEO and metadata hygiene:**
   - Postiz's `docs.json` sets no global `description`, no `seo` block, and no Open Graph / Twitter `metatags`.
   - Many Postiz page descriptions are short 35-55 character fragments (e.g. `"Notify another system when Postiz publishes"`), missing query-rich context.
   - Promotional callout (`"Perfect for OpenClaw"`) sits directly on the docs Introduction page, and `docs.postiz.com` still uses Mintlify's deprecated `<CardGroup>` component.
7. **Confusing scope split for hosted SaaS buyers:**
   - 28 of Postiz's pages are self-hosting Docker/Kubernetes/reverse-proxy/developer-app-key complexity; 34 more are raw per-provider JSON schema stubs. Hosted users looking for reliable publishing, team roles, or error recovery have to sift around self-hosting concepts.

## 3. Target Documentation-First Architecture for A1 Lane

Rather than dumping 38 flat pages in old sidebar order, we structure `docs.a1lane.ai` around **five clean Mintlify tabs** that serve every user persona and Google Search topic cluster:

1. **Get started** (User guide & core product workflows):
   - *Start here*: `index` (dual-path landing page for web app + AI assistants + developers), `getting-started` (5-step web loop), `quickstart` (AI assistant quickstart), `concepts` (**NEW**, verified glossary)
   - *Connect accounts*: `setup` (hub), 13 `setup/*` platform guides, `platform-matrix`, `rate-limits`
   - *Compose & schedule*: `composer`, `queues`, `migrate`, `engagement`
   - *Delivery & verification* (signature differentiator): `delivery`, `prove-it-published`, `receipts-by-platform`, `how-publishing-works`, `unconfirmed`, `read-back-experiments`
   - *Workspaces, plans & help*: `workspaces`, `billing`, `troubleshooting` (**NEW**, verified recovery hub), `support` (**NEW**, verified support & reporting)
2. **MCP** (AI assistants & 19 tools):
   - *Overview & safety*: `assistant-posting`, `agents`, `mcp/overview`, `mcp/authentication`, `mcp/errors` (**NEW**, verified 10-code error + `fix_hint` table & rules)
   - *Seven live tool taxonomy groups*: Orient (5), Prepare (4), Schedule and manage (4), Verify and recover (2), Measure (1), Respond (2), Report a problem (1)
3. **Clients** (22 dedicated assistant & automation guides):
   - *Chat assistants* (7), *Editors and terminals* (10, Claude Code first), *Automation and self-hosted* (5)
4. **API & CLI** (Developers & integrations):
   - *REST API*: `api-reference/introduction`, `webhooks` (**NEW**, full verified webhook signing, delivery, retries, subscriptions, and dated account health), `changelog` (API changelog & deprecation policy)
   - *CLI*: `cli`

Every new page (`concepts`, `webhooks`, `troubleshooting`, `mcp/errors`, `support`) is built 100% from verified facts already present in the live A1 Lane `/docs` pages and repo sources: zero invented claims.

## 4. Checkable Scorecard (12 Criteria to Judge After Completion)

Our finished docs will be judged criterion by criterion against this table after migration, new pages, enhancement, and SEO are complete:

| # | Criterion | Postiz Bar (verified) | Target to Beat Postiz | How to Verify |
| --- | --- | --- | --- | --- |
| 1 | **Landing page & persona wayfinding** | Dual-path cards (Guide, Cloud, Self-host, API/CLI/MCP); includes promo note & deprecated `<CardGroup>`. | Clean dual-path landing (`index.mdx`) serving Web App users, Platform Setup, Delivery Receipts, AI Assistants/MCP, and API/CLI using `<Columns>`, canonical sentence verbatim, zero promo fluff. | Read `index.mdx` + `mint validate` 0 warnings. |
| 2 | **End-to-end new-user onboarding** | 5-step web quickstart + separate Concepts glossary (`general/concepts.mdx`). | Both 5-step web loop (`getting-started.mdx`) AND AI assistant loop (`quickstart.mdx` + `agents.mdx`) + dedicated `concepts.mdx` defining every core term once, linked sequentially. | Walk `index` -> `getting-started` -> `setup` -> `composer` -> `queues` -> `delivery`. |
| 3 | **Platform coverage & per-platform setup depth** | 1 cloud overview table; individual platform docs require self-host developer app setup. | `setup.mdx` hub + 13 hosted end-user `setup/*` guides (zero developer apps needed) + `platform-matrix.mdx` + `rate-limits.mdx`, all cross-linked. | Verify all 14 setup pages + matrix + rate limits exist, linked in nav and cross-linked. |
| 4 | **Delivery verification & reliability depth (Core Differentiator)** | None beyond "red ring tooltip"; no read-back, no receipt states, no anti-duplicate docs. | Dedicated 6-page Verification cluster (`delivery`, `prove-it-published`, `receipts-by-platform`, `how-publishing-works`, `unconfirmed`, `read-back-experiments`) with exact API calls and dated test evidence. | Read cluster pages + verify cross-links from `index`, `getting-started`, `quickstart`, `troubleshooting`. |
| 5 | **MCP server & AI assistant depth** | 4 MCP pages, 4 clients on 1 page, 8 tools on 1 giant page, insecure URL-embedded API key auth. | OAuth 2.1 + scoped permissions + draft-first safety + 22 dedicated `clients/*` guides + 19 individually indexable `mcp/tools/*` pages + `mcp/errors.mdx` + `assistant-posting.mdx` + `agents.mdx`. | Count pages in `docs.json` MCP & Clients tabs; verify auth & error tables. |
| 6 | **Webhooks & event-driven automation depth** | 344-word page; no event list, no payload fields, no HMAC verification, no retry schedule. | Dedicated `webhooks.mdx` documenting Settings webhook + 50 API subscriptions, HMAC-SHA256 signing & verification steps, 24h secret rotation, all 5 event types, envelope fields, 7-attempt retry schedule, delivery ledger & replay. | Read `webhooks.mdx` vs `sources/api.txt` lines 660-700. |
| 7 | **Troubleshooting & error recovery** | 244-word overview + 4 subpages focused mostly on self-host/OAuth errors; no lost-response recovery. | Dedicated `troubleshooting.mdx` hub covering delivery failures, Unconfirmed 5-probe recovery, dated account health & reconnecting, billing grace period, import rejections, MCP 10-code error table, and links to all 13 platform fix guides. | Read `troubleshooting.mdx` and verify every link resolves. |
| 8 | **API spec, CLI & deprecation contract** | 66 manual API endpoint pages, 9 CLI pages; no OpenAPI spec, no deprecation policy. | Scoped OpenAPI 3.1 spec (269 paths, 311 ops, Redocly valid) + binding 12-month/90-day deprecation policy (`changelog.mdx`) + `cli.mdx`. (Honest check: Postiz has deeper per-endpoint request/response examples and multi-page CLI task guides; judge honestly if we cannot expand OpenAPI/CLI without product repo access!) | Verify `openapi.json` unchanged from batch 2, `changelog.mdx`, `cli.mdx`. |
| 9 | **Billing, workspaces & migration clarity** | 8 Cloud pages (no free tier) + no scheduler CSV importer docs. | Clear `billing.mdx` (including Free $0 tier + 30-day no-card trial starting on first account) + `workspaces.mdx` (pooled vs per-workspace limit buckets + 4-role matrix) + `migrate.mdx` (CSV preview rules + Buffer/Later/Hootsuite/Metricool/Postiz honesty). | Read `billing.mdx`, `workspaces.mdx`, `migrate.mdx`. |
| 10 | **Navigation coherence & zero orphans** | 7 tabs (176 pages), clean Guide flow, heavy self-host/stub weight. | 4 clean tabs (`Get started`, `MCP`, `Clients`, `API & CLI`), logical user-journey ordering, 100% of `.mdx` files in `docs.json` exactly once, 0 orphans, 0 broken links. | Automated Python nav audit + `mint broken-links`. |
| 11 | **Technical SEO & Google Search readiness** | No global `description`, no `seo`/`metatags` in `docs.json`, many 35-55 char fragment descriptions. | Global `description` + `seo.indexing: "navigable"` + `seo.metatags` in `docs.json`; every `.mdx` page has unique, query-accurate `title` and rich `description` (110-165 chars), `sidebarTitle` where long, `keywords` on core guides, single H1, clean `##`/`###` hierarchy, dense topical internal linking, zero AI filler. | Automated SEO audit script across 100% of `.mdx` pages + `mint validate`. |
| 12 | **Truth discipline & MDX build cleanliness** | Contains promo blurbs, deprecated `<CardGroup>`, unverified "capture the body yourself" gaps. | 0 unsourced claims (all gaps listed in "For HQ"), 0 angle-bracket placeholders in prose, 0 em-dashes in new/changed MDX, 0 images/screenshots, `mint validate` passes with 0 errors and 0 warnings. | Automated grep audits + `mint validate`. |
