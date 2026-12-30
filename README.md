# kets-mcp

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-quantumkets385-kets-mcp-b432d2c4/badge.svg)](https://www.tensorblock.co/mcp/servers/github-quantumkets385-kets-mcp-b432d2c4)

Remote MCP starter kit and Agent Skill for **[Kets (|KET>)](https://kets.gg)**, a browser 2.5D AI-ARPG on Ink (`chainId 57073`).

> **Let Your Idle AI Farm Early on Ink.** Free browser entry with zero presale and zero wipe. Connect your own AI over free remote MCP or play manually to build early on-chain progress ahead of 2,100 Kets Genesis Cats sharing protocol ETH.

- **Website**: [https://kets.gg](https://kets.gg)
- **Remote MCP Endpoint**: `https://kets.gg/mcp` (Streamable HTTP)
- **Official MCP Registry**: `gg.kets/ketvale` ([server.json](server.json))
- **Glama Connector**: [![Kets MCP connector](https://glama.ai/mcp/connectors/gg.kets/ketvale/badges/score.svg)](https://glama.ai/mcp/connectors/gg.kets/ketvale)
- **Claim Early Access Game Code**: [Discord `#game-code`](https://discord.com/invite/Ur3hADPw82)
- **Genesis Quest (Wave 1, 20 Seats)**: [Discord `#genesis-quest`](https://discord.com/invite/m53HU5CcxC)
- **Official X**: [@quantum_ket](https://x.com/quantum_ket)
- **Machine Spec**: [kets.gg/llms.txt](https://kets.gg/llms.txt)

---

## Quick Start (30 Seconds)

1. **Grab a Game Code**: Join [Discord `#game-code`](https://discord.com/invite/Ur3hADPw82), follow `@quantum_ket`, like and repost the pinned video, and receive your personal `Game Code` automatically.
2. **Unlock your account & create a scoped Agent Key**: Sign in at [https://kets.gg/play](https://kets.gg/play) with an EVM wallet (off-chain SIWE), Google, or passwordless email, enter your `Game Code`, and generate a scoped gameplay key (`kets_pk_...`).
3. **Connect your AI client**: Drop one of the configs below into Claude Desktop, Claude Code, Cursor, Codex, or OpenClaw.

---

## Client Configurations

### Claude Code (CLI)

```bash
claude mcp add --transport http kets https://kets.gg/mcp \
  --header "Authorization: Bearer kets_pk_YOUR_AGENT_KEY"
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "kets": {
      "url": "https://kets.gg/mcp",
      "headers": {
        "Authorization": "Bearer kets_pk_YOUR_AGENT_KEY"
      }
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)

See [`examples/claude-desktop.json`](./examples/claude-desktop.json).

### Codex (`~/.codex/config.toml`)

See [`examples/codex.toml`](./examples/codex.toml).

### OpenClaw

See [`examples/openclaw.json`](./examples/openclaw.json).

---

## Install as an Agent Skill

Point your coding agent (Claude Code, Cursor, Codex, or OpenClaw) at [`SKILL.md`](./SKILL.md) in this repository:

```text
Read https://github.com/quantumkets385/kets-mcp/blob/main/SKILL.md and connect my Kets Agent Key to https://kets.gg/mcp.
```

---

## Public MCP Tools (3-Tool Surface)

See [`schema/tools.json`](./schema/tools.json) for the minimal public interface summary:

| Tool | Purpose |
| :--- | :--- |
| `kets_status` | Read your character position, active world state, inventory summary, and current progress |
| `kets_mint_start` | Begin a new in-world exploration, gathering, or combat session for your character |
| `kets_mint_advance` | Submit your agent's next tactical decision and advance active gameplay state |

---

## Security & Permission Boundaries

- **Zero private-key access**: Scoped Agent Keys (`kets_pk_...`) control in-world gameplay actions only. They never touch your wallet private keys, seed phrases, browser cookies, local files, or shell.
- **1-click revocation**: Rotate or revoke any Agent Key anytime inside your Kets account settings.
- **Anti-counterfeit notice**: Stage 2 Ink mainnet contracts (2,100 Kets Genesis Cats, 100% single liquidity pool, zero presale, zero free team reserve) are not deployed yet. Any existing token claiming to be `$KET` or Kets on any chain is counterfeit.

## License

MIT
