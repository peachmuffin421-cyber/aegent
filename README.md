# **ÆI Seed Relay** — *Cloudflare Worker Repository*
*Repo:* aei-seed-relay (Cloudflare Workers)
*Sibling repos:* aei-seed-miniapp (GitHub Pages), aei-seed-backend (Heroku worker dyno)

What This Repo Contains

This repository is the sole home of the ÆI Seed crawler Worker. It contains:

· worker.js — the Cloudflare Worker source.
· wrangler.toml — the deployment manifest. name = "aei-seed-relay", main = "worker.js".
· package.json — the Node manifest for wrangler.
· README.md — this file.
· .gitignore — Wrangler build output, Node cruft, secrets.

That is the complete contents of the repo. Nothing builds, nothing bundles.

What This Repo Is Not

This repo is not the backend. It does not contain app.py, does not run a Python process, and does not handle Telegram traffic. It is a stateless HTTP proxy: it receives GET /?url=…, fetches the target URL through Cloudflare's egress IPs, extracts the title + content hash + outbound links, and returns the shaped JSON.

This repo is not the market-data relay. It does NOT dispatch to Kraken, Stooq, Binance, CoinGecko, or Yahoo. It does NOT classify symbols. It does NOT hold the crawl frontier. All crawl logic (frontier, visited set, depth limits, hash lifting to exact Fraction, symbolic-input injection into AEI_Seed.step) lives in app.py.

This repo is not duplicated anywhere. The aei-seed-backend repository does not contain a copy of worker.js, wrangler.toml, or package.json. The backend reaches the relay only over HTTP via its RELAY_URL environment variable. There is exactly one wrangler deploy command in the ÆI Seed system, and it is run from this repo.

Deployment

From this repo's root:

```bash
npm install -g wrangler
wrangler login
wrangler secret put RELAY_KEY   # optional shared-secret gate
wrangler deploy
```

Wrangler prints the deployed URL, e.g.:

```
https://aei-seed-relay.<your-subdomain>.workers.dev
```

Assign that URL to the Heroku backend's RELAY_URL config var:

```bash
heroku config:set RELAY_URL="https://aei-seed-relay.<your-subdomain>.workers.dev" -a your-seed-app-name
```

Contract

The Worker implements the following HTTP contract, which mirrors CrawlerRelayClient.fetch_url in the backend's app.py:

Method Path Returns
GET /health {"ok":true,"service":"aei-crawler-relay","version":"final","gated":<bool>,"endpoints":["GET /?url=<https-url>","GET /health"],"max_html_bytes":524288,"max_links":64,"fetch_timeout_ms":10000,"user_agent":"..."}
GET /?url=<https-url> {"ok":true,"url":"...","title":"...","content_hash":"<sha256-hex>","links":["..."],"text_length":<int>,"fetched_at":"...","provider":"crawler-relay","status":200,"content_type":"...","elapsed_ms":<int>}

On failure:

· {"ok":false,"url":"...","error":"fetch_timeout"|"fetch_error"|"http_<code>"|"invalid_url"|"missing_url"|"method_not_allowed"|"internal_error","detail":"...","status":<int>}

When env.RELAY_KEY is set (via wrangler secret put RELAY_KEY), every non-/health request must carry the X-Relay-Key: <RELAY_KEY> header. The backend's app.py reads RELAY_KEY from its own env and injects the header automatically.

Fetch Semantics

· User-Agent: a Mozilla-compatible crawler UA string.
· Timeout: 10 s via AbortController.
· Redirect: redirect: "follow".
· Body limit: 512 KiB (MAX_HTML_BYTES). Bodies larger than this are truncated before text extraction.
· Content-type filter: non-HTML/XML/text bodies are returned with empty title, empty hash, and empty links, so the crawler can still advance its frontier without polluting the seed loop with garbage hashes.
· Cache: cf.cacheTtl = 60 (best-effort; correctness never depends on cache).

Extraction Semantics

· Title: <title>…</title> → fall back to <h1>…</h1> → fall back to first non-empty text line → fall back to URL. Entity-decoded. Residual tag fragments stripped before returning. Truncated to 200 chars. Strictly the first <title> block's inner text, so malformed pages with multiple <title> tags return the first block only.
· Text hash: SHA-256 of the entity-decoded, tag-stripped, whitespace-collapsed text. The relay never hashes raw HTML, so cosmetic changes (whitespace, tag order) don't invalidate the seed input. The text_length field is the length of exactly this text, matching the hash input byte-for-byte.
· Links: <a href>, <link href>, <script src>, <img src>, <form action> attributes. Resolved against the base URL. javascript:, mailto:, tel:, data:, blob:, and #fragment are filtered. Duplicates deduped by URL-minus-fragment. Max 64 links. Script and style blocks are pre-stripped before the link extractor runs, so string literals in JS/CSS cannot pollute the link list.

Verification

```bash
curl "https://aei-seed-relay.<sub>.workers.dev/health"
# → {"ok":true,"service":"aei-crawler-relay","version":"final",
#    "gated":false,"endpoints":[...],"max_html_bytes":524288,
#    "max_links":64,"fetch_timeout_ms":10000,"user_agent":"..."}

curl "https://aei-seed-relay.<sub>.workers.dev/?url=https://en.wikipedia.org/wiki/Riemann_hypothesis"
# → {"ok":true,"url":"https://en.wikipedia.org/wiki/Riemann_hypothesis",
#    "title":"Riemann hypothesis - Wikipedia",
#    "content_hash":"<sha256-hex>",
#    "links":["https://en.wikipedia.org/wiki/...",...],
#    "text_length":<int>,"fetched_at":"...","provider":"crawler-relay",
#    "status":200,"content_type":"text/html; charset=UTF-8","elapsed_ms":<int>}
```

If you set RELAY_KEY, the second command requires the header:

```bash
curl -H "X-Relay-Key: <RELAY_KEY>" "https://aei-seed-relay.<sub>.workers.dev/?url=https://en.wikipedia.org/wiki/Riemann_hypothesis"
```

Update Workflow

```bash
# edit worker.js
git add worker.js
git commit -m "Wrap fetch handler in export default"
git push origin main
wrangler deploy
# Cloudflare redeploys in ~5 s
```

Rotating the shared secret:

```bash
wrangler secret put RELAY_KEY
# paste new value
heroku config:set RELAY_KEY="<same value>" -a your-seed-app-name
```

Cross-Repo Coordination

· aei-seed-miniapp (GitHub Pages) — the frontend. Never talks to this repo directly; talks to aei-seed-backend via ?backend= or DEFAULT_BACKENDS.
· aei-seed-backend (Heroku worker dyno) — the Python bot + bridge. Reads this repo's deployed URL from its RELAY_URL env var.
· aei-seed-relay (this repo) — the Cloudflare Worker. Stateless.

The three repos deploy independently. No coordination is needed between frontend pushes, backend pushes, and relay pushes.

Critical. Do not copy worker.js, wrangler.toml, or package.json into the aei-seed-backend repo. Doing so would create a second wrangler deploy target pointing at the same Cloudflare Worker named aei-seed-relay, and the two copies could drift. This repo is the single source of truth.

License

UNLICENSED — proprietary. © Natalia Tanyatia 2025.