# Free web search providers for AI agents (researched 2026-12-23)

Summary of keyless and free-keyed web search APIs suitable for an agent harness like Freeblood.
Quotas and terms change often — verify before depending on them.

## Keyless (no API key)

| Route | Free? | Quota / limit | Best for | Notes |
|---|---|---|---|---|
| Tavily keyless (`X-Tavily-Access-Mode: keyless` / remote MCP) | Yes | unpublished rate limit; Search + Extract only | snippets + extract | official; crawl/map/research need a key |
| Exa MCP (`https://mcp.exa.ai/mcp`) | Yes | unpublished free rate limit; 429 at cap | semantic snippets + fetch | official |
| Parallel MCP (`https://mcp.parallel.ai/mcp`) | Yes | anonymous lower limits; `web_search`, `web_fetch`, `web_decisions`, `image_search` | snippets + fetch + typed answers | no account/card; `web_research` needs sign-in |
| You.com MCP (`https://api.you.com/mcp?profile=free`) | Yes | 100 queries/day + short-window limits | snippets | official keyless profile |
| Firecrawl keyless (hosted MCP/CLI/SDK) | Yes | two per-IP daily caps (unpublished), 429 | full-page Markdown + search | official; crawl/map/extract need key |
| Jina Reader (`https://r.jina.ai/<url>`) | Yes | 20 RPM keyless (Reader only; Search needs key) | full-page fetch → Markdown | official |
| Wikipedia / Wikimedia APIs | Yes | 200 req/min with compliant User-Agent (10/min anonymous) | reference/entity facts | CC-BY-SA attribution |
| SearXNG (self-hosted) | Yes | your server; upstream engines may CAPTCHA | snippets + news | AGPL; enable `json` format; public instances usually disable JSON |
| Marginalia | Yes (non-commercial) | `public` test key very limited; free key ~1,000/day, 15 QPM | indie/small-web | CC-BY-NC-SA; commercial needs paid key |
| DuckDuckGo HTML/Lite (`ddgs`) | Yes | unpublished; 202/429 on bursts | snippets/news fallback | unofficial scraper; ToS bars framing/resale |
| DuckDuckGo Instant Answer API | Yes | most queries empty | entity/definition lookups only | not a web-results API |

## Free API-key tiers (recurring)

| Provider | Free allowance | Card? | Best for | Notes |
|---|---|---|---|---|
| Tavily | 1,000 credits/mo | No | snippets + extract/crawl/research | resets 1st; keyless also available |
| Exa | $10 credits/mo (~2,500 Lite) | No | semantic snippets + contents | first team only; no rollover |
| Firecrawl | 1,000 credits/mo | No | full-page fetch + search | crawl/map/extract need key; OSS self-host |
| Bright Data SERP | 5,000 credits/mo | No | Google/Bing/DDG/Yandex/Baidu/Yahoo/Naver snippets | largest recurring no-card allowance; PAYG $1.50/1k |
| You.com | $10 signup + $90 after verification (expire 60–90 days) | No | snippets/news + extract | $5/1k after |
| Linkup | $20 credit/mo (~4,000 standard searches) | No for eligible professional email | snippets + fetch + research | $5/1k |
| Parallel | $5 credit/mo + up to $80 signup | Yes | snippets + fetch + research | keyless MCP free at lower limits |
| Staan (Ecosia/Qwant JV) | 2,000 credits/mo | Not stated | European independent-index snippets | new 2026; €2/1k Web, €4/1k AI |
| SerpApi | 250 searches/mo, 50/hour | No | multi-engine snippets/news | $25/1k after |
| ScaleSerp | 125 searches/mo | Not stated | Google SERP | paid from ~$23–29/mo |
| Zenserp | 50 searches/mo (Google only) | Not stated | Google SERP | paid from $49.99/25k |
| Brave Search API | **No free plan** since Feb 2026; $5 credit/mo (~1,000 requests) | Yes | independent index; snippets/news/LLM Context | ToS bars storage beyond transient use and AI training/eval |
| Gemini grounding | 5,000 free grounded searches/mo (Gemini 3+), 1,500/day cap | No | grounded answers with citations | not raw SERP; token costs extra |
| Ollama web search | free tier with free Ollama account (quota unpublished) | No | snippets + `web_fetch` | key required; max 10 results |
| Jina AI (keyed) | 10M free tokens/new key | No | full-page fetch + search | Reader 500 RPM; Search 100 RPM |

## One-time credits / trials

| Provider | One-time free allowance | Card? | Notes |
|---|---|---|---|
| Serper | 2,500 queries | No | Google SERP JSON/news; packs from $50/50k, expire 6 months |
| SearchApi | 100 requests | No | multi-engine |
| ScrapingBee | 1,000 credits | No | scraping + Google Search endpoint |
| Serply | 2,500 credits (expire 30 days) | No | Google/news/maps |
| ValueSERP | 100 searches | No (reported) | Google SERP |
| cloro | 500 credits/mo (conflicting: up to 3,000) | Not stated | Google + AI engines |
| SpecStream | $2 credit (~2,000 searches) | No | SERP/Google JSON + extract |
| Serpex | 200 credits (some pages 1,000) | No | snippets + page content |
| String | $5 credit with work email; 50 keyless req/day per IP | No | new entrant |

