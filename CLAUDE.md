# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

US Virtual Mailbox Address Aggregator & Validator - scrapes addresses from ATMB (~2,000) and iPost1 (~4,000), validates them asynchronously via Smarty API for CMRA/RDI classification, and provides a dashboard for filtering and export.

**Tech Stack**: Go 1.25 (Gin) + React 19 (TypeScript/Vite/TanStack Query/Recharts) + Firebase Firestore + Smarty API + chromedp

## Commands

### Development

```bash
# Both services (repo root)
./start.sh                             # or: make start (creates apps/api/.env.local if missing)

# Backend (from apps/api/)
go run ./cmd/server                    # Loads .env.local, then .env (godotenv)

# Frontend (repo root, pnpm workspace)
pnpm install
pnpm dev:web                           # Vite dev server on :5173

# Testing
go test ./...                          # Run all tests
go test ./internal/business/crawler -v # Run specific package tests

# Build verification (run before commits, from apps/api/)
go build ./...
go vet ./...
go test ./...

# One-off tools (from apps/api/) — also exposed as make targets
go run ./cmd/check-firestore           # make check-firestore
go run ./cmd/check-rdi                 # make check-rdi
go run ./cmd/migrate-clean-addresses   # make migrate-clean[-dry|-all|-all-dry]
go run ./cmd/migrate-add-source        # make migrate-add-source
go run ./cmd/migrate-validation-fields # make migrate-validation-fields
go run ./scripts/force_revalidate      # make force-revalidate
go run ./scripts/fix_phantom_runs      # make fix-phantom-runs
go run ./scripts/batch_validate        # also: check_cmra_rdi, find_missing_html, test_fetch, test_smarty_api
```

### Deployment

```bash
# Docker (repo root): api + web (Nginx) containers
docker compose up --build              # make docker-up; needs .env (see .env.docker.example)

# Backend build (Render)
cd apps/api && go build -o server ./cmd/server/main.go

# Frontend (Vercel) — set VITE_API_BASE_URL (baked in at build time)
```

## Key Architecture Concepts

This project uses several critical patterns unique to this codebase:

### Crawl and Validation Are Decoupled
Crawlers **never call Smarty**. They save new/changed records with `validationStatus=pending` (priority `high`) via `BatchUpsert` every 20 items. The **validation service** (`internal/business/validation`) later picks `pending` and `needs_revalidation` records by priority, validates them with Smarty in batches of up to 100, and records daily quota usage. It runs every 5 min when `ENABLE_VALIDATION_WORKERS=true`, or on demand via `POST /api/validation/run`.

### Validation Status Lifecycle
`pending → validated`; failures go to `retry_scheduled` (transient: exponential backoff, max 1h; quota: 24h), `failed` (permanent) or `manual_review` (attempts ≥ `MaxRetryAttempts`). The daily revalidation checker (02:00 UTC, `ENABLE_REVALIDATION_CHECKER=true`) marks records validated > 90 days ago `needs_revalidation`.

### Parser Versioning
Records store `parserVersion` + `rawHTML`. To fix parser bugs: increment `CurrentParserVersion` (`crawler/scraper.go`, currently `v1.1`) → deploy → `POST /api/crawl/reprocess` with `{"onlyOutdated": true}`. Re-parses from stored HTML (~2 min vs ~30 min re-crawl). Reprocess is the one path that calls Smarty directly, and only when the data hash changed or `forceRevalidate` is set.

### Metadata-Only Fetching
`FetchAllMetadata()` loads only `{link, dataHash, cmra, rdi, id, source, active}` instead of full documents (no `rawHTML`). Keeps crawls within the Firestore free tier.

### ATMB vs iPost1
- **ATMB**: goquery over HTTP, fetched **sequentially**. `PreCheckLinks` fetches only links not yet stored; existing links are skipped and never re-fetched, so content changes on existing pages are not detected.
- **iPost1**: chromedp (headless Chrome) must visit the homepage first to pass Cloudflare, then calls AJAX endpoints for every state each run; skips a record only when `dataHash` is unchanged and CMRA is set.

### Critical Gotchas
- **Never** call Smarty from a crawler; set `validationStatus=pending` and let the validation service handle it
- **Never** call Smarty per address in a loop; use `ValidateMailboxBatch` (100/request). `BatchHandler` falls back to individual calls only for items the batch could not match, or after a transient/unknown batch error
- **Never** check `parsed.CMRA` after HTML parsing (always empty, check DB values)
- **Always** increment `CurrentParserVersion` when fixing parser bugs
- `CRAWLER_CONCURRENCY` and `USE_AGGRESSIVE_SCRAPING` are parsed but **unused**; `orchestrator.go`'s worker pool is not called

