# Frontend Component Patterns

> Layout: `apps/web/` has no `src/` directory. Entry `index.tsx` (QueryClientProvider + ToastProvider) → `App.tsx`, which switches pages with `useState` (no router): `pages/Mailboxes.tsx`, `pages/Analytics.tsx`, `pages/Crawler.tsx`, plus a Settings placeholder.

## Toast Notification System

**Location**: `contexts/ToastContext.tsx`, `components/Toast.tsx`, `components/ToastContainer.tsx`

### Basic Usage

```typescript
import { useToast } from '../contexts/ToastContext';

function MyComponent() {
  const { showToast } = useToast();

  const handleClick = () => {
    showToast('Operation successful!', 'success');
    showToast('Error occurred', 'error', 5000); // Custom duration
  };
}
```

### Toast Types

| Type | Color | Icon | Use Case |
|------|-------|------|----------|
| `success` | Green | ✓ | Successful operations |
| `error` | Red | ✗ | Failed operations |
| `info` | Blue | ℹ | Informational messages |
| `warning` | Yellow | ⚠ | Warnings |

### Features

- **Auto-dismiss**: Default 5 seconds via `showToast(message, type, duration)`; `duration <= 0` keeps it until closed
- **Positioning**: Bottom-right corner (`ToastContainer`)
- **Max visible**: 3 (`toasts.slice(-3)` shows the newest three)
- **No dependencies**: Pure React implementation

### Pattern: Operation Lifecycle

```typescript
const handleExport = async () => {
  showToast('Preparing export...', 'info');

  try {
    await exportData();
    showToast('Export completed!', 'success');
  } catch (error) {
    showToast('Export failed', 'error');
  }
};
```

---

## Reusable Badge Components

**Location**: `components/badges/` (re-exported from `components/badges/index.ts`)

### Available Badges

```typescript
import { RDIBadge, CMRABadge, SourceBadge } from '../components/badges';

// RDI Badge (lucide icon + text)
<RDIBadge rdi="Commercial" />    // Blue "Commercial"
<RDIBadge rdi="Residential" />   // Green "Residential" — any non-Commercial value renders this

// CMRA Badge
<CMRABadge cmra="Y" />           // Amber "CMRA"
<CMRABadge cmra="N" />           // Slate "Not CMRA" — any non-Y value renders this

// Source Badge
<SourceBadge source="iPost1" />  // Purple "iPost1"
<SourceBadge source="ATMB" />    // Indigo "ATMB" — any non-iPost1 value renders this
```

There is no "Unknown" state: empty values fall into the second branch. Add one if unvalidated records need to be distinguished.

### Styling Patterns

Each badge is a `React.FC` with a props interface and handles its own Tailwind classes:

```typescript
interface RDIBadgeProps {
  rdi: string;
}

export const RDIBadge: React.FC<RDIBadgeProps> = ({ rdi }) => {
  if (rdi === 'Commercial') {
    return (
      <span className="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-blue-100 text-blue-800">
        <Building2 size={12} className="mr-1" /> Commercial
      </span>
    );
  }
  return (
    <span className="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-green-100 text-green-800">
      <Home size={12} className="mr-1" /> Residential
    </span>
  );
};
```

**Pattern**: Encapsulate styling logic within the component, consistent size/shape. Tailwind is loaded from the CDN in `index.html`.

---

## StatCard Component

**Location**: `components/ui/StatCard.tsx`

### Usage

```typescript
import { StatCard } from '../components/ui/StatCard';

<StatCard
  title="Total Mailboxes"
  value="2,045"
  icon={<TrendingUp />}
  color="bg-primary text-primary"
  onClick={() => setFilter('all')}
  isActive={filter === 'all'}
/>
```

### Props

| Prop | Type | Description |
|------|------|-------------|
| `title` | string | Card header text |
| `value` | string | Main display value (format numbers before passing) |
| `icon` | ReactNode | Icon component (required) |
| `color` | string | Tailwind color classes (required) |
| `onClick` | () => void | Optional click handler (makes card interactive) |
| `isActive` | boolean | Optional visual active state |

### Pattern: Filter Cards

