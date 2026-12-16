# 7. UI / UX Specification

## 7.1 Design direction
Create a premium, glossy, modern operations dashboard with a dark-first glassmorphism aesthetic:
- Deep navy/charcoal background.
- Translucent cards with subtle blur and fine borders.
- Restrained gradients and soft shadows.
- Colourful provider icons and status accents.
- Clear typography and strong visual hierarchy.
- Responsive layouts for desktop, tablet, and mobile.
- Avoid excessive glow, low contrast, or decorative effects that reduce readability.

## 7.2 Main navigation
- Overview
- Providers
- Usage Analytics
- Request Logs
- Alerts
- Exports
- Settings
- Audit Logs (administrator only)

## 7.3 Overview dashboard
### Header
- Page title: AI API Control Centre
- Current date/time and selected timezone
- Global date filter
- Refresh indicator and last data refresh time
- User menu and notification bell

### KPI tiles
1. Configured Providers
2. Healthy Providers
3. Requests Today
4. Tokens Today
5. Quota Exhausted
6. Active Alerts

Each tile should include a coloured icon, main value, small trend indicator versus the previous equivalent period, and a short explanatory label. Trend calculations must use actual stored data and show “No comparison” when insufficient history exists.

### Provider status grid
Each card should show:
- Provider logo/name
- Health status badge
- Last checked time and freshness
- Latest request/token usage where available
- RPM/RPD/TPM/TPD remaining where available
- Reset countdown only if reset timestamp is known
- Data source badge: Provider reported / Locally tracked / Estimated / Unavailable
- View details action

### Charts
- Donut: requests by provider for selected period.
- Donut: successful vs failed requests.
- Line/area: daily token usage over time.
- Bar: requests by provider or model.
- Optional stacked bar: input vs output tokens.
All charts need tooltips, legends, empty states, accessible labels, and date-range awareness.

### Recent activity
Show recent API calls, monitoring checks, rate-limit events, provider failures, and alerts.

## 7.4 Provider details page
Tabs:
- Overview
- Quotas & Limits
- Models
- Request History
- Errors
- Configuration

Show separate sections for:
- Provider-reported quota metrics.
- Locally tracked usage.
- Account-level metrics, if available.
- Model-level metrics, if available.
- Last successful check and latest failed check.
- Reset time, timezone, source, and confidence.

## 7.5 Usage analytics page
Filters:
- Date range
- Provider
- Credential label
- Model
- Request outcome
- Metric source

Charts:
- Requests and tokens over time.
- Provider comparison.
- Model comparison.
- Latency trend.
- Error-rate trend.

Provide CSV/XLSX export.

## 7.6 Alerts page
- Active alerts and severity.
- Alert history.
- Threshold configuration.
- Cooldown and notification channel settings.

## 7.7 Provider setup flow
1. Select provider.
2. Enter a friendly credential label.
3. Enter API key/secret.
4. Enter provider-specific project/account/region settings if required.
5. Save securely.
6. Run connection test.
7. Display supported monitoring capabilities and unavailable metrics before enabling monitoring.

## 7.8 UI states
- Loading skeletons.
- Empty state for no providers.
- Stale data warning.
- Partial metrics warning.
- Quota exhausted state.
- Authentication/configuration failure.
- Provider unavailable.
- Unknown reset time.
- Export in progress/failed/completed.

## 7.9 Visual semantics
- Green: healthy.
- Amber: degraded or approaching threshold.
- Red: quota exhausted or unavailable.
- Grey: unknown or unsupported.
- Blue/purple: informational or locally measured.

Do not use colour alone to communicate status; include text labels and icons.

## 7.10 Accessibility
- Maintain readable contrast.
- Support keyboard navigation and visible focus.
- Provide text alternatives for charts.
- Use semantic headings and form labels.
- Respect reduced-motion preferences.
