# Hacker News Newest Tech Launches & Jobs Feed — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://news.ycombinator.com/jobs` in seconds — with **zero headless browser overhead** (`cheerio` engine) and **Pay-Per-Event** pricing (`$0.006` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/hn-whoishiring-jobs
- **Apify Actor ID:** `furkan_orbeyi/hn-whoishiring-jobs`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-hn-whoishiring-jobs": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/hn-whoishiring-jobs"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "QuestDB (YC S20) Is Hiring a Core Database Engineer",
  "link": "https://questdb.com/careers/core-database-engineer/",
  "meta": "(questdb.com)",
  "_sourceUrl": "https://news.ycombinator.com/jobs",
  "_extractedAt": "2026-12-10T12:03:43.512Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~hn-whoishiring-jobs/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
