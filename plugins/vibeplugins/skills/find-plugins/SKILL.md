---
description: Find and install a Claude Code plugin or skill for a task by searching the VibePlugins hub via its MCP, preferring marketplaces the user already has installed. Use when the user asks to find/recommend/install a plugin, skill, agent, or MCP server that does something.
argument-hint: "<what you want the plugin/skill to do>"
---

# Find a plugin or skill

Use this when the user asks for a plugin/skill/agent/MCP that can do something
(e.g. "find a skill that writes conventional commits", "is there a plugin for
Terraform reviews?", "install something that does X").

This skill pairs with the **VibePlugins MCP server** (tool: `search_plugins`).
The MCP does the search and ranking; you orchestrate and install.

## Steps

1. **Make sure the VibePlugins MCP is available.**
   Check whether the `search_plugins` tool is present. If it is not, tell the
   user to enable it once:
   - Create a free account and an API key at https://vibeplugins.dev
   - Add the VibePlugins MCP to this tool using the URL and `X-API-Key`
     shown on their account page (a streamable-HTTP MCP server; the key goes
     in the `X-API-Key` header).
   Then continue.

2. **Find what the user already has installed.**
   Determine the marketplaces already installed in the current tool so we can
   prefer them (no need to add a new source if an installed one already has a
   good option). In Claude Code, read the installed plugin marketplaces (e.g.
   via the `/plugin` marketplace list, or the user's plugin config). Collect a
   list of identifiers — each as `owner/repo` or the marketplace's name.
   If you cannot determine the installed marketplaces, continue without them
   (results will be ranked globally).

3. **Search.**
   Call the `search_plugins` MCP tool:
   - `query`: a concise phrase describing what the user wants it to do.
   - `installed_marketplaces`: the list from step 2 (omit if unknown).
   - `type`: optionally narrow to `skill`, `agent`, `command`, `hook`, `mcp`,
     or `lsp` if the user was specific; otherwise leave unset.
   - `limit`: 3.

4. **Present the top results.**
   Show the (up to) 3 results in order. Results from marketplaces the user
   already has installed come first and are marked as installed. For each,
   show the plugin name, its marketplace, its star count, and its license
   (e.g. `MIT`, `GPL-3.0`, or `No license`). Briefly say why the top one fits
   the request.

5. **Flag license concerns before offering to install.**
   If the top pick's license tier is `copyleft`, `unrecognized`, or `none`,
   say so explicitly before offering to install:
   - `none`: "Note: this project has no LICENSE file (all rights reserved by
     default) — only install if you're fine with that."
   - `copyleft`: "Note: {spdx_id} is copyleft — may require sharing source of
     derivative works."
   - `unrecognized`: "Note: this project's license ({spdx_id or 'custom'})
     isn't automatically recognized — check the repository directly."
   `permissive` licenses need no warning.

6. **Recommend and offer to install.**
   Recommend the best fit (prefer an already-installed marketplace when it is a
   reasonable match). Offer to install it, and on the user's confirmation use
   the result's `recommendedInstall` text — paste/run the AI-agnostic install
   prompt, or run the native commands it lists for this tool. Do not install
   without confirmation.

## Notes

- The ranking is: already-installed marketplaces first, then by freshness
  (decay score), then by GitHub stars. Trust that order.
- License info (`license`/`licenseTier`) comes straight from `search_plugins`;
  never guess a license — if the tool doesn't return one, treat it as unknown.
- If `search_plugins` returns no results, suggest broader or different search
  terms rather than inventing a plugin.
- Never fabricate install commands. Use only the `recommendedInstall` returned
  by the tool (or the repository's own README for non-standard installers).