```typescript
const [filter, setFilter] = useState<string>('all');

<div className="grid grid-cols-4 gap-4">
  <StatCard
    title="All Mailboxes"
    value={stats.total}
    onClick={() => setFilter('all')}
    isActive={filter === 'all'}
  />
  <StatCard
    title="Commercial"
    value={stats.commercial}
    onClick={() => setFilter('commercial')}
    isActive={filter === 'commercial'}
  />
</div>
```

**Pattern**: Use `isActive` to highlight selected filter, consistent grid layout.

---

## CSV Export Hook

**Location**: `hooks/useCSVExport.ts`

### Usage

```typescript
import { useCSVExport } from '../hooks/useCSVExport';

function MailboxesPage() {
  const { exportCSV } = useCSVExport();

  const handleExport = () => {
    exportCSV({ state, cmra, rdi, source });  // MailboxFilter; returns Promise<boolean>
  };

  return <button onClick={handleExport}>Export CSV</button>;
}
```

### Features

1. **Fetch-based download**: Better error handling than `window.open`
2. **Client-side filename**: built from the filters and the **local** time; the server's `Content-Disposition` filename is ignored
3. **Always active only**: sends `active=true`
4. **Toast notifications**: info (8s) → success / error
5. **Blob cleanup**: `revokeObjectURL` and anchor removal

### Implementation Pattern

```typescript
const API_BASE = import.meta.env.VITE_API_BASE_URL || 'http://localhost:8080';

export const useCSVExport = () => {
  const { showToast } = useToast();

  const exportCSV = async (filter?: MailboxFilter) => {
    try {
      showToast('Preparing your export...', 'info', 8000);

      const qs = filter
        ? toQueryString({ state: filter.state, cmra: filter.cmra, rdi: filter.rdi, source: filter.source, active: 'true' })
        : 'active=true';
      const response = await fetch(`${API_BASE}/api/mailboxes/export?${qs}`);
      if (!response.ok) throw new Error(`Export failed with status ${response.status}`);

      const filename = generateFilename(filter);  // client-side, local time
      const blob = await response.blob();
      const downloadUrl = window.URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = downloadUrl;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      window.URL.revokeObjectURL(downloadUrl);
      document.body.removeChild(a);

      showToast('CSV exported successfully!', 'success');
      return true;
    } catch (error) {
      showToast(error instanceof Error ? error.message : 'Export failed. Please try again.', 'error');
      return false;
    }
  };

  return { exportCSV };
};
```

### Why Fetch over window.open?

| Approach | Error Handling | Filename Control | Toast Feedback |
|----------|---------------|------------------|----------------|
| `window.open()` | ❌ No | ❌ No | ❌ No |
| `fetch()` + blob | ✅ Yes | ✅ Yes | ✅ Yes |

---

## Export Filename Format

Two filename generators exist; the **frontend's** is what users get.

### Frontend (used for downloads)

```
mailbox_{state}_{source}_{rdi}_{CMRA|Non-CMRA}_{YYYY-MM-DD-HH-MM-SS}.csv
```

- Underscore separators, empty filters skipped
- `cmra=Y` → `CMRA`, `cmra=N` → `Non-CMRA`
- Timestamp in the browser's **local** time

| Active Filters | Filename |
|----------------|----------|
| None | `mailbox_2026-03-14-21-33-16.csv` |
| State=CA | `mailbox_CA_2026-03-14-21-33-16.csv` |
| State=CA, Source=ATMB, RDI=Commercial, CMRA=Y | `mailbox_CA_ATMB_Commercial_CMRA_2026-03-14-21-33-16.csv` |

### Backend (`Content-Disposition`)

`generateExportFilename` in `internal/platform/http/router.go` produces `mailbox-{state}-{source}-{cmra}-{rdi}-{YYYYMMDDTHHMMSSZ}.csv` (hyphens, UTC). CORS exposes `Content-Disposition`, but the current UI does not read it. If you change one format, decide whether to keep both.

---

## Component Composition Patterns

### Container/Presenter Pattern

