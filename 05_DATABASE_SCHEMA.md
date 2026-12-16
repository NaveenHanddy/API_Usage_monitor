# 5. Database Schema

Use PostgreSQL in production. Use Django migrations and foreign keys. Suggested tables below are logical entities; exact Django model names can be adjusted.

## 5.1 `Provider`
- `id` — primary key
- `slug` — unique identifier, e.g. `gemini`, `groq`
- `name`
- `description`
- `documentation_url`
- `adapter_class`
- `is_enabled`
- `created_at`
- `updated_at`

## 5.2 `ProviderCapability`
- `id`
- `provider_id` — FK
- `capability_code` — e.g. `FETCH_ACCOUNT_USAGE`, `RATE_LIMIT_HEADERS`
- `support_level` — `SUPPORTED`, `PARTIAL`, `UNSUPPORTED`
- `notes`
- Unique constraint: provider + capability code

## 5.3 `ProviderCredential`
- `id`
- `provider_id` — FK
- `label`
- `encrypted_secret`
- `secret_fingerprint` — non-reversible identifier for duplicate detection, if appropriate
- `account_reference` — optional, non-secret project/account label
- `region`
- `is_enabled`
- `created_by_id`
- `last_rotated_at`
- `created_at`
- `updated_at`

Do not store plaintext API keys. Encryption key must be held outside the database, such as an environment secret manager.

## 5.4 `ProviderCheck`
- `id`
- `provider_id` — FK
- `credential_id` — nullable FK
- `check_type` — `CONNECTIVITY`, `USAGE`, `MODEL_LIST`
- `status`
- `status_reason`
- `response_time_ms`
- `checked_at`
- `error_code`
- `safe_error_message`
- `correlation_id`

## 5.5 `QuotaSnapshot`
- `id`
- `provider_id` — FK
- `credential_id` — nullable FK
- `model_name` — nullable
- `metric_code`
- `metric_kind`
- `used_value` — nullable decimal
- `limit_value` — nullable decimal
- `remaining_value` — nullable decimal
- `unit`
- `window_code` — e.g. `MINUTE`, `DAY`, `MONTH`, `CUSTOM`
- `reset_at` — nullable timestamp
- `source`
- `confidence`
- `observed_at`
- `raw_metric_name` — nullable
- Indexes: provider + observed_at; credential + observed_at; metric_code + observed_at

## 5.6 `ApiRequestEvent`
- `id`
- `provider_id` — FK
- `credential_id` — nullable FK
- `model_name`
- `endpoint_category`
- `http_status`
- `outcome`
- `input_tokens`
- `output_tokens`
- `total_tokens`
- `token_source` — `PROVIDER_REPORTED`, `ESTIMATED`, `UNAVAILABLE`
- `latency_ms`
- `occurred_at`
- `provider_request_id` — nullable
- `error_category`
- `safe_error_message`
- `correlation_id`

Only records requests routed through this application or explicitly imported from an authorised source. Do not imply this is account-wide usage if traffic bypasses the application.

## 5.7 `UsageAggregate`
- `id`
- `provider_id` — FK
- `credential_id` — nullable FK
- `model_name` — nullable
- `period_start`
- `period_type` — `HOUR`, `DAY`, `MONTH`
- `request_count`
- `success_count`
- `failure_count`
- `input_tokens`
- `output_tokens`
- `total_tokens`
- `estimated_token_count`
- Unique constraint over provider, credential, model, period start, period type.

## 5.8 `AlertRule`
- `id`
- `name`
- `provider_id` — nullable FK
- `metric_code`
- `condition` — `ABOVE`, `AT_OR_ABOVE`, `BELOW`, `EQUALS`
- `threshold_value`
- `enabled`
- `cooldown_minutes`
- `created_by_id`
- timestamps

## 5.9 `Notification`
- `id`
- `alert_rule_id` — nullable FK
- `provider_id` — nullable FK
- `severity`
- `title`
- `message`
- `created_at`
- `read_at`
- `deduplication_key`

## 5.10 `AuditLog`
- `id`
- `actor_id`
- `action`
- `object_type`
- `object_id`
- `safe_metadata` — JSON
- `created_at`
- IP address only if required by policy.

## 5.11 Data retention
- Detailed request events: configurable, e.g. 90 days by default.
- Quota snapshots: configurable, e.g. 180 days.
- Daily/monthly aggregates: retain longer.
- Audit logs: retain according to organisation policy.
- Provide a scheduled cleanup task and document retention settings.