**For detailed implementation patterns**, see `.claude/rules/` directory.

## Project Structure

```
apps/api/                           # Go Backend
├── cmd/
│   ├── server/main.go              # HTTP server + background workers
│   └── check-*/, migrate-*/        # One-off data tools
├── internal/
│   ├── business/
│   │   ├── crawler/                # Crawling
│   │   │   ├── service.go          # Start/StartIPost1Crawl/Reprocess jobs (30-min timeout, cancel)
│   │   │   ├── scraper.go          # ATMB ScrapeAndUpsert + PreCheckLinks + CurrentParserVersion
│   │   │   ├── discovery.go        # ATMB seed listing → detail links
│   │   │   ├── fetcher.go          # HTTP fetcher (20s timeout, 3 attempts)
│   │   │   ├── parser.go           # ATMB HTML parsing
│   │   │   ├── reprocess.go        # Re-parse from stored HTML
│   │   │   ├── orchestrator.go     # MarkAndSweep/StartRun/FinishRun (+ unused worker pool)
│   │   │   ├── job_manager.go      # Cancellation registry
│   │   │   └── ipost1/             # chromedp client, discovery, parser
│   │   └── validation/             # Async validation
│   │       ├── service.go          # ProcessPendingValidations, ProcessRetries
│   │       ├── batch_handler.go    # Batch → individual fallback
│   │       ├── quota_manager.go    # Daily budget per priority
│   │       ├── revalidation_checker.go
│   │       └── backoff.go, errors.go
│   ├── platform/
│   │   ├── config/                 # Env Config + layered CrawlerConfig loader
│   │   ├── firestore/              # Firestore client
│   │   ├── smarty/                 # Smarty API (multi-cred round-robin + breaker)
│   │   └── http/                   # Gin router + CORS
│   └── repository/                 # mailbox, run, validation_run, stats repos
├── pkg/model/                      # Shared types (model.go, config.go)
├── pkg/util/                       # Address cleaning, hashing
├── scripts/                        # Each in own subdirectory
└── firestore.indexes.json

apps/web/                           # React Frontend (no src/ dir)
├── App.tsx                         # Page switch: Mailboxes / Analytics / Crawler / Settings placeholder
├── pages/                          # Mailboxes, Analytics, Crawler
├── components/                     # Layout, Toast*, badges/, ui/StatCard
├── hooks/useCSVExport.ts
├── contexts/ToastContext.tsx
├── services/api.ts                 # API client (VITE_API_BASE_URL)
└── types.ts
```

**Key Types** (`pkg/model/`): `Mailbox`, `AddressRaw`, `StandardizedAddress`, `CrawlRun`, `CrawlRunStats`, `ValidationRun`, `ValidationRunStats`, `ValidationItem`, `SystemStats`, `CrawlerConfig`. The env `Config` lives in `internal/platform/config`.

**Rule**: Always use shared types from `pkg/model/`. Before creating a struct, run `Grep "type StructName struct"`.

## Development Workflow

### Making Changes

