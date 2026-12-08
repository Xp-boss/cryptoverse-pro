# Code review — CryptoVerse Pro Phase 1

**Reviewed:** `index.html` at `c968c23629b0` ("Rename github-pages-index.html to index.html"), i.e. the single-file app from `8b56386` (1731 lines: CSS, HTML shell, and ~1350 lines of inline `type="module"` JS in IIFE "modules").
**Method:** line-by-line read, plus a throwaway Node 22 harness that extracts the inline script and stubs `document`/`window`/`fetch` so the HTTP, limiter, normalizer and service modules can be exercised deterministically. Provider endpoints are not reachable from this sandbox, so findings about third-party APIs are based on code reading, not live traffic.
**Verdict:** **Request changes.** The architecture is clean for a Phase 1 (dependency-free, hash routing, declarative DOM construction with `textContent`, explicit cache/staleness metadata, conservative API quotas), but the rate-limiting + HTTP layers undermine the app's stated goal of "strict adherence to free-tier API limits to prevent IP bans" and there are a few correctness/UX bugs in the request lifecycle. No code was changed as part of this review, so all line numbers below refer to the reviewed commit.

---

## What's good

- Data is inserted with `textContent`/DOM APIs throughout — no `innerHTML` with provider data, so no obvious XSS sink.
- Token-bucket limiter (`__m_ratelimiter`, lines 390–775) is lazy, timer-free, validates config/cost, and has a clean snapshot/stats API.
- Cache layer returns `{ value, ageMs, stale }` and the service layer degrades to `source: 'stale'` with `fetchedAt`, which is the right shape for honest freshness reporting.
- Normalizers (`__m_normalize`, lines 1161–1232) are defensive; formatters guard non-finite values with "Unavailable".
- Hash routing is the right choice for GitHub Pages; responsive sidebar/footer layout and the "not financial advice" disclaimer are in place.

---

## Findings (ordered by severity)

| # | Severity | Area | Summary |
|---|----------|------|---------|
| H1 | High | rate limit / HTTP | Retries and host fallback bypass the limiter: 3–6 real requests per token |
| H2 | High | HTTP | Timeout only covers headers; a stalled body hangs forever and poisons GET dedup |
| H3 | High | HTTP | `AbortSignal` is ignored when already aborted or aborted during a retry wait |
| H4 | High | rate limit / persistence | Limiter and cache are per-tab, in-memory state: reload/multi-tab defeats the quota |
| H5 | Medium | rate limit | Binance "request weight" quota modelled as 1 token per call; `cost` never used |
| M1 | Medium | UX / status | Loading shown as "UNAVAILABLE"; stale shown as "CACHED"; skeleton/delayed styles dead |
| M2 | Medium | services | Stale fallback is delayed by the limiter wait; `RATE_LIMITED` escapes the stale fallback |
| M3 | Medium | services | Malformed Binance payloads are treated as success (`[]` or `NaN`), no host fallback |
| M4 | Medium | lifecycle | No cancellation on route change; async `.then()` callbacks write to detached nodes |
| M5 | Medium | HTTP | Unbounded `Retry-After`, no overall deadline, no abortable sleeps; HTTP-date form ignored |
| M6 | Medium | testability | Everything is inline IIFEs, no exports/imports, no tests, no build/CI/README |
| L1 | Low | maintainability | Two clock domains (`performance.now()` vs `Date.now()`) |
| L2 | Low | robustness | `this`-dependent public methods break when destructured |
| L3 | Low | correctness | GET dedup keyed on URL only; ignores `headers`, `timeoutMs`, `signal`, different options |
| L4 | Low | correctness | URL query params built by raw string interpolation, no `encodeURIComponent` |
| L5 | Low | routing | `route.params` parsed but discarded; `#/chart` silently falls back to dashboard |
| L6 | Low | perf / a11y / hygiene | 100×168-point sparklines, no `<caption>`/`scope`, no CSP/noscript, unused CSS/dead modules |

