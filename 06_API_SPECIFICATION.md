# 6. Internal REST API Specification

Base path: `/api/v1/`

All endpoints require authentication unless explicitly marked public. Use JSON. Enforce role-based access and pagination.

## 6.1 Provider endpoints
### `GET /providers/`
List providers visible to the current user.

### `GET /providers/{provider_id}/`
Return provider metadata and capabilities. Never return credential secrets.

### `POST /providers/{provider_id}/credentials/`
Add a credential. Accept secret only over HTTPS. Encrypt before storage. Return a masked credential label and ID, never the secret.

### `POST /credentials/{credential_id}/test/`
Run a connection test and return:
- `status`
- `checked_at`
- `response_time_ms`
- `safe_message`
- `capabilities_checked`

### `POST /credentials/{credential_id}/rotate/`
Replace a credential after permission checks. Audit the operation.

## 6.2 Monitoring endpoints
### `GET /providers/status/`
Return latest status per provider, including `checked_at`, `freshness`, and `status_reason`.

### `GET /providers/{provider_id}/metrics/latest/`
Return latest quota/usage metrics. Each metric includes:
- `metric_code`
- `metric_kind`
- `used`
- `limit`
- `remaining`
- `unit`
- `window`
- `reset_at`
- `source`
- `confidence`
- `observed_at`

### `GET /providers/{provider_id}/checks/`
Paginated monitoring history.

## 6.3 Usage endpoints
### `GET /usage/summary/`
Query parameters:
- `from`
- `to`
- `provider`
- `model`
- `credential`
- `group_by` (`provider`, `model`, `day`, `hour`)

Return totals and clearly label the data as locally tracked, imported, or provider-reported.

### `GET /usage/timeseries/`
Return time-series data for charting. Missing periods should be represented consistently.

### `GET /usage/events/`
Return filtered request events with pagination.

### `POST /usage/export/`
Start an asynchronous CSV/XLSX export. Return job ID.

### `GET /exports/{job_id}/`
Return export status and a time-limited download link/path after permission checks.

## 6.4 Alerts endpoints
- `GET /alerts/rules/`
- `POST /alerts/rules/`
- `PATCH /alerts/rules/{id}/`
- `DELETE /alerts/rules/{id}/`
- `GET /notifications/`
- `POST /notifications/{id}/read/`

## 6.5 Availability endpoint for other applications
### `GET /availability/`
Return provider status and capability information.

Example response:
```json
{
  "generated_at": "2026-12-16T10:00:00Z",
  "providers": [
    {
      "slug": "groq",
      "status": "HEALTHY",
      "checked_at": "2026-12-16T09:59:00Z",
      "is_stale": false,
      "available_for_routing": true,
      "reason": null
    }
  ]
}
```

`available_for_routing` is a policy decision based on configured rules and current observations; it is not a guarantee that the next request will succeed.

## 6.6 Error response format
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request could not be processed.",
    "details": {},
    "correlation_id": "..."
  }
}
```

## 6.7 API conventions
- Use UTC ISO-8601 timestamps.
- Use decimal/integer numeric values, not formatted strings.
- Use `null` for unknown values.
- Paginate list endpoints.
- Apply throttling to internal API endpoints.
- Do not expose provider secrets, raw sensitive payloads, or unfiltered provider headers.
