# Firestore Database Patterns

## Repository Pattern Structure

All database operations go through the repository layer (`internal/repository/`), with one exception: `validation.QuotaManager` and `config.ConfigLoader` use the Firestore client directly for `system_config` documents.

### Collections

| Collection / Document | Repository | Contents |
|-----------------------|------------|----------|
| `mailboxes` | `MailboxRepository` | One doc per location: address, CMRA/RDI, `rawHTML`, `parserVersion`, `dataHash`, `validationStatus`, `validationPriority` |
| `crawl_runs` | `RunRepository` | Crawl / reprocess job status and stats |
| `validation_runs` | `ValidationRunRepository` | Validation job status, stats, samples |
| `system/stats` | `StatsRepository` | Singleton aggregate for the dashboard |
| `system_config/crawler_config` | `config.ConfigLoader` | Optional DB layer of `CrawlerConfig` |
| `system_config/quota_usage/daily/{YYYY-MM-DD}` | `validation.QuotaManager` | Daily Smarty usage per priority (transaction) |

### MailboxRepository

```go
func NewMailboxRepository(client *firestore.Client) *MailboxRepository

func (r *MailboxRepository) FetchAllMap(ctx) (map[string]model.Mailbox, error)        // full docs, keyed by link
func (r *MailboxRepository) FetchAllMetadata(ctx) (map[string]model.Mailbox, error)   // 7 fields, keyed by link
func (r *MailboxRepository) BatchUpsert(ctx, []model.Mailbox) error
func (r *MailboxRepository) List(ctx, MailboxQuery) ([]model.Mailbox, int, error)
func (r *MailboxRepository) StreamAll(ctx, activeOnly bool, fn func(model.Mailbox) error) error
func (r *MailboxRepository) StreamWithQuery(ctx, MailboxQuery, fn func(model.Mailbox) error) error
func (r *MailboxRepository) BulkSetActive(ctx, ids []string, active bool) error
func (r *MailboxRepository) FetchByValidationStatus(ctx, status, priority string, limit int) ([]model.Mailbox, error)
func (r *MailboxRepository) UpdateValidationStatus(ctx, id, status, priority, errMsg string, nextRetryAt time.Time, attempts int) error
func (r *MailboxRepository) GetValidationStats(ctx) (ValidationStats, error)
```

**Pattern**: Business code depends on small interfaces (`crawler.MailboxStore`, `validation.MailboxRepository`), not on `*firestore.Client`.

### Document IDs

`documentID(m)` uses `m.ID` if set, otherwise a hash of `m.Link`, otherwise a hash of name + address. Preserve `prev.ID` when updating an existing record.

---

## Metadata-Only vs Full Document Fetching

### When to Use Each

| Method | Use Case | Fields Loaded |
|--------|----------|---------------|
| `FetchAllMetadata()` | Crawl dedupe / pre-check | `link`, `dataHash`, `cmra`, `rdi`, `id`, `source`, `active` |
| `FetchAllMap()` | Reprocess (needs `rawHTML`), stats recompute | All fields |

### Implementation

```go
func (r *MailboxRepository) FetchAllMetadata(ctx context.Context) (map[string]model.Mailbox, error) {
    iter := r.client.Collection("mailboxes").
        Select("link", "dataHash", "cmra", "rdi", "id", "source", "active").
        Documents(ctx)
    // ... decode into model.Mailbox, key by Link (fallback: doc ID) ...
}
```

**Pattern**: Use `FetchAllMetadata()` for crawl-time checks. Only use `FetchAllMap()` when you need `rawHTML` or other full fields. Note that every crawl currently ends with a `FetchAllMap()` to recompute `system/stats`, which reads every full document.

---

## Batch Operations

### BatchUpsert Pattern

```go
func (r *MailboxRepository) BatchUpsert(ctx context.Context, mailboxes []model.Mailbox) error {
    const batchSize = 400  // under Firestore's 500-op limit

    for start := 0; start < len(mailboxes); start += batchSize {
        end := min(start+batchSize, len(mailboxes))
        batch := r.client.Batch()
        for _, m := range mailboxes[start:end] {
            ref := r.client.Collection("mailboxes").Doc(documentID(m))
            batch.Set(ref, m)  // full overwrite
        }
        if _, err := batch.Commit(ctx); err != nil {
            return fmt.Errorf("commit batch [%d:%d]: %w", start, end, err)
        }
    }
    return nil
}
```

`batch.Set` overwrites the whole document, so callers must carry forward fields they want to keep (e.g., CMRA/RDI for unchanged records). `BulkSetActive` uses `batch.Update` on `active` only, in chunks of 500.

**Pattern**: Always batch writes. Callers flush every 20 records; `BatchUpsert` handles larger slices.

---

## Query Patterns with Filters

### Building Filtered Queries

