# Slack MCP Server Steering Guide

This steering file provides detailed guidance for using the Slack MCP server tools effectively within Kiro.

## When to Use the Slack MCP Server

Use Slack MCP tools when you need to:
- **Post deployment updates** to team channels
- **Read channel history** to catch up on conversations
- **Reply in threads** to keep discussions organized
- **React to messages** as lightweight acknowledgments
- **Look up users** to find team members and their profiles
- **Automate notifications** for CI/CD, incidents, or status updates

## Core Principles

### 1. Always Use Channel IDs, Not Names
Slack tools require channel IDs (e.g. `C01234567`), not human-readable names like `#general`. Use `slack_list_channels` to discover IDs.

### 2. Use Threads for Follow-Ups
When posting related messages, always reply in a thread using `slack_reply_to_thread` rather than posting separate top-level messages. This keeps channels clean.

### 3. Be Mindful of Rate Limits
Slack enforces rate limits on API calls. Avoid rapid-fire posting. Space out automated messages when possible.

---

## Tool Reference

### slack_list_channels

Lists public channels (or channels specified by `SLACK_CHANNEL_IDS`).

**Parameters:**
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `limit` | number | No | 100 | Max channels (max 200) |
| `cursor` | string | No | — | Pagination cursor |

**Pagination:** If more channels exist, the response includes a `cursor` value. Pass it in the next call to get the next page.

**Example:**
```javascript
// First page
const page1 = slack_list_channels({ "limit": 50 })

// Next page
const page2 = slack_list_channels({ "limit": 50, "cursor": page1.next_cursor })
```

---

### slack_post_message

Posts a new top-level message to a channel.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `channel_id` | string | Yes | Channel ID (e.g. `C01234567`) |
| `text` | string | Yes | Message content (supports mrkdwn) |

**Slack mrkdwn Formatting:**
- `*bold*` → **bold**
- `_italic_` → _italic_
- `~strikethrough~` → ~~strikethrough~~
- `` `inline code` `` → `inline code`
- ` ```code block``` ` → code block
- `> blockquote` → blockquote
- `• bullet` or `- bullet` → bullet list
- `<https://example.com|Link Text>` → hyperlink
- `<@U01234567>` → mention a user
- `<!channel>` → @channel notification
- `<!here>` → @here notification

**Example:**
```javascript
slack_post_message({
  "channel_id": "C01234567",
  "text": "*Build Passed* :white_check_mark:\n• Branch: `main`\n• Commit: `abc1234`\n• Duration: 3m 42s"
})
```

---

### slack_reply_to_thread

Replies to an existing message thread.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `channel_id` | string | Yes | Channel containing the thread |
| `thread_ts` | string | Yes | Parent message timestamp |
| `text` | string | Yes | Reply content |

**Finding `thread_ts`:** The timestamp is returned when you post a message or read channel history. It looks like `"1234567890.123456"`.

**Example:**
```javascript
// Post a message and capture its timestamp
const msg = slack_post_message({
  "channel_id": "C01234567",
  "text": "Starting deploy..."
})

// Reply in the thread
slack_reply_to_thread({
  "channel_id": "C01234567",
  "thread_ts": msg.ts,
  "text": "Deploy complete!"
})
```

---

### slack_add_reaction

Adds an emoji reaction to a message.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `channel_id` | string | Yes | Channel containing the message |
| `timestamp` | string | Yes | Message timestamp |
| `reaction` | string | Yes | Emoji name (no colons) |

**Common Emoji Names:**
| Emoji | Name |
|-------|------|
| ✅ | `white_check_mark` |
| ❌ | `x` |
| 👍 | `thumbsup` |
| 👀 | `eyes` |
| 🚀 | `rocket` |
| 🔴 | `red_circle` |
| 🟢 | `large_green_circle` |
| ⏳ | `hourglass_flowing_sand` |
| 🎉 | `tada` |
| 🔥 | `fire` |
| 🚨 | `rotating_light` |

**Example:**
```javascript
slack_add_reaction({
  "channel_id": "C01234567",
  "timestamp": "1234567890.123456",
  "reaction": "rocket"
})
```

---

### slack_get_channel_history

Retrieves recent messages from a channel.

**Parameters:**
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `channel_id` | string | Yes | — | Channel ID |
| `limit` | number | No | 10 | Number of messages |

**Response Fields:**
Each message includes:
- `ts` — Timestamp (use as thread_ts for replies)
- `user` — User ID of the sender
- `text` — Message content
- `thread_ts` — Present if the message has a thread
- `reply_count` — Number of thread replies (if threaded)

**Example:**
```javascript
slack_get_channel_history({
  "channel_id": "C01234567",
  "limit": 25
})
```

---

### slack_get_thread_replies

Gets all replies in a message thread.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `channel_id` | string | Yes | Channel containing the thread |
| `thread_ts` | string | Yes | Parent message timestamp |

**Example:**
```javascript
slack_get_thread_replies({
  "channel_id": "C01234567",
  "thread_ts": "1234567890.123456"
})
```

---

### slack_get_users

Lists workspace users with basic profile info.

**Parameters:**
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `cursor` | string | No | — | Pagination cursor |
| `limit` | number | No | 100 | Max users (max 200) |

**Example:**
```javascript
slack_get_users({ "limit": 50 })
```

---

### slack_get_user_profile

Gets detailed profile for a specific user.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `user_id` | string | Yes | User ID (e.g. `U01234567`) |

**Response includes:** Display name, real name, email, title, status, avatar URL, timezone.

**Example:**
```javascript
slack_get_user_profile({ "user_id": "U01234567" })
```

---

## Common Workflows

### 1. CI/CD Pipeline Notifications

Post build/deploy status to a channel with threaded updates:

