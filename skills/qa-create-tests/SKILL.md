---
name: qa-create-tests
description: >-
  Generate structured QA test cases from a Jira story, GitHub issue, links, or
  .md specification plus PR/code changes using three focused sub-agents
  (Story Analyst, PR Analyst, Test Case Writer), and save them to
  <project-root>/qa-tests/<name>.md. Use when the user asks to create,
  draft, or update QA test cases for a story, ticket, issue, spec, or PR.
---

# QA Create Tests

Orchestrate three single-purpose sub-agents. Keep each sub-agent scoped to its own job.

## Sub-Agents

Read the corresponding prompt in `./references/` and configure/spawn each sub-agent using your IDE/environment's sub-agent mechanism:

| Role | Reference | Capabilities |
| :--- | :--- | :--- |
| `story-analyst` | [story-analyst.md](./references/story-analyst.md) | File read, web/link fetch (if available), configured MCP tools (read-only) |
| `pr-analyst` | [pr-analyst.md](./references/pr-analyst.md) | File read, read-only shell/git inspection, configured MCP tools (read-only) |
| `test-case-writer` | [test-case-writer.md](./references/test-case-writer.md) | File read/create/edit (no MCP tools needed) |

## Workflow

> **Note:** Scan the configured MCP tools in your current IDE/environment first and use them inside corresponding sub-agents (`story-analyst` and `pr-analyst`), passing any available integrations (e.g., Jira/Atlassian, GitHub, Confluence) in their task prompts.

1. **Prepare sub-agents** using the system prompt from each reference file (reuse active ones if already spawned in this session).
2. **Analyze in parallel**:
   - Launch `story-analyst` with the story source (Jira key/URL, GitHub issue/URL, external link, or `.md` file path).
   - If code changes/PR exist, launch `pr-analyst` in parallel with the PR reference/URL, branch/commit ref, or local repository path.
   - Wait for both sub-agents to finish.
3. **Clarify with human-in-the-loop (if needed)**:
   - If `story-analyst` returns clarifying questions (gaps, ambiguities, or conflicting comments), ask the human-in-the-loop directly.
   - Pass the user's answers back to `story-analyst` (continuing the same sub-agent session if supported) to finalize the requirements summary.
4. **Write & save test cases**:
   - Launch `test-case-writer` with:
     - Finalized Story + Acceptance Criteria + Clarifications
     - Code changes + Existing test coverage summary (if any)
     - Project root directory and target path `<project-root>/qa-tests/<slug>.md`
   - Present the generated test cases table to the user and explicitly notify them of the saved file path.
5. **Handle change requests**:
   - When the user suggests changes, forward them to `test-case-writer` (continuing the same sub-agent session if supported).
   - `test-case-writer` updates the corresponding `.md` file in `qa-tests/` and reports what changed; notify the user of the updated file location and changes.
6. **Optional upload at end of cycle**:
   - Ask the human-in-the-loop whether they want to upload the created test cases to Zephyr, TestRail, or another destination (e.g., Jira, Confluence, GitHub).
   - If **Yes** and a matching MCP tool is available in your current IDE/environment, upload the test cases using MCP (confirming target project/suite/parent if unclear) and notify the user with a table:
     `| Title | Link |`
   - If no MCP tool is available for the requested destination, notify the user of the missing integration and point to the saved `qa-tests/<slug>.md` file.
