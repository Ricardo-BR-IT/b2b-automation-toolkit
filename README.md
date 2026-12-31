# B2B Automation, Data Extraction & AI RAG Toolkit (Apify + Python + n8n + MCP)

Production-ready, pay-per-event **web data extraction APIs** built for **AI Agents (MCP / LangChain / LlamaIndex)**, **n8n / Make workflows**, **B2B Lead Generation**, **SEO Audits**, and **Competitive Pricing Intelligence** — with **zero monthly subscription lock-in**.

---

## Top Production Actors (Ready to Run via REST API, Python, Node.js, n8n & MCP)

| Category | Actor / API | What It Extracts | Run / API Docs |
|---|---|---|---|
| **Brand & Launch Intelligence** | **Trustpilot & Product Hunt Brand Sentiment Spy** | Live Product Hunt launches (40+ items/run) & paginated Trustpilot reviews with sentiment & verified flags | [Open on Apify Store →](https://apify.com/ricardo_dev/trustpilot-ph-sentiment-spy) |
| **Brazil B2B Leads** | **Brazil CNPJ B2B Leads Enricher & Scorer** | Official Brazilian company data (Razão Social, CNAE, QSA partners, address, capital, status & B2B lead score) | [Open on Apify Store →](https://apify.com/ricardo_dev/brazil-cnpj-b2b-leads-enricher) |
| **AI & RAG Pipelines** | **AI RAG & LLM Knowledge Base Clean Markdown Crawler** | Boilerplate-free Markdown from docs/blogs with semantic chunking & GPT/Claude token counts | [Open on Apify Store →](https://apify.com/ricardo_dev/ai-rag-markdown-crawler) |
| **YouTube & Content AI** | **YouTube Transcript, Metadata & Channel Analytics** | Full timestamped transcripts, view counts, duration, keywords & channel uploads | [Open on Apify Store →](https://apify.com/ricardo_dev/youtube-transcript-channel-analytics) |
| **Technical SEO** | **Sitemap & Broken Link SEO Health Crawler** | Concurrent `sitemap.xml` & page link auditor returning HTTP status, redirects & latency (ms) per URL | [Open on Apify Store →](https://apify.com/ricardo_dev/sitemap-broken-link-crawler) |
| **SaaS Intelligence** | **SaaS Competitor Pricing & Plan Tier Monitor** | Structured competitor pricing tiers, billing intervals & feature tables | [Open on Apify Store →](https://apify.com/ricardo_dev/saas-pricing-monitor) |
| **E-Commerce** | **Shopify & WooCommerce Catalog & Price Drop Spy** | Real-time SKUs, variants, stock status & price drops from any Shopify/WooCommerce store | [Open on Apify Store →](https://apify.com/ricardo_dev/shopify-woocommerce-spy) |
| **B2B Lead Enrichment** | **B2B Lead & Contact Intelligence Enricher** | Verified business emails, phone numbers, social handles & JSON-LD organization profiles | [Open on Apify Store →](https://apify.com/ricardo_dev/b2b-lead-contact-enricher) |
| **Developer Recruiting** | **GitHub Developer Talent, Maintainer & OSS Growth Scout** | Open-source maintainer profiles, repo momentum, languages & public contact signals | [Open on Apify Store →](https://apify.com/ricardo_dev/github-oss-talent-scout) |
| **Local B2B Directory** | **Local Business Directory, Geo Coordinates & Review Harvester** | Local business NAP, latitude/longitude, ratings & schema.org records | [Open on Apify Store →](https://apify.com/ricardo_dev/local-business-schema-harvester) |

---

## Quick Start (Python — 5 Lines)

```bash
pip install apify-client
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_API_TOKEN")

# Example: Extract 40 live Product Hunt launches / brand signals in <1 second
run = client.actor("ricardo_dev/trustpilot-ph-sentiment-spy").call(run_input={
    "startUrls": [{"url": "https://www.producthunt.com/feed"}],
    "maxItems": 40
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(f"[{item['source']}] {item['title']} — {item['reviewUrl']}")
```

## Quick Start (n8n / Make / cURL)

Call any Actor synchronously and get JSON items back in one HTTP POST:

```bash
curl -X POST "https://api.apify.com/v2/acts/ricardo_dev~sitemap-broken-link-crawler/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"startUrls": [{"url": "https://apify.com/sitemap.xml"}], "maxLinksToCheck": 25}'
```

## Enterprise & Custom Integrations
Need dedicated webhooks, Microsoft Teams / Stripe integrations, or custom B2B crawlers?
- Contact: `ventures@cronorio.com.br`
- Web Portal: https://www.cronorio.com.br/venture-studio/
