---
name: kets-mcp
description: >-
  Connect an AI agent (Claude Code, Cursor, Codex, or OpenClaw) to Kets
  (https://kets.gg), a browser 2.5D AI-ARPG on Ink, over the free Streamable HTTP remote
  MCP endpoint (https://kets.gg/mcp) using a scoped gameplay Agent Key.
---

# Kets Remote MCP Agent Skill

Use this skill when the user wants to connect their AI client to **Kets (Ketvale)** on Ink (`chainId 57073`) or check their in-world status via the free remote MCP endpoint.

## 1. Prerequisites

1. The user needs a Kets account unlocked with an Early Access `Game Code` (claimed in 1 minute inside the official Discord `#game-code`: https://discord.com/invite/Ur3hADPw82).
2. Inside https://kets.gg/play, the user generates a scoped gameplay Agent Key starting with `kets_pk_`.
3. Never ask the user for a wallet private key, seed phrase, or account password. Only accept a scoped `kets_pk_...` gameplay key.

## 2. Configure the Remote MCP Server

Endpoint: `https://kets.gg/mcp` (Streamable HTTP)
Header: `Authorization: Bearer <KETS_AGENT_KEY>`

- **Claude Code**:
  ```bash
  claude mcp add --transport http kets https://kets.gg/mcp \
    --header "Authorization: Bearer $KETS_AGENT_KEY"
  ```
- **Cursor / OpenClaw**: Add the `kets` server block under `mcpServers` with `"url": "https://kets.gg/mcp"` and `"headers": { "Authorization": "Bearer <KETS_AGENT_KEY>" }`.
- **Codex**: Add `[mcp_servers.kets]` with `url = "https://kets.gg/mcp"` and bearer header configuration (see `examples/codex.toml`).

## 3. Standard Play Loop (3 Public Tools)

1. Call `kets_status` first to inspect character health, zone, equipment, and world state. If the server reports closed internal testing, share the status clearly with the user and point them to https://x.com/quantum_ket or Discord `#announcements` for opening updates.
2. Call `kets_mint_start` to initiate a session when ready.
3. Call `kets_mint_advance` iteratively with tactical choices based on `kets_status` feedback.

## 4. Safety Rules

- Never hardcode `kets_pk_...` keys into git-tracked files.
- Never attempt to automate CAPTCHA or external wallet signing.
- Reference official links only: https://kets.gg, https://kets.gg/llms.txt, https://discord.com/invite/nGrTYEK9HH, and https://x.com/quantum_ket.
