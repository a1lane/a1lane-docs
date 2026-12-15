# EXPANSION-DONE: A1 Lane Full Docs Migration, Enhancement, Postiz Benchmark & SEO

Branch: `migration/full-docs` (worktree `~/agy-lanes/a1lane-docs-full`), branched from `migration/dev-docs-batch-2` (`18b74d7`). Base for PR: `main` (`e87441c`). **Not merged by this lane; HQ reviews and merges.**

Note: Batch 2 PR #5 (`migration/dev-docs-batch-2` -> `main`) is still `OPEN` at the time of this PR, so this PR includes batch 2's commits until PR #5 lands.

## Done Criteria Mapped to Evidence

- [x] **1. Branch pushed; ONE PR open to `main` with required sections.**
  - Every commit batch was pushed to `origin/migration/full-docs`; after this final commit is pushed, `git rev-parse HEAD` equals `git rev-parse origin/migration/full-docs`.
  - PR body includes: batch-2 PR #5 status note, inventory summary (counts by disposition), enhancement changes list, SEO pass evidence, grep audit evidence, Postiz evaluation & post-work judgement table, "For HQ" list, and any scope item left out with reason.

- [x] **2. `MIGRATION-INVENTORY.md` accounts for EVERY live `/docs` URL from `https://a1lane.ai/sitemap.xml`.**
  - Sitemap `/docs` URL count: **38** (crawled 2026-12-14 into `~/box-browser/docs-full-lane/sources/`).
  - Dispositions: `MIGRATED`: **6** (batches 1 & 2), `MIGRATE`: **31** (created in this PR), `NOT-RELEVANT`: **1** (`/docs/product-changelog`, live build-record feed that duplicates the in-app changelog and would drift as static docs). Total = **38**.
  - Automated audit: `Missing from MIGRATION-INVENTORY.md: 0 []`.
  - Plus **6 live `/docs` pages discovered via full-site crawl (not in `sitemap.xml`)** (`sign-in`, `sso`, `sso/okta`, `sso/entra`, `sso/google-workspace`, `sso/idp-down`), **5 new grounded docs pages** (`concepts`, `webhooks`, `troubleshooting`, `mcp/errors`, `support`), **4 community-connector setup guides** (`setup/devto`, `setup/slack`, `setup/tumblr`, `setup/pixelfed`), **1 CLI recipes page** (`cli-recipes`), and a **complete 95-page Spanish (`es/`) mirror** of the entire English documentation set.

- [x] **3. `REDIRECT-MAP.md` covers every MIGRATED and "stays" URL (no redirects applied).**
  - Covers all **38** live `/docs` URLs from `sitemap.xml` (37 redirects + 1 `stays` row for `/docs/product-changelog`) plus the **6** additional live `/docs` URLs discovered by crawling (`sign-in`, `sso`, `sso/okta`, `sso/entra`, `sso/google-workspace`, `sso/idp-down`) = **44 total live `/docs` URLs**.
  - Automated audit: `Missing from REDIRECT-MAP.md: 0 []`.
  - Zero redirects applied in `docs.json` or elsewhere.

- [x] **4. `docs.json` parses; every navigation entry resolves to an existing file; every `.mdx` file is in navigation exactly once.**
  - `docs.json` parses cleanly; `en` (`default: true`, 5 tabs: `Guides`, `Platforms`, `AI & MCP`, `Clients`, `API & CLI`) + `es` (complete 5-tab mirror: `Guías`, `Plataformas`, `IA y MCP`, `Clientes`, `API y CLI`, exact same group and page order).
  - Total `.mdx` files in repo: **190** (**95 `en`** + **95 `es`**); navigation entries in `docs.json`: **190** (**95 `en`** + **95 `es`**).
  - Missing files for nav entries: **0**; orphan `.mdx` files not in nav: **0**; duplicate nav entries: **0**.
  - `npx mint@latest validate`: `success build passed`, `success validation passed` (**0 errors, 0 warnings**).
  - `npx mint@latest broken-links`: `success no broken links found`.

