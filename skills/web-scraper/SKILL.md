---
name: web-scraper
description: "Search the web semantically with Exa and extract content from JavaScript-heavy pages with Firecrawl. Use when asked to research a topic online, scrape a URL, find and extract web content, or build a search-then-scrape pipeline. Triggers on: \"search the web\", \"scrape this URL\", \"find pages about\", \"extract content from\", \"crawl\", \"web research\", \"JavaScript page\", \"SPA\", \"dynamic content\"."
---

# Web Scraper

- **Exa** — semantic/neural search to find relevant URLs by concept
- **Firecrawl** — headless-browser scraping for JS-rendered pages (SPAs, React, Vue, dynamic content)

## Setup

```python
import os
from exa_py import Exa
from firecrawl import FirecrawlApp

exa = Exa(api_key=os.environ["EXA_API_KEY"])
firecrawl = FirecrawlApp(api_key=os.environ["FIRECRAWL_API_KEY"])
```

## Workflows

### 1. Semantic search (Exa)

```python
# Find relevant URLs by concept — not just keywords
results = exa.search("companies using retrieval-augmented generation in production", num_results=5)
for r in results.results:
    print(r.url, r.title)

# Search + pull text in one call (skips Firecrawl for static pages)
results = exa.search_and_contents("your query", text=True, num_results=5)
for r in results.results:
    print(r.url)
    print(r.text[:500])
```

### 2. Scrape a JS-heavy page (Firecrawl)

Use Firecrawl when the page requires JavaScript to render (SPAs, dashboards, infinite scroll, login-gated content that needs a real browser).

```python
# Renders JS before extracting — handles React/Vue/Angular apps
result = firecrawl.scrape_url("https://app.example.com/dashboard", formats=["markdown"])
print(result.markdown)
```

### 3. Search → scrape pipeline

```python
# 1. Find relevant pages semantically
search_results = exa.search("topic to research", num_results=5)
urls = [r.url for r in search_results.results]

# 2. Scrape with JS rendering for full content
for url in urls:
    page = firecrawl.scrape_url(url, formats=["markdown"])
    print(f"## {url}\n{page.markdown[:1000]}\n")
```

### 4. Crawl a JS-rendered site

```python
# Crawl up to N pages, rendering JS on each
crawl = firecrawl.crawl_url("https://docs.example.com", limit=20)
for page in crawl.data:
    print(page.url, page.markdown[:200])
```

## When to use which tool

| Task | Tool |
|------|------|
| Find relevant URLs by concept | Exa search |
| Page uses React/Vue/Angular/SPA | Firecrawl (JS rendering) |
| Static HTML page, need clean text | Exa `search_and_contents` or Firecrawl |
| Discover all pages on a site | Firecrawl `crawl_url` |
| Research + extract in one step | Exa `search_and_contents` |

## Tips

- Exa understands **concepts**, not just keywords — describe what you're looking for in plain language
- Use Firecrawl whenever a page's content doesn't appear in `view-source` (it's JS-rendered)
- Firecrawl `formats=["markdown"]` strips boilerplate, nav, and ads automatically
- For large crawls, use `limit` to cap pages; use `map_url` first to see site structure
- Set API keys in environment: `EXA_API_KEY`, `FIRECRAWL_API_KEY`
