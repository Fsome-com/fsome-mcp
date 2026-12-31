# FSOME MCP Server

FSOME gives AI assistants B2B sales data: 48.6M human-verified contacts with work email and mobile, 16.4M+ companies, and daily funding, acquisition, investment, news and leadership signals. The server is remote, so there is nothing to install or run.

- **Endpoint:** `https://fsome.com/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth 2.1 in the browser, or `Authorization: Bearer <FSOME API key>` ([make a key](https://fsome.com/my-account#api-keys))
- **Tools:** 18, all read-only
- **Plans:** included in every plan, also in the [7-day trial](https://fsome.com) with 1,000 contacts

This repository holds the registry entry, setup guides and plugins. The server itself runs at fsome.com.

## Set up

### Claude (web and desktop)

Settings, Connectors, **Add custom connector**. Paste `https://fsome.com/mcp`, connect and sign in.

### Claude Code

```bash
claude mcp add --transport http fsome https://fsome.com/mcp
```

Then type `/mcp` and sign in. Or use the plugin, see below.

### Cursor

`.cursor/mcp.json` in your project, or `~/.cursor/mcp.json` for all projects:

```json
{ "mcpServers": { "fsome": { "url": "https://fsome.com/mcp" } } }
```

### VS Code

`.vscode/mcp.json`:

```json
{ "servers": { "fsome": { "type": "http", "url": "https://fsome.com/mcp" } } }
```

### Gemini CLI

```bash
gemini extensions install https://github.com/Fsome-com/fsome-mcp
```

Then `/mcp auth fsome` to sign in.

### Other clients, with an API key

```json
{
  "mcpServers": {
    "fsome": {
      "type": "http",
      "url": "https://fsome.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_FSOME_API_KEY" }
    }
  }
}
```

Keep the key out of files you share or commit.

## Use FSOME as a Claude plugin

The plugin connects the server and adds three skills: prospecting, enrichment and signals. In Claude Code:

```
/plugin marketplace add Fsome-com/fsome-mcp
/plugin install fsome@fsome
```

The same repository is a Cursor plugin (`.cursor-plugin/`) and a Gemini CLI extension (`gemini-extension.json`).

## Ask for

- "Find VP Sales at Series A fintech companies in Germany with a verified mobile"
- "Which companies raised a Series B this week?"
- "Enrich these 10 work emails"

## Tools

| Tool | What it does |
|---|---|
| `find_company` | Find a company by domain, name or LinkedIn page (free) |
| `search_companies` | Search companies by industry, size, country, funding and more |
| `get_company` | One company profile |
| `search_contacts` | Search contacts by title, level, country, company and more |
| `enrich_contacts` | Look up people you already have by email, LinkedIn URL, or name and company |
| `get_contact` | One contact record |
| `get_company_contacts` | Contacts at one company |
| `search_executives` | Search founders, executives and investors |
| `get_executive` | One founder or executive profile |
| `get_company_events` | Timeline of one company: funding, M&A, IPO, leadership, news |
| `search_funding_rounds` | Search funding rounds |
| `search_acquisitions` | Search acquisitions |
| `search_investments` | Search investments |
| `search_news` | Search news |
| `count_records` | Count matches before fetching them (free) |
| `autocomplete_values` | Turn words into exact filter values (free) |
| `list_filters` | List tables and filters (free) |
| `get_usage` | What is left on the plan (free) |

Records use credits of your plan. Counting, filter lists and usage are free, and so is an empty answer. [examples/](examples) shows what a tool returns.

## Links

- [Guide](https://fsome.com/platform/mcp)
- [API documentation](https://fsome.com/api-docs)
- [Privacy](https://fsome.com/privacy#mcp)
- Help: support@fsome.com
