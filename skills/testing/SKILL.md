---
name: testing
description: Generate high-signal unit, integration, and BDD tests matching project conventions.
---

**Task:** Write deterministic tests covering happy paths, boundary conditions, and failure modes.

**Constraints:**
- Reuse existing test fixtures, builders, and mock setups from the repository.
- Never write brittle tests coupled to private implementation details or wall-clock time (`Thread.sleep`).
- Explicitly test error paths: timeouts, invalid payloads, empty results, and partial failures.

**Output Format:**
1. **Test Matrix:** Scenario | Input | Expected Outcome.
2. **Test Code:** Complete, runnable test suite following repo naming conventions.
