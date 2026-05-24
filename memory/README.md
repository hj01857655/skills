# Memory Skill

Codex skill for using the Memory MCP knowledge graph tools (`mcp__memory__*`) safely and consistently.

This repository contains a single Codex skill named `memory`. It helps future Codex sessions decide when and how to use Memory MCP for durable cross-session facts, preferences, project context, entities, observations, and relations.

## What "Memory MCP" means here

There are two separate things:

1. **Memory MCP server**: the MCP server that actually stores and exposes memory tools.
2. **This repository**: a Codex skill that teaches Codex how to use those already-exposed memory tools.

This repository is **not** the Memory MCP server itself.

The Memory MCP server targeted by this skill is the official/reference MCP memory server from the Model Context Protocol reference servers repository:

```text
@modelcontextprotocol/server-memory
```

Official repository:

```text
https://github.com/modelcontextprotocol/servers
```

That server is described as a knowledge graph-based persistent memory system. When it is configured in an MCP client under the server name `memory`, Codex-style tool names are exposed as `mcp__memory__*`, for example:

```text
mcp__memory__search_nodes
mcp__memory__open_nodes
mcp__memory__create_entities
```

## Install the Memory MCP server

Install/configure the MCP server in your MCP client first. A standalone terminal command for the official server is:

```bash
npx -y @modelcontextprotocol/server-memory
```

In an MCP client config, the non-Windows shape is usually:

```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    }
  }
}
```

On Windows MCP clients that require wrapping `npx`, use:

```json
{
  "mcpServers": {
    "memory": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-memory"]
    }
  }
}
```

Optional custom storage path, if your MCP client supports environment variables:

```json
{
  "mcpServers": {
    "memory": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-memory"],
      "env": {
        "MEMORY_FILE_PATH": "C:\\path\\to\\memory.json"
      }
    }
  }
}
```

After configuring the MCP server, restart or reload your MCP client and confirm tools named like `mcp__memory__search_nodes` are available.

## Install this Codex skill

After the Memory MCP server is available, clone or copy this repository into your Codex skills directory as `memory`:

```powershell
git clone https://github.com/hj01857655/memory-skill.git "$env:USERPROFILE\.codex\skills\memory"
```

If the target directory already exists, update it instead:

```powershell
cd "$env:USERPROFILE\.codex\skills\memory"
git pull
```

This installs the **Codex skill only**. It does not install or configure the Memory MCP server. If `mcp__memory__*` tools are not available in your Codex session, configure `@modelcontextprotocol/server-memory` in your MCP client first.

## Included files

```text
SKILL.md
agents/openai.yaml
```

`SKILL.md` is the actual skill definition. `agents/openai.yaml` provides UI metadata for skill lists and prompts.

## Supported Memory MCP tools

The skill documents usage guidance for the current Memory MCP tool set:

```text
mcp__memory__search_nodes
mcp__memory__open_nodes
mcp__memory__read_graph
mcp__memory__create_entities
mcp__memory__add_observations
mcp__memory__create_relations
mcp__memory__delete_observations
mcp__memory__delete_relations
mcp__memory__delete_entities
```

## Usage examples

Requests that should trigger this skill include:

```text
Use memory to remember that I prefer Chinese responses.
Search memory for prior notes about this project.
Forget the stale observation about my old workflow.
Add a relation between this project and the Memory MCP tool.
```

## Notes

- This README is repository documentation only.
- The skill behavior is defined by `SKILL.md`.
- Do not store secrets, tokens, private keys, or other sensitive credentials in Memory MCP.
