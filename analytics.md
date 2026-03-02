# Analytics engine idea (Android + FastAPI + DuckDB + Parquet)

## 1) High-level architecture

```text
Android App (Jetpack Compose)
  -> local event queue (Room/DataStore)
  -> periodic batch upload (WorkManager)
  -> FastAPI /v1/events/batch
  -> writes NDJSON staging files (optional)
  -> transforms to partitioned Parquet
  -> DuckDB reads Parquet directly for analytics
```

Core principle: **events are append-only**. Keep ingestion simple, then model/aggregate in SQL.

---

## 2) Event model (contract)

Use a stable schema with versioning:

```json
{
  "event_id": "uuid-v7",
  "event_name": "screen_view",
  "event_ts": "2026-03-01T23:45:22.123Z",
  "user_id": "hashed_user_or_null",
  "session_id": "uuid",
  "device_id": "install_scoped_id",
  "app_version": "1.4.2",
  "platform": "android",
  "os_version": "14",
  "locale": "en-US",
  "network_type": "wifi",
  "properties": {
    "screen": "home",
    "source": "push"
  },
  "schema_version": 1
}
```

Recommended standard events:
- `app_open`, `app_background`
- `screen_view`
- `cta_click`
- `feature_used`
- `purchase_started`, `purchase_completed`
- `api_error`

---

## 3) Android side (Jetpack Compose)

### Capture strategy
- Create `AnalyticsTracker` interface (`track(name, props)`).
- Inject it into ViewModels/use-cases, not directly into Composables when possible.
- Use Compose navigation listener to automatically emit `screen_view`.

### Reliability
- Persist events locally first (Room).
- Use `WorkManager` for background flush every N minutes and on constraints (network available, battery not low).
- Batch 50-200 events per request.
- Retry with exponential backoff.
- Deduplicate by `event_id`.

### Minimal Kotlin shape

```kotlin
interface AnalyticsTracker {
    fun track(eventName: String, properties: Map<String, Any?> = emptyMap())
}
```

```kotlin
@Serializable
data class AnalyticsEvent(
    val eventId: String,
    val eventName: String,
    val eventTs: String,
    val userId: String?,
    val sessionId: String,
    val deviceId: String,
    val appVersion: String,
    val platform: String = "android",
    val properties: Map<String, String> = emptyMap(),
    val schemaVersion: Int = 1
)
```

---

## 4) FastAPI ingestion service

### Endpoints
- `POST /v1/events/batch` -> receives list of events.
- `GET /v1/health` -> healthcheck.

### Validation
- Pydantic models for schema and max payload size.
- Reject future timestamps beyond tolerance (e.g., >15 min).
- Validate `schema_version`.

### Ingestion flow
1. Receive batch.
2. Add `server_received_at`.
3. Write to temporary/staging (optional NDJSON).
4. Convert to Parquet partition:
   - `s3://analytics/events/dt=YYYY-MM-DD/hour=HH/part-xxxx.parquet`
   - or local filesystem equivalent.
5. Return accepted/rejected counts.

Partition by `dt` and `hour` for query speed and manageable file sizes.

---

## 5) DuckDB + Parquet model

DuckDB can query Parquet directly, so no heavy ETL required initially.

### Raw external table/view

```sql
CREATE VIEW events_raw AS
SELECT *
FROM read_parquet('data/events/dt=*/hour=*/*.parquet');
```

### Example sessionized/clean model

```sql
CREATE OR REPLACE TABLE events_clean AS
SELECT
  event_id,
  event_name,
  try_cast(event_ts AS TIMESTAMP) AS event_ts,
  user_id,
  session_id,
  device_id,
  app_version,
  platform,
  properties,
  schema_version,
  server_received_at
FROM events_raw
WHERE event_id IS NOT NULL;
```

### Example metrics

```sql
-- Daily Active Users
SELECT date_trunc('day', event_ts) AS day, count(DISTINCT user_id) AS dau
FROM events_clean
WHERE user_id IS NOT NULL
GROUP BY 1
ORDER BY 1;

-- Feature adoption
SELECT properties->>'feature' AS feature, count(*) AS uses
FROM events_clean
WHERE event_name = 'feature_used'
GROUP BY 1
ORDER BY 2 DESC;
```

---

## 6) File layout recommendation

```text
data/
  events/
    dt=2026-03-01/
      hour=18/
        part-0001.parquet
      hour=19/
        part-0002.parquet
  marts/
    daily_metrics.parquet
```

Tips:
- Target Parquet files around 64-256 MB.
- Compress with Snappy or ZSTD.
- Avoid too many tiny files.

---

## 7) Privacy and security

- Never send raw PII unless absolutely needed.
- Hash user identifiers on device or server.
- Encrypt in transit (HTTPS).
- Add API key / signed token between app and ingestion.
- Define retention policy (e.g., raw 90 days, aggregates 1 year).

---

## 8) Suggested implementation phases

1. **Phase 1 (MVP)**
   - Android event queue + batch upload
   - FastAPI endpoint + Parquet writer
   - DuckDB raw queries
2. **Phase 2**
   - Data quality checks (required fields, anomaly alerts)
   - Scheduled materialized metrics tables
