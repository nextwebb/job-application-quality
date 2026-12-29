# Claude Plugin

This repository includes Claude plugin metadata inspired by the same packaging pattern used by Career-Ops.

## Files

```text
.claude-plugin/plugin.json
.claude-plugin/marketplace.json
.claude/skills/job-application-quality/SKILL.md
```

The `.claude/skills` wrapper points to:

```text
.agents/skills/job-application-quality/SKILL.md
```

## Local validation and loading

The manifest exposes `./.agents/skills`, the canonical skill directory. Tool
permissions are controlled by Claude itself, not a plugin `permissions` field.

```bash
claude plugin validate .
claude --plugin-dir .
```

The session-start hook resolves `CLAUDE_PLUGIN_ROOT` in Claude, falling back to
`PLUGIN_ROOT` in Codex. Validation proves package discovery, not model execution.