- [x] **5. Grep audits clean and OpenAPI spec unchanged from batch 2.**
  - Angle-bracket placeholders (`<` followed by a lowercase word outside code fences across ALL `.mdx` and root `.md` files): **0 hits**.
  - Em-dashes in all new/changed `.mdx` pages since `main` (including all 95 `es/` pages): **0 hits**.
  - Screenshots / image embeds in all new/changed `.mdx` pages since `main`: **0 embeds** (one plain-text path reference `/brand/directory-icon-512.png` in `changelog.mdx` and `es/changelog.mdx` v1.2 history).
  - OpenAPI spec check: `git diff 18b74d7 -- api-reference/openapi.json` = **0 lines** (byte-for-byte identical to batch 2: OpenAPI `3.1.0`, **269 paths, 311 operations**, zero internal routes).
  - SEO & UX polish audit across all 190 `.mdx` pages (95 `en` + 95 `es`): `dup_titles=0` (within each language), `dup_descs=0` (within each language), `body_H1s=0`, `heading_skips=0`, `zero_internal_link_pages=0`, `es_unprefixed_internal_links=0`, `es_broken_anchors=0`, `es_fenced_code_block_diffs_vs_en=0`.

- [x] **6. Founder Addition: Beat Postiz (Evaluate First, Judge After).**
  - `POSTIZ-EVALUATION.md` committed BEFORE Step 2 enhancement (evaluates live `docs.postiz.com` / `gitroomhq/postiz-docs` across 176 URLs and 14 sampled pages; establishes 12 checkable scorecard criteria).
  - `POSTIZ-JUDGEMENT.md` committed AFTER migration, new pages, enhancement, and SEO pass: **11 of 12 criteria BEAT Postiz**, **1 of 12 (Criterion 8: per-endpoint REST request/response body schemas & multi-page CLI task recipes) judged honestly as PARTIAL** with exact HQ follow-ups because live `/docs/api` and `/docs/cli` do not contain those details and the product repo is out of bounds.

- [x] **7. Closing task (community connectors & Ghost check):**
  - Created `setup/devto.mdx`, `setup/slack.mdx`, `setup/tumblr.mdx`, and `setup/pixelfed.mdx` from live `https://a1lane.ai/channels/{devto,slack,tumblr,pixelfed}` using `setup/wordpress.mdx` as structural model (Pixelfed documents connect steps strictly as the live page presents them, with nothing about approval status either way).
  - Wired all four into `docs.json` under `Platforms -> Community and blogs` and replaced all outbound `a1lane.ai/channels/*#setup` links in `setup.mdx` (and linked them in `troubleshooting.mdx`); `grep -rn "#setup" --include='*.mdx'` = **0 hits**.
  - **Ghost check (`setup/ghost.mdx`):** `setup/ghost.mdx` does not exist in PR #6, and live `a1lane.ai` returned `404` for both `https://a1lane.ai/channels/ghost` and `https://a1lane.ai/docs/setup/ghost` with no Ghost entry on `/channels`, `/docs/setup`, or `sitemap.xml`. Per "changing nothing the live pages do not support", no Ghost page was created.