### H1 — Retries and host fallback bypass the rate limiter (lines 799–862, 1259–1265, 1308–1359)

`__m_coingecko`, `__m_feargreed` and `__m_binancerest` acquire **one** token per service call, then call `fetchJson` → `_executeFetch`, which internally retries up to `retries + 1 = 3` times on 429/5xx/network/abort errors; `__m_binancerest` additionally loops over two `BASES`, so one `getKlines()` can issue **6** requests while the limiter only sees 1 token. This directly contradicts the `__m_ratelimiter` docblock ("Strict adherence to free-tier API limits to prevent IP bans", line 414) and the `DEFAULT_LIMITS` comment (line 465).

Repro (mocked `fetch` returning 503, `router.start()` disabled):

```
HTTP requests issued for ONE getTopMarkets() with 1 rate-limiter token: 3
HTTP requests issued for ONE getKlines() with 1 rate-limiter token: 6 [ 'data-api.binance.vision', 'api.binance.com' ]
```

Also note the 429 path sleeps and `continue`s inside `_executeFetch` (lines 824–841) on the same token. **Fix:** make the limiter authoritative at the HTTP-attempt layer — e.g. pass a limiter into `fetchJson`/`_executeFetch` (keyed by `new URL(url).origin`) and `await limiter.acquire()` inside the retry loop before *every* `fetch`, with fallback hosts also consuming tokens; alternatively set `retries: 0` for limiter-managed endpoints and move retry/fallback orchestration into the service layer where tokens are counted. Prefer a single shared queue over the "wait `timeUntilAvailable()` then `tryAcquire()`" pattern (lines 1259–1265, 1308–1316, 1388–1394), which is not FIFO and can randomly throw `RATE_LIMITED` when several callers wake at once.

### H2 — Timeout covers headers only; stalled body hangs and pins the dedup entry (lines 805–819, 865–879)

`clearTimeout(timeoutId)` runs immediately after `await fetch(...)` resolves headers (line 813), *before* `await response.json()` (line 819) or `await response.text()` (line 822). A server that sends headers and then stalls the body leaves the promise pending indefinitely, and because `fetchJson` only removes `inFlightRequests[url]` in `.finally()` (line 873), **every subsequent GET for that URL dedups to the hung promise forever** — the dashboard stays in its initial state with no recovery until reload.

Repro (`json()` returns a never-settling promise, `timeoutMs: 20`): after 200 ms, 1 fetch call, no abort, no retry, promise still pending. **Fix:** clear the timer in a `finally` around the whole attempt (including body reads), or use `AbortSignal.any([signal, AbortSignal.timeout(timeoutMs)])`; add an overall deadline across attempts. Make sure dedup is always removed (`.finally` is fine once the attempt itself is guaranteed to settle).

### H3 — Abort signal ignored when already aborted or aborted during a backoff (lines 799–805, 824–841, 853–858)

`signal.addEventListener('abort', onExternalAbort)` misses an abort that already fired (`AbortController.abort()` before the call). The catch only rethrows for `error.name === 'AbortError' && signal?.aborted` (line 853), so a timeout-driven `AbortError` with a live external signal is retried, and aborts during the `setTimeout` sleeps (lines 834, 839, 857) go unnoticed — the next iteration attaches a listener to an already-aborted signal and fetches anyway.

Repro:

```
result with pre-aborted signal: { ok: true }   calls: [ { url: '...', aborted: false } ]
result (abort fired during 503 backoff): { ok: true }   fetch calls after abort: 2
```

**Fix:** `signal?.throwIfAborted()` at the top of each attempt and after each sleep; use `AbortSignal.any` to combine the external signal with the timeout; implement backoff as an abortable sleep; remove listeners in `finally` (currently duplicated in both try/catch branches).

### H4 — Quota is per-tab and lost on reload (lines 390–415, 1120–1158, 1245–1246, 1374–1375, 1064–1116)

