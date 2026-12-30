# Salesforce DX, CLI, Debugging and Agentforce Developer Tools

---

## 🔷 1. Salesforce DX and Command-Line Interface

### 🔹 BRIEF NOTES
- Salesforce DX = source-driven development workflow.
- Salesforce CLI (`sf`) runs developer tasks from a terminal.
- VS Code edits source; Git tracks changes; an org executes metadata and tests.

### 🔹 DETAILED NOTES
A Salesforce DX project stores source files in a predictable layout, commonly `force-app/main/default`. The project configuration identifies package directories. Authenticate only the intended training org, keep secrets out of Git, review changed metadata and deploy only the intended files.

Example commands:
```bash
sf project generate --name sample-app
cd sample-app
sf org login web --alias TrainingOrg
sf org list
sf project retrieve start --metadata ApexClass --target-org TrainingOrg
sf project deploy start --source-dir force-app --target-org TrainingOrg
```

Use `sf help` and command-specific help for installed version options. Do not deploy unreviewed or unrelated code to production. A successful deploy does not prove that all behavior is correct; run tests.

---

## 🔷 2. Org Development Model

- Scratch org: temporary, configurable development environment.
- Sandbox: isolated copy of a Salesforce environment, depending on type.
- Developer Edition: standalone environment for learning and development.
- Production: live system, protect it from unintended changes.

Workflow: retrieve or create source → commit focused changes → deploy to test org → run tests → review changes → release through the approved process. Resolve conflicts with source history rather than blindly overwriting metadata.

---

## 🔷 3. Apex Replay Debugger

Debug logs show execution events, queries, exceptions and variable information. Replay debugging uses a saved log and source code to inspect an earlier execution. It is useful when reproducing a bug is difficult.

Steps:
1. Reproduce the issue in a test org.
2. Capture a log for the relevant execution.
3. Open the matching source in VS Code.
4. Replay the log and inspect variables and control flow.
5. Fix the cause and rerun tests.

Do not commit logs containing private data or access tokens to a public repository.

---

## 🔷 4. Agentforce Vibes and Agentforce DX

AI-assisted development can offer code explanations, drafts and suggestions. Review generated Apex, Lightning components and configuration just like ordinary code. Verify object names, permissions, tests and governor limits.

Agentforce DX supports a source-based workflow for agent configuration. An agent needs a clearly scoped job, appropriate topics/actions and tests. Use development tools to review, test and deploy only the intended agent changes.

---

## 🔷 FINAL UNDERSTANDING
CLI handles repeatable developer operations, Git preserves source history, and debugging/tests make deployments safer. AI coding assistance is useful but must be reviewed.

### References
- [Quick Start: Salesforce DX](https://trailhead.salesforce.com/content/learn/projects/quick-start-salesforce-dx)
- [Command-Line Interface](https://trailhead.salesforce.com/content/learn/modules/cli-basics)
- [Org Development Model](https://trailhead.salesforce.com/content/learn/modules/org-development-model)
- [Apex Replay Debugger](https://trailhead.salesforce.com/content/learn/projects/find-and-fix-bugs-with-apex-replay-debugger)
- [Agentforce Vibes Extension](https://trailhead.salesforce.com/content/learn/modules/einstein-for-developers)
- [Build an Agent Using Agentforce DX](https://trailhead.salesforce.com/content/learn/projects/create-an-agent-using-pro-code-tools)
