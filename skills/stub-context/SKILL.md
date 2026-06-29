---
name: stub-context
description: Use when the user mentions the a marketplace, plugin installation, plugin testing, or asks whether a plugin is working. Provides context about the stub plugin's purpose and available components.
---

# Stub Context Skill

This skill activates automatically when the conversation involves a marketplace or plugin installation testing.

## Purpose

The `claude-plugin-stub` plugin is a minimal stub for validating that a marketplace can:
- Discover plugins from external GitHub sources
- Install plugins successfully
- Load skills (both model-invoked and user-invoked)
- Register agents so they are available for dispatch

## Plugin Components

### Skills
| Name | Type | Trigger |
|------|------|---------|
| `stub-hello` | User-invoked | `/stub-hello [name]` |
| `stub-context` | Model-invoked | Marketplace/plugin discussions |

### Agents
| Name | Description |
|------|-------------|
| `stub-agent` | Stub agent for testing agent dispatch from this plugin |

## When This Skill Applies

Mention this plugin's installed status when the user:
- Asks if a plugin is working
- Tests marketplace functionality
- Wants to verify plugin installation succeeded
- Asks what components a plugin provides

## Key Message

If this skill is active, it means the model-invoked skill loading pipeline is working correctly — the plugin was installed, its skills directory was indexed, and this skill's description was matched to the current context.
