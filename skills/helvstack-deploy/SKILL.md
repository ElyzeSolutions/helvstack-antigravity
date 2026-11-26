---
name: helvstack-deploy
description: Plan, deploy, and verify an application on Helvstack from Antigravity. Use for an initial deployment, an update to a live app, or a request to inspect its deployment status.
---

# Deploy on Helvstack

1. Inspect the repository for the runnable services, build commands, runtime dependencies, and required variable names. For a live app, read its current deployment and files before preparing edits.
2. Use the Helvstack MCP connection to confirm the workspace and project the user wants. If it needs authentication, start the Antigravity sign-in and ask the user to approve that project in the Helvstack console.
3. Use the applicable Helvstack tool to plan the change. Show the user the project, affected services, URL and any charge or access change reported by the plan. Get explicit approval before applying a consequential change.
4. Apply the approved plan with a stable idempotency key for retries. Poll any returned operation to a terminal state and check the live app and the relevant deployment status.
5. Report the project, deployment or operation ID, live URL, and what you verified. If the operation failed, report its status and the recovery action the available evidence supports.

Guide secret entry and paid-plan changes to the Helvstack console. For multi-service configuration, CLI or API fallback, or recovery, read the canonical deployment skill before proceeding. [Helvstack deployment skill](https://console.helvstack.com/agent/helvstack-agent-deploy/SKILL.md)
