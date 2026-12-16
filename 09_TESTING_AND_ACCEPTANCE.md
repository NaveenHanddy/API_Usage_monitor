# 9. Testing Strategy and Acceptance Criteria

## 9.1 Testing layers
### Unit tests
- Metric normalisation.
- Header parsing.
- Reset timestamp parsing.
- Error classification.
- Token source classification.
- Encryption/decryption.
- Alert threshold evaluation.

### Adapter contract tests
Every adapter must:
- Declare capabilities.
- Return a consistent result schema.
- Handle missing optional fields.
- Handle authentication errors, 429 responses, 5xx errors, timeouts, and malformed JSON.
- Never return secrets in logs or safe error messages.

### Integration tests
- Add provider credential.
- Encrypt and persist credential.
- Run connection test.
- Execute scheduled monitoring task.
- Persist quota snapshot.
- Render provider status and dashboard data.
- Export filtered usage.
- Create and deduplicate alerts.

### UI tests
- Responsive dashboard.
- Filters and date range.
- Empty, loading, stale, and error states.
- Provider detail tabs.
- Masked credential display.
- Keyboard and accessibility checks.

### Security tests
- Permission checks.
- CSRF.
- Secret leakage scans in logs/responses.
- SSRF checks for configurable endpoints.
- Export authorisation.
- Credential rotation.

## 9.2 Acceptance criteria
1. An administrator can add, test, disable, and rotate provider credentials.
2. Credentials are encrypted at rest and never returned in plaintext after creation.
3. Each provider shows only metrics supported by its adapter.
4. Every metric includes a source and observation timestamp.
5. Unknown metrics show “Unavailable”, not zero.
6. Locally tracked usage is clearly distinguished from provider account-wide usage.
7. Reset countdown is displayed only when a reliable reset timestamp/window exists.
8. 429 responses are captured and classified without assuming every 429 means daily quota exhaustion.
9. Dashboard cards and charts respond to date/provider filters.
10. CSV/XLSX exports respect permissions and filters.
11. Alerts trigger at configured thresholds and are deduplicated during cooldown.
12. A failed monitoring check does not erase the last successful snapshot.
13. Stale data is clearly marked.
14. Automated tests cover all supported adapters and critical security controls.

## 9.3 Definition of done
A feature is complete when code, tests, documentation, permission checks, error handling, and UI states are implemented; migrations are included; and no secrets or fabricated metrics are exposed.
