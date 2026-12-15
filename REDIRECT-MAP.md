# Redirect map (`a1lane.ai/docs` to `docs.a1lane.ai`)

Deliverable for HQ cutover. **No redirects are applied in this repo or on `a1lane.ai`.**
Every one of the **38** live `/docs` URLs from `https://a1lane.ai/sitemap.xml` (crawled 2026-12-14) is listed below.

- **Redirect rows:** 37 (6 previously migrated in batches 1 and 2, plus 31 migrated in this PR).
- **Stays on `a1lane.ai`:** 1 (`/docs/product-changelog`).
- **Total:** 38 (matches `MIGRATION-INVENTORY.md` and `https://a1lane.ai/sitemap.xml`).

| Old URL (`a1lane.ai`) | New URL (`docs.a1lane.ai`) | Disposition | Notes |
| --- | --- | --- | --- |
| `https://a1lane.ai/docs` | `https://docs.a1lane.ai/` | Redirect (301) | Maps to `index.mdx`. |
| `https://a1lane.ai/docs/agents` | `https://docs.a1lane.ai/agents` | Redirect (301) | Maps to `agents.mdx`. |
| `https://a1lane.ai/docs/api` | `https://docs.a1lane.ai/api-reference/introduction` | Redirect (301) | Maps to `api-reference/introduction.mdx` (scoped spec at `api-reference/openapi.json`; webhooks split to `/webhooks`). |
| `https://a1lane.ai/docs/assistant-posting` | `https://docs.a1lane.ai/assistant-posting` | Redirect (301) | Maps to `assistant-posting.mdx`. |
| `https://a1lane.ai/docs/billing` | `https://docs.a1lane.ai/billing` | Redirect (301) | Maps to `billing.mdx`. |
| `https://a1lane.ai/docs/changelog` | `https://docs.a1lane.ai/changelog` | Redirect (301) | Maps to `changelog.mdx`. |
| `https://a1lane.ai/docs/cli` | `https://docs.a1lane.ai/cli` | Redirect (301) | Maps to `cli.mdx`. |
| `https://a1lane.ai/docs/composer` | `https://docs.a1lane.ai/composer` | Redirect (301) | Maps to `composer.mdx`. |
| `https://a1lane.ai/docs/delivery` | `https://docs.a1lane.ai/delivery` | Redirect (301) | Maps to `delivery.mdx`. |
| `https://a1lane.ai/docs/engagement` | `https://docs.a1lane.ai/engagement` | Redirect (301) | Maps to `engagement.mdx`. |
| `https://a1lane.ai/docs/getting-started` | `https://docs.a1lane.ai/getting-started` | Redirect (301) | Maps to `getting-started.mdx`. |
| `https://a1lane.ai/docs/how-publishing-works` | `https://docs.a1lane.ai/how-publishing-works` | Redirect (301) | Maps to `how-publishing-works.mdx`. |
| `https://a1lane.ai/docs/mcp` | `https://docs.a1lane.ai/mcp/overview` | Redirect (301) | Maps to `mcp/overview.mdx` (19 per-tool pages under `/mcp/tools/*`, errors at `/mcp/errors`). |
| `https://a1lane.ai/docs/mcp-clients` | `https://docs.a1lane.ai/quickstart` | Redirect (301) | Maps to `quickstart.mdx` (22 client guides under `/clients/*`). |
| `https://a1lane.ai/docs/migrate` | `https://docs.a1lane.ai/migrate` | Redirect (301) | Maps to `migrate.mdx`. |
| `https://a1lane.ai/docs/platform-matrix` | `https://docs.a1lane.ai/platform-matrix` | Redirect (301) | Maps to `platform-matrix.mdx`. |
| `https://a1lane.ai/docs/product-changelog` | stays | Stays (`NOT-RELEVANT`) | Live "What's new" product changelog generated from app build records; duplicates the in-app changelog and would drift as static docs. |
| `https://a1lane.ai/docs/prove-it-published` | `https://docs.a1lane.ai/prove-it-published` | Redirect (301) | Maps to `prove-it-published.mdx`. |
| `https://a1lane.ai/docs/queues` | `https://docs.a1lane.ai/queues` | Redirect (301) | Maps to `queues.mdx`. |
| `https://a1lane.ai/docs/rate-limits` | `https://docs.a1lane.ai/rate-limits` | Redirect (301) | Maps to `rate-limits.mdx`. |
| `https://a1lane.ai/docs/read-back-experiments` | `https://docs.a1lane.ai/read-back-experiments` | Redirect (301) | Maps to `read-back-experiments.mdx`. |
| `https://a1lane.ai/docs/receipts-by-platform` | `https://docs.a1lane.ai/receipts-by-platform` | Redirect (301) | Maps to `receipts-by-platform.mdx`. |
| `https://a1lane.ai/docs/setup` | `https://docs.a1lane.ai/setup` | Redirect (301) | Maps to `setup.mdx`. |
| `https://a1lane.ai/docs/setup/bluesky` | `https://docs.a1lane.ai/setup/bluesky` | Redirect (301) | Maps to `setup/bluesky.mdx`. |
| `https://a1lane.ai/docs/setup/discord` | `https://docs.a1lane.ai/setup/discord` | Redirect (301) | Maps to `setup/discord.mdx`. |
| `https://a1lane.ai/docs/setup/facebook` | `https://docs.a1lane.ai/setup/facebook` | Redirect (301) | Maps to `setup/facebook.mdx`. |
| `https://a1lane.ai/docs/setup/instagram` | `https://docs.a1lane.ai/setup/instagram` | Redirect (301) | Maps to `setup/instagram.mdx`. |
| `https://a1lane.ai/docs/setup/linkedin` | `https://docs.a1lane.ai/setup/linkedin` | Redirect (301) | Maps to `setup/linkedin.mdx`. |
| `https://a1lane.ai/docs/setup/mastodon` | `https://docs.a1lane.ai/setup/mastodon` | Redirect (301) | Maps to `setup/mastodon.mdx`. |
| `https://a1lane.ai/docs/setup/pinterest` | `https://docs.a1lane.ai/setup/pinterest` | Redirect (301) | Maps to `setup/pinterest.mdx`. |
| `https://a1lane.ai/docs/setup/telegram` | `https://docs.a1lane.ai/setup/telegram` | Redirect (301) | Maps to `setup/telegram.mdx`. |
| `https://a1lane.ai/docs/setup/threads` | `https://docs.a1lane.ai/setup/threads` | Redirect (301) | Maps to `setup/threads.mdx`. |
| `https://a1lane.ai/docs/setup/tiktok` | `https://docs.a1lane.ai/setup/tiktok` | Redirect (301) | Maps to `setup/tiktok.mdx`. |
| `https://a1lane.ai/docs/setup/wordpress` | `https://docs.a1lane.ai/setup/wordpress` | Redirect (301) | Maps to `setup/wordpress.mdx`. |
| `https://a1lane.ai/docs/setup/x` | `https://docs.a1lane.ai/setup/x` | Redirect (301) | Maps to `setup/x.mdx`. |
| `https://a1lane.ai/docs/setup/youtube` | `https://docs.a1lane.ai/setup/youtube` | Redirect (301) | Maps to `setup/youtube.mdx`. |
| `https://a1lane.ai/docs/unconfirmed` | `https://docs.a1lane.ai/unconfirmed` | Redirect (301) | Maps to `unconfirmed.mdx`. |
| `https://a1lane.ai/docs/workspaces` | `https://docs.a1lane.ai/workspaces` | Redirect (301) | Maps to `workspaces.mdx`. |

