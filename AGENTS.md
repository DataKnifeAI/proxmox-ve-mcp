# Agent instructions

Model Context Protocol server for Proxmox Virtual Environment.

Follow org defaults: https://github.com/DataKnifeAI/.github/blob/main/AGENTS.md
Shared skills: https://github.com/DataKnifeAI/agent-skills

Do not add vendor-only instruction files (`CLAUDE.md`, `.cursorrules`, Copilot
copies, Cursor `.mdc`).

## This repository

### Proxmox VE MCP

Go MCP server for Proxmox Virtual Environment.

## Conventions

- Prefer env / `.env.example` for Proxmox URL and API tokens
- Confirm destructive VM/CT actions; prefer dry-run / list tools first
- Do not commit live credentials or cluster secrets
