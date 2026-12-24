# Second Brain for Grok Bot and Cursor

Connects Grok Bot and Cursor to your own [Second Brain](https://www.thesecondbrain.dev): one memory shared across Grok, Claude, ChatGPT, Cursor and other AI tools, running in your own Cloudflare account.

Ask what you decided last month, save a preference once, and have it available in every tool you connect.

## Before you install

You need a Second Brain that is already running. If you don't have one, [set it up first](https://github.com/rahilp/second-brain-cloudflare#readme). This plugin only connects to it.

Have ready:

- **Your MCP URL:** your Worker address ending in `/mcp`, for example `https://second-brain.you.workers.dev/mcp`
- **Your token:** the password you chose when you set up Second Brain (`AUTH_TOKEN`), or your member token on a team brain

## Install

1. Find **Second Brain** in **Connect apps** (Grok Bot) or **Settings → Plugins** (Cursor).
2. Enter your **Second Brain MCP URL** and tap **Connect**.
3. Your Second Brain's sign-in page opens. Enter your token there. Never paste it into chat or the URL field.

Then try: "What do you know about my current projects?"

## What's included

| Component | What it does |
| --- | --- |
| `mcp.json` | Connects to the MCP URL you entered |
| `skills/second-brain-memory` | Teaches the agent when to look things up, when to save, and what not to save |

The tools come from your own Second Brain, so the list depends on the version you run. The main ones are `recall`, `remember`, `append`, `update`, `brief`, `forget` and `undo`. See the [full list](https://github.com/rahilp/second-brain-cloudflare#memory-tools).

## Sign-in

Everyone's Second Brain has its own URL, so there is no default and no shared server. Sign-in is OAuth against your own Worker, and the client registers itself, so there is no client ID or secret to enter.

## Privacy and network access

- **Where it connects:** only the MCP URL you enter. The plugin has no server of its own, no telemetry, and no scripts or hooks.
- **Where memories live:** in your own Cloudflare account.
- **What the AI tool sees:** anything the agent recalls or saves passes through Grok Bot or Cursor, under that product's own privacy terms.
- **What the agent can do:** read, add, change and forget the memories your token can access. Forgotten memories go to the trash first and can be restored, for 14 days by default.

To disconnect, remove the plugin. To cut off every connected app at once, send `POST /oauth/revoke-all` to your Worker with your admin token.

## Troubleshooting

| Problem | Try |
| --- | --- |
| Fails before the sign-in page opens | Check that the URL starts with `https://` and ends in `/mcp`. Grok Bot connects from the cloud, so your Worker must be reachable from the public internet. Cloudflare Access or bot blocking in front of it will stop the connection. |
| The token is rejected | Use the token from your Second Brain setup, not a Cloudflare API token. |
| Worked before, now fails | Remove the plugin, add it again and sign in. |

Still stuck? [Open an issue](https://github.com/rahilp/second-brain-plugin-grok/issues). Leave out your token and any private memories.

## License

[MIT](LICENSE)
