# Testing Guidelines

## Test File Naming

### Convention

```
package_file.go       → package_file_test.go
parser.go            → parser_test.go
validation.go        → validation_test.go
```

**Pattern**: Test file has same name as source file with `_test` suffix.

### Test Package Naming

```go
// Option 1: Same package (white-box testing)
package crawler

func TestInternalFunction(t *testing.T) {
    // Can access unexported functions
}

// Option 2: Separate package (black-box testing)
package crawler_test

import "github.com/.../internal/business/crawler"

func TestPublicAPI(t *testing.T) {
    // Only access exported functions
}
```

**Pattern**: Use same package for testing internal logic, separate package for testing public API.

---

## Test Data Location

### testdata Directory

```
internal/business/crawler/
├── parser.go
├── parser_test.go
└── testdata/
    └── sample_page.html      # real ATMB detail page
```

**Pattern**: Store test fixtures in `testdata/` subdirectory (Go convention, excluded from builds). Add new fixtures (e.g., an iPost1 AJAX response) here rather than inlining large HTML.

### Loading Test Data

```go
func TestParseMailboxHTML(t *testing.T) {
    f, err := os.Open("testdata/sample_page.html")
    if err != nil {
        t.Fatalf("open sample html: %v", err)
    }
    defer f.Close()

    mailbox, err := ParseMailboxHTML(f, "https://anytimemailbox.com/locations/default")
    if err != nil {
        t.Fatalf("ParseMailboxHTML: %v", err)
    }
    if mailbox.AddressRaw.State != "IL" {
        t.Errorf("state = %q, want %q", mailbox.AddressRaw.State, "IL")
    }
}
```

---

## Running Tests

### All Tests

```bash
# From apps/api/
go test ./...
```

### Specific Package

```bash
# Verbose output
go test ./internal/business/crawler -v

# Specific test function
go test ./internal/business/crawler -run TestParseMailboxHTML -v

# With coverage
go test ./internal/business/crawler -cover
```

### Test Flags

| Flag | Purpose | Example |
|------|---------|---------|
| `-v` | Verbose output | `go test -v` |
| `-run` | Run specific test | `go test -run TestParser` |
| `-cover` | Show coverage | `go test -cover` |
| `-short` | Skip long tests | `go test -short` |
| `-timeout` | Set timeout | `go test -timeout 30s` |

---

## Mock Patterns

### Existing Test Files

| Package | Tests |
|---------|-------|
| `internal/business/crawler` | `parser_test.go`, `scraper_test.go`, `reprocess_test.go` |
| `internal/business/validation` | `service_test.go`, `batch_handler_test.go`, `backoff_test.go`, `errors_test.go` |
| `internal/platform/smarty` | `client_test.go` (mock, circuit breaker, batch) |
| `internal/platform/http` | `router_test.go` (export filename) |

### Smarty API Mock

Runtime mock mode via environment variable:

```bash
# .env.local
SMARTY_MOCK=true
```

**Implementation** (`smarty/client.go`): `ValidateMailbox` and `ValidateMailboxBatch` check `c.mock` and return the input with `CMRA="Y"`, `RDI="Commercial"`, a `StandardizedAddress` built from `AddressRaw`, and `LastValidatedAt=now`, without network calls.

In unit tests, construct the client directly:

```go
c := New(http.DefaultClient, Config{Mock: true})
```

or inject a fake `HTTPClient` to test real request/response handling:

```go
type roundTripperFunc func(req *http.Request) (*http.Response, error)
func (f roundTripperFunc) Do(req *http.Request) (*http.Response, error) { return f(req) }

c := New(roundTripperFunc(func(req *http.Request) (*http.Response, error) {
    return &http.Response{StatusCode: http.StatusTooManyRequests, Body: io.NopCloser(bytes.NewReader(nil))}, nil
}), Config{AuthIDs: []string{"id"}, AuthTokens: []string{"tok"}})
```

### Interface Fakes

Business code depends on small interfaces, so tests use in-memory fakes instead of Firestore, e.g. `scraper_test.go`:

