# claude-plugin-stub

A minimal stub plugin for testing the my custom marketplace's ability to install and load external GitHub-sourced plugins.

## Purpose

This plugin validates the full installation pipeline:

1. **Discovery** — marketplace indexes this repo as an external plugin source
2. **Installation** — Claude Code clones and installs the plugin
3. **Skill loading** — both model-invoked and user-invoked skills become available
4. **Agent registration** — the stub agent appears in the harness's agent registry

## Components

### Skills

| Skill | Type | How to trigger |
|-------|------|----------------|
| `stub-hello` | User-invoked (slash command) | `/stub-hello [name]` |
| `stub-context` | Model-invoked | Mention marketplace or plugin installation |

### Agents

| Agent | Description |
|-------|-------------|
| `stub-agent` | Reports its own identity to confirm agent dispatch works |

## Plugin Structure

```
claude-plugin-stub/
├── package.json              # Plugin manifest (declares skills + agents)
├── README.md
├── skills/
│   ├── stub-hello/
│   │   └── SKILL.md          # /stub-hello slash command
│   └── stub-context/
│       └── SKILL.md          # Model-invoked context skill
└── agents/
    └── stub-agent.md         # Stub agent definition
```

## Usage

After installing from the plugin:

```
/stub-hello              # → "Hello, World! Plugin installed ✅"
/stub-hello Oscar        # → "Hello, Oscar! Plugin installed ✅"
```

To verify agent dispatch, ask Claude to "use the stub-agent" or dispatch it via the Agent tool with `subagent_type: "stub-agent"`.

## Source

GitHub: `oscarbotteri/claude-plugin-stub`