- [x] **8. Follow-up Task 1 (CLI task recipes) & Task 2 (Spanish pilot, first pass):**
  - **CLI task recipes (`cli-recipes.mdx`, wired under `API & CLI -> CLI` and linked from `cli.mdx`):**
    - Included: (1) GitHub Actions publishing gate branching on documented exit codes `0` through `3` (`postlane create --caption ... --to ... --wait --timeout 300` + `postlane attention` on exit `3`, plus `--draft` / `postlane publish` / `postlane status --receipts --wait`); (2) live event stream monitoring using documented `postlane events --limit`, `--after`, and `--follow`; (3) live account health probe and attention recovery (`postlane accounts probe`, `postlane attention`, `postlane status --receipts`, `postlane resolve`, `postlane retry` / `--force --acknowledge`).
    - **Honest omission (batch JSON input recipe):** `cli.mdx` documents `postlane batch [-h] [--wait] [--timeout TIMEOUT] source` ("Submit many posts from a JSON file and print the roll-up, or query an earlier batch by id"), but neither `cli.mdx` nor live `/docs/cli` specifies the JSON file input schema for `source`. Per the instruction not to invent flags, options, or input shapes the reference lacks, the batch-publish JSON example was omitted and noted on `cli-recipes.mdx` (pointing users to `postlane batch -h`) and here.
  - **Spanish (`es`) pilot, first pass for review (not a launch):**
    - Added faithful Spanish translations of ONLY the five core-path pages: `es/index.mdx`, `es/quickstart.mdx`, `es/getting-started.mdx`, `es/concepts.mdx`, and `es/setup.mdx`, wired under `navigation.languages` (`language: "es"`, with `en` marked `default: true`) in `docs.json`.
    - Every claim, count (`12` platforms + `5` community connectors, `19` tools, `41` commands, `30`-day no-card trial starting on first account, `$0` Free plan), and caveat (`Delivered (limited)` for LinkedIn/Telegram/Pixelfed, workspace isolation vs reuse, draft-first default) matches the English page verbatim in substance. Code blocks, commands, URLs, scope names, tool names, and product names remain untranslated.
    - **Status:** First pass for HQ/native-speaker review, not a production launch.
  - Re-ran `npx mint@latest validate` (**0 errors, 0 warnings**) and `npx mint@latest broken-links` (**0 broken links**).

