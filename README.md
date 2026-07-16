# claude-skill-yandex-search-api

A [Claude and agent skill](https://agentskills.io/specification) that returns structured Yandex search results without an official API key, powered by the [Yandex Search Scraper](https://apify.com/johnvc/Scrape-Yandex?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

One query returns the full Yandex SERP as JSON: organic results with positions, snippets, and sitelinks, plus optional ads, knowledge graph, and inline media, targeted by Yandex domain, language, and any of 123,000 plus lr region IDs. Built for SEO and market research in Russian-speaking markets.

## Install

```bash
npx skills add johnisanerd/claude-skill-yandex-search-api
```

The skill lives in the `apify-yandex-search-api/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Yandex Search Scraper](https://apify.com/johnvc/Scrape-Yandex?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-yandex-image-search-api](https://github.com/johnisanerd/claude-skill-yandex-image-search-api)
