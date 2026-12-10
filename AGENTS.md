# AGENTS.md

Repository guidance for AI agents working in `ai-harness`.

## Structure

```text
ai-harness/
├── .agents/hooks.json                   # Antigravity PreToolUse hook config
├── .claude/settings.json                # Claude Code PreToolUse hook config
├── .cursor/hooks.json                   # Cursor beforeShellExecution hook config
├── .github/hooks/qa-no-auto-commit.json # GitHub Copilot preToolUse hook config
├── hooks/                               # Deterministic no-auto-commit guardrail and tests
├── rules/                               # Writing and behavior rules
└── skills/                              # IDE-agnostic QA skills
```

## Rules

- Keep skills, rules, and guardrails IDE-agnostic (capability-based wording; avoid IDE-specific tool or path names inside `skills/`).
- Never commit `qa-tests/` test cases or automated tests without explicit confirmation from the human in the loop.
- Keep `hooks/qa_no_auto_commit.py` stdlib-only and preserve support for Antigravity, Cursor, Claude Code, GitHub Copilot, and Git `pre-commit`.
- Follow `rules/simplified-technical-english.mdc` for documentation and prose.

## Validation

Run guardrail unit tests after any hook change:

```sh
python3 -m unittest discover -s hooks -p "test_*.py" -v
```