1. **Check relevant rules**: See `.claude/rules/` for topic-specific patterns
2. **Make changes**
3. **Pre-commit checks**: `go build ./... && go vet ./... && go test ./...`
4. **Commit** using [Conventional Commits](https://www.conventionalcommits.org/) format (see `.claude/rules/git-conventions.md`)

### Common Tasks

| Task | Steps |
|------|-------|
| Fix parser bug | 1. Increment `CurrentParserVersion` in `scraper.go`<br>2. Deploy<br>3. `POST /api/crawl/reprocess` with `{"onlyOutdated": true}` |
| Add API endpoint | Follow patterns in `.claude/rules/api-design.md` |
| Add frontend component | See `.claude/rules/frontend-components.md` |
| Modify struct in `pkg/model/` | See `.claude/rules/go-development.md` § Struct Field Changes |
| Write tests | See `.claude/rules/testing.md` |

## Environment Variables

Required for local development (`apps/api/.env.local`):

```bash
PORT=8080                                 # default 8080
GIN_MODE=debug                            # default release
ALLOWED_ORIGINS=http://localhost:5173

# Firebase (one of CREDS_FILE / CREDS_BASE64 required; no mock mode — startup pings Firestore)
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_CREDS_FILE=service-account.json  # Local
FIREBASE_CREDS_BASE64=...                 # Production

# Smarty (comma-separated for multiple accounts; not required when SMARTY_MOCK=true)
SMARTY_AUTH_ID=id1,id2,id3
SMARTY_AUTH_TOKEN=token1,token2,token3
SMARTY_MOCK=true                          # Skip real API calls in dev

# Crawler
CRAWL_LINK_SEEDS=https://...              # ATMB seeds used when /api/crawl/run gets {}

# Background workers (default false)
ENABLE_VALIDATION_WORKERS=true            # every 5 min
ENABLE_REVALIDATION_CHECKER=true          # daily 02:00 UTC

# Tuning (optional): CRAWLER_DAILY_VALIDATION_BUDGET, CRAWLER_HIGH/MEDIUM_PRIORITY_QUOTA,
# CRAWLER_VALIDATION_BATCH_SIZE, CRAWLER_MAX_RETRY_ATTEMPTS, CRAWLER_RETRY_BACKOFF_*,
# CRAWLER_REVALIDATION_INTERVAL / _THRESHOLD
```

**Mock mode**: `SMARTY_MOCK=true` skips real Smarty calls and returns CMRA=Y, RDI=Commercial.

**CrawlerConfig layers**: code defaults → `config.yaml` (API working dir) → `CRAWLER_*` env → Firestore `system_config/crawler_config`. `MergeJobOverrides` exists but no endpoint calls it.

## Quick Reference

### API Endpoints

- `GET /healthz` - Health check

**Crawl Control**:
- `POST /api/crawl/run` - Start ATMB crawl (JSON body required: `{}` or `{"links":[...]}`)
- `POST /api/crawl/ipost1/run` - Start iPost1 crawl
- `POST /api/crawl/reprocess` - Re-parse from stored HTML (`onlyOutdated`, `targetVersion`, `forceRevalidate`)
- `GET /api/crawl/status?runId=X` - Poll job status
- `GET /api/crawl/runs` - Last 20 runs
- `POST /api/crawl/runs/{runId}/cancel` - Cancel running job

**Validation**:
- `POST /api/validation/run` - Start validation in background (returns immediately)
- `GET /api/validation/stats` - Count per validation status
- `GET /api/validation/runs`, `GET /api/validation/runs/{runId}` - Run history / detail
- `POST /api/validation/revalidation/check` - Run revalidation check now (synchronous)

**Data Access**:
- `GET /api/mailboxes` - List with filters (state, cmra, rdi, source, active), `page`, `pageSize` (default 50)
- `GET /api/mailboxes/export` - CSV streaming download (defaults to `active=true`)
- `GET /api/stats` - Dashboard metrics (reads 1 document)
- `POST /api/stats/refresh` - Recompute aggregates (reads all mailboxes)

### Common Pitfalls

1. **Forgetting to increment parser version** → Reprocess won't pick up changes
2. **Calling Smarty from crawler code** → Breaks the quota model; set `pending` instead
3. **Not running `go build ./...` before commit** → Breaks CI
4. **Creating duplicate types** → Should use `pkg/model/`
5. **Multiple `main.go` in `scripts/`** → Must use subdirectories
6. **Checking `parsed.CMRA` after HTML parse** → Always empty, check DB values
7. **Expecting ATMB re-crawls to refresh existing pages** → Only new links are fetched

## Firestore Indexes

Defined in `apps/api/firestore.indexes.json` (collection `mailboxes`):

- `(active, addressRaw.state)`, `(active, rdi)`
- `(source, active)`, `(source, active, addressRaw.state)`
- `(source, cmra)`, `(source, rdi)`
- `(crawlRunId)`, `(parserVersion, lastParsedAt)`

## Performance Notes

- **Firestore free tier**: 50K reads/day, 20K writes/day
- **Batch writes**: crawlers flush every 20 items; `BatchUpsert` commits ≤ 400 docs per Firestore batch
- **Job timeout**: crawl/reprocess jobs 30 min; validation worker run 10 min; revalidation check 30 min
- **Metadata-only fetching**: crawl dedupe avoids loading `rawHTML`

## Detailed Rules

For detailed implementation patterns, see `.claude/rules/`:

- **[go-development.md](.claude/rules/go-development.md)** - Go patterns, struct changes, imports, error handling
- **[crawler-architecture.md](.claude/rules/crawler-architecture.md)** - Crawl pipeline, async validation, parser versioning, deduplication
- **[api-design.md](.claude/rules/api-design.md)** - RESTful naming, request/response patterns, CORS, streaming
- **[frontend-components.md](.claude/rules/frontend-components.md)** - Toast system, badges, hooks, CSV export
- **[database.md](.claude/rules/database.md)** - Repository pattern, batch operations, indexes, streaming queries
- **[testing.md](.claude/rules/testing.md)** - Test organization, mocks, table-driven tests, coverage
- **[git-conventions.md](.claude/rules/git-conventions.md)** - Conventional Commits format, commit workflow, message guidelines

For comprehensive architecture documentation and diagrams, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/diagrams/](docs/diagrams/).
