# Plan: A1 Lane full docs migration, enhancement, Postiz benchmark, and SEO

Branch: `migration/full-docs` (branched from `migration/dev-docs-batch-2` at `18b74d7`).
Worktree: `~/agy-lanes/a1lane-docs-full`.
Deliverable: ONE open PR to `main`. Never merge. Note in the PR body if PR #5 (batch 2) has not merged yet.

## Rules carried over from batch 2
- Content comes ONLY from the live `/docs` pages crawled into `~/box-browser/docs-full-lane/sources/` and existing repo pages. Never invent claims. Never fetch or read `dheerajitbhu/A1Lane`.
- Canonical sentence verbatim where an intro needs it: "A1 Lane is a social publishing service: draft, schedule and publish posts and videos to 12 platforms, plus 5 community connectors, and every post gets a delivery receipt read back from the platform and verified live."
- OpenAPI: keep batch 2's scoped `api-reference/openapi.json` byte-for-byte unchanged (269 paths, 311 operations). Do not widen it.
- No screenshots or image embeds, no em-dashes in public copy, no angle-bracket placeholders in MDX prose.

## Execution phases (incremental commits, pushed per phase)

1. **Plan and ignore config (this commit):** Write `PLAN.md` and update `.mintignore` so lane working/report Markdown files (`PLAN.md`, `BATCH2-DONE.md`, `MIGRATION-INVENTORY.md`, `REDIRECT-MAP.md`, `POSTIZ-EVALUATION.md`, `POSTIZ-JUDGEMENT.md`, `EXPANSION-DONE.md`, `FULL-DONE.md`) are not built as docs pages.
2. **Step 1a: Crawl and Inventory:** Script-fetch `https://a1lane.ai/sitemap.xml`, extract every `/docs` URL (38 URLs including `/docs` and `/docs/setup/*`), fetch each page, strip nav/script/style/footer boilerplate into `~/box-browser/docs-full-lane/sources/SLUG.txt` (preserving headings, tables, lists, links, and code blocks). Inspect every fetched page and commit `MIGRATION-INVENTORY.md` mapping all 38 live URLs to `MIGRATED`, `MIGRATE`, or `NOT-RELEVANT` with plain reasons.
3. **Step 1b: Full Migration:** Convert every `MIGRATE` page into faithful MDX with parallel paths (e.g. `delivery.mdx`, `setup/youtube.mdx`), verifying existing batch 1/2 pages against the crawled sources and fixing only clear factual mismatches. Commit in clean batches:
   - Batch A: Using A1 Lane core guides (getting-started, composer, queues, migrate, engagement, billing, workspaces)
   - Batch B: Delivery, receipts, platform matrix, limits, and explainers (delivery, prove-it-published, platform-matrix, assistant-posting, receipts-by-platform, rate-limits, how-publishing-works, unconfirmed, read-back-experiments)
   - Batch C: Platform setup overview and 13 platform setup guides (`setup.mdx` + `setup/*.mdx`)
   - Batch D: Remaining relevant developer docs (e.g. `changelog.mdx` / `product-changelog.mdx` per inventory disposition) and initial `docs.json` navigation so every page appears once.
4. **Founder Addition Part 1: Independent Postiz Evaluation (before enhancement):** Inspect Postiz's live documentation (`docs.postiz.com` / `gitroomhq/postiz-docs`) across coverage, structure/navigation, getting-started quality, per-feature depth, discoverability/search, SEO surface, and explicit weaknesses/gaps. Commit `POSTIZ-EVALUATION.md` with concrete, checkable scorecard criteria before starting Step 2.
5. **Step 2: Enhance for Users:**
   - Organize `docs.json` navigation coherently following the live docs grouping (Using A1 Lane / For developers) and user journey (getting started -> connect accounts/assistants -> scheduling/composing -> delivery and receipts -> plans and billing -> developers) while addressing scorecard opportunities.
   - Strengthen getting-started flows (`index.mdx`, `quickstart.mdx`, `getting-started.mdx`) to link onward to account setup, composing/scheduling, and receipts. Replace deprecated `<CardGroup>` in `index.mdx` with `<Columns>`.
   - Add relative cross-links across migrated pages wherever a page's text references another migrated topic.
   - Resolve duplicated or contradictory statements (keep fuller version + link; more specific live page governs; record every resolution for the PR body).
   - Collect any improvements that would require a new public claim under "For HQ" instead of writing them.
6. **Step 3: SEO Pass and Redirect Map:**
   - Audit every `.mdx` page (new and existing) for accurate frontmatter `title` and `description` drawn from page content, single H1 (frontmatter title only), clean `##` / `###` hierarchy, and zero broken links.
   - Verify `docs.json` navigation against all `.mdx` files (1:1 match, zero orphans).
   - Commit `REDIRECT-MAP.md` covering every live `/docs` URL (`https://a1lane.ai/docs/...` -> `https://docs.a1lane.ai/...` or `stays` with reason).
7. **Founder Addition Part 2: Judge After Work and Fix Gaps:**
   - Evaluate finished docs against every criterion in `POSTIZ-EVALUATION.md` with verifiable evidence.
   - Fix any gaps that can be closed truthfully from existing sources without adding unsourced claims; flag anything requiring product/claim decisions to HQ.
   - Commit `POSTIZ-JUDGEMENT.md` with the criterion / Postiz state / our state / verdict table.
8. **Final Audits, DONE Sentinels, and PR:**
   - Run grep audits (angle-bracket placeholders outside fences, em-dashes in new/changed MDX, images/screenshots, OpenAPI spec unchanged from batch 2, navigation 1:1 check, `mint validate`, `mint broken-links`).
   - Final commit adds `EXPANSION-DONE.md` and `FULL-DONE.md` mapping every done criterion to its evidence.
   - Push `migration/full-docs`, verify `HEAD == origin/migration/full-docs`, and open ONE PR to `main` via `gh pr create`.
