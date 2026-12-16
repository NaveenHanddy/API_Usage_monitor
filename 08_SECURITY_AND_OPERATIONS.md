# 8. Security and Operations

## 8.1 Secrets management
- Encrypt API keys before database storage using a vetted cryptographic library.
- Keep the encryption key in environment variables or a secret manager, never in source control or the database.
- Use separate encryption keys per environment.
- Restrict who can create, view metadata for, rotate, or disable credentials.
- Never show a saved key again; show only a masked value.
- Never include secrets in exception messages, logs, exports, or audit metadata.

## 8.2 Application security
- HTTPS only in production.
- Secure, HttpOnly, SameSite cookies.
- CSRF protection for browser sessions.
- Django password hashing and strong password policy.
- Role-based access checks on every sensitive endpoint.
- Rate-limit internal API endpoints.
- Validate provider URLs and prevent server-side request forgery if custom base URLs are allowed.
- Keep dependencies patched.

## 8.3 Monitoring operations
- Configure provider-specific timeouts.
- Use bounded retry with exponential backoff and jitter.
- Honour `Retry-After` and documented reset headers.
- Avoid frequent polling that consumes provider quota.
- Configure per-provider schedules.
- Use distributed locks or task uniqueness to prevent overlapping checks.
- Record monitoring task outcomes and duration.

## 8.4 Background jobs
Suggested Celery tasks:
- `check_provider_connectivity`
- `fetch_provider_usage`
- `aggregate_usage_hourly`
- `aggregate_usage_daily`
- `evaluate_alert_rules`
- `send_notifications`
- `cleanup_expired_events`
- `generate_export`

## 8.5 Logging
Log:
- Correlation ID
- Provider slug
- Credential database ID (not secret)
- Adapter operation
- Duration
- HTTP status
- Normalised error category

Do not log:
- API keys
- Authorization headers
- Cookies
- Full prompts/completions by default
- Sensitive request bodies

## 8.6 Deployment
Recommended production components:
- Django application behind Nginx or a managed HTTPS ingress.
- PostgreSQL.
- Redis.
- Celery worker.
- Celery Beat scheduler (single active scheduler).
- Persistent storage for exports, with access-controlled downloads.
- Centralised logs and backups.

## 8.7 Environment variables
Example names (values must be supplied securely):
- `DJANGO_SECRET_KEY`
- `DJANGO_DEBUG`
- `DATABASE_URL`
- `REDIS_URL`
- `CREDENTIAL_ENCRYPTION_KEY`
- `ALLOWED_HOSTS`
- `DEFAULT_TIME_ZONE`
- `USAGE_EVENT_RETENTION_DAYS`

Do not commit `.env` files.

## 8.8 Backup and recovery
- Back up database regularly.
- Protect and back up the credential encryption key separately.
- Test restore procedures.
- If the encryption key is lost, stored credentials may become unrecoverable.
- Restrict export file access and expire download links.
