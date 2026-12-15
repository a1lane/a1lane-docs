# BATCH2-DONE: A1 Lane docs batch 2

Branch `migration/dev-docs-batch-2` (worktree `~/agy-lanes/a1lane-docs-batch2`), base `e87441c` (main). PR to `main`; not merged by this lane.

## Done criteria and evidence

- [x] **1. Branch pushed; its head is the worktree head.** Every commit batch was pushed with `git push` to `origin/migration/dev-docs-batch-2`. This file is the last commit; after its push, `git rev-parse HEAD` equals `git rev-parse origin/migration/dev-docs-batch-2` (checked before opening the PR).

- [x] **2. Files exist; spec parses with `openapi` starting "3.".**
  - 19 tool pages in `mcp/tools/`: `list_accounts`, `get_workspace`, `get_platform_schema`, `search_instagram_audio`, `list_posts`, `add_media`, `list_media`, `save_draft`, `submit_batch`, `publish_post`, `repeat_post`, `remove_post`, `manage_accounts`, `get_receipt`, `resolve_attention`, `get_analytics`, `list_post_comments`, `reply_to_comment`, `report_problem` (audit: "tool page files present: 19 / 19"; the directory holds exactly these 19 files).
  - `agents.mdx`, `clients/claude-code.mdx`.
  - `api-reference/openapi.json`: parses; `openapi` = `3.1.0`; `info.title` "A1 Lane API", `info.version` "1.0.0"; servers `https://a1lane.ai`. Redocly lint: "Your API description is valid" (warnings only: no tag descriptions, no operationIds, no 2xx responses, because the live page states none).
  - `api-reference/introduction.mdx`: one added section, "Scoped public spec"; existing wording unchanged (diff is 4 added lines).

- [x] **3. `docs.json` parses and names every new page exactly once.** Audit: "docs.json parses: yes"; "new pages in navigation exactly once: True (21 pages)"; "every navigation page has a file: True". MCP tab: groups Working with agents, Orient, Prepare, Schedule and manage, Verify and recover, Measure, Respond, Report a problem (live taxonomy order). Clients tab: `clients/claude-code` first in Editors and terminals. `mint validate`: build passed (one pre-existing warning in `index.mdx`, untouched). `mint broken-links`: no broken links found.

- [x] **4. PR open to `main`** with pages added, spec counts and source sections, and the omission with its reason (see the PR body).

- [x] **5. This file is the last commit.**

## Grep audit results (run over every file changed since `e87441c`)

| Audit | Result |
| --- | --- |
| Bracketed placeholders: a less-than sign followed by a lowercase word, outside code fences and code spans, in new/changed MDX/MD files | **0 hits** |
| Em-dashes in new/changed MDX pages | **0 hits** |
| Image embeds or screenshots in new/changed MDX pages | **0 hits** |
| Spec operations whose method+path is not a row in the `sources/api.txt` route tables | **0** |
| Spec operations whose summary differs from the live page's wording | **0** |
| Routes in `sources/api.txt` tables | 312 (matches the page's "312 routes on this request") |
| Spec | **269 paths, 311 operations** |
| Source routes not in the spec | 1: `* /api/v1/workspaces/{ws}/posts/{id}/autosave` (see omissions) |

## Spec details

- Source: only the route tables of `sources/api.txt` (method, path, summary, section heading). Nothing from any other source contributes a route.
- 66 source sections, used as tags: 46 "Workspace" sections (tenant routes under `/api/v1/workspaces/{ws}`) plus auth, engagement, health, invites, link page, mcp, me, notice, oauth, oauth2, plans, platforms, ready, receipts, review, status, support, upload links, well-known, workspaces.
- Security: HTTP bearer, described as a session token (`ses_…`) or workspace API token (`plt_…`) with scopes read, write, publish. `security: []` only on the three routes the page marks "no token": `GET /api/v1/status`, `GET /api/v1/health`, `GET /api/v1/health/db`.
- Responses per operation: shared `{error, detail}` error (`default`), 402 with `detail.code = plan_limit`, and 404 on tenant routes ("a workspace you cannot see is a 404"). No request or response body schemas: the page states none.
- Path parameters are declared from the path templates (name, in path, required, string) because OpenAPI requires them; no descriptions are added.

## Omissions and judgment calls

- **Omitted:** `* /api/v1/workspaces/{ws}/posts/{id}/autosave`. The live page lists its method as `*`, which OpenAPI cannot express, and no source names a concrete method for it. Omitted rather than guessed.
- **`* /mcp/v1`** is included as POST, because the sources state "Streamable HTTP, JSON-RPC over POST" (`sources/mcp.txt`); the operation carries `x-a1lane-listed-method: "*"` to record the page's listing.
- **Em-dashes in the spec:** 15 route summaries contain an em-dash on the live page, several of them truncated mid-sentence there. They are kept verbatim because the brief requires summaries exactly as the live page words them. HQ may prefer them rewritten; the MDX pages contain none.
- **Tool pages:** source text is transcribed verbatim. The one em-dash in the source (`save_draft`, `media_ids` note) became a semicolon. JSON fragments in prose are wrapped in code spans so MDX does not parse them. The source gives example arguments for every tool but no example results, so each page has an "Example arguments" block and no result block. "What it returns" quotes the source's own return sentences; where the source gives none (`save_draft`, `repeat_post`, `resolve_attention`), the page quotes what other parts of the same reference say and states that the result fields are not listed.
- **Agents page:** em-dashes in the source became colons or commas; the receipt is labelled "Sample" as in the source; empty "Asked for" cells stand for the source's dash.
- **Claude Code page:** commands follow Claude Code's own MCP documentation (`claude mcp add --transport http`, `/mcp` then Authenticate, `claude mcp list`, `--scope user`, `--header` for the token fallback). It carries the same not-yet-tested Note as the Gemini CLI and Codex CLI pages.
- **`.mintignore`:** `PLAN.md` and `BATCH2-DONE.md` were added so the lane's working files never build as pages.
