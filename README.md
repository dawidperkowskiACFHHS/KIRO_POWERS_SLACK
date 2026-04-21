# Kiro Power: Slack Integration

<p align="center">
  <img src="https://a.slack-edge.com/80588/marketing/img/icons/icon_slack_hash_colored.png" alt="Slack Logo" width="120" />
</p>

<p align="center">
  <strong>Community-built Kiro Power by Dawid Perkowski</strong><br/>
  <em>This is an unofficial community project and is not affiliated with or endorsed by Slack Technologies, Inc.</em>
</p>

---

A [Kiro Power](https://kiro.dev/docs/powers/) that connects your Kiro agent to Slack workspaces via the [Slack MCP Server](https://www.npmjs.com/package/@modelcontextprotocol/server-slack).

## Capabilities

- **List channels** — Browse public channels in your workspace
- **Post messages** — Send messages to any channel the bot is in
- **Reply to threads** — Keep conversations organized with threaded replies
- **Add reactions** — React to messages with emoji
- **Read history** — Retrieve recent messages from channels
- **Browse threads** — Get all replies in a conversation thread
- **List users** — View workspace members
- **User profiles** — Look up detailed profile information

## Quick Start

### 1. Create a Slack App

1. Go to [api.slack.com/apps](https://api.slack.com/apps) → Create New App → From scratch
2. Add Bot Token Scopes under OAuth & Permissions:
   - `channels:history`, `channels:read`, `chat:write`, `reactions:write`, `users:read`, `users.profile:read`
3. Install to your workspace and copy the Bot User OAuth Token (`xoxb-...`)
4. Note your Team ID (`T...`)

### 2. Install the Power

Install from the Kiro Powers panel or point to this repository as a custom power source.

### 3. Set Environment Variables

The power needs these environment variables:

| Variable | Required | Description |
|----------|----------|-------------|
| `SLACK_BOT_TOKEN` | Yes | Bot token starting with `xoxb-` |
| `SLACK_TEAM_ID` | Yes | Workspace ID starting with `T` |
| `SLACK_CHANNEL_IDS` | No | Comma-separated channel IDs to restrict access |

## Structure

```
├── POWER.md              # Power metadata, documentation, and tool reference
├── mcp.json              # MCP server configuration
├── steering/
│   └── steering.md       # Detailed usage guide, workflows, and troubleshooting
└── README.md             # This file
```

## Author

Created by **Dawid Perkowski**.

This is a community-built power and is not officially affiliated with or endorsed by Slack Technologies, Inc. Slack is a registered trademark of Slack Technologies, Inc.

## License

MIT