```typescript
// Container (pages/Mailboxes.tsx)
function MailboxesPage() {
  const [data, setData] = useState([]);
  const [filters, setFilters] = useState({});

  // Fetch data, handle state
  useEffect(() => {
    fetchMailboxes(filters).then(setData);
  }, [filters]);

  return <MailboxesTable data={data} onFilterChange={setFilters} />;
}

// Presenter (components/MailboxesTable.tsx)
function MailboxesTable({ data, onFilterChange }) {
  return (
    <table>
      {data.map(item => <MailboxRow key={item.id} {...item} />)}
    </table>
  );
}
```

**Pattern**: Pages handle state/data fetching, components handle presentation.

---

## TanStack Query Patterns

### Basic Query

```typescript
import { useQuery } from '@tanstack/react-query';
import { fetchMailboxes } from '../services/api';

function MailboxesPage() {
  const { data, isLoading, error } = useQuery({
    queryKey: ['mailboxes', filters],
    queryFn: () => fetchMailboxes(filters),
  });

  if (isLoading) return <Loading />;
  if (error) return <Error message={error.message} />;

  return <MailboxesTable data={data} />;
}
```

### Mutation Pattern

```typescript
import { useMutation, useQueryClient } from '@tanstack/react-query';

function CrawlerPage() {
  const queryClient = useQueryClient();
  const { showToast } = useToast();

  const startCrawl = useMutation({
    mutationFn: () => api.startCrawl(),
    onSuccess: (data) => {
      showToast('Crawl started!', 'success');
      queryClient.invalidateQueries({ queryKey: ['crawl-runs'] });
    },
    onError: (error) => {
      showToast('Failed to start crawl', 'error');
    },
  });

  return <button onClick={() => startCrawl.mutate()}>Start Crawl</button>;
}
```

---

## Loading States

### Skeleton Pattern

```typescript
function MailboxesTable({ isLoading, data }) {
  if (isLoading) {
    return (
      <div className="animate-pulse">
        {[...Array(5)].map((_, i) => (
          <div key={i} className="h-16 bg-gray-200 mb-2 rounded" />
        ))}
      </div>
    );
  }

  return <table>{/* actual data */}</table>;
}
```

**Pattern**: Show skeleton UI that matches final layout during loading.

---

## Error Boundaries

### Component-Level Error Handling

```typescript
function MailboxesPage() {
  const [error, setError] = useState<string | null>(null);

  const handleExport = async () => {
    try {
      await exportCSV(filters);
    } catch (err) {
      setError('Export failed. Please try again.');
      showToast('Export failed', 'error');
    }
  };

  return (
    <div>
      {error && <ErrorBanner message={error} onDismiss={() => setError(null)} />}
      <button onClick={handleExport}>Export</button>
    </div>
  );
}
```

**Pattern**: Show inline errors near the action that failed, allow dismissal.

---

## TypeScript Patterns

### Props Interface

```typescript
interface StatCardProps {
  title: string;
  value: string | number;
  icon?: React.ReactNode;
  color?: string;
  onClick?: () => void;
  isActive?: boolean;
}

export function StatCard({
  title,
  value,
  icon,
  color = 'bg-gray-100',
  onClick,
  isActive = false
}: StatCardProps) {
  // ...
}
```

**Pattern**: Define props interface, use default values, mark optional with `?`.

### API Response Types

Shared types live in `types.ts` (`Mailbox`, `MailboxFilter`, `Stats`, `CrawlRun`, `ValidationStats`, `ValidationRun`). All HTTP calls go through the `api` object in `services/api.ts`:

```typescript
// services/api.ts
const API_BASE = import.meta.env.VITE_API_BASE_URL || 'http://localhost:8080';

export const api = {
  getMailboxes: async (filter: MailboxFilter) => { /* GET /api/mailboxes */ },
  getStats: async (): Promise<Stats> => { /* ... */ },
  triggerCrawl: async (links: string[]): Promise<string> => { /* POST /api/crawl/run */ },
  triggerValidation: async () => { /* POST /api/validation/run */ },
  // getCrawlRuns, cancelCrawlRun, refreshStats, getValidationStats, getValidationRuns, ...
};
```

**Pattern**: Add new endpoints to `api` in `services/api.ts` and their types to `types.ts`; components call them through TanStack Query (`useQuery` / `useMutation`). `VITE_API_BASE_URL` is baked in at build time.
