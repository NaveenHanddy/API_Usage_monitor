# AI API Usage Monitor — Documentation Pack

This documentation pack defines a Django-based platform for monitoring AI provider API usage, quotas, rate limits, reset windows, health, and historical consumption.

## Documents
1. `01_PROJECT_REQUIREMENTS.md` — product goals, scope, user stories, and acceptance criteria.
2. `02_SRS.md` — Software Requirements Specification (functional and non-functional requirements).
3. `03_SYSTEM_ARCHITECTURE.md` — architecture, components, monitoring flow, and design decisions.
4. `04_PROVIDER_INTEGRATION_SPEC.md` — provider adapters, data availability, quota semantics, and safe handling of unknown metrics.
5. `05_DATABASE_SCHEMA.md` — proposed entities, fields, relationships, and retention.
6. `06_API_SPECIFICATION.md` — internal REST API endpoints and response conventions.
7. `07_UI_UX_SPECIFICATION.md` — premium dashboard layout, pages, visual language, and interactions.
8. `08_SECURITY_AND_OPERATIONS.md` — key security, background jobs, logging, deployment, and operations.
9. `09_TESTING_AND_ACCEPTANCE.md` — test strategy and release acceptance criteria.
10. `10_IMPLEMENTATION_ROADMAP.md` — phased implementation plan and deliverables.

## Important product rule
Provider quota data is not uniformly available. The application must distinguish:
- **Provider-reported**: returned directly by an official API or response header.
- **Locally measured**: calculated from requests routed through this application.
- **Estimated**: calculated from a documented assumption; must be labelled as an estimate.
- **Unavailable**: provider does not expose the metric through the connected integration.

Never display locally counted tokens or requests as the provider's complete account-wide usage unless all relevant traffic is routed through this application. Never invent a reset time or remaining quota.

## Recommended initial stack
- Python 3.12+
- Django 5.x (pin a supported version at implementation time)
- Django REST Framework
- PostgreSQL for production; SQLite only for local development
- Celery + Redis for scheduled checks and asynchronous tasks
- Chart.js for dashboard visualisations
- Bootstrap 5 or a component-based frontend
- `cryptography` for encrypted provider credentials
- Docker Compose for local development

## Implementation principle
Build a provider-neutral monitoring core and add one adapter per provider. Start with providers that expose useful usage or rate-limit data, then add integrations with partial visibility.
