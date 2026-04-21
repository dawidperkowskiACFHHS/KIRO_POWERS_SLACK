---
name: "slack"
displayName: "Slack Integration"
description: "Interact with Slack workspaces from Kiro - list channels, post messages, reply to threads, add reactions, browse channel history, and look up user profiles."
keywords: ["slack", "messaging", "channels", "chat", "team", "communication", "workspace", "notifications"]
author: "Dawid Perkowski"
---

# Onboarding

## Prerequisites

1. A Slack workspace where you have permission to create apps
2. Node.js 18+ installed (for npx)

## Create a Slack App

1. Visit https://api.slack.com/apps and click "Create New App"
2. Choose "From scratch", name your app, and select your workspace
3. Navigate to **OAuth & Permissions** and add these Bot Token Scopes:
   - `channels:history` — View messages in public channels
   - `channels:read` — View basic channel info
   - `chat:write` — Send messages as the app
   - `reactions:write` — Add emoji reactions
   - `users:read` — View users and basic info
   - `users.profile:read` — View detailed user profiles
4. Click **Install to Workspace** and authorize
5. Copy the **Bot User OAuth Token** (starts with `xoxb-`)
6. Get your **Team ID** (starts with `T`) from your workspace URL or admin settings

## Configure Environment

Set these environment variables before using the power:

- `SLACK_BOT_TOKEN` — Your bot token (`xoxb-...`)
- `SLACK_TEAM_ID` — Your workspace ID (`T...`)
- `SLACK_CHANNEL_IDS` (optional) — Comma-separated channel IDs to restrict access

# Overview

The Slack Integration Power connects Kiro to your Slack workspace via the official Slack MCP server. You can read channels, post messages, reply to threads, react to messages, and look up users — all from within your development workflow.

**Key capabilities:**
- **Channels**: List public channels, read history, browse conversations
- **Messaging**: Post messages, reply to threads
- **Reactions**: Add emoji reactions to messages
- **Users**: List workspace members, view detailed profiles

## Available Steering Files

- **steering** — Detailed query patterns, workflow examples, and troubleshooting

## Available MCP Servers

### slack
**Package:** `@modelcontextprotocol/server-slack`
**Connection:** Local stdio via npx

**Tools:**

1. **slack_list_channels** — List public channels in the workspace
   - Optional: `limit` (number, default: 100, max: 200) — Max channels to return
   - Optional: `cursor` (string) — Pagination cursor for next page
   - Returns: List of channels with IDs and metadata

2. **slack_post_message** — Post a message to a channel
   - Required: `channel_id` (string) — Channel ID to post to
   - Required: `text` (string) — Message text
   - Returns: Confirmation with message timestamp

3. **slack_reply_to_thread** — Reply to a message thread
   - Required: `channel_id` (string) — Channel containing the thread
   - Required: `thread_ts` (string) — Timestamp of the parent message
   - Required: `text` (string) — Reply text
   - Returns: Confirmation with reply timestamp

4. **slack_add_reaction** — Add an emoji reaction to a message
   - Required: `channel_id` (string) — Channel containing the message
   - Required: `timestamp` (string) — Message timestamp to react to
   - Required: `reaction` (string) — Emoji name without colons (e.g. `thumbsup`)
   - Returns: Reaction confirmation

5. **slack_get_channel_history** — Get recent messages from a channel
   - Required: `channel_id` (string) — Channel ID
   - Optional: `limit` (number, default: 10) — Number of messages to retrieve
   - Returns: Messages with content and metadata

6. **slack_get_thread_replies** — Get all replies in a thread
   - Required: `channel_id` (string) — Channel containing the thread
   - Required: `thread_ts` (string) — Timestamp of the parent message
   - Returns: Replies with content and metadata

7. **slack_get_users** — List workspace users
   - Optional: `cursor` (string) — Pagination cursor
   - Optional: `limit` (number, default: 100, max: 200) — Max users to return
   - Returns: Users with basic profile info