`createRateLimiter` and `createCache` hold state in closures/`Map`; a page refresh starts with a *full* bucket of 10 CoinGecko tokens (and 5/min Fear & Greed), and N open tabs each get their own full bucket. Reload-heavy usage or multiple tabs therefore generates N× the intended request rate — precisely the "IP bans" scenario the limiter's docblock says it prevents. `__m_storage.settingsStorage` (lines 1064–1116) exists but is never used.

**Fix:** persist bucket tokens + `lastRefillTime` (and cached payloads + `storedAt`) in `localStorage` via `createStorage`, with a version/schema key; coordinate tabs with `BroadcastChannel`/`Web Locks` or a shared-worker limiter. At minimum document this as a known Phase-1 limitation (and lower the burst capacity).

### H5 — Binance limit is "weight", but every call costs 1 token (lines 467–486, 655–667, 1318–1359)

`DEFAULT_LIMITS.binanceRest` is documented as "1200 request weight per minute", yet `getKlines()`/`getTicker24h()` call `acquire()` → `tryAcquire()` with the default `cost = 1`. Binance weights endpoints (e.g. `/api/v3/klines` and `/api/v3/ticker/24hr` are weighted responses, with higher weights for larger `limit`/multiple symbols), so accounting in requests rather than weight over-estimates available quota. `validateCost`/`tryAcquire(cost)` support weighted costs — nothing uses it. **Fix:** pass weight as `cost` (`tryAcquire(weight)` / `timeUntilAvailable(weight)`), derive it from endpoint and `limit`, and consume `X-MBX-USED-WEIGHT-*` / `Retry-After` headers when `HttpError.status === 429` (currently `HttpError.status` isn't inspected by any caller).

### M1 — Misleading freshness/loading states (lines 1467–1487, 1538, 1557, 1585–1676; CSS 220–251, 300–317, 333–370)

`renderDashboard` seeds both badges with `statusBadge('error')` → **"UNAVAILABLE"** while requests are merely in flight, then flips them when data arrives. With the default 10 s × 3 attempts (H2/M5) users can stare at "UNAVAILABLE" for ~30 s on a cold load. `source: 'stale'` maps to **"CACHED"** (line 1474), so hour/day-old data is indistinguishable from fresh cache. `.skeleton` (and its `@keyframes shimmer`), `.badge-delayed` (the only consumer of `--status-delayed`), `.btn` and `.toast` appear only in the stylesheet — no JS ever creates those classes. Also `result.data.timeMs` (normalized at line 1227) is never shown, so F&G age reflects *fetch* time, not the daily index's measurement time.

**Fix:** add a `loading` badge + real skeleton rows while pending, map `stale` → `.badge-delayed` ("DELAYED · 3h ago"), show measurement time for F&G, and delete (or intentionally defer) unused CSS with a comment.

### M2 — Stale fallback blocked by limiter wait (lines 1259–1265, 1282–1292, 1388–1394, 1408–1418)

When a cached entry is stale, the code still `await`s `timeUntilAvailable()` before attempting the network — up to 6 s for CoinGecko and 12 s for Fear & Greed (`5/60` tokens/s) — even though stale data is already available to render immediately. Worse, `throw new Error('RATE_LIMITED')` happens **before** the `try/catch` that returns stale data, so an exhausted/contended limiter produces an "unavailable" UI while a perfectly good cached value sits in memory. **Fix:** render stale immediately, refresh in the background; move the whole acquire/fetch sequence inside the `try`, or explicitly return the stale result on `RATE_LIMITED`.

### M3 — Invalid provider payloads silently reported as success (lines 1187–1211, 1318–1359)

`normalizeBinanceKlines` returns `[]` for any non-array input, and `getKlines` returns `{ data: [], source: base }` without checking length — so the second `BASES` host is never tried. `getTicker24h` constructs an object with `Number(raw.lastPrice)` etc. with no validation, so `{}` yields five `NaN`s presented as a successful response.

Repro (mocked `fetch` returning `{ unexpected: 'payload' }` for klines, `{}` for ticker):

```
getKlines with wrong shape: { data: [], source: 'https://data-api.binance.vision' } requests: 1
getTicker24h with empty object: { data: { symbol: 'BTCUSDT', price: NaN, ... } } requests: 1
```

`fmtUsd`/`fmtPct` mask `NaN` as "Unavailable" today, but downstream phases (chart, signals, paper trading) would compute with `NaN`. **Fix:** validate shapes at the boundary (throw `Invalid response format` like `getTopMarkets` does at line 1269, or reuse `toNum`), require non-empty klines, and let the fallback loop handle it; consider a shared schema-validator for all normalizers.

### M4 — No cancellation on navigation (lines 1585–1676, 1698–1723)

`render(route)` calls `root.replaceChildren()` and `renderDashboard` fires two untracked promises; the `.then()`/`.catch()` handlers still mutate their (now detached) badge/body/tbody nodes, and the underlying requests keep consuming limiter tokens and may trigger retries/backoffs after the user has left the dashboard. Re-entering the dashboard starts another pair of fetches (dedup helps only while identical URLs are in flight). **Fix:** give each render a generation token or an `AbortController` passed through `getTopMarkets`/`getFearGreed` → `fetchJson` → `_executeFetch` (which will then need H3 fixed), and check `isConnected`/generation before touching DOM.

### M5 — Unbounded retry scheduling (lines 789–862)

`Retry-After` is `parseInt`-ed and used verbatim as `delay = parsed * 1000` with no cap, no jitter, and no signal check during the sleep; HTTP-date form of the header silently falls back to exponential backoff. `timeoutMs` is per attempt, so total latency can be `3 × (10 s + backoff)` plus a possibly hour-long `Retry-After`, with no overall deadline and no way for the UI to cancel. Retries apply to all methods (once Phase 1 adds POST/Paper trading, non-idempotent requests must not be retried blindly). **Fix:** cap `delay`, add jitter, use abortable sleeps, parse HTTP-date via `Date.parse`, add a global deadline, and limit retries to idempotent methods.

### M6 — No testability / project scaffolding (whole file)

The "modules" are `const __m_x = (() => { ... })()` inside one inline `<script type="module">` with no `import`/`export`. They can't be imported by a test runner, and there is no `package.json`, `README`, lockfile, linter, CI workflow or test directory. That is why the defects above are easy to introduce and hard to regress. **Fix:** split into real `src/*.js` ES modules (`export`/`import`) loaded from `<script type="module" src="src/main.js">`, add `node:test` unit tests (limiter with a fake clock; `_executeFetch` with mocked `fetch`; normalizers; cache/stale transitions) and a jsdom/Playwright smoke test for dashboard rendering; add a `README` with how to serve locally and which provider limits apply.

### L1 — Mixed clocks (lines 504–517, 1123–1141, 888–893, 606–621)

The limiter uses `performance.now()` (page-relative monotonic), while `createCache`, `createLogger`, `fetchedAt` and `snapshot().stats.createdAt` docs use/claim `Date.now()`-style timestamps. Repro: `snapshot().stats.createdAt ≈ 26.9` while `Date.now() ≈ 1.79e12`. `createdAt`/`lastAcquireTime`/`lastRefillTime` are documented as "Timestamp (in milliseconds)" (lines 435–436, 444), which reads like epoch time but isn't; wall-clock jumps (NTP, manual changes, sleep) affect TTL but not refill; fake-clock tests must patch both APIs. **Fix:** pick one clock (inject a `now()` function at module boundaries); document the epoch clearly, or expose ISO/epoch fields in `snapshot()`.

### L2 — `this`-dependent public methods (lines 942, 994)

`createState().set` calls `this.get()` and `createEventBus().on` returns `() => this.off(...)`. Both throw `Cannot read properties of undefined` when the method is destructured (`const { set } = appState`) — a very common usage with these store APIs, and something later phases will hit. **Fix:** use closure-scoped helper functions (`const get = () => ({...state})`) instead of `this`.

### L3 — GET dedup keyed only on URL (lines 865–879)

`inFlightRequests` ignores `headers`, `timeoutMs`, `retries`, `signal`, etc. Two callers of the same URL with different options share the first promise (and its options); aborting one caller's signal would abort everyone's request once H3 is fixed. **Fix:** include the relevant options in the key (or explicitly document dedup as URL-only and never vary options), and pass `signal` as an argument to the deduplicated promise rather than storing it in the entry.

### L4 — Query strings built by interpolation (lines 1267, 1323, 1341)

`symbol`, `interval`, `limit`, `perPage` are interpolated into URLs without `encodeURIComponent`/validation. Phase 1 supplies constants, but `#chart?symbol=...` (see L5) will feed user-controlled hashes into `getKlines`/`getTicker24h`; a value like `BTCUSDT&limit=1` can inject extra query params. **Fix:** build with `URL`/`URLSearchParams`, validate `interval`/`limit` against whitelists and upper bounds.

### L5 — Router parses params that nothing consumes (lines 1024–1037, 1698–1720)

`parseHash` returns `{ page, params }`, but `render()` only uses `page`; `#/chart` (leading slash) resolves to `''` → silently `dashboard` (repro confirmed), and unknown hashes silently fall back instead of showing a 404-ish state. Duplicate query keys overwrite. **Fix:** forward `params` to page renderers, normalize leading slashes, and consider an explicit not-found state.

### L6 — Minor polish

- **Perf:** `getTopMarkets()` defaults to 100 coins with 7-day sparklines (~168 points each); `renderDashboard` builds 100 SVG polylines + 700 cells on every dashboard visit (lines 1608–1662). Downsample sparklines and/or cap rows / virtualize the table for mobile.
- **A11y:** table has no `<caption>`, `<th scope="col">`, or `aria-sort`; active nav link is color-only (no `aria-current="page"`); shimmer animation has no `prefers-reduced-motion` guard; no `<noscript>` fallback so JS-off users see an empty `<main>`.
- **Hygiene:** no CSP (`connect-src` for the four API origins would be a cheap hardening win); unused CSS variables (`--cyan`, `--purple`, `--radius-full`, `--font-lg`, `--font-xl`), unused classes (`.skeleton`, `.btn`, `.toast`, `.badge-delayed`), unused modules/exports (`__m_eventbus`, `settingsStorage`, `createRateLimiterSet`, `createLogger`, `router.stop/current`, `cache.has/delete/clear/size`), lots of blank space where modules were concatenated (e.g. lines 1239–1242), and inline style strings in `renderDashboard` that could be CSS classes.

---

## Suggested follow-up order

1. H1 + H5: one authoritative, weight-aware, persisted limiter at the HTTP-attempt layer (this is the "don't get banned" requirement).
2. H2 + H3: correct timeout/abort handling with an overall deadline; H3's `AbortSignal.any` also unblocks M4 cancellation.
3. M1 + M2 + M3: honest loading/stale states, immediate stale rendering, payload validation.
4. M6: extract ES modules and add `node:test` coverage for each item above (the repro commands used here are a good starting point for regression tests).
5. L1–L6 as cleanup while extracting modules.

## Checks run

- `node --input-type=module` harness loading the extracted inline script with stubbed DOM/`fetch` — all 14 `__m_*` modules parse and initialize; no syntax/runtime errors at startup.
- Mocked-`fetch` reproductions for H1 (3/6 requests per token), H2 (hung body + pinned dedup), H3 (pre-aborted and mid-backoff aborts), M3 (malformed Binance payloads), L1 (clock mismatch), L2 (destructured methods), L5 (hash parsing).
- `grep`-based audit of CSS class / variable usage and dead exports.

No repository files were modified by this review; `REVIEW.md` is the only addition.
