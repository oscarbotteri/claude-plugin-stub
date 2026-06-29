---
name: stub-hello
description: Stub greeting command for testing marketplace plugin installation. Confirms the plugin is installed and its skills are available.
argument-hint: "name"
---

# Stub Hello

This skill confirms that the `claude-plugin-stub` plugin is installed and working correctly.

## Instructions

When this skill is invoked:

1. Greet the user (use the argument as their name if provided, otherwise use "World")
2. Display plugin status confirmation
3. List available plugin components

## Response Format

Reply with:

```
Hello, {name}! 👋

Plugin: claude-plugin-stub v1.0.0 ✅ INSTALLED

Available components:
  Skills:
    • /stub-hello  — this command (user-invoked)
    • stub-context — activates on marketplace discussions (model-invoked)

  Agents:
    • stub-agent   — stub agent for testing agent dispatch

The marketplace plugin installation is working correctly.
```

## Arguments

The user invoked this with: $ARGUMENTS

If `$ARGUMENTS` is empty, use "World" as the name.
