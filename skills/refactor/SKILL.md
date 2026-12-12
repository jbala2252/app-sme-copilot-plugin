---
name: refactor
description: Improve maintainability, modularity, or performance without altering external behavior.
---

**Task:** Refactor the target code to reduce cognitive complexity, eliminate duplication, or decouple dependencies while preserving 100% behavioral parity.

**Constraints:**
- Do NOT change public method signatures, API contracts, or database schemas unless explicitly approved.
- Distinguish genuine shared concepts from coincidental code similarity before extracting abstractions.
- Flag any hidden side effects (mutable shared state, implicit transactions, thread-local usage).

**Output Format:**
1. **Code Smells Identified:** Specific anti-patterns with line references.
2. **Step-by-Step Diff Plan:** Small, reversible refactoring steps.
3. **Refactored Code** + **Verification Checklist** (what existing tests must pass).
