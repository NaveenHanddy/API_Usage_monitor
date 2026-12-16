# 1. Project Requirements Document (PRD)

## 1.1 Project name
**AI API Usage Monitor**

## 1.2 Purpose
Build a centralised web application that helps developers and administrators monitor multiple AI API providers from one dashboard. The platform should show usage, rate limits, quota availability, reset information, API health, model-level activity, errors, and historical trends.

## 1.3 Problem statement
AI providers expose usage and quota information in different ways. Some expose rate-limit headers on API responses, some provide account usage endpoints or dashboards, and others expose only partial information. Developers need one place to view available information without confusing provider-reported data with locally tracked usage.

## 1.4 Goals
- Register and manage multiple AI providers and API credentials.
- Monitor provider connectivity and supported quota metrics.
- Track requests and token usage generated through this application.
- Capture provider rate-limit headers and API error responses.
- Show quota reset times or reset windows when the provider exposes them.
- Provide historical analytics by provider, model, key, and time period.
- Notify users when configured thresholds are reached.
- Offer an internal API that other applications can use to inspect provider health and availability.
- Support safe provider selection/fallback as a separate, optional capability.

## 1.5 Target users and roles
### Administrator
- Manage users, providers, credentials, monitoring settings, and system configuration.
- View all provider and usage information.
- Configure alert thresholds and retention.

### Developer / Operator
- View assigned providers and usage.
- Add or rotate credentials if permitted.
- Inspect errors, reset information, and model usage.
- Export reports.

### Read-only viewer
- View dashboards and reports without changing credentials or settings.

## 1.6 Scope — MVP
1. Authentication and role-based access.
2. Provider catalogue and provider configuration.
3. Secure API-key storage.
4. Provider connection test.
5. Monitoring adapters for selected providers.
6. Local request/token accounting for traffic sent through the platform.
7. Capture rate-limit headers and provider error metadata.
8. Dashboard with KPI tiles, charts, filters, and provider cards.
9. Provider details page.
10. Reset countdown only when a reliable reset timestamp/window is available.
11. Usage history and CSV/XLSX export.
12. Alert rules and in-app notifications.
13. Audit log for credential and configuration changes.

## 1.7 Out of scope for MVP
- Reading private browser sessions or provider dashboards by scraping.
- Guaranteeing account-wide usage where the provider has no usage API.
- Circumventing provider limits, rotating identities, or creating accounts to evade quotas.
- Automatic model quality evaluation.
- Billing/payment processing.
- Automatically retrying every failed request without idempotency and retry policy controls.

## 1.8 Supported providers — initial catalogue
The application should be designed to support adapters for:
- Google Gemini API
- Groq
- OpenRouter
- Cloudflare Workers AI
- Cohere
- NVIDIA API / NIM services
- SambaNova Cloud

Provider support must be represented by capability flags. A provider may support connectivity checks but not account-wide token usage or exact reset timestamps.

## 1.9 Core dashboard requirements
Display:
- Number of configured providers.
- Number of healthy, degraded, unavailable, and quota-exhausted providers.
- Requests and tokens tracked today.
- Provider-reported remaining requests/tokens, when available.
- Locally tracked requests and tokens, clearly labelled.
- Usage trends over selectable periods.
- Provider distribution donut chart.
- Requests and tokens by provider/model.
- Success/failure distribution.
- Recent errors and latest monitoring checks.
- Reset countdown and timezone, only where known.

## 1.10 User stories
- As an administrator, I want to add a provider credential so the platform can monitor that provider.
- As an operator, I want to see whether a provider is reachable before routing traffic to it.
- As a developer, I want to see request and token usage by model and date.
- As an operator, I want to know whether a 429 response is a per-minute or daily quota issue when the provider supplies that detail.
- As an administrator, I want an alert when usage reaches a configured threshold.
- As a developer, I want to query provider availability from another application.
- As a viewer, I want to export a filtered usage report.

## 1.11 Product rules
- Every metric must include its source, observation time, and confidence/type.
- Unknown values must be `null` / “Not available”, never `0`.
- A provider API key is not assumed to have one universal quota; limits may vary by model, account tier, project, region, and endpoint.
- Reset times must retain the provider's timezone or offset and be displayed in the user's selected timezone.
- Provider-reported metrics and application-observed metrics must be visually distinct.
- Never log full API keys, authorization headers, or sensitive request payloads.

## 1.12 Success criteria
- A user can configure at least one provider and run a connection test.
- The dashboard clearly differentiates reported and locally measured metrics.
- Rate-limit headers are stored with request records where available.
- Unavailable metrics are clearly identified without fabricated values.
- All sensitive credentials are encrypted at rest and masked in the UI.
- Usage filters and exports return consistent data.