```go
type MailboxQuery struct {
    State    string
    CMRA     string
    RDI      string
    Source   string
    Active   *bool    // Pointer for optional boolean
    Page     int
    PageSize int
}

func (r *MailboxRepository) List(ctx context.Context, q MailboxQuery) ([]model.Mailbox, int, error) {
    collection := r.client.Collection("mailboxes")
    query := collection.Query

    // Apply filters
    if q.State != "" {
        query = query.Where("addressRaw.state", "==", q.State)
    }
    if q.CMRA != "" {
        query = query.Where("cmra", "==", q.CMRA)
    }
    if q.RDI != "" {
        query = query.Where("rdi", "==", q.RDI)
    }
    if q.Source != "" {
        query = query.Where("source", "==", q.Source)
    }
    if q.Active != nil {
        query = query.Where("active", "==", *q.Active)
    }

    // Count total (before pagination)
    total := r.count(ctx, query)

    // Apply pagination
    query = query.Offset((q.Page - 1) * q.PageSize).Limit(q.PageSize)

    // Execute
    iter := query.Documents(ctx)
    // ... collect results ...

    return results, total, nil
}
```

### Optional Boolean Pattern

```go
Active *bool  // Can distinguish: true, false, or nil (not set)

// Usage
if q.Active != nil {
    query = query.Where("active", "==", *q.Active)
}
```

**Why pointer**: Distinguish between `false` and "not provided".

---

## Required Composite Indexes

Firestore requires composite indexes for queries with multiple filters. They are defined in `apps/api/firestore.indexes.json` (collection `mailboxes`):

```
1. (active, addressRaw.state)
2. (active, rdi)
3. (source, active)
4. (source, active, addressRaw.state)
5. (source, cmra)
6. (source, rdi)
7. (crawlRunId)
8. (parserVersion, lastParsedAt)
```

### How to Add One

1. Add it to `firestore.indexes.json` and deploy with the Firebase CLI, or
2. Run the query; Firestore's error message links to create the missing index (takes ~2 minutes)

Keep `firestore.indexes.json` in sync with any index created in the console.

### Index Requirements

| Query Filters | Index Required |
|---------------|----------------|
| Single field | ❌ No (auto-indexed) |
| Multiple equality filters | Usually served by merging single-field indexes; add a composite if Firestore asks |
| Range + equality | ✅ Yes |
| `orderBy` + `where` | ✅ Yes |

Note: `FetchByValidationStatus` deliberately avoids `OrderBy("nextRetryAt")`, because Firestore drops documents missing the ordered field.

---

## Streaming Queries for Large Datasets

For CSV exports, stream results instead of loading all in memory.

### Pattern

```go
func (r *MailboxRepository) StreamWithQuery(
    ctx context.Context,
    query MailboxQuery,
    callback func(model.Mailbox) error,
) error {
    iter := r.buildQuery(query).Documents(ctx)
    defer iter.Stop()

    for {
        doc, err := iter.Next()
        if err == iterator.Done {
            break
        }
        if err != nil {
            return err
        }

        var mb model.Mailbox
        if err := doc.DataTo(&mb); err != nil {
            return err
        }

        // Process immediately, don't accumulate
        if err := callback(mb); err != nil {
            return err
        }
    }

    return nil
}
```

### Usage in HTTP Handler

```go
func (r *Router) exportMailboxes(c *gin.Context) {
    writer := csv.NewWriter(c.Writer)
    defer writer.Flush()

    err := r.mailboxes.StreamWithQuery(ctx, query, func(mb model.Mailbox) error {
        row := []string{mb.Name, mb.AddressRaw.Street, mb.AddressRaw.City}
        return writer.Write(row)
    })
}
```

### Why Streaming?

| Approach | 4000 Documents | Memory Usage | Time to First Row |
|----------|----------------|--------------|-------------------|
| Load all | 4000 | ~200MB | 5s (wait for all) |
| Streaming | 4000 | ~2MB | <100ms (immediate) |

---

## Soft Delete Pattern

Use `active` boolean field instead of deleting documents.

### Pattern

```go
// Mark as inactive (soft delete)
func (r *MailboxRepository) BulkSetActive(ctx context.Context, ids []string, active bool) error {
    const batchSize = 500
    for start := 0; start < len(ids); start += batchSize {
        end := min(start+batchSize, len(ids))
        batch := r.client.Batch()
        for _, id := range ids[start:end] {
            ref := r.client.Collection("mailboxes").Doc(id)
            batch.Update(ref, []firestore.Update{{Path: "active", Value: active}})
        }
        if _, err := batch.Commit(ctx); err != nil {
            return fmt.Errorf("bulk set active [%d:%d]: %w", start, end, err)
        }
    }
    return nil
}
```

### Why Soft Delete?

1. **Historical data**: Preserves records for analytics
2. **Recovery**: Can restore if source temporarily unavailable
3. **Reactivation**: ATMB crawls set `active=true` again when a link reappears
4. **Debugging**: Investigate why location disappeared

### Querying Active Records

