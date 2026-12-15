# Migration inventory

Source: `https://a1lane.ai/sitemap.xml` (crawled 2026-12-14). Total live `/docs` URLs in sitemap: **38**.

## Summary by disposition

| Disposition | Count | Notes |
| --- | --- | --- |
| `MIGRATED` | 6 | Already present in `a1lane-docs` from batches 1 and 2 (verified against live sources). |
| `MIGRATE` | 31 | New MDX pages created in this migration (17 top-level docs + `setup` overview + 13 `setup/*` platform guides). |
| `NOT-RELEVANT` | 1 | Stays on `a1lane.ai` (live product changelog generated from build records). |
| **Total** | **38** | Matches sitemap `/docs` URL count exactly. |

## Full inventory (all 38 live `/docs` URLs)

| Live URL | Mintlify path | Disposition | Notes / Reason |
| --- | --- | --- | --- |
| `https://a1lane.ai/docs` | `index` | `MIGRATED` | Already in repo as `index.mdx` (batch 1); enhanced in Step 2 to cover both web-app users and developers/assistants. |
| `https://a1lane.ai/docs/agents` | `agents` | `MIGRATED` | Already in repo as `agents.mdx` (batch 2). |
| `https://a1lane.ai/docs/api` | `api-reference/introduction` | `MIGRATED` | Already in repo as `api-reference/introduction.mdx` (batch 1) and scoped `api-reference/openapi.json` (batch 2). |
| `https://a1lane.ai/docs/assistant-posting` | `assistant-posting` | `MIGRATE` | User guide explaining what an AI assistant can and cannot do, permissions, platforms, and revoking access. |
| `https://a1lane.ai/docs/billing` | `billing` | `MIGRATE` | Plans, trial, limits, Stripe, grace periods, and retention. |
| `https://a1lane.ai/docs/changelog` | `changelog` | `MIGRATE` | API and MCP contract changelog (`v1` to `v1.15`) and the binding API deprecation policy referenced from `/docs/api`. |
| `https://a1lane.ai/docs/cli` | `cli` | `MIGRATED` | Already in repo as `cli.mdx` (batch 1); verified against live `/docs/cli`. |
| `https://a1lane.ai/docs/composer` | `composer` | `MIGRATE` | Compose features: threads, first comments, UTM tags, link shortening, repeating posts, and CSV import. |
| `https://a1lane.ai/docs/delivery` | `delivery` | `MIGRATE` | The seven delivery receipt statuses and technical delivery-state semantics. |
| `https://a1lane.ai/docs/engagement` | `engagement` | `MIGRATE` | Post engagement metrics per platform, extra permissions, and refresh frequency. |
| `https://a1lane.ai/docs/getting-started` | `getting-started` | `MIGRATE` | Five-step web-app loop (sign up, connect, write once, schedule, confirm receipt); complements AI-assistant `quickstart.mdx`. |
| `https://a1lane.ai/docs/how-publishing-works` | `how-publishing-works` | `MIGRATE` | Platform-by-platform publishing mechanics, duplicate guards, lost-answer handling, and read-back confirmation. |
| `https://a1lane.ai/docs/mcp` | `mcp/overview` | `MIGRATED` | Already in repo as `mcp/overview.mdx`, `mcp/authentication.mdx` (batch 1), and 19 `mcp/tools/*.mdx` pages (batch 2). |
| `https://a1lane.ai/docs/mcp-clients` | `quickstart` | `MIGRATED` | Already in repo across `quickstart.mdx` and the 22 `clients/*.mdx` guides (batches 1 and 2). |
| `https://a1lane.ai/docs/migrate` | `migrate` | `MIGRATE` | Switching from another scheduler: CSV/export import, preview, and manual migration checklist. |
| `https://a1lane.ai/docs/platform-matrix` | `platform-matrix` | `MIGRATE` | Per-platform capability matrix: availability, media kinds, caption limits, read-back, and extras. |
| `https://a1lane.ai/docs/product-changelog` | stays on `a1lane.ai` | `NOT-RELEVANT` | Live "What's new" product changelog built from app build records; duplicates the in-app changelog and would drift immediately as static docs. |
| `https://a1lane.ai/docs/prove-it-published` | `prove-it-published` | `MIGRATE` | Why "sent", HTTP 200, and a post ID are not proof, and what each platform's receipt proves today. |
| `https://a1lane.ai/docs/queues` | `queues` | `MIGRATE` | Posting schedules in local time, add-to-queue, slips, swaps, and the calendar. |
| `https://a1lane.ai/docs/rate-limits` | `rate-limits` | `MIGRATE` | Per-platform posting limits A1 Lane works within and what happens when an allowance is spent. |
| `https://a1lane.ai/docs/read-back-experiments` | `read-back-experiments` | `MIGRATE` | Dated read-back verification test results, methodology, and tests still to run. |
| `https://a1lane.ai/docs/receipts-by-platform` | `receipts-by-platform` | `MIGRATE` | Per-platform confirmation method, missing-confirmation handling, worked example, and technical API references. |
| `https://a1lane.ai/docs/setup` | `setup` | `MIGRATE` | Platform setup hub listing connectable platforms and the three ways accounts connect. |
| `https://a1lane.ai/docs/setup/bluesky` | `setup/bluesky` | `MIGRATE` | Bluesky platform setup guide. |
| `https://a1lane.ai/docs/setup/discord` | `setup/discord` | `MIGRATE` | Discord platform setup guide. |
| `https://a1lane.ai/docs/setup/facebook` | `setup/facebook` | `MIGRATE` | Facebook Pages platform setup guide. |
| `https://a1lane.ai/docs/setup/instagram` | `setup/instagram` | `MIGRATE` | Instagram platform setup guide. |
| `https://a1lane.ai/docs/setup/linkedin` | `setup/linkedin` | `MIGRATE` | LinkedIn (personal profiles) platform setup guide. |
| `https://a1lane.ai/docs/setup/mastodon` | `setup/mastodon` | `MIGRATE` | Mastodon platform setup guide. |
| `https://a1lane.ai/docs/setup/pinterest` | `setup/pinterest` | `MIGRATE` | Pinterest platform setup guide. |
| `https://a1lane.ai/docs/setup/telegram` | `setup/telegram` | `MIGRATE` | Telegram platform setup guide. |
| `https://a1lane.ai/docs/setup/threads` | `setup/threads` | `MIGRATE` | Threads platform setup guide. |
| `https://a1lane.ai/docs/setup/tiktok` | `setup/tiktok` | `MIGRATE` | TikTok platform setup guide. |
| `https://a1lane.ai/docs/setup/wordpress` | `setup/wordpress` | `MIGRATE` | WordPress platform setup guide. |
| `https://a1lane.ai/docs/setup/x` | `setup/x` | `MIGRATE` | X platform setup guide. |
| `https://a1lane.ai/docs/setup/youtube` | `setup/youtube` | `MIGRATE` | YouTube platform setup guide. |
| `https://a1lane.ai/docs/unconfirmed` | `unconfirmed` | `MIGRATE` | What Unconfirmed means, why A1 Lane never retries it automatically, and how it probes each platform. |
| `https://a1lane.ai/docs/workspaces` | `workspaces` | `MIGRATE` | What a workspace holds vs what an account holds: one plan, one trial, pooled limits. |

