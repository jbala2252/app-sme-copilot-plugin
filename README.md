# Enterprise Application SME Copilot Plugin

A modular GitHub Copilot plugin framework that provides Principal-level engineering guidance across the entire application lifecycle.

## Structure
- `.github/plugin.json` — Plugin manifest and skill registrations.
- `agents/app-sme.agent.md` — Master orchestrator persona and global operating rules.
- `skills/` — 9 specialized lifecycle skills (`solution-architect`, `code-dev`, `refactor`, `code-review`, `upgrade`, `debug-rca`, `leak-detection`, `prod-support`, `testing`).
- `context/` — Application-specific ground truth (`architecture-map.md`, `coding-standards.md`, `runbooks.md`).
- `.mcp.json` — Model Context Protocol server definitions for Git history and live library docs.

## Quick Start
1. Extract this folder into your workspace (e.g., `C:\Users\bala_\Projects\wrkspc\app-sme-copilot-plugin`).
2. Populate the 3 markdown files inside `context/` with your application's architecture, standards, and production runbooks.
3. Reference the agent in Copilot Chat (e.g., `@app-sme`) with your task or use case.
# app-sme-copilot-plugin
