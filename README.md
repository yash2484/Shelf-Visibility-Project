# Quick-Commerce Shelf Visibility

Two Python pipelines that track where a brand's products appear in quick-commerce search results, store by store and keyword by keyword.

- **Zepto crawler** (`part1/`) pulls live Zepto search results for three Bengaluru localities through Zepto's official MCP server and exports one CSV row per result.
- **Peakfuel monitor** (`part2/`) crawls a fault-injecting mock marketplace into SQLite, grades every store/keyword/day cell for trustworthiness, and serves a React dashboard with an ask-box that answers in exact, traceable numbers.

The two parts share no code or data.

**Stack:** Python 3.11, asyncio, httpx, MCP Python SDK, Pydantic, SQLite, FastAPI, React, Vite, Tailwind, OpenAI or Anthropic API.

---

## Zepto crawler

For each of 3 localities × 10 keywords, the crawler binds the account's delivery location to that locality's store, pages through search results to the end, resolves the brand of every product, and writes position, price, stock, sponsored flag and store ID per row.

Results from the 2026-11-30 run, in [`part1/output/`](part1/output/):

| Measure | Value |
|---|---|
| Searches | 30 of 30 complete |
| Result rows | 2,633 (30 to 130 per search) |
| Unique products | 1,277, all with a resolved brand |
| In-search repeats flagged | 44 |
| Max Protein (target brand) rows | 89 |

### Getting the data

I tried Zepto's storefront first. zepto.com sends its API calls through a Partytown service worker, so DevTools and CDP on the page never saw them. Search results arrive as a 200 KB React Server Components payload, location travels in four cookies tied to a store ID, and AWS WAF answers plain HTTP clients with a JavaScript challenge whose token only a browser can mint. Calling that from Python would have put a browser in every crawl.

Zepto also runs an official MCP server (`mcp.zepto.co.in`). The crawler calls it as an MCP client over HTTP: `get_location_serviceability` binds a latitude and longitude to a store, `search_products` pages the results, and `get_product_details` supplies the brand. Before trusting the location binding I tested it: the same search at two localities returned a different store product ID on every row, and a repeat call four minutes later came back byte-identical.

The cost: the MCP is not the endpoint the storefront calls, and it has the gaps listed below. [`DECISIONS.md`](DECISIONS.md) (D01) and [`RESEARCH.md`](RESEARCH.md) record both routes.

### Engineering details

- **Read-only by construction.** Zepto's MCP server can also edit carts and place orders. The client refuses every tool except the three above, and login requests read scopes only.
- **Store drift detection.** Zepto holds the delivery location per account, not per connection, so another session can move the crawler's store mid-run. The crawler re-binds and re-checks the store before every keyword, then spot-checks one product's store-specific ID after each search. A mismatch sets the pages aside and fetches the search again.
- **Rate limits.** Calls run at least 3 seconds apart, with backoff. The MCP SDK hides HTTP status and `Retry-After` from tool errors, so an httpx response hook reads them off the raw response.
- **End of results.** Rows can shift between pages, so a single empty page can sit mid-list. A search ends at the first empty page only once the page after it is also empty, with a cap of 30 pages.
- **Resume.** Each page lands on disk as raw JSON before the next request. Rerunning `crawl` skips saved pages.
- **Circuit breaker.** After 5 calls in a row exhaust their retries, the crawl exits with code 3 and keeps what it saved.

### Known gaps

- `sponsored` comes from Zepto's `isAd` flag, which was false on all 2,633 rows. The MCP may not mark ads at all, so treat sponsored data as unmeasured.
- MCP search appears to leave out out-of-stock products, so `in_stock` reads `yes` on every row. The CSV can't show stock-outs.
- The first run takes about 75 minutes: roughly 270 searches plus about 1,000 one-time brand lookups, 3 seconds apart. Later runs reuse the brand cache.

---

## Peakfuel monitor

A brand manager wants one answer each morning: where did we lose shelf space overnight, and to whom? The source here is QuickShelf, a mock quick-commerce API with 12 stores across Bengaluru and Pune, 12 keywords and 14 days of history. It fails the way real sources do:

- 4% of requests return `200 OK` with an empty result list and no `total` field
- 3% return a transient 500
- a 12 req/s rate limit answers with 429 and `Retry-After`
- one Pune store stalls for 8 seconds on 30% of requests
- one store is an alias of another, with the same coordinates and results
- on Nov 9, pages 2 and 3 return 502 for five Bengaluru stores
- one keyword is empty in Pune for real

The pipeline has to tell a real zero from a failed fetch, and show which one you're looking at.

### Architecture

```
QuickShelf API ─► crawler ─────► SQLite ──────► analytics ─► FastAPI ─┬─► React dashboard
                  async,         raw bytes,     trust-aware           └─► ask-box
                  resumable      pages, cells   metrics
```

**Crawler.** One sequential worker per store, a global request pacer and a shared `Retry-After` cooldown. Each request records its endpoint, timing, HTTP status, outcome and exact response bytes, and each page gets at most three attempts. Resume reads accepted pages from the database, so you can kill the process at any point and rerun the same command.

**Coverage states.** Every store/keyword/day cell exists in the database before the first request and starts as `missing`.

| State | Meaning |
|---|---|
| `complete` | Every page accepted, totals match |
| `partial` | Page 1 accepted, later pages failed |
| `soft_fail_resolved` | Empty 200 without `total`, recovered on retry |
| `genuine_empty` | Valid response with `total: 0` |
| `missing` | No accepted page 1 |

A partial cell counts toward first-screen metrics but not full-search metrics. The dashboard draws missing data as a gap, never as zero, and keeps organic and sponsored visibility in separate channels.

