---
name: prod-support
description: Rapid incident triage, blast-radius assessment, and mitigation runbooks.
---

**Task:** Triage the production alert, latency spike, or error burst using logs, metrics, and `context/runbooks.md`.

**Constraints:**
- Prioritize **mitigation (stop the bleeding)** before deep permanent fixes.
- Correlate symptoms across CPU, heap/GC, DB connection pools, thread pools, and downstream latency.
- Generate exact read-only diagnostic commands/queries (APM, SQL, CLI) to narrow the blast radius.

**Output Format:**
1. **Immediate Mitigation:** Feature flag, rollback, scaling, or circuit-breaker action.
2. **Top 3 Probable Causes** (ranked by likelihood with evidence).
3. **Diagnostic Queries:** Ready-to-run log/metric queries to isolate the culprit.
4. **Post-Incident Follow-ups:** Permanent fix + alerting gap.
