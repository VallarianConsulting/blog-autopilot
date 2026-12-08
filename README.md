# blog-autopilot

The articles lane of a content operation: theme → research with sources → a draft whose every
claim carries a `[n]` marker → an SEO pass → a human approval gate → publish prep → a **draft
PR** against your site repo. Client-site adapters send an approved article to WordPress,
Shopify or Webflow **as a draft** — going live is a separate, explicit act. **Nothing publishes
without a named human approving the exact text they saw.**

## The safety model (the point of the whole thing)

- **Sourced or refused**: a factual claim with no source is refused, never filled in; a draft
  refuses a marker no sourced claim carries; an uncited claim is reported, not silently
  published.
- **The gate is bound to the text**: `prepare` prints a payload hash; `approve --hash <that
  hash> --approved-by "<name>" --approved-at <iso>` mints an approval only if the hash equals
  the current payload. The content hash covers title and body — any edit after approval needs
  a new approval. Approvals expire after 72 h and are spent on use; the approval key stays
  mode 600.
- **Draft-first everywhere**: the site step opens a DRAFT PR (the merge is the approval); the
  client adapters send drafts and refuse to go live unless `allowLive` is explicitly set.
- **Fail-closed identity gate**: the draft-PR step refuses to run under a CI bot identity or an
  unconfirmable git identity — Vercel blocks previews for commit authors it cannot match to a
  team account, and the preview is the one thing the approver reviews.
- The trust model, stated plainly: the gate proves a named person approved this exact text.
  It does not defend against someone who already controls the operator account.

## What's inside

- `articles/lane.mjs` — the run: research → draft → SEO → publish prep, one item per call.
- `articles/research.mjs` — claim extraction with wording, URL, title and read-date required.
- `articles/article.mjs` — the drafting pass behind a strict-JSON gate (model output is
  untrusted text).
- `articles/seo.mjs` — title ≤60, description ≤155, slug, canonical link.
- `articles/charts.mjs` — one chart per metric citation; a metric that cannot render refuses
  the run.
- `articles/vallarian-publish.mjs` — writes the post into your site repo's blog shape, runs
  its generator, opens the draft PR (`SITE_GH_REPO` required, fail-closed).
- `articles/adapters/` — WordPress, Shopify-blog and Webflow senders: approved article in,
  draft out, one request, approval spent only on success.
- `articles/header-card.mjs` — the post's header card, rasterized with resvg; no rasterizer,
  no image — it refuses rather than faking one.
- `articles/run-daily.mjs` — the daily wake: hand out themes, archive used ones, never
  invents a theme.
- The gate core (`approval.mjs`, `publish.mjs`, `store.mjs`, `steps.mjs`, `llm.mjs`,
  `links.mjs`, `platform-rules.mjs`, `reader.mjs`) ships duplicated so this repo stands alone.

## Setup

1. **Prereqs**: Node ≥ 22 (`node --test`, built-in SQLite) and `npm install` (the only
   dependency is `@resvg/resvg-js`, for the header-card rasterizer).
2. **State**: `ARTICLE_STORE` (the SQLite store), `APPROVAL_KEY` (mode 600),
   `CONTENT_LOOP_DIR` (default `~/.content-loop` — the canonical-route live facts read the
   brands file and store from here).
3. **Writing model** (`llm.mjs`): point `CONTENT_LOOP_LLM_MODEL` / the injectable client at
   your provider; every response goes through the strict-JSON gate.
4. **Publishing**: `SITE_GH_REPO` (the repo the draft PR targets — the live path refuses
   without it) and `CI_BOT_EMAIL` (optional; the identity gate refuses commits made under
   that bot address — set it to your own CI bot).
5. **Client adapters**: per-site credentials from env (`SHOPIFY_TOKEN`, WordPress application
   password, Webflow token) — never committed.
6. **Tests**: `npm test` (`node --test`, hermetic — stubbed fetch, temp SQLite stores, no
   network, no real credentials).

## Measured results

- Full suite: **86 passed, 0 failed, 2 skipped of 88** (`node --test`, Node 24.21, clean
  install). The 2 skips are the live-state facts — they run only when a live brands file and
  store exist, which is the hermetic design.
- The gate's refusal paths are tested by watching them block: wrong hash, edited after
  approval, expired, spent, bad signature, unknown item — each sends nothing and leaves the
  approval unspent.
- The adapters' refusal paths are tested the same way: no approval, no key, edited title or
  body, expired, spent, archived — each makes zero fetch calls.

## Layout

```
articles/          the lane: research, draft, SEO, charts, publish prep, daily wake
articles/adapters/ wordpress / shopify-blog / webflow draft senders
approval.mjs publish.mjs store.mjs steps.mjs llm.mjs links.mjs platform-rules.mjs reader.mjs
                  the duplicated gate core — this repo stands alone
scripts/           check-brand-routes.mjs — canonical route checker (ships with its test)
tests/             the hermetic suite (node --test)
```

---

© Vallarian. All rights reserved.