```go
type mockFetcher struct {                                 // implements crawler.HTMLFetcher
    html   []byte
    perURL map[string][]byte
    err    error
}

type mockStore struct {                                   // implements crawler.MailboxStore
    existing    map[string]model.Mailbox
    saved       []model.Mailbox
    activeCalls []bulkSetActiveCall
}

func (m *mockStore) BatchUpsert(ctx context.Context, mailboxes []model.Mailbox) error {
    m.saved = append(m.saved, mailboxes...)
    return nil
}
```

**Pattern**: Fake the interface at the package boundary (`HTMLFetcher`, `MailboxStore`, `ValidationClient`, `validation.MailboxRepository`); assert on what was saved.

---

## Table-Driven Tests

### Pattern

```go
func TestParseMailboxHTMLCases(t *testing.T) {
    tests := []struct {
        name     string
        html     string
        expected model.Mailbox
        wantErr  bool
    }{
        {
            name: "valid location",
            html: `<html>...</html>`,
            expected: model.Mailbox{
                Name: "ABC Mailbox",
                AddressRaw: model.AddressRaw{
                    Street: "123 Main St",
                    City:   "Dover",
                    State:  "DE",
                },
            },
            wantErr: false,
        },
        {
            name:    "missing name",
            html:    `<html><div class="address">123 Main</div></html>`,
            wantErr: true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result, err := ParseMailboxHTML(strings.NewReader(tt.html), "https://example.com/l/test")

            if tt.wantErr {
                if err == nil {
                    t.Errorf("expected error, got nil")
                }
                return
            }

            if err != nil {
                t.Errorf("unexpected error: %v", err)
            }

            if result.Name != tt.expected.Name {
                t.Errorf("name = %v, want %v", result.Name, tt.expected.Name)
            }
            // ... more assertions ...
        })
    }
}
```

**Pattern**: Test multiple cases in one function, each case gets its own subtest with `t.Run()`.

---

## Parser Testing Patterns

### Testing HTML Parsing

- ATMB: `ParseMailboxHTML(r io.Reader, sourceLink string) (model.Mailbox, error)` against `testdata/sample_page.html`
- iPost1: `ipost1.ParseLocationsHTML(htmlContent string) ([]model.Mailbox, error)` against an AJAX `display` fragment

**Pattern**: Use real HTML fixtures from the actual sites and assert every extracted field (name, street, city, state, zip, price). When a parser fix changes output, add a fixture case and bump `CurrentParserVersion`.

---

## Integration vs Unit Tests

### Unit Test

Tests single function in isolation:

```go
func TestHashMailboxKey(t *testing.T) {
    addr := model.AddressRaw{Street: "123 Main", City: "Dover", State: "DE", Zip: "19901"}
    hash1 := util.HashMailboxKey("ABC Store", addr)
    hash2 := util.HashMailboxKey("ABC Store", addr)
    hash3 := util.HashMailboxKey("XYZ Store", addr)

    if hash1 != hash2 {
        t.Error("Same input should produce same hash")
    }

    if hash1 == hash3 {
        t.Error("Different input should produce different hash")
    }
}
```

### Integration Test

Tests multiple components together. There are no Firestore-backed integration tests in the repo today; if you add one, guard it like this (illustrative):

```go
func TestCrawlerFullWorkflow(t *testing.T) {
    if testing.Short() {
        t.Skip("Skipping integration test in short mode")
    }

    // Setup
    ctx := context.Background()
    firestoreClient := setupTestFirestore(t)
    defer firestoreClient.Close()

    smartyClient := &smarty.Client{Config: smarty.Config{Mock: true}}
    repo := repository.NewMailboxRepository(firestoreClient)

    // Run crawler
    scraper := crawler.NewScraper(repo, smartyClient)
    err := scraper.Run(ctx, []string{"https://example.com/test"})

    if err != nil {
        t.Fatalf("Scraper failed: %v", err)
    }

    // Verify results in database
    results, err := repo.FetchAllMap(ctx)
    if err != nil {
        t.Fatalf("Failed to fetch results: %v", err)
    }

    if len(results) == 0 {
        t.Error("Expected at least one result")
    }
}
```

