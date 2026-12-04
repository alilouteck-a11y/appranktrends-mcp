# AppRankTrends MCP server

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/alilouteck-a11y/appranktrends-mcp)

App Store and Google Play data for AI assistants (Claude, ChatGPT, Cursor, Windsurf and any MCP client):
live top charts, app details, reviews, keyword research, growth, new releases and removed apps.

- **Endpoint:** `https://appranktrends.com/api/mcp` (Streamable HTTP, no install needed)
- **Auth:** `Authorization: Bearer <API key>` or `?api_key=<API key>`
- **API key:** https://appranktrends.com/dashboard/api (included from the Pro plan, $19/month)
- **Docs:** https://appranktrends.com/mcp

## Tools

| Tool | What it returns |
|---|---|
| `search_apps` | Search Google Play or the App Store like a user would; results in store order |
| `get_app` | Full live details of one app: rating, ratings count, installs (Play), version, release notes, description, screenshots |
| `get_reviews` | Most recent user reviews of an app |
| `top_charts` | Live top chart (top_free, top_paid, top_grossing) for a country and category |
| `keyword_report` | Keyword research: popularity and difficulty scores (0–100), store autocomplete suggestions and the current top 10 apps |
| `keyword_suggestions` | Store search autocomplete suggestions for a prefix |
| `keyword_index` | Phrases used in app titles, with how many apps use them and their size (index, opportunities, rising) |
| `explore_market` | Filter 4M+ apps by keyword, category, release window, installs and ratings |
| `new_releases` | Apps released in the last N days |
| `growth` | Fastest-growing apps (early, breakout, rising) |
| `removed_apps` | Apps removed from the stores (confirmed twice), most recent first, with last known metrics |

## Connect

### Claude Code

```bash
claude mcp add --transport http appranktrends https://appranktrends.com/api/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

### Claude (claude.ai) and other clients that only take a URL

Add a custom connector with this URL:

```
https://appranktrends.com/api/mcp?api_key=YOUR_API_KEY
```

### Cursor / Windsurf / VS Code (`mcp.json`)

```json
{
  "mcpServers": {
    "appranktrends": {
      "url": "https://appranktrends.com/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

## Example prompts

- "What are the top free finance apps in Brazil on Google Play today?"
- "Find app niches in Health & Fitness where the top 10 apps have under 100k installs."
- "Which apps with 1M+ installs were removed from Google Play this week?"
- "Keyword report for 'habit tracker' on the US App Store: popularity, difficulty, who ranks."
- "Compare the last 50 reviews of Calm and Headspace and list the top complaints."

## About

AppRankTrends (https://appranktrends.com) is a free App Store and Google Play intelligence site:
top charts in 55 countries, download estimates, removed apps and keyword research, in 9 languages.
Not affiliated with Google or Apple.
