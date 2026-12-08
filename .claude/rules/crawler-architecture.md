# Crawler Architecture Patterns

> Diagrams: [system overview](../../docs/diagrams/system-overview.html), [validation lifecycle](../../docs/diagrams/validation-lifecycle.html).

## Crawl Writes, Validation Enriches

Crawling and Smarty validation are two separate pipelines that meet in the `mailboxes` collection.

```
Crawl job (ATMB / iPost1)                 Validation service
─────────────────────────                 ──────────────────
1. Discover / pre-check links             1. ProcessRetries: retry_scheduled → pending when due
2. Fetch + parse                          2. For each priority (high, medium, low) within quota:
3. Set validationStatus=pending,             fetch pending + needs_revalidation
   validationPriority=high                3. BatchHandler → Smarty (≤100 per request)
4. BatchUpsert every 20 items             4. BatchUpsert successes, record quota usage
5. Mark-and-sweep (active=false)          5. Failures → retry_scheduled / failed / manual_review
6. Recompute system/stats
```

### Critical Rules

**Crawlers never call Smarty.** Set `ValidationStatus = "pending"` and let `internal/business/validation` do it.

**Never call Smarty per address in a loop.** Use `ValidateMailboxBatch` (100 addresses/request). `BatchHandler.ValidateBatch` falls back to `ValidateMailbox` per item only for rows the batch returned no candidate for, or after a transient/unknown batch error. Quota-exhausted and permanent batch errors fail the whole batch without individual calls.

❌ **Wrong** - validating inside a crawler:
```go
parsed, _ := ParseMailboxHTML(body, link)
parsed, _ = smarty.ValidateMailbox(ctx, parsed)  // crawler must not call Smarty
```

✅ **Correct**:
```go
parsed.ValidationStatus = "pending"
parsed.ValidationPriority = "high"
toSave = append(toSave, parsed)  // BatchUpsert every 20; validation worker picks it up
```

### Triggers

| Trigger | Where | Notes |
|---------|-------|-------|
| Validation worker, every 5 min | `cmd/server/main.go` | Only if `ENABLE_VALIDATION_WORKERS=true`; runs `ProcessRetries` then `ProcessPendingValidations("automatic")`, 10-min timeout |
| `POST /api/validation/run` | router | `ProcessPendingValidations("manual")` in a background goroutine; does not run `ProcessRetries` |
| Revalidation checker, daily 02:00 UTC | `cmd/server/main.go` | Only if `ENABLE_REVALIDATION_CHECKER=true`; also `POST /api/validation/revalidation/check` |

---

## Validation Status Lifecycle

```
pending ──Smarty OK──────────────▶ validated ──> 90 days (daily check)──▶ needs_revalidation
   │  ▲                               │  ▲                                     │
   │  └──nextRetryAt reached──┐       │  └────────────re-validated─────────────┘
   │                          │       └──iPost1 crawl: data changed──▶ pending
   ├──transient / quota──▶ retry_scheduled
   ├──permanent error────▶ failed
   └──attempts ≥ MaxRetryAttempts──▶ manual_review
```

`handleFailedValidations` (`validation/service.go`):

| Error type | Next status | nextRetryAt | Attempts |
|------------|-------------|-------------|----------|
| Permanent | `failed` | none | +1 |
| Quota exhausted | `retry_scheduled` | now + 24h | unchanged |
| Transient, attempts ≥ `MaxRetryAttempts` | `manual_review` | none | +1 |
| Transient | `retry_scheduled` | exponential backoff (base/multiplier/jitter from config, max 1h) | +1 |

Revalidation checker (`revalidation_checker.go`) over `validated` records:
- older than `RevalidationInterval` (90 days) → `needs_revalidation`, priority `high`
- older than `RevalidationThreshold` (70 days) → priority `medium`
- otherwise → priority `low`

### Quota

`QuotaManager` splits `DailyValidationBudget` into high/medium priority quotas (low gets the remainder) and records usage in `system_config/quota_usage/daily/{YYYY-MM-DD}`.

---

## Parser Versioning System

Records store `parserVersion` and `rawHTML` to enable reprocessing without re-fetching.

### Workflow

1. **Parser bug found** → Increment `CurrentParserVersion` in `crawler/scraper.go`:
   ```go
   const CurrentParserVersion = "v1.2"  // currently "v1.1"
   ```

2. **Deploy code** to production

3. **Trigger reprocessing**:
   ```bash
   POST /api/crawl/reprocess
   {
     "onlyOutdated": true
   }
   ```
   Optional fields: `targetVersion` (defaults to `CurrentParserVersion`), `forceRevalidate`.

4. **System re-parses** outdated records from stored HTML (~2 min vs ~30 min re-crawl)

### How Reprocess Works

`ReprocessFromDB` loads **all** mailboxes with `FetchAllMap()` (full documents, needs `rawHTML`), filters in memory (`OnlyOutdated` skips records already at the target version), re-parses `rawHTML`, and upserts in batches of 100.

Reprocess is the **only** path that calls Smarty directly: it batch-validates a record when its `dataHash` changed or `forceRevalidate` is set (useful after switching from mock to real Smarty). Otherwise it copies the existing CMRA/RDI.

### When to Use Reprocessing

✅ **Use for**: parser bug fixes, parser improvements, new extracted fields

❌ **Don't use for**: new data sources, changed source HTML structure, changed URLs (all need a re-crawl)

---

## Metadata-Only Fetching

`FetchAllMetadata()` selects only `link, dataHash, cmra, rdi, id, source, active` and returns `map[string]model.Mailbox` keyed by `link` (falls back to doc ID).

