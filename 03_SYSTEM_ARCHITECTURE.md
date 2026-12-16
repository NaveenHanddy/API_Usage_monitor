# 3. System Architecture

## 3.1 Architecture overview

```text
Browser
  |
  v
Django Web UI ---- Django REST Framework API
  |                         |
  +-----------+-------------+
              |
        Application Services
              |
     +--------+---------+
     |                  |
Provider Registry   Usage / Metrics Service
     |                  |
Provider Adapters   Normalisation Layer
     |                  |
External AI APIs    PostgreSQL
                        |
                  Aggregation Jobs
                        |
                  Dashboard APIs

Celery Beat ---> Celery Workers ---> Provider Adapters
      |                |
      +-------------- Redis
```

## 3.2 Main components

### Web application
Responsible for authentication, navigation, dashboards, provider configuration, reports, and administration.

### Provider registry
Loads enabled provider adapters and their capabilities. The registry must not assume that all adapters support the same metrics.

### Provider adapter
Each adapter implements a common contract:
- `validate_configuration()`
- `test_connection()`
- `fetch_usage()` (optional)
- `fetch_models()` (optional)
- `normalise_response_headers()` (optional)
- `classify_error()`
- `get_capabilities()`

An adapter must explicitly return `unsupported` for unavailable capabilities.

### Provider gateway (optional MVP component)
Routes application-generated model requests through configured credentials. It records request metadata and token usage. If the application only monitors external projects without routing traffic through the gateway, local request counts will not represent total provider usage.

### Monitoring scheduler
Celery Beat schedules health and usage checks. Workers execute adapter operations with timeouts, retry policies, and provider-specific intervals.

### Metrics normalisation service
Converts provider-specific metrics into a common schema while retaining original metric name and source metadata.

### Aggregation service
Builds hourly/daily aggregates for charts and reporting.

### Alert service
Evaluates thresholds and creates deduplicated notifications.

## 3.3 Monitoring lifecycle
1. Scheduler selects an enabled provider credential due for checking.
2. Worker loads the adapter and decrypts the credential only in memory.
3. Adapter calls an official provider endpoint or performs a safe connectivity check.
4. Adapter parses response data and supported headers.
5. Normaliser creates common metric records.
6. Check result and safe diagnostics are persisted.
7. Alert rules are evaluated.
8. Dashboard reads the latest records and historical aggregates.

## 3.4 Provider request lifecycle (when gateway is enabled)
1. Client sends an authenticated request to the internal gateway.
2. Gateway checks provider availability and configured routing policy.
3. Gateway forwards the request to the provider.
4. Gateway records start time, response status, latency, model, token counts, and rate-limit headers.
5. Gateway returns the provider response to the client.
6. A 429 response is classified and recorded; retry only when safe and permitted.

## 3.5 Status model
- `HEALTHY`: last check succeeded and no known quota exhaustion.
- `DEGRADED`: reachable but rate-limited, partial metrics unavailable, or elevated errors.
- `QUOTA_EXHAUSTED`: provider explicitly reports exhaustion or a reliable rate-limit response indicates it.
- `UNAVAILABLE`: connection/authentication/configuration failure.
- `UNKNOWN`: no successful observation or data is stale.

Status must be accompanied by `status_reason`, `checked_at`, and `data_freshness`.

## 3.6 Metric source model
- `PROVIDER_API`
- `RESPONSE_HEADER`
- `PROVIDER_ERROR`
- `LOCAL_GATEWAY`
- `DERIVED`
- `MANUAL`

Every metric includes a `source` and `is_estimated`/`confidence` indicator.

## 3.7 Technology decisions
- Django + Django REST Framework for backend and internal API.
- PostgreSQL for production relational storage.
- Redis + Celery for scheduled monitoring and asynchronous tasks.
- Chart.js for graphs.
- Server-rendered Django templates are suitable for MVP; a separate SPA is optional.
- Docker Compose for local development.

## 3.8 Failure handling
- Apply connection and read timeouts to every provider request.
- Use bounded exponential backoff for transient failures.
- Do not retry invalid credentials or permanent client errors automatically.
- Respect `Retry-After` and provider reset headers.
- Circuit-break repeatedly failing providers.
- Do not allow monitoring jobs to overlap indefinitely.
- Keep the last known metric visible with a stale-data label if the latest check fails.

## 3.9 Extensibility
Adding a provider should require:
1. New adapter.
2. Provider-specific configuration schema.
3. Capability declaration.
4. Normalisation and error mapping.
5. Adapter unit tests and contract tests.
No dashboard schema changes should be required for standard metrics.
