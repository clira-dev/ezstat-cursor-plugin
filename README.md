# EzStat plugin for Cursor

[EzStat](https://ezstat.dev/?ref=cursor-plugin) is a simple metrics API. One HTTPS POST records a count or a
value, stats create themselves, and charts render automatically. Setup takes minutes.
Existing StatHat code works by changing the base URL, and StatsD-style counters and
values work over plain HTTP.

This package lets your AI agent record and read metrics and manage alerts.

## What's inside

- **Skill `ezstat-metrics`:** teaches the agent when and how to record counters and
  values, read stats, set alerts, and instrument code safely (curl or MCP).
- **EzStat MCP server** (works on every plan, within plan limits) with seven tools:

| Tool | What it does |
| --- | --- |
| `track_metric` | Record a counter increment or a value |
| `list_stats` | List the account's stats and their type |
| `read_stat` | Latest value, recent series and a summary for one stat |
| `ask_ezstat` | Ask a plain-English question; the answer comes from your real data |
| `create_alert` | Webhook alert: above, below, % change, heartbeat, missing data, sustained |
| `list_alerts` | List alerts |
| `delete_alert` | Delete an alert |

## Install

Install from GitHub as a local plugin: clone this repository into Cursor's local
plugins folder, reload the window, and open Customize to confirm it is loaded. Set
`EZSTAT_API_KEY` in your environment or MCP settings (the plugin sends it as a Bearer header).

```sh
git clone https://github.com/clira-dev/ezstat-cursor-plugin ~/.cursor/plugins/local/ezstat
```

This plugin is not listed in the Cursor marketplace yet, so install it from GitHub as shown above.

**From a local checkout:** copy this folder to `~/.cursor/plugins/local/ezstat`, reload the window,
and open Customize to confirm the `ezstat-metrics` skill, the instrumentation rule and the
`ezstat` MCP server.

The plugin uses the hosted MCP server at `https://mcp.ezstat.dev` (MCP works on every plan, within plan limits) and sends your key as a
Bearer header. To run the server locally instead, add this to `.cursor/mcp.json`:

```json
{"mcpServers": {"ezstat": {"command": "npx", "args": ["-y", "ezstat-mcp-server"], "env": {"EZSTAT_API_KEY": "YOUR_KEY"}}}}
```

You need an EzStat API key: create one at https://ezstat.dev/?ref=cursor-plugin (the Free plan needs no card). MCP works on every plan, within plan limits.
Keep the key out of git; every option below reads it from your settings or environment.

## Plans

Free $0 (no card, 10 stats, 300,000 datapoints/month, 30-day retention). Indie $19, Pro $49, Scale $99 per month (USD). Threshold alerts by webhook or Slack from Indie up; Smart Alerts on Pro. MCP works on every plan, within plan limits. Email alerts are coming soon. See https://ezstat.dev/pricing?ref=cursor-plugin.

## Links

- Docs: https://ezstat.dev/docs?ref=cursor-plugin
- MCP server: https://ezstat.dev/mcp?ref=cursor-plugin · source https://github.com/clira-dev/ezstat-mcp-server (MIT)
- Agent-readable summary: https://ezstat.dev/llms.txt?ref=cursor-plugin

## License

MIT