8. **slack_get_user_profile** — Get detailed profile for a user
   - Required: `user_id` (string) — The user's ID
   - Returns: Detailed profile information

## Tool Usage Examples

### Listing Channels

```javascript
usePower("slack", "slack", "slack_list_channels", {})
// Returns: All public channels with IDs

usePower("slack", "slack", "slack_list_channels", { "limit": 10 })
// Returns: First 10 channels
```

### Posting Messages

```javascript
usePower("slack", "slack", "slack_post_message", {
  "channel_id": "C01234567",
  "text": "Deployment to production completed successfully :rocket:"
})
```

### Replying to Threads

```javascript
usePower("slack", "slack", "slack_reply_to_thread", {
  "channel_id": "C01234567",
  "thread_ts": "1234567890.123456",
  "text": "Build logs attached — all tests passed."
})
```

### Adding Reactions

```javascript
usePower("slack", "slack", "slack_add_reaction", {
  "channel_id": "C01234567",
  "timestamp": "1234567890.123456",
  "reaction": "white_check_mark"
})
```

### Reading Channel History

```javascript
usePower("slack", "slack", "slack_get_channel_history", {
  "channel_id": "C01234567",
  "limit": 20
})
// Returns: Last 20 messages from the channel
```

### Getting Thread Replies

```javascript
usePower("slack", "slack", "slack_get_thread_replies", {
  "channel_id": "C01234567",
  "thread_ts": "1234567890.123456"
})
```

### Looking Up Users

```javascript
// List all users
usePower("slack", "slack", "slack_get_users", {})

// Get a specific user's profile
usePower("slack", "slack", "slack_get_user_profile", {
  "user_id": "U01234567"
})
```

## Combining Tools (Workflows)

### Workflow 1: Daily Standup Summary

```javascript
// Step 1: Get the standup channel history
const messages = usePower("slack", "slack", "slack_get_channel_history", {
  "channel_id": "C_STANDUP",
  "limit": 50
})

// Step 2: For threaded standups, get replies
const replies = usePower("slack", "slack", "slack_get_thread_replies", {
  "channel_id": "C_STANDUP",
  "thread_ts": messages[0].ts
})

// Step 3: Post a summary to a different channel
usePower("slack", "slack", "slack_post_message", {
  "channel_id": "C_ENGINEERING",
  "text": "📋 Standup Summary:\n• ..."
})
```

### Workflow 2: Deployment Notification

```javascript
// Step 1: Post deployment start message
const msg = usePower("slack", "slack", "slack_post_message", {
  "channel_id": "C_DEPLOYS",
  "text": "🚀 Starting deployment of v2.1.0 to production..."
})

// Step 2: After deploy completes, reply in thread with details
usePower("slack", "slack", "slack_reply_to_thread", {
  "channel_id": "C_DEPLOYS",
  "thread_ts": msg.ts,
  "text": "✅ Deployment complete. All health checks passing."
})

// Step 3: React to confirm
usePower("slack", "slack", "slack_add_reaction", {
  "channel_id": "C_DEPLOYS",
  "timestamp": msg.ts,
  "reaction": "white_check_mark"
})
```

### Workflow 3: Incident Response

```javascript
// Step 1: Post incident alert
const alert = usePower("slack", "slack", "slack_post_message", {
  "channel_id": "C_INCIDENTS",
  "text": "🔴 INCIDENT: API latency spike detected on checkout service"
})

// Step 2: Add severity reaction
usePower("slack", "slack", "slack_add_reaction", {
  "channel_id": "C_INCIDENTS",
  "timestamp": alert.ts,
  "reaction": "rotating_light"
})

// Step 3: Post investigation updates in thread
usePower("slack", "slack", "slack_reply_to_thread", {
  "channel_id": "C_INCIDENTS",
  "thread_ts": alert.ts,
  "text": "Investigating — CPU at 95% on host web-3. Scaling up."
})

// Step 4: Resolve
usePower("slack", "slack", "slack_reply_to_thread", {
  "channel_id": "C_INCIDENTS",
  "thread_ts": alert.ts,
  "text": "✅ Resolved. Scaled to 5 instances, latency back to normal."
})
```