```go
// Default to active only
query := collection.Where("active", "==", true)

// Include all (active + inactive)
query := collection.Query  // No filter
```

---

## Document Structure Conventions

### Timestamps

Always use `time.Time` for timestamps, stored as Firestore Timestamp, with matching `json` and `firestore` tags. Optional times use `omitempty`:

```go
type Mailbox struct {
    LastValidatedAt time.Time `json:"lastValidatedAt,omitempty" firestore:"lastValidatedAt,omitempty"`
    LastParsedAt    time.Time `json:"lastParsedAt,omitempty" firestore:"lastParsedAt,omitempty"`
    NextRetryAt     time.Time `json:"nextRetryAt,omitempty" firestore:"nextRetryAt,omitempty"`
}
```

Beware: a field written with `omitempty` is absent on documents where it is zero, so `OrderBy` on it hides those documents.

### Nested Objects

Use named structs from `pkg/model` for related fields:

```go
type AddressRaw struct {
    Street string `json:"street,omitempty" firestore:"street,omitempty"`
    City   string `json:"city,omitempty" firestore:"city,omitempty"`
    State  string `json:"state,omitempty" firestore:"state,omitempty"`
    Zip    string `json:"zip,omitempty" firestore:"zip,omitempty"`
}

type Mailbox struct {
    AddressRaw          AddressRaw          `json:"addressRaw,omitempty" firestore:"addressRaw,omitempty"`
    StandardizedAddress StandardizedAddress `json:"standardizedAddress,omitempty" firestore:"standardizedAddress,omitempty"`
    // ...
}

// Query nested field
query.Where("addressRaw.state", "==", "CA")
```

### Arrays

Store arrays for multi-value fields:

```go
type CrawlRun struct {
    ErrorSample []model.ErrorSample `firestore:"errorsSample,omitempty"`
}
// ValidationRun has ItemsSample / ErrorsSample the same way.
// Keep these arrays capped to avoid large documents.
```

---

## Singleton Documents

For system-wide stats, use the singleton document `system/stats`.

### Pattern

```go
func (r *StatsRepository) GetSystemStats(ctx context.Context) (model.SystemStats, error) {
    snap, err := r.client.Collection("system").Doc("stats").Get(ctx)
    if err != nil {
        return model.SystemStats{}, fmt.Errorf("get system stats: %w", err)
    }
    var stats model.SystemStats
    if err := snap.DataTo(&stats); err != nil {
        return model.SystemStats{}, fmt.Errorf("decode system stats: %w", err)
    }
    return stats, nil
}

func (r *StatsRepository) SaveSystemStats(ctx context.Context, stats model.SystemStats) error {
    stats.LastUpdated = time.Now().UTC()
    _, err := r.client.Collection("system").Doc("stats").Set(ctx, stats)
    // ...
}
```

Stats are recomputed (`crawler.AggregateSystemStats`) at the end of every crawl and by `POST /api/stats/refresh`.

### Why Singleton?

**Efficiency**: the dashboard reads 1 document instead of aggregating 4000+ documents on every load.

---

## Transaction Patterns

Use transactions for read-modify-write atomicity. The live example is `QuotaManager.RecordUsage`, which increments the day's usage counters:

```go
docRef := qm.firestoreClient.Collection("system_config").Doc("quota_usage").Collection("daily").Doc(today)
err := qm.firestoreClient.RunTransaction(ctx, func(ctx context.Context, tx *firestore.Transaction) error {
    doc, err := tx.Get(docRef)
    // ... read QuotaUsage (any Get error → start at zero), add count to HighUsed/MediumUsed/LowUsed/TotalUsed ...
    return tx.Set(docRef, usage)
})
```

---

## Firestore Free Tier Limits

| Resource | Free Tier Limit | Notes |
|----------|----------------|-------|
| Reads | 50K/day | Use metadata-only fetches |
| Writes | 20K/day | Use batch operations |
| Deletes | 20K/day | Use soft delete to reduce |
| Storage | 1GB | Monitor `rawHTML` field size |

### Optimization Tips

1. **Reads**: Use `FetchAllMetadata()` instead of full fetch (90% savings)
2. **Writes**: Batch upserts (500 per batch)
3. **Deletes**: Soft delete pattern (reduces delete operations)
4. **Storage**: Consider compressing `rawHTML` if approaching limit

---

## Error Handling

### Wrapping

Repositories in this codebase wrap errors with context (`fmt.Errorf("get system stats: %w", err)`). There is no shared `ErrNotFound`; check `status.Code(err) == codes.NotFound` where a missing document is expected (`QuotaManager` currently treats any `Get` error on the daily usage doc as "not found" and starts from zero).

### Timeout Handling

Background work sets its own deadlines: crawl/reprocess jobs 30 min, validation worker 10 min, revalidation checker 30 min. Long-running jobs use `context.Background()` (not the HTTP request context) so they survive the request; `FinishRun` also uses `context.Background()` so the final status is written after cancellation.
