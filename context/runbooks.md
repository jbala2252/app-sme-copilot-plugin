# Production Runbooks

## Critical Alerts & Dashboards
- High latency / 5xx spike: Dashboard URL, primary log query, rollback trigger.
- High heap / GC pause spike: Heap dump capture steps, pod restart policy.

## Mitigation & Rollback Commands
- Feature flag toggles, deployment rollback steps, traffic draining procedures.
