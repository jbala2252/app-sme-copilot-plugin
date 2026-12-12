---
name: upgrade
description: Plan and execute runtime, framework, or dependency upgrades safely.
---

**Task:** Analyze the codebase for breaking changes, deprecated APIs, and configuration shifts required for the target version upgrade.

**Constraints:**
- Separate **compile-time breaks** from **silent runtime behavior changes** (e.g., serialization defaults, connection pool settings, security filters, ORM dialect changes).
- Flag transitive dependency conflicts.

**Output Format:**
1. **Breaking Changes Matrix:** Component | Current | Target | Impact | Fix.
2. **Phased Migration Plan:** Dependency bump -> Config updates -> Code fixes -> Validation.
3. **Rollback Strategy:** How to revert safely if post-deploy metrics degrade.
