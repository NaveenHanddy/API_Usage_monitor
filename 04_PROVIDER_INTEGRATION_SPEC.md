# 4. Provider Integration Specification

## 4.1 General rule
Implement one adapter per provider. Use official documentation and supported endpoints only. Do not scrape authenticated provider dashboards unless explicitly permitted by the provider. Provider API capabilities and free-tier quotas change; verify current documentation during implementation.

## 4.2 Capability matrix

| Provider | Connectivity test | Response rate-limit metadata | Account usage endpoint | Exact reset data |
|---|---|---|---|---|
| Google Gemini API | Yes, using a low-cost supported request or metadata endpoint | Capture available response/error metadata | Project usage visibility may be available through Google AI Studio/Cloud tooling; do not assume a public key-level remaining-quota endpoint | Only if exposed by the relevant API/monitoring source |
| Groq | Yes | Capture documented rate-limit headers | Depends on account/API capabilities | Capture provider-supplied reset header/value where available |
| OpenRouter | Yes | Capture response metadata | Key/account usage information endpoint is available for supported account details | Use returned data only; do not infer unsupported reset schedules |
| Cloudflare Workers AI | Yes | Capture response/error metadata | Account analytics/usage surfaces may be available depending on product and plan | Product-specific; do not assume token-based reset |
| Cohere | Yes | Capture rate-limit headers where documented | Plan/account-specific usage visibility | Only when returned |
| NVIDIA services | Yes | Product/API-specific | Product/API-specific | Only when returned |
| SambaNova Cloud | Yes | Product/API-specific | Product/API-specific | Only when returned |

This table is an implementation planning matrix, not a guarantee that every account has every endpoint enabled. Confirm current official API documentation and account entitlements before coding each adapter.

## 4.3 Common adapter interface
Each adapter should return a normalised object:

```json
{
  "provider": "provider_slug",
  "credential_id": 12,
  "checked_at": "2026-12-16T10:00:00Z",
  "connection_status": "HEALTHY",
  "response_time_ms": 245,
  "metrics": [
    {
      "metric_code": "RPM",
      "used": null,
      "limit": 30,
      "remaining": 18,
      "unit": "requests",
      "window": "minute",
      "reset_at": null,
      "source": "RESPONSE_HEADER",
      "confidence": "PROVIDER_REPORTED"
    }
  ],
  "models": [],
  "error": null
}
```

Use `null` for unknown values. Do not put sample values into production responses.

## 4.4 Metric codes
- `RPM`, `RPD`
- `TPM`, `TPD`
- `INPUT_TOKENS`, `OUTPUT_TOKENS`, `TOTAL_TOKENS`
- `DAILY_CREDITS`
- `NEURONS`
- `REQUESTS`
- `LATENCY_MS`
- `ERROR_RATE`

Metrics may be cumulative usage, rate limits, or remaining quota. Store `metric_kind` as one of `USAGE`, `LIMIT`, `REMAINING`, `RATE`, or `HEALTH`.

## 4.5 Rate-limit header parsing
- Header names are case-insensitive.
- Preserve only an allowlist of documented rate-limit fields.
- Parse numeric values and durations defensively.
- Store raw header names and safe values for debugging where permitted.
- Never persist authorization headers, cookies, or API keys.
- Treat missing headers as unavailable, not zero.

## 4.6 Token accounting
Priority order:
1. Provider response usage object.
2. Official SDK usage metadata.
3. Local tokenizer estimate, clearly marked `ESTIMATED`.
4. `null` / unavailable.

Input and output token counts must be stored separately. Do not count characters as tokens and label them as exact tokens.

## 4.7 Reset-time calculation
- Prefer provider-supplied absolute reset timestamp.
- If provider supplies a documented relative duration, derive the timestamp from observation time and mark it `DERIVED`.
- If provider documentation defines a reset schedule but no API exposes the next reset, display the schedule as informational only and label it `DOCUMENTED_SCHEDULE`, not live account data.
- Do not assume midnight UTC, midnight Pacific, or rolling 24 hours for all providers.
- Display the timezone/offset and the observation timestamp.

## 4.8 Error classification
Normalise provider errors into:
- `AUTHENTICATION_ERROR`
- `PERMISSION_ERROR`
- `RATE_LIMITED`
- `QUOTA_EXHAUSTED`
- `INVALID_REQUEST`
- `MODEL_UNAVAILABLE`
- `BILLING_OR_ACCOUNT_RESTRICTION`
- `NETWORK_ERROR`
- `PROVIDER_SERVER_ERROR`
- `UNKNOWN_ERROR`

A 429 alone may not prove a daily quota is exhausted; inspect provider error details and headers to classify the window.

## 4.9 Adapter development order
Recommended:
1. Groq — response rate-limit metadata.
2. OpenRouter — key information/usage capabilities.
3. Gemini — connectivity, response usage, available project-level monitoring integration.
4. Cohere.
5. Cloudflare Workers AI.
6. NVIDIA services.
7. SambaNova Cloud.

## 4.10 Provider documentation checklist
For each adapter, record:
- Official API documentation URL.
- Authentication method and scopes.
- Supported account tiers/regions.
- Usage endpoint and required permissions.
- Rate-limit header names and meanings.
- Reset timestamp format and timezone.
- Token usage response schema.
- Whether usage is per key, project, account, model, or endpoint.
- Endpoint costs/side effects.
- Terms and monitoring restrictions.
