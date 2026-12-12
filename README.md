# Production Streamable HTTP MCP Servers for AI Agents

A suite of **6 zero-browser, ultra-lightweight (256 MB RAM) Streamable HTTP MCP Servers** hosted on [Apify Store](https://apify.com/innocuous_hologram) and published in the **Official MCP Registry** (`io.github.Lucasyeer/*`).

Every server is engineered for **Claude, Cursor, Windsurf, VS Code Copilot, OpenAI Agents, LangChain, CrewAI, and n8n**:
- **Streamable HTTP MCP (`/mcp`)** + Batch Actor + REST API — zero local setup, zero headless browsers, zero proxies required
- **28 verified live MCP tools** powered strictly by official public APIs & protocols (SEC EDGAR, IANA RDAP, DNS-over-HTTPS, GitHub/HN/arXiv APIs, RFC email/MX standards)
- **Predictable Pay-Per-Event (PPE)** pricing (platform compute included; Apify gives every new account **$5/month free usage** to test immediately)
- **Hardened security**: `LIMITED_PERMISSIONS`, strict SSRF guards, zero cookies or third-party credentials needed

---

## Live MCP Server Portfolio (6 Servers · 28 Tools)

| # | MCP Server (Apify Store) | Official MCP Registry ID | Tools | Live 1-Click Demo | Streamable HTTP Endpoint |
| :-: | :--- | :--- | :-: | :--- | :--- |
| **1** | **[SEC EDGAR Filings, XBRL, Form 4 & Form D MCP](https://apify.com/innocuous_hologram/sec-edgar-mcp-actor)** | `io.github.Lucasyeer/sec-edgar-mcp` | **6** | [NVDA & AAPL 3-Yr XBRL Demo](https://apify.com/innocuous_hologram/sec-edgar-mcp-actor/examples/sec-edgar-nvda-aapl-xbrl-demo) | `https://innocuous-hologram--sec-edgar-mcp-actor.apify.actor/mcp` |
| **2** | **[Domain WHOIS, RDAP, DNS/DMARC, SSL & Tech Stack MCP](https://apify.com/innocuous_hologram/domain-intel-mcp-actor)** | `io.github.Lucasyeer/domain-intel-mcp` | **5** | [Stripe & Apify Domain Audit Demo](https://apify.com/innocuous_hologram/domain-intel-mcp-actor/examples/domain-intel-saas-audit-demo) | `https://innocuous-hologram--domain-intel-mcp-actor.apify.actor/mcp` |
| **3** | **[AI Readiness, llms.txt, robots.txt AI Bots & GEO/AEO MCP](https://apify.com/innocuous_hologram/ai-readiness-geo-mcp-actor)** | `io.github.Lucasyeer/ai-readiness-geo-mcp` | **5** | [Docs AI-GEO Audit Demo](https://apify.com/innocuous_hologram/ai-readiness-geo-mcp-actor/examples/ai-geo-readiness-audit-demo) | `https://innocuous-hologram--ai-readiness-geo-mcp-actor.apify.actor/mcp` |
| **4** | **[PDF to Markdown, RAG Chunks & Metadata Extractor MCP](https://apify.com/innocuous_hologram/pdf-to-markdown-mcp-actor)** | `io.github.Lucasyeer/pdf-to-markdown-mcp` | **4** | [arXiv Attention RAG Demo](https://apify.com/innocuous_hologram/pdf-to-markdown-mcp-actor/examples/pdf-arxiv-attention-rag-demo) | `https://innocuous-hologram--pdf-to-markdown-mcp-actor.apify.actor/mcp` |
| **5** | **[GitHub, Hacker News, arXiv & RSS AI/Dev Intel MCP](https://apify.com/innocuous_hologram/dev-ai-intel-mcp-actor)** | `io.github.Lucasyeer/dev-ai-intel-mcp` | **5** | [Daily MCP Topic Digest Demo](https://apify.com/innocuous_hologram/dev-ai-intel-mcp-actor/examples/dev-ai-mcp-daily-digest-demo) | `https://innocuous-hologram--dev-ai-intel-mcp-actor.apify.actor/mcp` |
| **6** | **[Bulk Email Verifier, Disposable Filter & Deliverability MCP](https://apify.com/innocuous_hologram/email-verifier-mcp-actor)** | `io.github.Lucasyeer/email-verifier-mcp` | **3** | [B2B Lead Hygiene Demo](https://apify.com/innocuous_hologram/email-verifier-mcp-actor/examples/email-verifier-b2b-lead-demo) | `https://innocuous-hologram--email-verifier-mcp-actor.apify.actor/mcp` |

---

## Quick Start (Cursor / Claude / Windsurf / VS Code)

1. Grab your free Apify API token from [Apify Console → Integrations](https://console.apify.com/settings/integrations) (free tier includes **$5/month usage**).
2. Add any or all servers to your MCP client config (full multi-server file in [`mcp-clients-config.json`](./mcp-clients-config.json)):

```json
{
  "mcpServers": {
    "sec-edgar": {
      "url": "https://innocuous-hologram--sec-edgar-mcp-actor.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "domain-intel": {
      "url": "https://innocuous-hologram--domain-intel-mcp-actor.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "ai-readiness-geo": {
      "url": "https://innocuous-hologram--ai-readiness-geo-mcp-actor.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "pdf-to-markdown": {
      "url": "https://innocuous-hologram--pdf-to-markdown-mcp-actor.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "dev-ai-intel": {
      "url": "https://innocuous-hologram--dev-ai-intel-mcp-actor.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "email-verifier": {
      "url": "https://innocuous-hologram--email-verifier-mcp-actor.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

### Verify with `curl` (JSON-RPC 2.0 Streamable HTTP)

```bash
curl -sS -X POST "https://innocuous-hologram--sec-edgar-mcp-actor.apify.actor/mcp"   -H "Authorization: Bearer $APIFY_TOKEN"   -H "Content-Type: application/json"   -H "Accept: application/json, text/event-stream"   -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Tool Catalog (28 Live Tools)

### 1. SEC EDGAR Filings, XBRL, Form 4 & Form D MCP
- `sec_company_filings` — 10-K, 10-Q, 8-K, DEF 14A, S-1 filings by ticker/CIK
- `sec_financials_xbrl` — Normalized XBRL financial statements (revenue, net income, EPS, FCF, assets)
- `sec_insider_trades_form4` — Parsed Form 4 XML insider buys/sells
- `sec_startup_funding_form_d` — Private startup funding filings (Form D XML)
- `sec_full_text_search` — Full-text EDGAR search across filings
- `sec_filing_text_extract` — Clean LLM-ready filing text extraction

### 2. Domain WHOIS, RDAP, DNS/DMARC, SSL & Tech Stack MCP
- `domain_full_audit` — End-to-end RDAP, email auth, SSL, and tech stack report
- `domain_rdap_whois` — Live IANA RDAP/WHOIS registrar, creation, and expiry dates
- `domain_dns_email_auth` — DNS-over-HTTPS SPF, DMARC, DKIM & MX deliverability scoring
- `domain_ssl_certificate` — Live TLS/SSL cert chain, SANs, and expiry inspection
- `domain_tech_stack` — HTTP headers, CDN, analytics, and framework fingerprinting

### 3. AI Readiness, `llms.txt`, `robots.txt` AI Bots & GEO/AEO MCP
- `geo_full_audit` — Full Generative Engine Optimization (GEO/AEO) audit & score
- `robots_ai_bots` — Access permissions across 16 AI crawlers (GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, etc.)
- `llms_txt_inspect` — Validates `/llms.txt` and `/llms-full.txt` compliance
- `sitemap_audit` — Streaming XML sitemap & freshness health audit
- `schema_geo_extract` — Extracts and audits Schema.org JSON-LD entities

### 4. PDF to Markdown, RAG Chunks & Metadata Extractor MCP
- `pdf_to_markdown` — Pure-JS PDF URL to clean LLM Markdown (auto-strips repeating headers/footers)
- `pdf_rag_chunks` — Token-budgeted overlapping chunks ready for vector databases
- `pdf_page_extract` — Page-by-page structured JSON extraction with page range filters
- `pdf_metadata_links` — PDF metadata, TOC outlines, embedded hyperlinks, and DOIs

### 5. GitHub, Hacker News, arXiv & RSS AI/Dev Intel MCP
- `ai_dev_daily_digest` — 3-in-1 topic intelligence combining rising GitHub repos, HN stories, and arXiv papers
- `github_repo_search` — Official GitHub API rising repository search with stars/topics
- `hacker_news_search` — Algolia search + Top / Best / Show HN / Ask HN feeds
- `arxiv_paper_search` — Latest arXiv preprints with direct PDF links and BibTeX citations
- `rss_atom_reader` — SSRF-hardened universal RSS 2.0 / Atom 1.0 / Podcast XML reader

### 6. Bulk Email Verifier, Disposable Filter & Deliverability MCP
- `verify_email` — Single email RFC syntax, disposable/role/B2B checks, MX + SPF/DMARC & typo correction
- `verify_emails_bulk` — High-throughput bulk lead hygiene verification
- `extract_and_verify_emails` — Extracts and verifies all emails from unstructured text

---

## Official Registry Manifests

Validated Official MCP Registry manifests (`2025-12-11` schema) for all 6 servers are included under [`servers/`](./servers/).

- **Apify Creator Profile**: [https://apify.com/innocuous_hologram](https://apify.com/innocuous_hologram)
- **Official MCP Registry Search**: [https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.Lucasyeer](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.Lucasyeer)
