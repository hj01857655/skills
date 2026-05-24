---
name: memory
description: Use when the user asks to use Memory MCP or mcp__memory__ tools, save or retrieve persistent memory, remember or forget durable facts, inspect prior saved context, or manage knowledge graph entities, observations, and relations.
---

# Memory

## Overview

Use the Memory MCP server as the durable knowledge graph backend. Its data model is: entities contain observations, and entities can be connected by typed relations.

Do not treat memory as a scratchpad. Use it only for durable facts that should help future sessions.

## Available Memory MCP Tools

Current `mcp__memory__` tools:

| Tool | Use for |
| --- | --- |
| `mcp__memory__search_nodes` | Search entities by query across names, types, and observation text. Prefer this for discovery. |
| `mcp__memory__open_nodes` | Read exact entities by name after search or when the name is already known. |
| `mcp__memory__read_graph` | Read the entire graph. Use sparingly for audits, exports, or broad graph-wide analysis. |
| `mcp__memory__create_entities` | Create new entities with `name`, `entityType`, and initial `observations`. |
| `mcp__memory__add_observations` | Add observations to existing entities. Use for appending durable facts. |
| `mcp__memory__create_relations` | Create typed links between entities. Relation types should be active voice. |
| `mcp__memory__delete_observations` | Remove specific stale or incorrect observations from entities. |
| `mcp__memory__delete_relations` | Remove specific links between entities. |
| `mcp__memory__delete_entities` | Delete whole entities and their relations. Use only for explicit full-removal requests. |

## Tool Argument Shapes

Use these shapes when preparing tool calls:

```json
// mcp__memory__search_nodes
{ "query": "topic or entity name" }

// mcp__memory__open_nodes
{ "names": ["Entity Name"] }

// mcp__memory__read_graph
{}

// mcp__memory__create_entities
{
  "entities": [
    { "name": "Entity Name", "entityType": "type", "observations": ["atomic durable fact"] }
  ]
}

// mcp__memory__add_observations
{
  "observations": [
    { "entityName": "Entity Name", "contents": ["atomic durable fact"] }
  ]
}

// mcp__memory__create_relations
{
  "relations": [
    { "from": "Source Entity", "relationType": "active_voice_relation", "to": "Target Entity" }
  ]
}

// mcp__memory__delete_observations
{
  "deletions": [
    { "entityName": "Entity Name", "observations": ["exact observation text to remove"] }
  ]
}

// mcp__memory__delete_relations
{
  "relations": [
    { "from": "Source Entity", "relationType": "relation_to_remove", "to": "Target Entity" }
  ]
}

// mcp__memory__delete_entities
{ "entityNames": ["Entity Name"] }
```

## When to Use Memory

Use Memory MCP when the user asks to:

- remember, save, record, persist, or store a durable fact;
- recall, retrieve, search, inspect, or summarize saved memory;
- update, correct, forget, delete, or remove saved memory;
- manage entities, observations, relations, nodes, or the memory graph;
- maintain stable cross-session preferences, project decisions, recurring commands, architecture notes, or durable constraints.

Do not use Memory MCP for:

- self-contained questions with no need for prior context;
- temporary notes or intermediate reasoning;
- private chain-of-thought;
- secrets, credentials, tokens, private keys, or other sensitive data unless the user explicitly requests it and policy permits it;
- noisy bulk imports without user approval.

## Read Workflow

1. Start with `mcp__memory__search_nodes` using a focused keyword, project name, person, tool, or topic.
2. If exact entity names are known or found, call `mcp__memory__open_nodes` for those names.
3. Use `mcp__memory__read_graph` only when graph-wide context is necessary.
4. Treat memory as potentially stale. When current correctness matters, verify against live files, runtime behavior, or authoritative sources.
5. If relying on unverified memory in the response, say it is memory-derived and may be stale.

## Write Workflow

Write only after the user explicitly asks to remember, save, update, or delete memory.

1. Identify the durable fact, its scope, and whether it is stable enough to store.
2. Search first if unsure whether the entity, observation, or relation already exists.
3. Avoid duplicates: if an equivalent observation already exists, do not add another copy.
4. Use `mcp__memory__create_entities` for new subjects.
5. Use `mcp__memory__add_observations` for new facts about existing subjects.
6. Use `mcp__memory__create_relations` when two entities should be linked.
7. For corrections, delete or replace the stale observation before adding the corrected one.
8. Use delete tools only for explicit correction or forgetting requests.

## Entity, Observation, and Relation Style

Entity names:

- Use stable, human-readable names: `User`, project names, product names, tool names, or short decision names.
- Prefer the repository/product name for project entities, e.g. `kiro-account-manager`.
- Avoid vague buckets such as `Misc`, `Notes`, or `Important`.

Observations:

- Store one atomic fact per observation.
- Include scope when useful: project, date, source, or affected component.
- Keep observations concise and reusable.
- Summarize long artifacts instead of copying logs or documents verbatim.

Relations:

- Use active-voice relation types such as `prefers`, `uses`, `works_on`, `depends_on`, `contains`, `replaces`, or `conflicts_with`.
- Keep relation labels short and stable.

## Response Expectations

When using Memory MCP, briefly report the action:

- Read: say what topic/entity was searched or opened, and whether relevant memory was found.
- Write: say which entity, observation, or relation was created or updated.
- Delete: say which entity, observation, or relation was removed.

If no relevant memory is found, say so plainly and continue from current evidence.