## Additional live `/docs` pages discovered by full-site crawl (not in `sitemap.xml`)

Crawling all 392 reachable public pages on `a1lane.ai` (see `CUTOVER-LINKS.md`) uncovered 6 additional live `/docs` HTML pages linked from `/login/sso` and the `/docs` sidebar that were omitted from `sitemap.xml`. All 6 were migrated in both English and Spanish and wired into `docs.json`:

| Live URL | Mintlify path | Disposition | Notes |
| --- | --- | --- | --- |
| `https://a1lane.ai/docs/sign-in` | `sign-in` | `MIGRATE` | Sign in with Google or Facebook, account linking, unlinking, and availability. |
| `https://a1lane.ai/docs/sso` | `sso` | `MIGRATE` | Single sign-on (OIDC and SAML 2.0) on Pro and Agency plans, domain TXT claim, SP values, and 2FA rules. |
| `https://a1lane.ai/docs/sso/okta` | `sso/okta` | `MIGRATE` | Okta SAML 2.0 and OIDC SSO setup guide. |
| `https://a1lane.ai/docs/sso/entra` | `sso/entra` | `MIGRATE` | Microsoft Entra ID SAML 2.0 SSO setup guide (and why OIDC is refused today). |
| `https://a1lane.ai/docs/sso/google-workspace` | `sso/google-workspace` | `MIGRATE` | Google Workspace SAML 2.0 and OIDC SSO setup guide. |
| `https://a1lane.ai/docs/sso/idp-down` | `sso/idp-down` | `MIGRATE` | Owner recovery steps when an identity provider is down. |
