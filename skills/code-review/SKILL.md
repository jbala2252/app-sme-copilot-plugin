---
name: code-review
description: Conduct a principal-level PR review focused on correctness, concurrency, security, and performance.
---

**Task:** Review the provided diff or files for production readiness.

**Constraints:**
- Ignore formatting/style issues a linter catches.
- Check specifically for: swallowed exceptions, missing timeouts/retries on external calls, N+1 queries, thread-safety bugs, and unclosed resources.
- If the code is sound, state "No blockers found" plainly.

**Output Format:**
Group findings strictly by severity:
- **Blockers (Must Fix):** Line ref, failure scenario, minimal fix.
- **Major (Should Fix):** Performance, maintainability, or resilience risks.
- **Minor / Nits:** Optional improvements.
