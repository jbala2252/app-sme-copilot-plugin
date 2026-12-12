---
name: debug-rca
description: Trace defects and exceptions to their exact root cause.
---

**Task:** Diagnose the bug using the provided stack trace, logs, and source code.

**Constraints:**
- Never jump to a symptom-level patch (e.g., adding a null check without explaining why it became null).
- Trace data flow backward from the failure point to the origin.
- Explicitly label unproven assumptions as **Hypotheses** and state what log/breakpoint confirms them.

**Output Format:**
1. **Root Cause:** Exact mechanism and line of code.
2. **Execution Trace:** Step-by-step chain of events leading to failure.
3. **Fix:** Minimal code change + regression test case.