### Workflow 4: Find Who Sent a Message

```javascript
// Step 1: Get channel history
const history = usePower("slack", "slack", "slack_get_channel_history", {
  "channel_id": "C01234567",
  "limit": 5
})

// Step 2: Look up the user who posted
const profile = usePower("slack", "slack", "slack_get_user_profile", {
  "user_id": history[0].user
})
// Now you know who posted and their profile details
```

## Best Practices

### ✅ Do:
- Use channel IDs (e.g. `C01234567`), not channel names
- Keep messages concise and well-formatted with Slack mrkdwn
- Use threads for follow-up messages to keep channels clean
- Add reactions to acknowledge messages programmatically
- Paginate with `cursor` when listing many channels or users
- Restrict access with `SLACK_CHANNEL_IDS` env var in production

### ❌ Don't:
- Post to channels the bot hasn't been invited to
- Send excessively long messages (Slack truncates at 40,000 chars)
- Spam channels with rapid automated messages
- Hardcode channel IDs — use `slack_list_channels` to discover them
- Forget to install the app to your workspace after creating it

## Troubleshooting

### Error: "not_in_channel"
**Cause:** The bot hasn't been added to the channel.
**Solution:** In Slack, open the channel → click the channel name → Integrations → Add the bot app.

### Error: "channel_not_found"
**Cause:** Invalid channel ID or the bot can't see the channel.
**Solution:** Use `slack_list_channels` to get valid channel IDs. Ensure the channel is public or the bot has been invited.

### Error: "invalid_auth"
**Cause:** Bot token is missing or invalid.
**Solution:** Verify `SLACK_BOT_TOKEN` starts with `xoxb-` and is correctly set in your environment.

### Error: "missing_scope"
**Cause:** The Slack app doesn't have the required OAuth scope.
**Solution:** Go to your app's OAuth & Permissions page, add the missing scope, and reinstall the app.

### Error: "no_text"
**Cause:** Empty message text.
**Solution:** Ensure the `text` parameter is a non-empty string.

### MCP Server Won't Start
**Cause:** npx can't find or run the package.
**Solution:**
1. Verify Node.js 18+ is installed: `node --version`
2. Clear npx cache: `npx clear-npx-cache`
3. Test manually: `npx -y @modelcontextprotocol/server-slack`

## Configuration

**Authentication Required:** Slack Bot Token and Team ID

**Setup in mcp.json:**
```json
{
  "mcpServers": {
    "slack": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-your-bot-token",
        "SLACK_TEAM_ID": "T01234567"
      }
    }
  }
}
```

**Optional: Restrict to specific channels:**
```json
{
  "mcpServers": {
    "slack": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-your-bot-token",
        "SLACK_TEAM_ID": "T01234567",
        "SLACK_CHANNEL_IDS": "C01234567,C76543210"
      }
    }
  }
}
```

## Tips

1. **Discover channels first** — Use `slack_list_channels` before posting to find the right channel ID
2. **Use threads** — Reply in threads to keep channels organized
3. **React to acknowledge** — Use `slack_add_reaction` as a lightweight acknowledgment
4. **Paginate large lists** — Use `cursor` parameter when workspaces have many channels/users
5. **Format with mrkdwn** — Slack supports `*bold*`, `_italic_`, `` `code` ``, and `>` blockquotes
6. **Restrict channels** — Set `SLACK_CHANNEL_IDS` to limit which channels the bot can access

---

**Package:** `@modelcontextprotocol/server-slack`
**Author:** Dawid Perkowski
**License:** MIT
**Connection:** Local stdio via npx

> **Disclaimer:** This is a community-built Kiro Power and is not officially affiliated with or endorsed by Slack Technologies, Inc.
