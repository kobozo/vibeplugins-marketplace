# VibePlugins marketplace

The official [VibePlugins](https://vibeplugins.dev) marketplace. It ships one
plugin — **vibeplugins** — whose `find-plugins` skill lets your AI coding agent
discover and install Claude Code plugins and skills conversationally.

Ask your agent things like:

> "find a skill that writes conventional commits"
> "is there a plugin for reviewing Terraform?"
> "install something that runs my tests and summarizes failures"

The skill calls the **VibePlugins MCP** (`search_plugins`), which searches the
hub and returns the top matches ranked **installed-first → freshness (decay)
→ GitHub stars**, then recommends an install.

## Install

In Claude Code:

```
/plugin marketplace add kobozo/vibeplugins-marketplace
/plugin install vibeplugins@VibePlugins
```

Other AI coding tools: copy the install prompt shown for this plugin on
https://vibeplugins.dev, or follow your tool's plugin/extension instructions.

## Enable the search (one-time)

The `find-plugins` skill needs the VibePlugins MCP server:

1. Create a free account and an API key at https://vibeplugins.dev
2. Add the VibePlugins MCP to your tool using the URL and `X-API-Key` shown on
   your account page (a streamable-HTTP MCP server; the key goes in the
   `X-API-Key` header).

## Layout

```
.claude-plugin/marketplace.json        # marketplace manifest
plugins/vibeplugins/
  .claude-plugin/plugin.json           # plugin manifest
  skills/find-plugins/SKILL.md         # the discovery skill
```

Not affiliated with, endorsed by, or sponsored by Anthropic.