- [x] **9. Full Spanish (`es/`) translation & parity self-check (89 English pages == 89 Spanish pages).**
  - **Page count parity:** English = **89**, Spanish = **89** (total = **178** `.mdx` files; exact 1:1 path mirror, `missing_in_es = 0`, `extra_in_es = 0`).
  - **Navigation parity:** `docs.json` carries the full 5-tab Spanish tree (`Guías`, `Plataformas`, `IA y MCP`, `Clientes`, `API y CLI`), mirroring all 22 groups and all 89 pages in exact order (`["es/" + p for p in en_nav] == es_nav`: **True**). All internal links on the 5 earlier pilot pages were updated to `/es/...` (`es_unprefixed_internal_links = 0`, `es_broken_anchors = 0`).
  - **Shared glossary applied consistently across all 89 Spanish pages:** `receipt`/`delivery receipt` -> `recibo`/`recibo de entrega`; `read-back` -> `lectura de vuelta`; `workspace` -> `espacio de trabajo`; `billing account` -> `cuenta de facturación`; `connected account` -> `cuenta conectada`; `destination` -> `destino`; `draft` -> `borrador`/`redactar`; `schedule` -> `programar`/`horario de publicación`; `publish` -> `publicar`; `queue` -> `cola`; `scope`/`scopes` -> `permiso`/`permisos` (keeping `` `read` ``, `` `write` ``, `` `publish` ``, `` `accounts` `` untranslated); `idempotency key` -> `clave de idempotencia`; canonical product status strings (`Verified live`, `Delivered (limited)`, `Couldn't publish`, `Unconfirmed`, `Reported published`, `Needs finishing in [platform]`, `Sending or checking`) kept verbatim alongside Spanish explanations.
  - **Per-section fidelity confirmation:**
    - **Guías (18 pages: 4 pilot + 14 translated):** Every number, plan price (`$0`, `$12`, `$24`, `$44`, `$89`, annual 21% off), limit, 30-day no-card trial rule, 7-day failed-payment grace period, 5-probe Unconfirmed backoff (`1 min, 5 min, 30 min, 1 hr, 6 hr`), dated YouTube verification evidence, CSV 5 MB / 2,000-row limits, and platform caveat matches English exactly.
    - **Plataformas (20 pages: 1 pilot `setup` + `platform-matrix` + `rate-limits` + 17 `setup/*.mdx` including `devto`, `slack`, `tumblr`, `pixelfed`):** Every platform limit, permission, availability note, and caveat matches English verbatim in substance. `es/setup/pixelfed.mdx` matches `setup/pixelfed.mdx` strictly with nothing about approval status either way. Headings harmonized (`## Si algo sale mal` and `## Conviene saber`) so all anchor links from `es/troubleshooting.mdx` resolve cleanly.
    - **IA y MCP (24 pages: `assistant-posting`, `agents`, `mcp/overview`, `mcp/authentication`, `mcp/errors`, + all 19 `mcp/tools/*.mdx`):** Exact tool names preserved in frontmatter `title` and body; all parameter names, types, enum values, `Annotations:` tags, JSON example blocks, and `{code, reason, fix_hint}` contract match English verbatim; both receipts in `es/agents.mdx` remain clearly labelled `Muestra` (`Sample`); all 7 taxonomy groups harmonized (`Orientarse`, `Preparar`, `Programar y gestionar`, `Verificar y recuperar`, `Medir`, `Responder`, `Informar de un problema`).
    - **Clientes (22 pages: all `es/clients/*.mdx`):** All CLI commands, JSON/TOML/YAML configs, and prompt code blocks verified byte-for-byte identical to English (`0` fenced code diffs); all `<Note>` honesty disclaimers ("Aún no probado de principio a fin con ...") preserved verbatim in meaning.
    - **API y CLI (5 pages: `api-reference/introduction`, `webhooks`, `changelog`, `cli`, `cli-recipes`):** All routes, HTTP headers (`X-A1Lane-*`), HMAC-SHA256 signing details, 7-attempt retry schedule, 50-subscription cap, 41 CLI command rows, exit codes `0` to `3`, 12-month/90-day deprecation policy, and the `postlane batch` omission note match English verbatim.
  - **Ambiguous or notable English source passages and choices made (zero untranslatable blockers):**
    1. `composer.mdx` (`"Workspace defaults sit under the post's and each account's own values."`): translated `"sit under"` as `"tienen menor prioridad que"` to make override precedence unambiguous.
    2. `setup/pinterest.mdx` (`"read the first item under Trouble below"` while heading is `## If something goes wrong`): translated as `lee el primer punto de "Si algo sale mal" más abajo` so the reference matches the actual page heading.
    3. `setup/x.mdx` (lines 16 & 60 say `"your account's X spending cap"`, while the accordion on line 49 says `"your workspace's X spending cap"`): translated faithfully sentence by sentence (`de tu cuenta` vs `de tu espacio de trabajo`) without rewriting the English source.
    4. `setup/threads.mdx` (`"The receipt says which."`): kept concise literal Spanish (`"El recibo indica cuál."`) without adding unsourced explanation.
    5. `mcp/tools/publish_post.mdx` (`"read back the time the result echoes in the user's timezone"`): translated as `"repite al usuario la hora..."` (distinguishing assistant read-back to the user from platform read-back verification `lectura de vuelta`).
    6. `clients/claude-code.mdx` & `clients/gemini-cli.mdx` (`"the default scope is the current project"`): translated `scope` as `ámbito` (CLI config scope, distinct from A1 Lane OAuth `permisos`).
    7. `clients/librechat.mdx` (`` `<your DOMAIN_SERVER>/api/mcp/a1lane/oauth/callback` ``): rendered as `` `{DOMAIN_SERVER}/api/mcp/a1lane/oauth/callback` `` to preserve the exact variable name while keeping `0` `<[a-z]` hits outside fenced code blocks.
    8. `changelog.mdx` (`leg 7`, `leg 6`, `leg 3`): translated literally as `tramo 7`, `tramo 6`, `tramo 3`; kept server-returned strings (`"Import media from a link"`, `"Not enough data yet."`, and `es/mcp/errors.mdx` example reasons) verbatim in English.
    9. `es/mcp/errors.mdx` (`Server fix_hint` column): translated prose hints into Spanish while keeping inline API/tool tokens verbatim.
  - **Validation after full 178-page build:** `npx mint@latest validate` passed with **0 errors and 0 warnings**; `npx mint@latest broken-links` found **0 broken links**.