## No free tier / paid-only / retired

| Provider | Free? | Access | Price | Notes |
|---|---|---|---|---|
| Perplexity Search / Sonar | No API free credits | paid key | Search $5/1k (`fast` $1/1k) + tokens | Pro/Max subscription does not include API credits |
| xAI `web_search` / `x_search` | No documented free credits | paid key | $5/1k calls + tokens | old Live Search `search_parameters` returns HTTP 410 |
| OpenAI `web_search` | No | paid key | $10/1k calls + search content tokens | Responses API tool |
| Anthropic web search | No | paid key | $10/1k searches + tokens | Claude API tool |
| OpenRouter web plugin | No | paid credits | $4/1k web results | extra cost even on free models |
| Kagi API | No (100-search trial) | paid key | $12/1k Search, $4/1k Extract | |
| Mojeek | No (Startup signup credit) | paid key + card | £2/1k Startup, £3/1k Business | |
| Yandex Search API | No | paid key + billing | ~$4/1k day, $3/1k night | |
| Google Custom Search JSON API | Existing customers only: 100/day | paid key | $5/1k after | closed to new customers Jan 2026; shuts down Jan 1, 2027 |
| Bing Search API | No (retired) | n/a | n/a | retired Aug 11, 2025 |
| Startpage / Ecosia / Qwant direct / Yahoo | No public API | n/a | n/a | Ecosia/Qwant via Staan |

## Recommendation for a CLI agent harness

1. **Keyless primary:** Parallel MCP (`https://mcp.parallel.ai/mcp`) or Exa MCP
   (`https://mcp.exa.ai/mcp`) — official, no key, snippets + fetch.
2. **Keyless fallbacks:** Tavily keyless, Firecrawl keyless (Markdown fetch), Jina Reader, You.com
   keyless MCP (hard 100/day cap).
3. **Zero-SaaS backstop:** self-hosted SearXNG (JSON enabled) + Wikipedia/Wikimedia REST. Keep
   DuckDuckGo HTML scraping only as a last resort.
4. **First free keys to add:** `TAVILY_API_KEY` (1,000/mo, no card), `EXA_API_KEY` ($10/mo, no
   card), `FIRECRAWL_API_KEY` (1,000/mo, no card), `BRIGHTDATA_API_KEY` (5,000/mo, no card) or
   Serper (2,500 one-time) for Google SERP; Staan (2,000/mo) for an independent EU index; Gemini
   grounding (5,000/mo) if already using Gemini.
5. **Selection logic:** `TAVILY_API_KEY` → Tavily; `EXA_API_KEY` → Exa; else Parallel/Exa MCP;
   fallback SearXNG/Wikipedia. Handle 429/202 with backoff and cache results.

## Key sources

- Bing retirement: https://learn.microsoft.com/en-us/lifecycle/announcements/bing-search-api-retirement
- Google CSE: https://developers.google.com/custom-search/v1/overview
- Gemini grounding: https://ai.google.dev/gemini-api/docs/pricing
- Tavily keyless: https://docs.tavily.com/documentation/keyless
- Exa: https://exa.ai/pricing ; https://exa.ai/docs/get-started/exa-mcp.md
- Brave: https://brave.com/search/api
- You.com: https://you.com/pricing ; https://api.you.com/
- Firecrawl: https://firecrawl.com/pricing ; https://docs.firecrawl.dev/mcp-server/keyless
- Jina: https://jina.ai/reader
- Bright Data SERP: https://brightdata.com/pricing/serp
- Serper/SerpApi: https://serper.dev/ ; https://serpapi.com/pricing
- Parallel MCP: https://docs.parallel.ai/integrations/mcp/quickstart.md
- Staan: https://staan.ai/pricing
- Perplexity: https://docs.perplexity.ai/docs/getting-started/pricing
- xAI: https://docs.grok.com/developers/tools/tool-usage-details
- OpenAI: https://platform.openai.com/docs/pricing
- Anthropic: https://docs.anthropic.com/en/docs/build-with-claude/tool-use/web-search-tool
- Ollama: https://docs.ollama.com/capabilities/web-search
- Wikimedia rate limits: https://www.mediawiki.org/wiki/Wikimedia_APIs/Rate_limits
- SearXNG: https://docs.searxng.org/
- Marginalia: https://about.marginalia-search.com/article/api
- Kagi: https://kagi.com/api/pricing
- Linkup: https://linkup.so/pricing ; Parallel: https://parallel.ai/pricing