| Method | Fields Loaded | Used by |
|--------|---------------|---------|
| `FetchAllMetadata()` | 7 metadata fields | ATMB `PreCheckLinks`, iPost1 `ProcessAndValidate` |
| `FetchAllMap()` | All (including `rawHTML`) | Reprocess, `system/stats` recompute after each crawl, `POST /api/stats/refresh` |

---

## Data Deduplication

Uses `dataHash` to skip unchanged records. Hashing differs by source:
- ATMB: `util.HashMailboxKey(name, addressRaw)`
- iPost1: `hashMailbox(mb)` in `ipost1/discovery.go`

### ATMB: link-level pre-check

`PreCheckLinks` splits seed/discovered links:

| Category | Action |
|----------|--------|
| Not in DB | Fetch, parse, save as `pending` |
| In DB | Counted as skipped, **never re-fetched** |
| In DB, same source, inactive | Re-activated (`BulkSetActive(true)`) |
| In DB for this source but not in links | Deactivated (`BulkSetActive(false)`) |

Consequence: content changes on an existing ATMB page are not detected by a crawl.

### iPost1: hash comparison

All locations are reloaded each run. A record is skipped when `prev.DataHash == mb.DataHash && prev.CMRA != ""`; otherwise it's saved as `pending` (keeping its document ID).

### Critical Gotcha

**Cannot rely on `parsed.CMRA` from HTML parsing** - it's always empty after parsing. Check stored values from `FetchAllMetadata()`.

❌ **Wrong**:
```go
if parsed.CMRA == "Y" {  // Always false - CMRA not in HTML
    skip()
}
```

✅ **Correct**:
```go
if prev, ok := existing[mb.Link]; ok && prev.DataHash == mb.DataHash && prev.CMRA != "" {
    skip()
}
```

---

## Job Lifecycle

`crawler.Service.Start`, `StartIPost1Crawl` and `Reprocess`:

1. `StartRun` writes a `crawl_runs` doc (`status=running`)
2. Run in a goroutine with `context.WithTimeout(context.Background(), 30*time.Minute)` plus a cancel func registered in `JobManager`
3. `POST /api/crawl/runs/:runId/cancel` → `JobManager.Cancel` + `RunRepository.CancelRun`
4. A deferred `FinishRun` always writes the final status (`success` / `failed` / `cancelled`), even after a panic
5. A run is marked `failed` if nothing validated or skipped and `Failed ≥ Found`

### No Worker Pool

ATMB detail pages are fetched **sequentially** in `ScrapeAndUpsert`. `Orchestrator`/`NewOrchestrator` in `orchestrator.go` is not called anywhere, and `CRAWLER_CONCURRENCY` / the `workerCnt` passed to `NewService` (hard-coded 5 in `main.go`) have no effect. If you add concurrency, wire it here and document it.

---

## Multi-Credential Smarty Client

`internal/platform/smarty/client.go`:

- **Round-robin** start index across `SMARTY_AUTH_ID`/`SMARTY_AUTH_TOKEN` pairs
- **Circuit breaker per credential**: after `BreakerMax` (default 5) consecutive 402/429 responses the credential is skipped; it resets only on a later success (no time-based cooldown)
- Returns `ErrAllCredentialsExhausted` when every credential is open
- Batch requests are chunked at 100 addresses (`maxBatchSize`)
- **Mock mode** (`SMARTY_MOCK=true`): returns CMRA=Y, RDI=Commercial without network calls

---

## ATMB vs iPost1 Differences

| Aspect | ATMB | iPost1 |
|--------|------|--------|
| **Fetching** | `HTTPFetcher` (20s timeout, 3 attempts) | chromedp headless Chrome |
| **Discovery** | Expand seed listing pages (`/l/usa…`) in `discovery.go` | AJAX: `get_states_list`, then `get_mail_centers&state_id=` per state |
| **Parser** | `crawler/parser.go` (goquery) | `crawler/ipost1/parser.go` (goquery + regex) |
| **Change detection** | New links only | Hash comparison on every location |
| **Cloudflare** | No | Must visit `https://ipostal1.com` first (8s wait) |

### iPost1 Session Requirement

```go
chromedp.Run(c.ctx,
    chromedp.Navigate(BaseURL),         // establish session, pass Cloudflare
    chromedp.Sleep(8*time.Second),
)
chromedp.Run(c.ctx,
    chromedp.Navigate(BaseURL+StatesEndpoint),
    chromedp.Text("body", &responseBody, chromedp.NodeVisible),
)
```

In Docker set `CHROME_NO_SANDBOX=true` (adds `--no-sandbox`, `--disable-dev-shm-usage`).

---

## Incremental Batch Writes

Crawlers flush to Firestore every 20 records (`incrementalWriteThreshold` in ATMB, `batchSize` in iPost1); `BatchUpsert` itself commits up to 400 docs per Firestore batch. A crash loses at most the unflushed buffer.

```go
const incrementalWriteThreshold = 20

toSave = append(toSave, parsed)
if len(toSave) >= incrementalWriteThreshold {
    if err := store.BatchUpsert(ctx, toSave); err != nil {
        return stats, fmt.Errorf("batch upsert: %w", err)
    }
    toSave = toSave[:0]
}
// ...flush remainder after the loop
```

---

## Common Pitfalls

1. **Forgetting to increment parser version** → Reprocess won't pick up changes
2. **Calling Smarty from a crawler** → bypasses quota and retry handling
3. **Checking `parsed.CMRA` after HTML parse** → Always empty, check DB values
4. **Expecting ATMB re-crawls to refresh existing pages** → only new links are fetched
5. **Not establishing chromedp session for iPost1** → Cloudflare blocks
6. **Loading full documents for deduplication** → Exceeds Firestore read budget
7. **Assuming background workers run** → both flags default to `false`
