# Recordwire MCP server

Search U.S. companies, read their filing history, and get alerts for new companies and changes
to names, status, addresses, registered agents, and officers. Recordwire hosts the MCP server.

- **Server:** `https://api.recordwirehq.com/mcp` (Streamable HTTP)
- **Auth:** `Authorization: Bearer <key>`. Get a key at https://recordwirehq.com/app.
- **Docs:** https://recordwirehq.com/mcp and https://recordwirehq.com/docs
- **Same data over REST:** `https://api.recordwirehq.com/v1/...`

## Connect

Claude Code:

```sh
claude mcp add recordwire --transport http https://api.recordwirehq.com/mcp \
  --header "Authorization: Bearer $RECORDWIRE_API_KEY"
```

Cursor, Claude Desktop, or any client that takes a JSON config:

```json
{
  "mcpServers": {
    "recordwire": {
      "url": "https://api.recordwirehq.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

`initialize` and `tools/list` work without a key, so you can see the tools before signing up.

## Tools

| Tool | What it does |
|---|---|
| `search_businesses` | Find companies by name prefix, state, entity type, status, or formation date range |
| `get_business` | One company's current record: name, type, status, dates, addresses, registered agent, officers where published |
| `get_business_events` | One company's change history, oldest to newest |
| `search_events` | Change events across a state or all states, by type and date (e.g. every new formation since Monday) |
| `list_sources` | Check coverage and company counts by state |
| `create_subscription` | Get signed webhook POSTs when matching companies change |
| `list_subscriptions` | Your webhook subscriptions and their health |
| `delete_subscription` | Stop a subscription |
| `enable_subscription` | Resume a disabled subscription where delivery stopped |

## Coverage

Recordwire covers Colorado, Connecticut, Delaware, Florida, Idaho, Iowa, Massachusetts,
New York, Oregon, Pennsylvania, Texas, and Virginia.
[Compare fields and change events across all 12 states](https://recordwirehq.com/states).

## Example prompts

- "List Florida LLCs formed this week whose names start with Acme."
- "Has ACME LOGISTICS LLC in Virginia changed its registered agent or name since 2020?"
- "Which Colorado companies were dissolved in the last 30 days?"
- "How many new Delaware LLCs were formed this week, and which registered agents filed them?"

## Pricing

The [API and MCP plan](https://recordwirehq.com/#pricing) includes every covered state for
**$199/month or $1,990/year**. The 7-day free trial requires a card.

The [weekly CSV digest](https://recordwirehq.com/digest) costs **$19/month per state**.
Get last week's new companies by email right away, then a new file every Monday.

## Contact

brian@recordwirehq.com
