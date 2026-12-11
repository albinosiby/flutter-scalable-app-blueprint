# Verification and handoff

Choose checks proportional to the work. Run available build/type/lint checks and relevant tests for implemented applications. Avoid tests that mirror implementation or assert documentation wording. Record unavailable checks and failures precisely.

## Acceptance cases

| Area | Verify |
| --- | --- |
| Navigation | Sidebar/mobile navigation, active routes, deep links, back/forward |
| Data | Loading, empty, populated, failure/retry, filters/sort/pagination |
| Forms | Invalid/valid input, server errors, pending state, duplicate prevention |
| Authorization | Signed-out and forbidden role/tenant access enforced server-side |
| Accessibility | Keyboard completion, focus, labels, contrast, reduced motion |
| Responsive UI | Mobile/desktop views, overflow, chart/table readability |
| Rendering | Hydration errors, layout shifts, server/client boundaries |
| Motion | Correct scroll container, cleanup on navigation, offscreen behavior |
| Performance | Production scroll traces with representative data; before/after for fixes |

Use unit tests for domain/validation logic, integration tests for data/mutation/authorization boundaries, and end-to-end tests for critical workflows. Use available browser tools for visual inspection and interaction. Static analysis cannot replace running the interface.

Match security review to scope: server authorization, tenant isolation where needed, validation, sessions, safe caches, secret isolation, dependency review, sanitized logs. Avoid unnecessary infrastructure for mock UIs and identify their limits.

## Deployment and documentation

For deployed products verify CI, environment variables, migration ordering, health/error monitoring, sensitive logs, and rollback. For persistent data document backup ownership, retention, and tested or explicitly untested restores. Confirm hosting limits/access before deployment; a build request does not authorize deployment.

Provide setup commands based on the actual package manager/lockfile, required variable names without secret values, API contracts where present, and user workflows. Distinguish mock features from working integrations.

Handoff: summarize outcomes, key architecture/design choices, verification, performance evidence with conditions, and remaining limits. Link changed artifacts. Do not claim every test passed when only a subset ran.
