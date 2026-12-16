# 10. Implementation Roadmap

## Phase 0 — Project foundation
- Create Django project and apps: `accounts`, `providers`, `monitoring`, `usage`, `alerts`, `reports`, `audit`.
- Configure PostgreSQL, environment settings, logging, and Docker Compose.
- Add authentication and role-based permissions.
- Add base layout and navigation.

**Deliverable:** secure application skeleton.

## Phase 1 — Provider catalogue and credentials
- Provider registry and capability model.
- Provider configuration screens.
- Encrypted credential storage.
- Masked key display.
- Manual connection test.
- Audit logging.

**Deliverable:** providers can be configured and tested securely.

## Phase 2 — Monitoring core
- Common adapter interface.
- Celery + Redis integration.
- Monitoring schedules.
- ProviderCheck and QuotaSnapshot persistence.
- Normalised statuses, metrics, and errors.
- Stale-data handling.

**Deliverable:** scheduled provider monitoring framework.

## Phase 3 — First provider adapters
Implement and test adapters one by one, prioritising documented usage/rate-limit interfaces:
1. Groq
2. OpenRouter
3. Gemini
4. Cohere

Then add Cloudflare, NVIDIA, and SambaNova according to verified official capabilities.

**Deliverable:** provider-specific data collected with clear capability reporting.

## Phase 4 — Usage tracking and gateway
- Add optional internal AI request gateway.
- Capture provider response usage metadata and rate-limit headers.
- Store request events.
- Add local token/request aggregates.
- Clearly label traffic that is only observed through this gateway.

**Deliverable:** reliable local usage tracking for routed traffic.

## Phase 5 — Dashboard and analytics
- KPI tiles and provider cards.
- Donut, line, area, and bar charts.
- Provider details.
- Filters and time ranges.
- Recent activity and error views.
- Reset countdown for known reset timestamps.

**Deliverable:** premium monitoring dashboard.

## Phase 6 — Alerts, exports, and internal API
- Threshold alerts and cooldown.
- In-app notifications.
- CSV/XLSX exports.
- Availability API for other applications.
- API authentication and throttling.

**Deliverable:** operational monitoring platform.

## Phase 7 — Hardening and deployment
- Security review.
- Performance testing.
- Backup/restore testing.
- Monitoring worker health.
- Production deployment.
- Documentation and handover.

**Deliverable:** production-ready release.

## Suggested Django app structure

```text
ai_api_usage_monitor/
├── config/
├── apps/
│   ├── accounts/
│   ├── providers/
│   │   └── adapters/
│   ├── monitoring/
│   ├── usage/
│   ├── alerts/
│   ├── reports/
│   └── audit/
├── templates/
├── static/
├── tests/
├── requirements/
├── .env.example
├── manage.py
└── README.md
```

## Development rules
- Build in phases; do not generate the whole application in one unreviewed step.
- Use service classes for business logic and adapters for provider-specific behaviour.
- Add migrations for every schema change.
- Add tests alongside each feature.
- Keep provider secrets out of source control.
- Verify current official provider documentation before implementing each integration.
- Do not hard-code free-tier quotas; quotas vary and change.