## Additional live `/docs` pages discovered via site crawl (not in `sitemap.xml`)

| Old URL (`a1lane.ai`) | New URL (`docs.a1lane.ai`) | Disposition | Notes |
| --- | --- | --- | --- |
| `https://a1lane.ai/docs/sign-in` | `https://docs.a1lane.ai/sign-in` | Redirect (301) | Maps to `sign-in.mdx` (and `es/sign-in.mdx`). |
| `https://a1lane.ai/docs/sso` | `https://docs.a1lane.ai/sso` | Redirect (301) | Maps to `sso.mdx` (and `es/sso.mdx`). |
| `https://a1lane.ai/docs/sso/entra` | `https://docs.a1lane.ai/sso/entra` | Redirect (301) | Maps to `sso/entra.mdx` (and `es/sso/entra.mdx`). |
| `https://a1lane.ai/docs/sso/google-workspace` | `https://docs.a1lane.ai/sso/google-workspace` | Redirect (301) | Maps to `sso/google-workspace.mdx` (and `es/sso/google-workspace.mdx`). |
| `https://a1lane.ai/docs/sso/idp-down` | `https://docs.a1lane.ai/sso/idp-down` | Redirect (301) | Maps to `sso/idp-down.mdx` (and `es/sso/idp-down.mdx`). |
| `https://a1lane.ai/docs/sso/okta` | `https://docs.a1lane.ai/sso/okta` | Redirect (301) | Maps to `sso/okta.mdx` (and `es/sso/okta.mdx`). |

## New pages on `docs.a1lane.ai` (no prior `/docs/*` URL)

These five pages were created from verified content across the live `/docs` sources to improve navigation, user recovery and search discoverability:

- `https://docs.a1lane.ai/concepts` (`concepts.mdx`)
- `https://docs.a1lane.ai/webhooks` (`webhooks.mdx`, extracted from the webhook and account-health sections of live `/docs/api`)
- `https://docs.a1lane.ai/troubleshooting` (`troubleshooting.mdx`)
- `https://docs.a1lane.ai/mcp/errors` (`mcp/errors.mdx`, extracted from the server errors and `fix_hint` table of live `/docs/mcp`)
- `https://docs.a1lane.ai/support` (`support.mdx`)
