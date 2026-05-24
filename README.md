# Skills

A collection of Codex skills.

## Available skills

| Skill | Description |
| --- | --- |
| [`memory`](./memory) | Codex skill for using Memory MCP / `mcp__memory__*` knowledge graph tools. |

## Install a skill

Copy or clone the desired skill directory into your Codex skills directory.

For the `memory` skill on Windows PowerShell:

```powershell
git clone https://github.com/hj01857655/skills.git E:\VSCodeSpace\skills
Copy-Item -Recurse -Force E:\VSCodeSpace\skills\memory "$env:USERPROFILE\.codex\skills\memory"
```

If the skill already exists locally, update it by replacing the target directory or pulling from its dedicated repository.

## Notes

- This repository is a collection repo for multiple skills.
- Individual skill behavior is defined by each skill's `SKILL.md`.
- The `memory` skill assumes a Memory MCP server is configured separately.
