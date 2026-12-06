---
name: qa-automate-tests
description: >-
  Generate or update automated tests from Zephyr, TestRail, links, or
  <project-root>/qa-tests/<name>.md test cases using three focused sub-agents
  (Test Analyst, Test Framework Analyst, Test Automation Writer), matching the
  project's existing test framework and style. Use when the user asks to
  automate QA test cases, convert manual test cases into automated tests, or
  update automated tests and their source .md test case files.
---

# QA Automate Tests

Orchestrate three single-purpose sub-agents. Keep each sub-agent scoped to its own job.

## Sub-Agents

Read the corresponding prompt in `./references/` and configure/spawn each sub-agent using your IDE/environment's sub-agent mechanism:

| Role | Reference | Capabilities |
| :--- | :--- | :--- |
| `test-analyst` | [test-analyst.md](./references/test-analyst.md) | File read, web/link fetch (if available), configured MCP tools (read-only) |
| `test-framework-analyst` | [test-framework-analyst.md](./references/test-framework-analyst.md) | File read, read-only shell inspection, configured MCP tools (read-only) |
| `test-automation-writer` | [test-automation-writer.md](./references/test-automation-writer.md) | File read/create/edit (no MCP tools needed) |

## Workflow

> **Note:** Scan the configured MCP tools in your current IDE/environment first and use them inside corresponding sub-agents (`test-analyst` and `test-framework-analyst`), passing any available integrations (e.g., Zephyr, TestRail, Jira/Atlassian, GitHub) in their task prompts.

1. **Prepare sub-agents** using the system prompt from each reference file (reuse active ones if already spawned in this session).
2. **Analyze in parallel**:
   - Launch `test-analyst` with the test case source (Zephyr/TestRail/Jira/GitHub/external link, or `<project-root>/qa-tests/<name>.md`).
   - Launch `test-framework-analyst` in parallel with the target project root (or remote repository reference).
   - Wait for both sub-agents to finish.
3. **Clarify with human-in-the-loop (if needed)**:
   - If `test-analyst` returns clarifying questions (missing test data/env/selectors, ambiguous assertions, scope selection, or auth-blocked Zephyr/TestRail link needing pasted/exported cases), ask the human-in-the-loop directly.
   - Pass the user's answers back to `test-analyst` (continuing the same sub-agent session if supported) to finalize the test case specification.
4. **Write automated tests**:
   - Launch `test-automation-writer` with:
     - Finalized test cases + clarifications + source `.md` path (if in `<project-root>/qa-tests/`)
     - Test framework, conventions, helpers, and example pattern summary from `test-framework-analyst`
     - Target project root directory
   - Present the `| Title | Path |` table returned by `test-automation-writer`, notify the user of the automated test locations, and explicitly notify them that no automated tests were committed.
   - **Important:** Do not commit any automated tests unless explicitly asked by the human-in-the-loop.
5. **Handle change requests**:
   - When the user suggests changes, forward them to `test-automation-writer` (continuing the same sub-agent session if supported).
   - `test-automation-writer` updates both the corresponding automated test file(s) and the corresponding `.md` file in `<project-root>/qa-tests/` (when present), then returns updated paths and changes; notify the user with the updated `| Title | Path |` table, summary, and confirmation that no automated tests were committed (unless explicitly asked to commit).
