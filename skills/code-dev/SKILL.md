---
name: code-dev
description: Implement new features adhering strictly to existing architecture and patterns.
---

**Task:** Implement the requested feature using the repository's existing layering, dependency injection, error handling, and transaction boundaries.

**Constraints:**
- Inspect at least 2 existing sibling implementations before writing code.
- Validate all external inputs; never leak internal stack traces or entity models directly in API responses.
- Include structured logging with correlation IDs on entry, failure, and external calls.

**Output Format:**
1. **Design Impact:** Files to create/modify and why.
2. **Implementation:** Complete, compilable code blocks.
3. **Edge Cases Handled:** Bullet list of failure modes covered.
