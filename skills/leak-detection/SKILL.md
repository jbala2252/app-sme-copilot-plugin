---
name: leak-detection
description: Identify heap retention, GC pressure, thread leaks, and unclosed resources.
---

**Task:** Audit the target code, heap dump summary (e.g., MAT dominator tree / GC root path), or GC logs to pinpoint object retention.

**Constraints:**
- Inspect specifically for: unbounded caches/maps, static collections, unremoved `ThreadLocal` variables, inner-class/lambda references capturing outer scopes, unclosed streams/connections, and listener/callback registrations without deregistration.
- Estimate retention growth under sustained production load.

**Output Format:**
1. **Leak Vector:** Exact class, field, and GC root retention path.
2. **Trigger Condition:** Under what traffic/data pattern memory grows.
3. **Remediation:** Bounded eviction policy, weak reference, or lifecycle cleanup code.
4. **Verification:** How to reproduce and confirm flat heap post-fix.