```javascript
// Post initial build notification
const build = slack_post_message({
  "channel_id": "C_BUILDS",
  "text": "🔨 *Build Started*\n• Branch: `feature/auth`\n• Triggered by: <@U_DEV>"
})

// Update with test results in thread
slack_reply_to_thread({
  "channel_id": "C_BUILDS",
  "thread_ts": build.ts,
  "text": "✅ Tests passed (142/142)\n⏱ Duration: 2m 18s"
})

// Update with deploy status
slack_reply_to_thread({
  "channel_id": "C_BUILDS",
  "thread_ts": build.ts,
  "text": "🚀 Deployed to staging at https://staging.example.com"
})

// React with success
slack_add_reaction({
  "channel_id": "C_BUILDS",
  "timestamp": build.ts,
  "reaction": "white_check_mark"
})
```

### 2. Incident Management

Coordinate incident response through Slack:

```javascript
// Declare incident
const incident = slack_post_message({
  "channel_id": "C_INCIDENTS",
  "text": "🚨 *SEV-2 INCIDENT*: Payment processing failures\n• Impact: 5% of checkout attempts failing\n• Started: 14:32 UTC"
})

// Post investigation updates
slack_reply_to_thread({
  "channel_id": "C_INCIDENTS",
  "thread_ts": incident.ts,
  "text": "📊 Root cause identified: Database connection pool exhausted on db-primary-2"
})

// Post resolution
slack_reply_to_thread({
  "channel_id": "C_INCIDENTS",
  "thread_ts": incident.ts,
  "text": "✅ *RESOLVED*: Connection pool limit increased, all systems nominal\n• Duration: 23 minutes\n• Postmortem scheduled for tomorrow"
})

slack_add_reaction({
  "channel_id": "C_INCIDENTS",
  "timestamp": incident.ts,
  "reaction": "large_green_circle"
})
```

### 3. Channel Digest

Summarize recent activity from a channel:

```javascript
// Get recent messages
const messages = slack_get_channel_history({
  "channel_id": "C_ENGINEERING",
  "limit": 50
})

// For messages with threads, get the full discussion
for (const msg of messages) {
  if (msg.reply_count > 0) {
    const replies = slack_get_thread_replies({
      "channel_id": "C_ENGINEERING",
      "thread_ts": msg.ts
    })
    // Process replies...
  }
}

// Look up who posted key messages
const profile = slack_get_user_profile({
  "user_id": messages[0].user
})
```

### 4. Team Directory Lookup

Find team members and their details:

```javascript
// List all users
const users = slack_get_users({ "limit": 200 })

// Get detailed profile for a specific person
const profile = slack_get_user_profile({
  "user_id": "U01234567"
})
// Returns: name, title, email, timezone, status
```

---

## Slack Message Formatting Tips

### Mentions
- `<@U01234567>` — Mention a user by ID
- `<!channel>` — Notify everyone in the channel
- `<!here>` — Notify active members only
- `<!subteam^S01234567>` — Mention a user group

### Links
- `<https://example.com>` — Auto-linked URL
- `<https://example.com|Click here>` — Named link

### Emoji
Use emoji shortcodes without colons in `slack_add_reaction`, but with colons in message text:
- In messages: `:rocket: Deploy started`
- In reactions: `rocket` (no colons)

### Block Formatting
```
*Bold text*
_Italic text_
~Strikethrough~
`Inline code`
> Blockquote
```code block```
• Bullet point
1. Numbered list
```

---

## Error Handling

### Common Errors and Solutions

| Error | Cause | Solution |
|-------|-------|----------|
| `not_in_channel` | Bot not in channel | Add bot to channel via Slack UI |
| `channel_not_found` | Bad channel ID | Use `slack_list_channels` to find valid IDs |
| `invalid_auth` | Bad or missing token | Check `SLACK_BOT_TOKEN` env var |
| `missing_scope` | Insufficient permissions | Add scope in Slack app settings, reinstall |
| `no_text` | Empty message | Provide non-empty `text` parameter |
| `thread_not_found` | Bad `thread_ts` | Verify timestamp from channel history |
| `already_reacted` | Duplicate reaction | Reaction already exists, safe to ignore |
| `too_many_attachments` | Message too complex | Simplify message content |
| `ratelimited` | Too many API calls | Wait and retry (check `Retry-After` header) |

### Rate Limiting

Slack enforces rate limits per method. If you hit a limit:
1. The error response includes a `Retry-After` header (seconds)
2. Wait that duration before retrying
3. Space out automated messages (1-2 seconds between calls)

### Bot Permissions Checklist

If tools aren't working, verify these scopes are configured:

| Tool | Required Scope |
|------|---------------|
| `slack_list_channels` | `channels:read` |
| `slack_post_message` | `chat:write` |
| `slack_reply_to_thread` | `chat:write` |
| `slack_add_reaction` | `reactions:write` |
| `slack_get_channel_history` | `channels:history` |
| `slack_get_thread_replies` | `channels:history` |
| `slack_get_users` | `users:read` |
| `slack_get_user_profile` | `users.profile:read` |

---

## Tips

1. **Always discover channels first** — Don't guess channel IDs; use `slack_list_channels`
2. **Thread everything** — Use threads for related messages to keep channels readable
3. **React as acknowledgment** — A ✅ reaction is faster than typing "done"
4. **Paginate large workspaces** — Use `cursor` for workspaces with 200+ channels or users
5. **Format messages well** — Use mrkdwn for readable, structured messages
6. **Restrict channel access** — Set `SLACK_CHANNEL_IDS` to limit bot scope in production
7. **Check bot membership** — The bot must be added to a channel before it can read or post
8. **Use timestamps carefully** — Message timestamps (`ts`) are unique identifiers; preserve their full precision
