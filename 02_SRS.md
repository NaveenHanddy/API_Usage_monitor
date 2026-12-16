# 2. Software Requirements Specification (SRS)

## 2.1 Introduction
This SRS defines the functional and non-functional requirements for AI API Usage Monitor.

### 2.1.1 System overview
A multi-user Django application that stores provider configurations, performs scheduled health/usage checks, records traffic routed through configured adapters, normalises provider metrics, and presents dashboards and reports.

### 2.1.2 Definitions
- **Provider**: external AI API service.
- **Credential**: API key or other secret used to access a provider.
- **Adapter**: provider-specific integration implementing a common interface.
- **RPM/RPD**: requests per minute/day.
- **TPM/TPD**: tokens per minute/day.
- **Provider-reported metric**: metric supplied by provider API or response metadata.
- **Locally measured metric**: metric calculated from requests made through this application.
- **Reset window**: provider-defined time at which a rate-limit counter or quota window refreshes.

## 2.2 Functional requirements

### FR-001 Authentication
The system shall allow authorised users to sign in and sign out.
The system shall enforce role-based permissions for administration, operations, and read-only access.

### FR-002 Provider catalogue
The system shall maintain a catalogue of supported providers.
Each provider shall have a display name, adapter identifier, documentation URL, enabled state, and supported capability list.

### FR-003 Credential management
The system shall allow permitted users to add, edit, disable, and rotate provider credentials.
Credentials shall be encrypted before database storage.
The UI shall show only a masked representation after saving.
The system shall never return plaintext credentials through normal read APIs.

### FR-004 Provider configuration
The system shall allow configuration of provider-specific options such as project/account identifiers, base URL where supported, region, organisation, and selected models.
Only options required by the relevant provider adapter shall be displayed.

### FR-005 Connectivity test
The system shall provide a manual connection test.
The result shall include success/failure, response time, checked timestamp, and a safe error summary.
A connection test shall not consume unnecessary generation tokens; use a low-cost metadata endpoint where available.

### FR-006 Scheduled monitoring
The system shall execute configurable background monitoring jobs.
Each check shall store provider, credential reference, check type, start/end time, result, response time, and safe error metadata.
The system shall support per-provider check intervals and backoff after repeated failures.

### FR-007 Request tracking
For API calls routed through the application's provider gateway, the system shall record provider, model, endpoint category, timestamp, HTTP status, latency, request ID where safe, and token counts when returned by the provider or SDK.
The system shall identify token counts as reported, estimated, or unavailable.

### FR-008 Rate-limit capture
The system shall capture recognised rate-limit response headers and provider error fields.
The adapter shall map provider-specific values into a common metric model.
Raw headers must be filtered to remove secrets and unrelated sensitive data.

### FR-009 Quota metrics
The system shall support the following optional metrics: RPM, RPD, TPM, TPD, daily credits, neurons, request count, input tokens, output tokens, and total tokens.
Each metric shall include value, limit, remaining value if supplied or safely derivable, unit, source, observation time, reset timestamp/window, and status.
The system shall not infer a provider's remaining quota from local traffic unless the metric is explicitly labelled as a local estimate and the baseline is known.

### FR-010 Reset information
The system shall store exact reset timestamps when supplied by the provider.
If only a reset duration/window is supplied, the system may calculate a derived timestamp and must label it as derived.
If no reset information is available, the UI shall show “Reset information unavailable”.
The system shall not assume all providers reset at midnight or at a universal timezone.

### FR-011 Dashboard
The system shall display KPI tiles, provider status cards, charts, recent events, and filters.
All charts shall be based on persisted data and shall show the selected date range and metric source.

### FR-012 Provider details
The system shall show provider-level health, credentials (masked), models, quota metrics, reset details, request history, token history, latency, and errors.

### FR-013 Search and filtering
The system shall allow filtering by provider, model, credential, date range, status, and metric source, subject to permissions.

### FR-014 Export
The system shall export filtered usage and monitoring records to CSV and XLSX.
Exports shall respect the user's access permissions and active filters.

### FR-015 Alerts
The system shall support configurable thresholds for locally measured usage and provider-reported remaining quota.
The system shall support in-app notifications in the MVP; email/Slack/webhook notifications may be added as optional channels.
Alert rules shall avoid repeated notifications by using cooldown/deduplication.

### FR-016 Provider availability API
The system shall expose authenticated internal endpoints for listing providers and retrieving their latest status/capabilities.
It shall clearly state the timestamp and source of the latest status.

### FR-017 Audit log
The system shall record credential creation, rotation, disablement, provider configuration changes, user permission changes, and alert-rule changes.
Audit records shall not contain secret values.

### FR-018 Retention
The system shall support configurable retention for detailed request events and longer retention for daily aggregates.

## 2.3 Non-functional requirements

### NFR-001 Security
- Use HTTPS in production.
- Encrypt provider credentials at rest using a key stored outside the database.
- Use CSRF protection, secure cookies, password hashing, and role-based access.
- Apply least-privilege permissions.
- Mask secrets in logs and UI.
- Support credential rotation and revocation.

### NFR-002 Performance
- Dashboard summary endpoints should target a response time under 2 seconds for normal datasets.
- Heavy aggregations and exports should run asynchronously when required.
- Use database indexes and pre-aggregated daily summaries.

### NFR-003 Reliability
- Monitoring failures must not crash the web application.
- Provider timeouts and retries must be bounded.
- Background tasks must be idempotent where practical.
- Store last successful check separately from latest check.

### NFR-004 Scalability
The system shall allow additional provider adapters without changing the dashboard's core data model.

### NFR-005 Usability
The UI shall be responsive, accessible, and understandable to users who are not familiar with provider-specific quota terminology.

### NFR-006 Observability
Application logs shall include correlation IDs and task IDs, but no credentials or sensitive payloads.
System health and background worker health shall be observable.

### NFR-007 Compatibility
The web application shall support current versions of major desktop and mobile browsers.

### NFR-008 Time handling
Store timestamps in UTC. Display timestamps in the user's selected timezone. Preserve provider-supplied timezone/offset details.

## 2.4 External interface requirements
- Provider HTTPS APIs and SDKs.
- PostgreSQL database.
- Redis broker/cache.
- Celery workers and scheduler.
- Browser-based web UI.
- Optional email provider for notifications.

## 2.5 Constraints and assumptions
- Provider quotas and API capabilities can change without notice.
- Some provider usage dashboards do not expose a public API for exact account-wide remaining quota.
- The platform cannot observe usage generated outside its gateway unless the provider offers an account-level usage endpoint.
- Model-specific quotas may differ from provider-level quotas.
- Provider terms of service and rate limits must be respected.

## 2.6 Acceptance conditions
The system is acceptable when all MVP requirements have corresponding tests and the release checklist in `09_TESTING_AND_ACCEPTANCE.md` passes.