**Ask-box.** The model turns a question into a structured intent. The server validates that intent against an allowlist, runs approved parameterized SQL, and writes the numbers into the answer itself. The model never sees metrics, raw responses or SQL, so it has no way to supply a figure. Each answer carries its SQL, parameters, scope, coverage and source attempt IDs. Refusals and malformed model output come back as clarifying questions.

I picked this over RAG because the questions are aggregations ("which stores lost organic share since Monday?"), and retrieval over text chunks can't guarantee the arithmetic.

**Storage.** I measured 42 real responses before choosing a format: mean 1,182 bytes, max 1,497. A full crawl projects to about 6.6 MB of raw bodies, small enough for SQLite BLOBs. That means no service to run, one file to back up, and attempt links that stay portable.

**Dashboard.** Five pages (Today, Visibility, Shelf moves, Stock, Data trust) share one scope bar for dates, city, stores, keywords and depth. Every number has an Evidence button that opens the SQL, parameters and rows behind it. Press `/` on any page to open the ask-box.

### What the full crawl found

A 14-day crawl, force-killed partway and resumed against the same database, settled all 1,848 cells in 5,643 request attempts:

| Status | Cells |
|---|---|
| `complete` | 1,548 |
| `soft_fail_resolved` | 173 |
| `genuine_empty` | 70 |
| `partial` | 57 |

The acceptance script ([`part2/scripts/verify_acceptance.py`](part2/scripts/verify_acceptance.py)) checked the database for the patterns hidden in the source:

- The Nov 9 outage left 55 partial cells. That day, 132 cells stay eligible for first-screen metrics and 77 for full-search.
- All 70 Pune `matcha powder` cells are genuine empties, not failures.
- From Nov 11, competitor Brawn holds sponsored slots 1 and 5 on `protein bar` and `energy bar` in Bengaluru (96 rows).
- From Nov 11, Peakfuel's hero protein bar is out of stock in Whitefield and Jayanagar (16 rows).
- The alias store never reaches the metrics.

Full output: [`part2/ACCEPTANCE-QUESTIONS.md`](part2/ACCEPTANCE-QUESTIONS.md).

### Running it nightly

The current design targets one host and one crawler per database. At 40 stores × 150 keywords × 4 runs a day, about 72,000 page requests, I would add a scheduler, a shared Redis token bucket for the rate limit, Postgres with day-partitioned tables in place of SQLite, pre-computed daily rollups for the dashboard, and alerts on weighted coverage, partial-cell rate and 429/500 rates.

---

## Running it

You need Python 3.11+, [uv](https://docs.astral.sh/uv/) and Node.js 18+. The commands below are PowerShell. Run each service in its own terminal.

### Zepto crawler

Needs a Zepto account (phone number and OTP).

```powershell
cd part1
uv sync
uv run python -m zepto_crawl login    # browser sign-in, once
uv run python -m zepto_crawl check    # confirms the three tools exist
uv run python -m zepto_crawl crawl    # all 30 searches; rerun to resume
uv run python -m zepto_crawl export   # CSV and coverage report into output/
```

Don't use Zepto's MCP anywhere else while a crawl runs. It shares the account's delivery location and can switch the crawler's store.

### Peakfuel monitor

1. Start the mock server from the repository root:

   ```powershell
   python relevant-docs/quickshelf_mock.py    # http://127.0.0.1:8765
   ```

2. Crawl from `part2/`:

   ```powershell
   cd part2
   uv sync --locked --python 3.11
   New-Item -ItemType Directory -Force data | Out-Null
   uv run peakfuel crawl --db data/peakfuel.sqlite3 --start 2026-11-01 --end 2026-11-14
   uv run peakfuel status --db data/peakfuel.sqlite3
   ```

3. Start the API from `part2/`. The dashboard works without a model key; the ask-box needs one.

   ```powershell
   $env:PEAKFUEL_DB = (Resolve-Path data/peakfuel.sqlite3).Path
   $env:ANTHROPIC_API_KEY = "<your key>"      # or OPENAI_API_KEY
   $env:PEAKFUEL_MODEL = "<model id>"         # required, no default
   uv run uvicorn peakfuel.api:app --host 127.0.0.1 --port 8000
   ```

   With both provider keys set, also set `PEAKFUEL_PROVIDER` to `openai` or `anthropic`.

4. Start the dashboard from `part2/frontend/`:

   ```powershell
   npm ci
   npm run dev                                 # http://127.0.0.1:5173
   ```

### Tests

```powershell
cd part1
uv run pytest
uv run ruff check .
```

```powershell
cd part2
uv run pytest -q
uv run ruff check src tests
uv run mypy src
uv run python scripts/verify_acceptance.py --db data/peakfuel.sqlite3
```

```powershell
cd part2/frontend
npm test
npm run typecheck
npm run lint
```

With the API and dashboard running, `python scripts/browser_acceptance.py` (from `part2/`) drives the real UI in a browser.

---

## Repository layout

| Path | Contents |
|---|---|
| `part1/` | Zepto crawler, tests, exported CSV and coverage report |
| `part2/` | Peakfuel pipeline: backend in `src/peakfuel/`, React app in `frontend/`, verifiers in `scripts/` |
| `relevant-docs/` | Problem brief, QuickShelf API spec and mock server |
| `DECISIONS.md` | Design decisions with alternatives and reasons |
| `RESEARCH.md` | Notes from probing Zepto's storefront and MCP, and the decoded mock behaviour |
| `zepto-mcp-audit/` | Raw replies from the first MCP audit |
| `docs/`, `Netr-AI-Chat-Session-*` | AI pair-programming session logs |

## Background

I built this in November 2026 as a take-home exercise for a founding-engineer role. The brief, the QuickShelf API spec and the mock server in `relevant-docs/` came with the exercise. I wrote the rest with AI pair-programming; the session logs are in the repo.