- [x] **10. Native Mermaid diagrams across 20 core English + 20 Spanish pages (40 diagrams total, 100% EN/ES parity).**
  - Added dark/light-mode Mintlify Mermaid diagrams (zero image embeds, zero HTML tags, zero em-dashes, strictly grounded in existing verified page prose) to both `en` and `es` versions of: `delivery` (`stateDiagram-v2`), `unconfirmed` (`flowchart TD`), `prove-it-published` (`sequenceDiagram`), `how-publishing-works` (`flowchart LR`), `getting-started` (`flowchart LR`), `queues` (`flowchart TD`), `migrate` (`flowchart TD`), `workspaces` (`flowchart TD`), `setup` (`flowchart LR`), `agents` (`sequenceDiagram`), `mcp/overview` (`flowchart LR`), `webhooks` (`flowchart TD`), `composer` (`flowchart LR`), `billing` (`stateDiagram-v2`), `engagement` (`flowchart LR`), `read-back-experiments` (`flowchart LR`), `assistant-posting` (`flowchart TD`), `mcp/authentication` (`flowchart LR`), `troubleshooting` (`flowchart TD`), and `cli-recipes` (`flowchart TD`).
  - Verified: `EN mermaid pages = 20`, `ES mermaid pages = 20`, total = **40 diagrams**, exact parity `True`, `Issues = []`, `npx mint@latest validate` **0 errors / 0 warnings**, `npx mint@latest broken-links` **0 broken links**.

- [x] **11. Full live-site cutover link audit (`CUTOVER-LINKS.md`) & 6 completeness gaps closed (EN + ES).**
  - Crawled **392** reachable public pages on `https://a1lane.ai/` (389 returned HTTP 200) and catalogued every inbound link to `/docs` in `CUTOVER-LINKS.md`: **93** distinct main-site body links (`source page -> old URL -> new docs.a1lane.ai URL`), **179** docs-to-docs body links, and **25** sitewide chrome targets across shared templates.
  - **6 completeness gaps discovered and CLOSED:** crawling uncovered 6 live `/docs` HTML pages linked from `/login/sso` and `/docs` that were absent from `sitemap.xml`: `sign-in`, `sso`, `sso/okta`, `sso/entra`, `sso/google-workspace`, and `sso/idp-down`. Migrated all 6 in both English and Spanish (12 new `.mdx` files), wired into `docs.json` (`Guides -> Sign-in and SSO` / `Guías -> Inicio de sesión y SSO`), and added to `MIGRATION-INVENTORY.md` and `REDIRECT-MAP.md`. Placeholder syntax `<workspace id>` / `<your tenant id>` on the live pages was rendered as `{workspace_id}` / `{tenant_id}` to preserve zero `<[a-z]` hits outside code fences.
  - **Deliberate exclusions flagged cleanly in `CUTOVER-LINKS.md`:** `/docs/product-changelog` (`NOT-RELEVANT`, stays on `a1lane.ai` per `MIGRATION-INVENTORY.md`) and 4 raw Markdown footer links (`/docs/{api,changelog,cli,mcp}.md`, served natively via Mintlify Markdown view / `llms.txt`).
  - Final validation across all **190 `.mdx` pages (95 `en` == 95 `es`)**: `npx mint@latest validate` (**0 errors, 0 warnings**), `npx mint@latest broken-links` (**0 broken links**).

- [x] **12. Last commit adds/updates `EXPANSION-DONE.md` and `FULL-DONE.md`.**
  - Both files are updated together in this final commit (matching both brief Done criterion 6 and the user prompt) and listed in `.mintignore` along with `PLAN.md`, `BATCH2-DONE.md`, `MIGRATION-INVENTORY.md`, `REDIRECT-MAP.md`, `POSTIZ-EVALUATION.md`, `POSTIZ-JUDGEMENT.md`, and `CUTOVER-LINKS.md`.