**Pattern**: Mark integration tests with `testing.Short()` check, skip with `go test -short`.

---

## Test Assertions

### Error Checking

```go
// Basic error check
if err != nil {
    t.Errorf("unexpected error: %v", err)
}

// Expected error
if err == nil {
    t.Error("expected error, got nil")
}

// Specific error
if !errors.Is(err, repository.ErrNotFound) {
    t.Errorf("expected ErrNotFound, got %v", err)
}
```

### Value Comparisons

```go
// Equality
if got != want {
    t.Errorf("got %v, want %v", got, want)
}

// Deep equality (for structs/slices)
if !reflect.DeepEqual(got, want) {
    t.Errorf("got %+v, want %+v", got, want)
}

// String contains
if !strings.Contains(result, "expected substring") {
    t.Errorf("result %q does not contain expected substring", result)
}
```

---

## Test Helpers

### Setup/Teardown Pattern

```go
func setupTestDB(t *testing.T) *firestore.Client {
    t.Helper()  // Marks this as helper function

    ctx := context.Background()
    client, err := firestore.NewClient(ctx, "test-project")
    if err != nil {
        t.Fatalf("Failed to create test client: %v", err)
    }

    // Cleanup
    t.Cleanup(func() {
        client.Close()
    })

    return client
}

func TestWithDatabase(t *testing.T) {
    db := setupTestDB(t)  // Automatic cleanup
    // ... use db ...
}
```

**Pattern**: Use `t.Helper()` in setup functions and `t.Cleanup()` for teardown.

---

## Test Coverage

### Running with Coverage

```bash
# Generate coverage report
go test ./... -coverprofile=coverage.out

# View coverage in browser
go tool cover -html=coverage.out

# Coverage by function
go tool cover -func=coverage.out
```

### Coverage Expectations

| Package Type | Target Coverage |
|-------------|----------------|
| Core business logic (crawler, parser) | 80%+ |
| Repository layer | 70%+ |
| HTTP handlers | 60%+ |
| Utilities | 90%+ |

**Pattern**: Focus on testing critical paths (parsers, validation) more than HTTP boilerplate.

---

## Common Test Patterns

### Testing Time-Dependent Code

```go
// Use fixed time for deterministic tests
func TestTimestamp(t *testing.T) {
    fixedTime := time.Date(2026, 3, 13, 12, 0, 0, 0, time.UTC)

    // Option 1: Pass time as parameter
    result := generateFilename(fixedTime)
    expected := "mailbox-20260313T120000Z.csv"

    if result != expected {
        t.Errorf("got %v, want %v", result, expected)
    }
}
```

### Testing Context Cancellation

```go
func TestContextCancellation(t *testing.T) {
    ctx, cancel := context.WithCancel(context.Background())
    cancel()  // Cancel immediately

    err := longRunningOperation(ctx)

    if !errors.Is(err, context.Canceled) {
        t.Errorf("expected context.Canceled, got %v", err)
    }
}
```

---

## What to Test

### ✅ Should Test

1. **Parsers**: All HTML parsing logic
2. **Validation**: Address validation, deduplication logic
3. **Data transformations**: Hash computation, filename generation
4. **Error handling**: Edge cases, invalid input
5. **Business logic**: Batch processing, mark-and-sweep

### ❌ Don't Need to Test

1. **Third-party libraries**: goquery, chromedp (already tested)
2. **Framework code**: Gin handlers (integration tests instead)
3. **Simple getters/setters**: No logic to test
4. **Configuration parsing**: Use integration tests

---

## Pre-Commit Testing

Always run before committing:

```bash
# Full test suite
go test ./...

# With coverage
go test ./... -cover

# Verbose for debugging failures
go test ./... -v
```

**Pattern**: Tests should be fast (<30s total) to encourage frequent running.
