# Local AI Score MCP server

Ask your assistant how often ChatGPT, Claude and Perplexity name your business. [Local AI Score](https://localaiscore.com/) asks these AIs the questions your customers ask and counts who gets recommended. This MCP server lets an assistant read your results. It is read-only.

The server is hosted, so there is nothing to install. This repository holds the documentation and the registry entry (`server.json`), not the server code. You need a Local AI Score account ([pricing](https://localaiscore.com/pricing/)).

**Endpoint:** `https://localaiscore.com/mcp` (Streamable HTTP)

## Connect

**Claude (web and desktop):** add a custom connector with the endpoint above and sign in through the window that opens (OAuth).

**Other clients:** create a key under **Connect AI** in your account and send it as a bearer token:

```json
{
  "mcpServers": {
    "local-ai-score": {
      "type": "http",
      "url": "https://localaiscore.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

The exact format of this file differs between clients.

## Tools

| Tool | What it returns |
|---|---|
| `list_companies` | Companies and markets in your account, with latest score and measurement dates |
| `get_score` | Share of answers that name a company, range to expect by chance, share per AI, rank, change and history |
| `get_ranking` | Companies the AIs named most often, for a company's questions or a whole market |
| `get_questions` | The customer questions asked, and how many answers per AI named the company |
| `get_sources` | Websites OpenAI and Claude cited most often |
| `get_tasks` | Open tasks, and what changed since finished ones |

Start with `list_companies`. The other tools need the `company_id` it returns.

## Example questions

- How often do AIs recommend us, and has that changed since last month?
- Which competitors are named more often than we are?
- Which websites do the AIs cite when they answer our customers' questions?

## Good to know

AI answers vary from one run to the next. The server only reports a change as up or down if it is larger than chance. The numbers come from the official APIs and can differ from what the apps show. [How we measure](https://localaiscore.com/methodology/).

Prefer plain HTTP? There is a [REST API](https://localaiscore.com/api/), a [Python client](https://github.com/localaiscore/localaiscore-python) and an [n8n node](https://github.com/localaiscore/n8n-nodes-localaiscore).

License: MIT (documentation and registry entry)