3. **Phase 3**
   - Dashboard layer (e.g., Metabase/Superset reading DuckDB outputs)
   - Cohort, funnel, retention analysis

---

## 9) Minimal FastAPI shape (example)

```python
from fastapi import FastAPI
from pydantic import BaseModel
from typing import Dict, List, Optional

app = FastAPI()

class Event(BaseModel):
    event_id: str
    event_name: str
    event_ts: str
    user_id: Optional[str] = None
    session_id: str
    device_id: str
    app_version: str
    platform: str = "android"
    properties: Dict[str, str] = {}
    schema_version: int = 1

@app.post("/v1/events/batch")
def ingest(events: List[Event]):
    # 1) validate + enrich
    # 2) write partitioned parquet
    # 3) return counts
    return {"accepted": len(events), "rejected": 0}
```

This structure gives you a low-cost analytics stack with strong scalability for mobile event data.

---

## 10) Android libraries and SDKs you can use

For your custom pipeline (FastAPI + Parquet + DuckDB), I recommend **manual event capture** with a few core Android libraries:

### Core app-side stack (recommended)
- **androidx.work:work-runtime-ktx**: reliable background batch upload.
- **androidx.room:room-ktx**: local persistent event queue.
- **org.jetbrains.kotlinx:kotlinx-serialization-json**: event serialization.
- **com.squareup.okhttp3:okhttp** (or Ktor client): batch transport to FastAPI.
- **androidx.datastore:datastore-preferences**: lightweight storage for device/session metadata.

### Device/OS info collection (no heavy SDK required)
Most of this can come from Android APIs directly:
- OS version: `Build.VERSION.RELEASE`, `Build.VERSION.SDK_INT`
- Device model/manufacturer: `Build.MODEL`, `Build.MANUFACTURER`
- App version: `PackageManager` (`versionName`, `versionCode`)
- Locale: `Locale.getDefault()`
- Time zone: `ZoneId.systemDefault()`
- Network type: `ConnectivityManager` + `NetworkCapabilities`

Optional helper libs (if you want convenience wrappers):
- **Timber** for structured local logging while developing analytics instrumentation.
- **Firebase Installations / your own UUID** for stable installation-scoped `device_id`.

### Third-party product analytics SDKs (optional)
If you want ready-made dashboards in parallel to your own warehouse:
- Firebase Analytics
- PostHog Android SDK
- Amplitude Android SDK
- Mixpanel Android SDK
- Segment Android SDK

Use these only if needed; your current architecture already supports full ownership of data.

---

## 11) OpenTelemetry on Android and FastAPI

Yes, **OpenTelemetry is possible** and a good idea, especially for distributed tracing.

### Android
- Use OpenTelemetry Java API/SDK manually in your app layer.
- Create spans around key flows: app start, screen load, checkout, API calls.
- Export via OTLP (directly or through your backend).

Practical note: mobile auto-instrumentation is less mature than backend; prefer **manual instrumentation** for high-value journeys.

### FastAPI
- Use `opentelemetry-instrumentation-fastapi` + OTLP exporter.
- Propagate trace context from Android request headers to backend spans.
- Add `trace_id` and `span_id` into analytics events so business events and traces can be correlated.

### Suggested dual model
1. **Business events** -> Parquet -> DuckDB (product analytics, KPIs)
2. **Telemetry traces/metrics/logs** -> OTel backend (Tempo/Jaeger/Grafana, etc.)

This separation keeps business reporting clean while still giving deep performance/latency debugging.

---

## 12) Marketplace-specific business analytics (seller rating, marketplace health)

Add business events with explicit domain fields in `properties` (or typed columns later in `events_clean`).

### Seller rating analytics
Track events:
- `seller_rating_submitted`
- `seller_rating_updated`
- `seller_review_reported`

Recommended properties:
- `seller_id`
- `buyer_id` (hashed)
- `order_id`
- `rating_value` (1-5)
- `rating_reason` (shipping, quality, communication)
- `response_time_hours`

Example KPIs:
- Average seller rating (7d, 30d)
- Rating distribution (% 1-star ... 5-star)
- Review-to-order ratio
- Seller response-time percentile

### Marketplace analytics
Track events:
- `listing_created`, `listing_published`, `listing_viewed`
- `offer_sent`, `offer_accepted`, `offer_rejected`
- `checkout_started`, `payment_succeeded`, `refund_issued`
- `dispute_opened`, `dispute_resolved`

Example KPIs:
- GMV by day/week
- Conversion funnel: listing view -> checkout start -> payment success
- Take rate (`platform_fee / gmv`)
- Refund rate and dispute rate
- Buyer repeat rate and seller retention

### DuckDB example for seller rating

```sql
SELECT
  properties->>'seller_id' AS seller_id,
  avg(cast(properties->>'rating_value' AS DOUBLE)) AS avg_rating,
  count(*) AS ratings_count
FROM events_clean
WHERE event_name = 'seller_rating_submitted'
GROUP BY 1
HAVING count(*) >= 5
ORDER BY avg_rating DESC;
```

If this grows, promote high-use fields (`seller_id`, `order_id`, `rating_value`, `gmv`) from JSON `properties` into typed columns for faster queries.
